# BandwagonHost Speed Test 完全教程：如何正确测速搬瓦工 VPS？哪个机房最快？各节点延迟、路由追踪与下载速度实测对比（附全部套餐选购清单）

You just opened a BandwagonHost VPS, ran `speedtest-cli`, saw a number flash by, and immediately thought: "Is this fast? Is this what I paid for?" If that's you, this article is exactly what you need. BandwagonHost speed test is not a single number — it's a layered process: ping latency, route tracing, download/upload throughput, and the actual experience from your local network to a specific datacenter. Skip any layer and you'll end up buying the wrong plan or blaming the wrong server.

This guide walks through how to actually run a BandwagonHost speed test, what each result means, which datacenters to test against, and how to pick the right plan once you understand your own network. All official package links below use the affiliate tracking parameter `aff=79616`, combined with each plan's product ID (`pid`), so they point to the exact order page for that plan.

## Why BandwagonHost Speed Test Matters Before You Buy

A lot of people pick a plan based on price or a random reviewer's screenshot. That's a gamble. BandwagonHost runs more than a dozen datacenters — DC2 QNET, DC3 CN2, DC4 MCOM, DC6 CN2 GIA-E, DC8 ZNET, DC9 CN2 GIA, EUNL_9 in the Netherlands, JPOS_1 Softbank in Osaka, HK_8 Hong Kong CN2 GIA, Singapore, Tokyo, Dubai — and each one routes differently depending on whether you're on China Telecom, China Unicom, China Mobile, or an overseas ISP.

A speed test tells you three things before you spend money:

- **Latency**: how fast the first packet round-trips. Matters for SSH, gaming, interactive work.
- **Route quality**: whether your traffic rides a premium CN2 GIA backbone or gets dumped onto a congested 163 transit path.
- **Throughput**: real download/upload speed from your location, not the gigabit number on the spec sheet.

If you skip the test, you might buy a cheap KVM plan in DC8 and discover your China Mobile connection routes through 163 with 30% packet loss at peak hours. BandwagonHost speed test exists precisely to prevent that.

## BandwagonHost Speed Test: The Official Test IPs and Looking Glass

Before running anything, you need a target. BandwagonHost publishes test IPs and Looking Glass pages for each datacenter. These let you measure latency and download speed from your own network without owning a VPS yet.

| Datacenter | Location | Test IP | Looking Glass / Demo |
| --- | --- | --- | --- |
| HK_8 | Hong Kong CN2 GIA | 93.179.124.235 | hk.bwg.wiki |
| JPOS_1 | Osaka Softbank | 185.212.58.133 | jp.bwg.wiki |
| USCA_6 (DC6) | Los Angeles CN2 GIA-E | 173.242.113.114 | dc6.bwg.wiki |
| USCA_9 (DC9) | Los Angeles CN2 GIA | 89.208.246.192 | dc9.bwg.wiki |
| USCA_2 (DC2) | Los Angeles QNET | 104.225.153.186 | dc2.bwg.wiki |
| USCA_3 (DC3) | Los Angeles CN2 (QN) | 104.243.21.212 | dc3.bwg.wiki |
| USCA_4 (DC4) | Los Angeles MCOM | 104.245.188.20 | dc4.bwg.wiki |
| USCA_8 (DC8) | Los Angeles ZNET | 198.181.42.121 | dc8.bwg.wiki |
| USCA_FMT | Fremont | 174.137.48.242 | — |
| USNJ | New Jersey | 23.29.138.5 | — |
| USNY_2 | New York | 208.167.227.122 | — |
| EUNL_3 | Netherlands | 45.62.120.202 | — |

Open a terminal and run `ping` against a few of these IPs from your own machine. For a fuller picture, use the Looking Glass pages — they host 25MB and 100MB test files you can download with `wget` or `curl` to measure real throughput:

bash
wget -O /dev/null https://dc9.bwg.wiki/LookingGlass/LookingGlass/25MB.test


Or on Windows, just paste the URL into a browser and watch the download speed. That's your real-world speed to that datacenter, on your current ISP, at this hour. Repeat at peak time (China evening, around 20:00–23:00 Beijing time) to see worst-case behavior.

## The Four Core Methods of BandwagonHost Speed Test

A proper BandwagonHost speed test combines four tools. Each measures a different layer.

### 1. Ping and Latency

The simplest. From your local machine:

bash
ping 89.208.246.192


Typical ranges from China:

- Hong Kong CN2 GIA: 30–60 ms
- Tokyo / Osaka: 50–90 ms
- Los Angeles CN2 GIA-E (DC6 / DC9): 140–180 ms
- Los Angeles 163 / CN2 GT (DC3 / DC8): 150–200 ms
- Netherlands / New York: 200–280 ms

Latency tells you about responsiveness, not throughput. A 170 ms CN2 GIA link can still pull 200 Mbps; a 60 ms congested link can choke at 5 Mbps. Don't confuse the two.

### 2. Speedtest-CLI — Throughput

Once you own the VPS, log in via SSH and run Speedtest CLI to measure internal bandwidth:

bash
pip install speedtest-cli
speedtest-cli


This tests upload and download between your VPS and the nearest Speedtest.net server. It's useful for verifying that the plan delivers its rated port speed (1 Gbps, 2.5 Gbps, 5 Gbps, 10 Gbps depending on tier). It does **not** tell you how fast China users can reach the VPS — for that you need route tracing and real downloads from China.

### 3. bench.sh — All-in-One Server Benchmark

`bench.sh` is the de facto one-click BandwagonHost speed test script. It reports system info, disk I/O, and network speed from multiple global test nodes in a single run:

bash
wget -qO- bench.sh | bash


Or the Teddysun variant:

bash
wget -qO- https://raw.githubusercontent.com/teddysun/across/master/bench.sh | bash


Output includes CPU model, Geekbench-ish scores, SSD I/O in MB/s, and download speed from Cachefly, Linode Tokyo, Softbank, and other nodes. Treat the disk I/O number as a sanity check — anything above 400 MB/s on the NVMe EPYC nodes is healthy. The download numbers tell you how the VPS reaches the rest of the internet, not how China reaches the VPS.

### 4. BestTrace / NextTrace / MTR — Route Tracing

This is the layer most people skip and most regret skipping. Route tracing shows the actual hops your packets take. CN2 GIA-E routes look clean — a few hops through 59.43.x.x (the CN2 backbone) and into China. 163 routes bloat with congested public-transit hops and show packet loss at peak hours.

Run BestTrace on the VPS to see the return path back to your home IP:

bash
wget -qO- https://raw.githubusercontent.com/BlueSkyXN/BestTrace/master/besttrace.sh | bash
besttrace -q 1 your.home.ip.address


Or use NextTrace for a more modern, geo-IP-aware view:

bash
nexttrace your.home.ip.address


On Windows, WinMTR does the same thing graphically. What you're looking for: a CN2 GIA-E plan should show 59.43.x.x hops on the China side; a CN2 GT plan shows 59.43.x.x on the outbound but 202.97.x.x (163) on the return; a plain KVM plan may show 202.97.x.x both ways. The return path matters more than the outbound path, because that's the path your downloads take.

## Reading BandwagonHost Speed Test Results: What's Actually Good

People ask "what's a good score?" The honest answer depends on your use case. Here's a rough reference frame, based on community-reported results.

**For a China-Telecom user on DC9 CN2 GIA-E (2.5 Gbps plan):**

- Ping from east China: 150–170 ms
- Download from VPS to China: 80–200 Mbps depending on plan port speed and congestion
- Return route: clean 59.43.x.x CN2 backbone, near-zero packet loss

**For a China-Unicom user on DC3 CN2 GT:**

- Ping: 160–190 ms
- Download: 50–150 Mbps off-peak, can drop hard at peak
- Return route: mix of CN2 GT and 163, occasional loss

**For a China-Mobile user on a plain KVM DC8 plan:**

- Ping: 180–220 ms
- Download: highly variable, 20–100 Mbps, peak-hour loss common
- Route: 163 transit both ways

**For Hong Kong CN2 GIA (HK_8):**

- Ping from anywhere in China: 30–60 ms
- Download: 100–900 Mbps depending on plan
- Route: premium, but the plan is priced accordingly — $89.99/month for the entry tier

The pattern: latency correlates with geography, throughput correlates with port speed and route premium, and stability correlates with route premium. BandwagonHost speed test helps you see all three before committing.

## Which BandwagonHost Plan Should You Pick After Speed Testing

Once you've tested your local network against the test IPs and decided which datacenter family suits you, the next step is matching that to a plan. BandwagonHost splits plans into KVM (cheap, 163 / mixed routing), CN2 GIA-E (premium three-network CN2 GIA, DC6 / DC9 / JPOS_1 / EUNL_9), Singapore CN2 GIA, Osaka CN2 GIA, Tokyo CN2 GIA, Hong Kong CN2 GIA, and the newer Dubai E-commerce line.

Here's the full current plan matrix pulled from the official site, with affiliate-tracked order links. Each link carries `aff=79616` plus the plan's `pid`, so it lands directly on that plan's order page.

### Standard KVM VPS — Multiple Locations

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 20G KVM | 1 GB | 2 cores | 20 GB | 1 TB/mo | 1 Gbps | $49.99/year | [Order 20G KVM](https://bwh81.net/aff.php?aff=79616&pid=44) |
| 40G KVM | 2 GB | 3 cores | 40 GB | 2 TB/mo | 1 Gbps | $52.99/half year | [Order 40G KVM](https://bwh81.net/aff.php?aff=79616&pid=45) |
| 80G KVM | 4 GB | 4 cores | 80 GB | 3 TB/mo | 1 Gbps | $19.99/month | [Order 80G KVM](https://bwh81.net/aff.php?aff=79616&pid=46) |
| 160G KVM | 8 GB | 5 cores | 160 GB | 4 TB/mo | 1 Gbps | $39.99/month | [Order 160G KVM](https://bwh81.net/aff.php?aff=79616&pid=47) |
| 320G KVM | 16 GB | 6 cores | 320 GB | 5 TB/mo | 1 Gbps | $79.99/month | [Order 320G KVM](https://bwh81.net/aff.php?aff=79616&pid=48) |
| 480G KVM | 24 GB | 7 cores | 480 GB | 6 TB/mo | 1 Gbps | $119.99/month | [Order 480G KVM](https://bwh81.net/aff.php?aff=79616&pid=49) |

The 20G KVM at $49.99/year is the cheapest entry point. Good for learning, light VPN, low-traffic personal sites. Don't expect premium China routing — test before committing.

### CN2 GIA ECOMMERCE — Premium Three-Network CN2 GIA (DC6 / DC9 / JPOS_1 / EUNL_9)

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CN2 GIA-E 20G | 1 GB | 2 cores | 20 GB | 1 TB/mo | 2.5 Gbps | $49.99/quarter · $169.99/year | [Order CN2 GIA-E 20G](https://bwh81.net/aff.php?aff=79616&pid=87) |
| CN2 GIA-E 40G | 2 GB | 3 cores | 40 GB | 2 TB/mo | 2.5 Gbps | $89.99/quarter · $299.99/year | [Order CN2 GIA-E 40G](https://bwh81.net/aff.php?aff=79616&pid=88) |
| CN2 GIA-E 80G | 4 GB | 4 cores | 80 GB | 3 TB/mo | 2.5 Gbps | $56.99/month · $549.99/year | [Order CN2 GIA-E 80G](https://bwh81.net/aff.php?aff=79616&pid=89) |
| CN2 GIA-E 160G | 8 GB | 6 cores | 160 GB | 5 TB/mo | 5 Gbps | $86.99/month · $879.99/year | [Order CN2 GIA-E 160G](https://bwh81.net/aff.php?aff=79616&pid=90) |
| CN2 GIA-E 320G | 16 GB | 8 cores | 320 GB | 8 TB/mo | 5 Gbps | $159.99/month · $1599.99/year | [Order CN2 GIA-E 320G](https://bwh81.net/aff.php?aff=79616&pid=91) |
| CN2 GIA-E 640G | 32 GB | 10 cores | 640 GB | 10 TB/mo | 10 Gbps | $289.99/month · $2759.99/year | [Order CN2 GIA-E 640G](https://bwh81.net/aff.php?aff=79616&pid=92) |
| CN2 GIA-E 1280G | 64 GB | 12 cores | 1280 GB | 12 TB/mo | 10 Gbps | $549.99/month · $5399.99/year | [Order CN2 GIA-E 1280G](https://bwh81.net/aff.php?aff=79616&pid=93) |

The 20G CN2 GIA-E at $169.99/year is the sweet spot for most China users building a website, running a proxy, or hosting a small service. Three-network CN2 GIA, 2.5 Gbps port, smooth through peak hours. Run your BandwagonHost speed test against DC6 and DC9 first to confirm your ISP likes the route.

### Singapore CN2 GIA

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SG CN2 GIA 40G | 2 GB | 2 cores | 40 GB | 0.5 TB/mo | 1.5 Gbps | $49.99/month · $499.99/year | [Order SG 40G](https://bwh81.net/aff.php?aff=79616&pid=173) |
| SG CN2 GIA 80G | 4 GB | 4 cores | 80 GB | 1 TB/mo | 1.5 Gbps | $86.99/month · $869.99/year | [Order SG 80G](https://bwh81.net/aff.php?aff=79616&pid=174) |
| SG CN2 GIA 160G | 8 GB | 6 cores | 160 GB | 2 TB/mo | 2.5 Gbps | $165.99/month · $1665.99/year | [Order SG 160G](https://bwh81.net/aff.php?aff=79616&pid=175) |
| SG CN2 GIA 320G | 16 GB | 8 cores | 320 GB | 4 TB/mo | 2.5 Gbps | $329.99/month · $3199.99/year | [Order SG 320G](https://bwh81.net/aff.php?aff=79616&pid=176) |
| SG CN2 GIA 640G | 32 GB | 10 cores | 640 GB | 6 TB/mo | 5 Gbps | $549.99/month · $5549.99/year | [Order SG 640G](https://bwh81.net/aff.php?aff=79616&pid=177) |
| SG CN2 GIA 1280G | 64 GB | 12 cores | 1280 GB | 8 TB/mo | 5 Gbps | $1059.99/month · $10559.99/year | [Order SG 1280G](https://bwh81.net/aff.php?aff=79616&pid=178) |

Singapore is the lowest-latency premium option for southern China and Southeast Asia. CN2 GIA routing on the China side, 1.5–5 Gbps ports. Pricier than Los Angeles but worth it if your users cluster around Guangdong / Fujian / Hong Kong.

### Osaka CN2 GIA

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Osaka 40G | 2 GB | 2 cores | 40 GB | 0.5 TB/mo | 1.5 Gbps | $49.99/month · $499.99/year | [Order Osaka 40G](https://bwh81.net/aff.php?aff=79616&pid=134) |
| Osaka 80G | 4 GB | 4 cores | 80 GB | 1 TB/mo | 1.5 Gbps | $86.99/month · $869.99/year | [Order Osaka 80G](https://bwh81.net/aff.php?aff=79616&pid=135) |
| Osaka 160G | 8 GB | 6 cores | 160 GB | 2 TB/mo | 1.5 Gbps | $165.99/month · $1665.99/year | [Order Osaka 160G](https://bwh81.net/aff.php?aff=79616&pid=136) |
| Osaka 320G | 16 GB | 8 cores | 320 GB | 4 TB/mo | 1.5 Gbps | $329.99/month · $3279.99/year | [Order Osaka 320G](https://bwh81.net/aff.php?aff=79616&pid=137) |
| Osaka 640G | 32 GB | 10 cores | 640 GB | 6 TB/mo | 1.5 Gbps | $549.99/month · $5549.99/year | [Order Osaka 640G](https://bwh81.net/aff.php?aff=79616&pid=138) |
| Osaka 1280G | 64 GB | 12 cores | 1280 GB | 8 TB/mo | 1.5 Gbps | $1059.99/month · $10559.99/year | [Order Osaka 1280G](https://bwh81.net/aff.php?aff=79616&pid=139) |

### Tokyo CN2 GIA

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tokyo 40G | 2 GB | 2 cores | 40 GB | 0.5 TB/mo | 1.2 Gbps | $89.99/month · $899.99/year | [Order Tokyo 40G](https://bwh81.net/aff.php?aff=79616&pid=108) |
| Tokyo 80G | 4 GB | 4 cores | 80 GB | 1 TB/mo | 1.2 Gbps | $155.99/month · $1559.99/year | [Order Tokyo 80G](https://bwh81.net/aff.php?aff=79616&pid=109) |
| Tokyo 160G | 8 GB | 6 cores | 160 GB | 2 TB/mo | 1.2 Gbps | $299.99/month · $2999.99/year | [Order Tokyo 160G](https://bwh81.net/aff.php?aff=79616&pid=110) |
| Tokyo 320G | 16 GB | 8 cores | 320 GB | 4 TB/mo | 1.2 Gbps | $589.99/month · $5899.99/year | [Order Tokyo 320G](https://bwh81.net/aff.php?aff=79616&pid=111) |
| Tokyo 640G | 32 GB | 10 cores | 640 GB | 6 TB/mo | 1.2 Gbps | $989.99/month · $9989.99/year | [Order Tokyo 640G](https://bwh81.net/aff.php?aff=79616&pid=123) |
| Tokyo 1280G | 64 GB | 12 cores | 1280 GB | 8 TB/mo | 1.2 Gbps | $1889.99/month · $18989.99/year | [Order Tokyo 1280G](https://bwh81.net/aff.php?aff=79616&pid=125) |

Tokyo commands a premium over Osaka — higher base price, lower 1.2 Gbps port ceiling — because demand outstrips supply. Run a BandwagonHost speed test against both before paying the Tokyo tax.

### Hong Kong CN2 GIA

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HK 40G | 2 GB | 2 cores | 40 GB | 0.5 TB/mo | 1 Gbps | $89.99/month · $899.99/year | [Order HK 40G](https://bwh81.net/aff.php?aff=79616&pid=95) |
| HK 80G | 4 GB | 4 cores | 80 GB | 1 TB/mo | 1 Gbps | $155.99/month · $1559.99/year | [Order HK 80G](https://bwh81.net/aff.php?aff=79616&pid=96) |
| HK 160G | 8 GB | 6 cores | 160 GB | 2 TB/mo | 1 Gbps | $299.99/month · $2999.99/year | [Order HK 160G](https://bwh81.net/aff.php?aff=79616&pid=97) |
| HK 320G | 16 GB | 8 cores | 320 GB | 4 TB/mo | 1 Gbps | $589.99/month · $5899.99/year | [Order HK 320G](https://bwh81.net/aff.php?aff=79616&pid=98) |
| HK 640G | 32 GB | 10 cores | 640 GB | 6 TB/mo | 1 Gbps | $989.99/month · $9989.99/year | [Order HK 640G](https://bwh81.net/aff.php?aff=79616&pid=122) |
| HK 1280G | 64 GB | 12 cores | 1280 GB | 8 TB/mo | 1 Gbps | $1889.99/month · $18989.99/year | [Order HK 1280G](https://bwh81.net/aff.php?aff=79616&pid=124) |

Hong Kong gives the lowest latency from mainland China — often 30–60 ms — but the cheapest tier starts at $89.99/month. BandwagonHost has pulled the lower-end Hong Kong SKUs over time, so what's listed is what's available. If latency is your hard constraint (gaming, real-time trading), this is the line. If throughput-per-dollar is your constraint, Los Angeles CN2 GIA-E wins easily.

### Dubai E-commerce

| Plan | RAM | CPU | SSD | Transfer | Port | Price | Order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dubai 20G | 1 GB | 2 cores | 20 GB | 0.5 TB/mo | 1 Gbps | $19.99/month · $169.99/year | [Order Dubai 20G](https://bwh81.net/aff.php?aff=79616&pid=114) |
| Dubai 40G | 2 GB | 3 cores | 40 GB | 1 TB/mo | 1 Gbps | $32.99/month · $299.99/year | [Order Dubai 40G](https://bwh81.net/aff.php?aff=79616&pid=115) |
| Dubai 80G | 4 GB | 4 cores | 80 GB | 2 TB/mo | 1 Gbps | $56.99/month · $549.99/year | [Order Dubai 80G](https://bwh81.net/aff.php?aff=79616&pid=116) |
| Dubai 160G | 8 GB | 6 cores | 160 GB | 3 TB/mo | 1 Gbps | $86.99/month · $879.99/year | [Order Dubai 160G](https://bwh81.net/aff.php?aff=79616&pid=117) |
| Dubai 320G | 16 GB | 8 cores | 320 GB | 4 TB/mo | 1 Gbps | $159.99/month · $1599.99/year | [Order Dubai 320G](https://bwh81.net/aff.php?aff=79616&pid=118) |
| Dubai 640G | 32 GB | 10 cores | 640 GB | 5 TB/mo | 1 Gbps | $289.99/month · $2759.99/year | [Order Dubai 640G](https://bwh81.net/aff.php?aff=79616&pid=119) |
| Dubai 1280G | 64 GB | 12 cores | 1280 GB | 6 TB/mo | 1 Gbps | $549.99/month · $5399.99/year | [Order Dubai 1280G](https://bwh81.net/aff.php?aff=79616&pid=120) |

Dubai is a newer BandwagonHost line aimed at Middle East, Africa, and South Asia traffic. Unusual entry point: $19.99/month for 1 GB / 20 GB / 0.5 TB — cheaper than Hong Kong by a wide margin, and the plan is portable to the CN2 GIA-E and CN2 GT datacenters via KiwiVM migration if you ever need to switch.

## Current BandwagonHost Promo Codes

BandwagonHost runs occasional sitewide promo codes. The codes are recurring — they apply on renewal too, not just the first invoice. Verified codes circulating in the affiliate community:

- **NODESEEK2026** — around 6.77% recurring discount
- **ireallyreadtheterms8** — around 5.5% recurring
- **ireadtheterms8** — around 4.4% recurring

To use one: pick a plan from the order links above, proceed to checkout, and paste the code into the **Promotional Code** field. The discount applies to the total and recurs on every renewal at the same percentage. Codes periodically expire; the affiliate community tracks current validity, and BandwagonHost has at times paused all generic codes during sale events like Black Friday and Double 11 (when a stronger event-specific code takes over).

If no code works on a given day, just order directly — pricing on the plans above is already the standard recurring rate, and the discount is a bonus, not a prerequisite.

## Putting BandwagonHost Speed Test Into a Buying Decision

Here's the short version of how to actually use everything above:

1. **Identify your users' networks.** If they're mostly China Telecom, prioritize CN2 GIA-E (DC6 / DC9). If mostly China Unicom, CN2 GIA-E still wins, but CN2 GT (DC3) is a budget fallback. If mostly China Mobile, premium CN2 GIA-E is the only thing that holds up at peak — plain KVM struggles.
2. **Ping the test IPs from your real network.** Not from a server in another country, not from a "speed test" website — from the network your users actually use. Repeat at peak hours.
3. **Download the 25MB test file** from the Looking Glass of the two or three datacenters that pinged best. Note the throughput.
4. **Pick a plan tier** that matches your expected load. The 20G CN2 GIA-E ($169.99/year) covers most personal sites and proxies. The 40G CN2 GIA-E ($299.99/year) is the comfortable mid-tier for a small business site or a heavier proxy. The 80G+ tiers are for real workloads.
5. **After purchase, run bench.sh and BestTrace** to confirm the return route is what you expected. If it isn't, KiwiVM lets you migrate between datacenters in the same plan family without losing your subscription.
6. **Re-test monthly.** Routes shift, capacity shifts, ISP peering shifts. A plan that tested great in January might degrade in July. BandwagonHost speed test is not a one-time ritual — it's a periodic health check.

The cheapest BandwagonHost plan is rarely the right BandwagonHost plan, and the most expensive is rarely necessary. The right plan is the one whose route your users' ISPs actually like, at the lowest tier that handles your traffic. BandwagonHost speed test is how you find that intersection before you pay, not after.
