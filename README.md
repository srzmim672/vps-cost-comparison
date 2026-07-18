# Vultr vs Lightsail Pricing: Head-to-Head on Cost, Performance, and Hidden Fees — Which Cheap VPS Wins? (Includes $300 Vultr Credit & Full Plan Breakdown)

If you've ever typed "vultr vs lightsail pricing" into a search bar, you're probably trying to answer one deceptively simple question: *"I just need a cheap VPS to host my site — which one actually costs less at the end of the month?"* It sounds like a 30-second decision. Two providers, both starting around five bucks, both promising simple flat-rate billing. Pick one and move on, right?

The honest answer is messier than that. Vultr and Amazon Lightsail both lead with a low entry price, but the math diverges fast once you start adding a database, a few snapshots, a static IP, or — the real budget killer — outbound data transfer in an Asia Pacific region. So instead of repeating the marketing copy, this guide walks you through what each plan actually costs, where the surprises live, and which provider wins for the specific thing you're trying to build.

Along the way you'll get a full breakdown of every Vultr plan currently on the pricing page, a side-by-side at the four price points where the two providers overlap, real benchmark data from independent testing, and a few decision rules that should save you from a "why is my bill 3x what I expected?" moment three months in. If you want to skip the analysis and just kick the tires, you can 👉 [claim $300 in Vultr credit and spin up a test instance](https://www.vultr.com/?ref=9738262-9J) — more on that promo at the end.

## Why "vultr vs lightsail pricing" Is Harder Than It Looks

Both Vultr and Lightsail use a flat-rate "bundle" model: one monthly price that includes compute, memory, SSD storage, and a chunk of monthly data transfer. That's the whole appeal — predictable billing, no à la carte surprise line items, no need to model EBS and Elastic IP and NAT gateway separately the way you do with raw EC2.

But the similarity ends there. Three structural differences shape almost every pricing comparison between them:

**Vultr bills hourly with a monthly cap and stops billing the moment you destroy an instance.** Lightsail bills hourly with a monthly cap too, but stopping an instance does **not** pause billing — only deletion does. If you like to spin up a staging box on Friday and shut it down Monday, that behavioral difference alone can swing the comparison.

**Vultr has 11 instance families and roughly 90+ stock-keeping units across Cloud Compute, Optimized Cloud Compute, Bare Metal, and GPU.** Lightsail has three families (General Purpose, Memory Optimized, Compute Optimized) in two IP variants (IPv4 / IPv6-only) for Linux and Windows. Lightsail is simpler to navigate; Vultr gives you more granularity to match a plan to a workload — including dedicated vCPUs, High Frequency 3 GHz+ cores, and NVMe tiers that Lightsail has no equivalent for.

**The data transfer allowance behaves differently.** Vultr's monthly transfer is a single pool of outbound bandwidth per instance. Lightsail counts both inbound and outbound against the allowance, but only charges overage on the outbound portion. Lightsail also halves the allowance in Mumbai, Sydney, Jakarta, and Malaysia — same price, half the transfer — which is a nasty surprise if you deploy in AP without reading the fine print.

With that framing, let's look at the actual numbers.

## Vultr Pricing: Every Plan Currently on the Pricing Page

Vultr's pricing page is dense — it's organized by product family, and within each family by tier. Below is the full set of plans available on the official pricing page, grouped by family so you can actually scan them. All prices are on-demand, billed hourly with a monthly cap, and include the listed monthly data transfer.

If you want to deploy any of these directly, the 👉 links next to each section drop you onto the corresponding product page with the affiliate credit already attached.

### Cloud Compute — Regular Performance

Shared vCPUs, previous-generation Intel CPUs, regular SSD. This is the cheapest tier Vultr sells and the natural comparison point against Lightsail's entry bundles.

👉 [Deploy a Regular Performance Cloud Compute instance](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| IPv6 Only | 1 | 0.5 GB | 10 GB | 0.50 TB | $2.50/mo ($0.004/hr) |

| Entry | 1 | 0.5 GB | 10 GB | 0.50 TB | $3.50/mo ($0.005/hr) |

| 1 GB | 1 | 1 GB | 25 GB | 1.00 TB | $5.00/mo ($0.007/hr) |

| 2 GB | 1 | 2 GB | 55 GB | 2.00 TB | $10.00/mo ($0.015/hr) |

| 2 vCPU | 2 | 2 GB | 65 GB | 3.00 TB | $15.00/mo ($0.022/hr) |

| 4 GB | 2 | 4 GB | 80 GB | 3.00 TB | $20.00/mo ($0.030/hr) |

| 8 GB | 4 | 8 GB | 160 GB | 4.00 TB | $40.00/mo ($0.060/hr) |

| 16 GB | 6 | 16 GB | 320 GB | 5.00 TB | $80.00/mo ($0.119/hr) |

| 32 GB | 8 | 32 GB | 640 GB | 6.00 TB | $160.00/mo ($0.238/hr) |

| 64 GB | 16 | 64 GB | 1280 GB | 10.00 TB | $320.00/mo ($0.476/hr) |

| 96 GB | 24 | 96 GB | 1600 GB | 15.00 TB | $640.00/mo ($0.952/hr) |

### Cloud Compute — High Performance (AMD EPYC / Intel Xeon, NVMe)

Same monthly price for AMD and Intel variants. Newer CPU generations, NVMe SSD, larger bandwidth allowance per tier.

👉 [Deploy a High Performance Cloud Compute instance](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| 1 GB | 1 | 1 GB | 25 GB | 2.00 TB | $6.00/mo ($0.009/hr) |

| 2 GB | 1 | 2 GB | 50 GB | 3.00 TB | $12.00/mo ($0.018/hr) |

| 2 vCPU / 2 GB | 2 | 2 GB | 60 GB | 4.00 TB | $18.00/mo ($0.027/hr) |

| 4 GB | 2 | 4 GB | 100 GB | 5.00 TB | $24.00/mo ($0.036/hr) |

| 8 GB | 4 | 8 GB | 180 GB | 6.00 TB | $48.00/mo ($0.071/hr) |

| 12 GB | 4 | 12 GB | 260 GB | 7.00 TB | $72.00/mo ($0.107/hr) |

| 16 GB | 8 | 16 GB | 350 GB | 8.00 TB | $96.00/mo ($0.143/hr) |

| 24 GB | 12 | 24 GB | 500 GB | 12.00 TB | $144.00/mo ($0.214/hr) |

### Cloud Compute — High Frequency (3 GHz+ Intel Xeon, NVMe)

For latency-sensitive workloads. Same hourly rates as High Performance but larger NVMe storage per dollar.

👉 [Deploy a High Frequency Cloud Compute instance](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| 1 GB | 1 | 1 GB | 32 GB | 1.00 TB | $6.00/mo ($0.009/hr) |

| 2 GB | 1 | 2 GB | 64 GB | 2.00 TB | $12.00/mo ($0.018/hr) |

| 2 vCPU / 2 GB | 2 | 2 GB | 80 GB | 3.00 TB | $18.00/mo ($0.027/hr) |

| 4 GB | 2 | 4 GB | 128 GB | 3.00 TB | $24.00/mo ($0.036/hr) |

| 8 GB | 3 | 8 GB | 256 GB | 4.00 TB | $48.00/mo ($0.071/hr) |

| 16 GB | 4 | 16 GB | 384 GB | 5.00 TB | $96.00/mo ($0.143/hr) |

| 24 GB | 6 | 24 GB | 448 GB | 6.00 TB | $144.00/mo ($0.214/hr) |

| 32 GB | 8 | 32 GB | 512 GB | 7.00 TB | $192.00/mo ($0.286/hr) |

| 48 GB | 12 | 48 GB | 768 GB | 8.00 TB | $256.00/mo ($0.381/hr) |

### Optimized Cloud Compute — General Purpose (Dedicated vCPUs)

Fully dedicated AMD EPYC vCPUs, NVMe SSD. The right tier for production web apps, e-commerce, game servers, streaming, and relational databases — anything that needs consistent performance without noisy-neighbor variance.

👉 [Deploy a General Purpose Optimized instance](https://www.vultr.com/pricing/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| 4 GB | 1 | 4 GB | 30 GB | 4.00 TB | $30.00/mo ($0.045/hr) |

| 8 GB | 2 | 8 GB | 50 GB | 5.00 TB | $60.00/mo ($0.089/hr) |

| 16 GB | 4 | 16 GB | 80 GB | 6.00 TB | $120.00/mo ($0.179/hr) |

| 32 GB | 8 | 32 GB | 160 GB | 7.00 TB | $240.00/mo ($0.357/hr) |

| 64 GB | 16 | 64 GB | 320 GB | 8.00 TB | $480.00/mo ($0.714/hr) |

| 96 GB | 24 | 96 GB | 480 GB | 9.00 TB | $720.00/mo ($1.071/hr) |

| 128 GB | 32 | 128 GB | 640 GB | 9.00 TB | $960.00/mo ($1.429/hr) |

| 160 GB | 40 | 160 GB | 768 GB | 10.00 TB | $1,200.00/mo ($1.786/hr) |

| 192 GB | 64 | 192 GB | 960 GB | 11.00 TB | $1,920.00/mo ($2.857/hr) |

| 256 GB | 96 | 256 GB | 1280 GB | 12.00 TB | $3,840.00/mo ($5.714/hr) |

### Optimized Cloud Compute — CPU Optimized (Dedicated vCPUs, High CPU-to-RAM)

For video encoding, batch processing, CI/CD, HPC, ad serving, analytics.

👉 [Deploy a CPU Optimized instance](https://www.vultr.com/pricing/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| 2 GB / 25 GB | 1 | 2 GB | 25 GB | 4.00 TB | $28.00/mo ($0.042/hr) |

| 4 GB / 50 GB | 2 | 4 GB | 50 GB | 5.00 TB | $40.00/mo ($0.060/hr) |

| 4 GB / 75 GB | 2 | 4 GB | 75 GB | 5.00 TB | $45.00/mo ($0.067/hr) |

| 8 GB / 75 GB | 4 | 8 GB | 75 GB | 6.00 TB | $80.00/mo ($0.119/hr) |

| 8 GB / 150 GB | 4 | 8 GB | 150 GB | 6.00 TB | $90.00/mo ($0.134/hr) |

| 16 GB / 150 GB | 8 | 16 GB | 150 GB | 7.00 TB | $160.00/mo ($0.238/hr) |

| 16 GB / 300 GB | 8 | 16 GB | 300 GB | 7.00 TB | $180.00/mo ($0.268/hr) |

| 32 GB / 300 GB | 16 | 32 GB | 300 GB | 8.00 TB | $320.00/mo ($0.476/hr) |

| 32 GB / 500 GB | 16 | 32 GB | 500 GB | 8.00 TB | $360.00/mo ($0.536/hr) |

| 64 GB / 500 GB | 32 | 64 GB | 500 GB | 9.00 TB | $640.00/mo ($0.952/hr) |

| 64 GB / 1000 GB | 32 | 64 GB | 1000 GB | 10.00 TB | $720.00/mo ($1.071/hr) |

### Optimized Cloud Compute — Memory Optimized (Dedicated vCPUs, High RAM)

For MySQL, in-memory caches (Memcached/Redis), real-time analytics, large in-memory datasets.

👉 [Deploy a Memory Optimized instance](https://www.vultr.com/pricing/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| 8 GB / 50 GB | 1 | 8 GB | 50 GB | 5.00 TB | $40.00/mo ($0.060/hr) |

| 16 GB / 100 GB | 2 | 16 GB | 100 GB | 6.00 TB | $80.00/mo ($0.119/hr) |

| 16 GB / 200 GB | 2 | 16 GB | 200 GB | 6.00 TB | $100.00/mo ($0.149/hr) |

| 16 GB / 400 GB | 2 | 16 GB | 400 GB | 6.00 TB | $125.00/mo ($0.186/hr) |

| 32 GB / 200 GB | 4 | 32 GB | 200 GB | 8.00 TB | $160.00/mo ($0.238/hr) |

| 32 GB / 400 GB | 4 | 32 GB | 400 GB | 8.00 TB | $195.00/mo ($0.290/hr) |

| 32 GB / 800 GB | 4 | 32 GB | 800 GB | 8.00 TB | $250.00/mo ($0.372/hr) |

| 64 GB / 400 GB | 8 | 64 GB | 400 GB | 9.00 TB | $320.00/mo ($0.476/hr) |

| 64 GB / 800 GB | 8 | 64 GB | 800 GB | 9.00 TB | $390.00/mo ($0.580/hr) |

| 64 GB / 1600 GB | 8 | 64 GB | 1600 GB | 9.00 TB | $500.00/mo ($0.744/hr) |

| 128 GB / 800 GB | 16 | 128 GB | 800 GB | 10.00 TB | $640.00/mo ($0.952/hr) |

| 128 GB / 1600 GB | 16 | 128 GB | 1600 GB | 10.00 TB | $785.00/mo ($1.168/hr) |

| 128 GB / 3200 GB | 16 | 128 GB | 3200 GB | 10.00 TB | $1,000.00/mo ($1.488/hr) |

| 192 GB / 1200 GB | 24 | 192 GB | 1200 GB | 11.00 TB | $960.00/mo ($1.429/hr) |

| 192 GB / 2400 GB | 24 | 192 GB | 2400 GB | 11.00 TB | $1,175.00/mo ($1.749/hr) |

| 192 GB / 4800 GB | 24 | 192 GB | 4800 GB | 11.00 TB | $1,500.00/mo ($2.232/hr) |

| 256 GB / 1600 GB | 32 | 256 GB | 1600 GB | 12.00 TB | $1,280.00/mo ($1.905/hr) |

| 256 GB / 3200 GB | 32 | 256 GB | 3200 GB | 12.00 TB | $1,565.00/mo ($2.329/hr) |

### Optimized Cloud Compute — Storage Optimized (Dedicated vCPUs, Large NVMe)

For Cassandra, MongoDB, high-frequency OLTP — workloads where disk capacity and IOPS dominate.

👉 [Deploy a Storage Optimized instance](https://www.vultr.com/pricing/?ref=9738262-9J)

| Plan | vCPU | Memory | Storage | Bandwidth | Monthly Price |

|---|---|---|---|---|---|

| 8 GB / 150 GB | 1 | 8 GB | 150 GB | 4.00 TB | $75.00/mo ($0.112/hr) |

| 16 GB / 320 GB | 2 | 16 GB | 320 GB | 6.00 TB | $125.00/mo ($0.186/hr) |

| 16 GB / 480 GB | 2 | 16 GB | 480 GB | 6.00 TB | $155.00/mo ($0.231/hr) |

| 32 GB / 640 GB | 4 | 32 GB | 640 GB | 7.00 TB | $250.00/mo ($0.372/hr) |

| 32 GB / 960 GB | 4 | 32 GB | 960 GB | 7.00 TB | $310.00/mo ($0.461/hr) |

| 64 GB / 1280 GB | 8 | 64 GB | 1280 GB | 8.00 TB | $500.00/mo ($0.744/hr) |

| 64 GB / 1920 GB | 8 | 64 GB | 1920 GB | 8.00 TB | $620.00/mo ($0.923/hr) |

| 128 GB / 2560 GB | 16 | 128 GB | 2560 GB | 9.00 TB | $1,000.00/mo ($1.488/hr) |

| 128 GB / 3840 GB | 16 | 128 GB | 3840 GB | 9.00 TB | $1,240.00/mo ($1.845/hr) |

| 192 GB / 3840 GB | 24 | 192 GB | 3840 GB | 10.00 TB | $1,500.00/mo ($2.232/hr) |

| 192 GB / 5760 GB | 24 | 192 GB | 5760 GB | 10.00 TB | $1,850.00/mo ($2.753/hr) |

| 256 GB / 5760 GB | 32 | 256 GB | 5760 GB | 12.00 TB | $2,000.00/mo ($2.976/hr) |

### Cloud GPU & Bare Metal (Highlights)

Vultr also sells fractional, full, and multi-GPU instances (NVIDIA GH200, H100, HGX A100, MI300X, etc.) and fully automated single-tenant Bare Metal servers. The GH200 starts around $2,913/mo on a 36-month prepaid reserved contract; H100 8-GPU nodes run $13,432/mo; Bare Metal starts at $120/mo and scales past $1,850/mo for a 32-core / 256 GB / 5.76 TB NVMe box. These tiers don't have a Lightsail equivalent at all — Lightsail tops out at a 512 GB memory-optimized bundle with no GPU option.

👉 [Explore Vultr Cloud GPU plans](https://www.vultr.com/pricing/?ref=9738262-9J) · 👉 [Explore Vultr Bare Metal](https://www.vultr.com/products/bare-metal/?ref=9738262-9J)

### Managed Kubernetes — Free Control Plane

Worth flagging separately because it's a place Vultr pricing genuinely undercuts Lightsail (which has no managed Kubernetes product at all). The Vultr Kubernetes Engine provides the control plane **free of charge** — you only pay for the worker nodes themselves, at standard Cloud Compute rates. AWS, GCP, and Azure typically charge $70+ per month just for the control plane, so a small 2-node cluster on Vultr can land near $24–$48/mo total, control plane included.

👉 [Deploy a Vultr Kubernetes Engine cluster](https://www.vultr.com/kubernetes/?ref=9738262-9J)

## Lightsail Pricing: The Plans That Actually Compete with Vultr

Lightsail's lineup is much smaller and easier to summarize. Below are the Linux General Purpose, Memory Optimized, and Compute Optimized bundles with public IPv4 — the configurations most people compare against Vultr. (Windows variants run roughly 90% higher; IPv6-only variants run 20–30% lower.)

| Lightsail Plan | vCPU | Memory | SSD | Transfer | Price |

|---|---|---|---|---|---|

| Nano | 2 | 512 MB | 20 GB | 1 TB | $5/mo |

| Micro | 2 | 1 GB | 40 GB | 2 TB | $7/mo |

| Small | 2 | 2 GB | 60 GB | 3 TB | $12/mo |

| Medium | 2 | 4 GB | 80 GB | 4 TB | $24/mo |

| Large | 2 | 8 GB | 160 GB | 5 TB | $44/mo |

| 2XLarge | 8 | 32 GB | 640 GB | 7 TB | $164/mo |

| 4XLarge | 16 | 64 GB | 1280 GB | 8 TB | $384/mo |

| 8XLarge | 32 | 128 GB | 1280 GB | 9 TB | $884/mo |

| 16XLarge | 64 | 256 GB | 1280 GB | 10 TB | $1,764/mo |

| Memory Opt Large | 2 | 16 GB | 160 GB | 5 TB | $74/mo |

| Memory Opt 4XLarge | 16 | 128 GB | 1280 GB | 8 TB | $584/mo |

| Memory Opt 16XLarge | 64 | 512 GB | 1280 GB | 10 TB | $2,344/mo |

| Compute Opt Small | 2 | 4 GB | 160 GB | 5 TB | $42/mo |

| Compute Opt Medium | 4 | 8 GB | 320 GB | 6 TB | $84/mo |

| Compute Opt Large | 8 | 16 GB | 640 GB | 7 TB | $168/mo |

Supporting services on Lightsail: load balancer $18/mo flat, block storage $0.10/GB-mo, snapshots $0.05/GB-mo, CDN starter free for year one then $2.50/mo (50 GB), object storage $1/mo (5 GB, free year one), managed MySQL/PostgreSQL from $15/mo Standard up to $980/mo HA.

## Head-to-Head at the Four Price Points Where They Actually Overlap

The most useful comparison isn't plan-name-to-plan-name — it's "what do I get for $X." Here are the four price points where Lightsail and Vultr both sell a meaningful plan, and how the specs shake out.

### $5/month

- **Lightsail Nano (Linux, IPv4):** 2 vCPU (shared), 512 MB RAM, 20 GB SSD, 1 TB transfer.

- **Vultr Cloud Compute 1 GB (Regular):** 1 vCPU (shared), 1 GB RAM, 25 GB SSD, 1 TB transfer.

Vultr gives you double the RAM and 25% more storage for the same money. Lightsail gives you a second vCPU, which matters for thread-parallel workloads but is largely wasted on a 512 MB box that can't keep two threads fed. For a low-traffic WordPress site or a tiny API, the extra RAM on Vultr is the more useful resource. For under-$5 entry-level pricing, Vultr also offers the IPv6-only tier at $2.50/mo — half the cheapest IPv4 Lightsail plan — which is hard to beat if your workload can live behind a CDN or load balancer.

### $12/month

- **Lightsail Small:** 2 vCPU, 2 GB RAM, 60 GB SSD, 3 TB transfer.

- **Vultr Cloud Compute High Performance 2 GB:** 1 vCPU, 2 GB RAM, 50 GB SSD, 3 TB transfer.

- **Vultr Cloud Compute Regular 2 vCPU:** 2 vCPU, 2 GB RAM, 65 GB SSD, 3 TB transfer.

Same RAM, same transfer. Lightsail wins on vCPU count (2 vs 1 in the High Performance tier) and ties Vultr's Regular tier on vCPU while offering slightly less storage. The interesting nuance is that Vultr's High Performance 2 GB uses NVMe and a newer AMD/Intel core, so per-core throughput is typically higher than Lightsail's burst-capable shared vCPU. The right answer depends on whether your workload is single-threaded and latency-sensitive (favor Vultr High Performance) or multi-threaded and bursty (favor Lightsail).

### $24/month

- **Lightsail Medium:** 2 vCPU, 4 GB RAM, 80 GB SSD, 4 TB transfer.

- **Vultr Cloud Compute High Performance 4 GB:** 2 vCPU, 4 GB RAM, 100 GB SSD, 5 TB transfer.

Identical vCPU and RAM. Vultr wins on storage (100 GB vs 80 GB) and on bandwidth (5 TB vs 4 TB), plus NVMe. The bandwidth difference alone can matter — 1 TB of overage in a US region is roughly $90 of equivalent EC2 egress, and Lightsail's per-GB overage starts at $0.09.

### $40–48/month

- **Lightsail Large (IPv4):** 2 vCPU, 8 GB RAM, 160 GB SSD, 5 TB transfer — $44/mo.

- **Vultr Cloud Compute Regular 8 GB:** 4 vCPU, 8 GB RAM, 160 GB SSD, 4 TB transfer — $40/mo.

- **Vultr Cloud Compute High Performance 8 GB:** 4 vCPU, 8 GB RAM, 180 GB SSD, 6 TB transfer — $48/mo.

- **Vultr Optimized CPU 4 GB / 50 GB (dedicated vCPU):** 2 vCPU, 4 GB RAM, 50 GB SSD, 5 TB transfer — $40/mo.

This is where Vultr's plan breadth really shows. For $4 less than Lightsail's Large, Vultr gives you double the vCPU count. For $4 more, you also get NVMe and an extra TB of transfer. And if you don't need the RAM, Vultr's CPU Optimized tier at the same $40 price point gives you dedicated (not shared) vCPUs — a category Lightsail has no equivalent for at any price.

## Independent Benchmarks: What the Performance Numbers Actually Say

Pricing only matters next to performance. The most thorough independent comparison currently available comes from VPSBenchmarks, which has tested 12 plans across the two providers and published letter grades (A best, F worst) across web performance, raw CPU, performance stability, disk IO, and network performance.

A few findings worth pulling out:

- **Vultr's data center footprint is more than double Lightsail's** — 31 locations across 5 continents vs 13 across 4. If your users are in South Africa, Chile, Poland, or Sweden, Lightsail simply doesn't have a region there.

- **Vultr's consistency score (61) is meaningfully higher than Lightsail's (50)**, which means less variance between two servers of the same type. That matters more than peak performance for production workloads.

- **At the $24 price point, Vultr's High Performance 4 GB scored C across the board** (web D, raw CPU D, stability C, disk IO C, network C) where Lightsail's 4 GB / 2 cores at the same price scored **F on web, F on raw CPU, E on stability, F on disk IO, C on network** — a meaningful advantage for Vultr at the most popular small-business price tier.

- **Vultr's newest VX1 instances are the highest-graded plans in the comparison**, with the VX1 GP 2C 8G 120S plan ($55.48/mo) scoring B on web, A on stability, and A on disk IO. Lightsail has nothing in that performance bracket.

- **Provisioning time advantage goes to Lightsail** — average 45 seconds vs Vultr's 85 seconds. Lightsail instances come up faster, but the difference is rarely operationally significant.

VPSBenchmarks also notes that Vultr offers DDoS protection and object storage as native features where Lightsail offers neither. If those matter to your architecture, that's a category difference, not a pricing difference.

## The Hidden Costs That Decide Real-World Bills

This is the part most "vultr vs lightsail pricing" comparisons skip. The plan price is the floor, not the ceiling. Five behaviors and fine-print rules shape what you actually pay.

**1. Stopping vs deleting.** Lightsail keeps billing stopped instances at the full monthly rate. Vultr stops billing the moment you destroy an instance, and hourly billing is genuine — a box running 100 hours in a month costs you 100 × the hourly rate, not the full month. For development, staging, or intermittent workloads, this is often the single largest line-item difference between the two providers.

**2. IPv6-only tiers.** Lightsail's IPv6-only bundles are 20–30% cheaper than their IPv4 counterparts. Vultr offers an IPv6-only entry plan at $2.50/mo — half the cheapest IPv4 plan on either platform. If your workload sits behind a load balancer or CDN that handles IPv4 termination, both providers let you skip the IPv4 premium. Vultr's pricing on this is more aggressive at the very bottom of the lineup.

**3. Asia Pacific transfer penalties.** Lightsail halves the data transfer allowance in Mumbai, Sydney, Jakarta, and Malaysia — same plan price, half the bandwidth. Vultr does not have an equivalent regional penalty on its standard Cloud Compute plans. If you're deploying in AP, this can swing the comparison by hundreds of dollars per month on transfer-heavy workloads.

**4. Snapshot accumulation.** Both providers charge for snapshots — Lightsail at $0.05/GB-month, Vultr at $0.05/GB-month as well. The catch on Lightsail is that automatic daily snapshots with 7-day retention on a 160 GB instance can quietly add $10+/mo to your bill. Set retention policies explicitly on both platforms and audit quarterly.

**5. Database HA doubling.** Lightsail's managed database High Availability tier costs exactly 2× the Standard price. Vultr's managed databases (MySQL, PostgreSQL, Redis, Valkey) follow their own pricing schedule and aren't simply 2× for HA. If you need a managed DB with failover, model both quotes side by side rather than assuming parity.

## Real-World Cost Scenarios

Numbers in a table are abstract; bills are specific. Here's how four common deployments actually stack up.

**Personal WordPress blog.** Lightsail's $5 nano + free first-year CDN + $1 object storage runs ~$6/mo in year one, ~$8.60/mo after. The Vultr equivalent — Cloud Compute 1 GB at $5/mo with Cloudflare in front (free tier) — runs $5/mo flat, and you can drop to the $2.50 IPv6-only tier if your DNS handles IPv4 termination. Vultr wins on raw price; Lightsail wins on integrated CDN/object storage convenience.

**Small business WordPress with managed database.** Lightsail Small ($12) + managed DB Standard 1 GB ($15) + CDN ($2.50) + object storage ($1) + snapshots (~$5) ≈ **$35.50/mo Standard / $50.50 HA**. Vultr equivalent — Cloud Compute Regular 2 vCPU ($15) + managed MySQL Starter ($15) + snapshots (~$3) ≈ **$33/mo**, and you can use the $300 free credit to wipe out the first month entirely. 👉 [Spin this up with $300 credit applied at signup](https://www.vultr.com/?ref=9738262-9J).

**SaaS MVP with load balancer.** Lightsail Small + LB ($18) + DB Standard ($15) = $45 base, ~$63 fully loaded with HA. Vultr equivalent — High Performance 4 GB ($24) + Load Balancer ($10) + managed DB ($15) ≈ $49, with newer NVMe hardware and higher per-core throughput.

**Staging / dev environment.** Lightsail IPv6-only nano ($3.50) + Standard DB ($15) ≈ $18.50/mo — but remember, you can't stop the Lightsail instance to save money mid-month, and deleting it means a snapshot+restore dance every time you want it back. Vultr's hourly billing genuinely lets you destroy the box on Friday and pay only for the ~30 hours you used. For intermittent dev work, Vultr's effective cost can be 60–70% lower than the equivalent Lightsail setup.

## The Promo That Tips the Scales: $300 in Vultr Credit

The pricing comparison above is for steady-state operation. For the first month (sometimes two), Vultr's signup promo can make the effective cost effectively zero.

Vultr's coupon page currently lists several active new-customer offers, including:

- 👉 [**FLY300VULTR** — $300 in free credit, valid for 30 days](https://www.vultr.com/coupons/?ref=9738262-9J)

- 👉 [**FLYTWOHUNDRED** — $200 in free credit for new accounts](https://www.vultr.com/coupons/?ref=9738262-9J)

- **VULTRMATCH** — a credit-match offer for qualifying accounts

Signing up through the affiliate link auto-applies the eligible credit, so you don't need to copy-paste a code. The $300 credit covers roughly 60 hours of the 96-vCPU Optimized General Purpose box, or 60 full days of the $5 Cloud Compute plan — long enough to actually benchmark your workload against real traffic before committing to a tier. Lightsail's competing offer is 3 months free on the $5/$7/$12 Linux bundles (about $24–$36 in credits) plus 12 months of free CDN and 1 year of free object storage — useful, but smaller in pure compute credit.

A note on the Reddit threads warning about Vultr promo credits: the credits are real, but they expire (typically 30 days) and don't roll over. Treat them as a free trial, not as permanent free hosting. Use them to validate performance, then size your real plan based on what you measured.

## Which One Should You Actually Pick?

After all the tables and the fine print, the decision usually collapses to a few rules.

**Pick Vultr if:**

- You destroy and recreate instances frequently and want genuine hourly billing.

- You deploy in Asia Pacific, Africa, or South America and need full data transfer allowance at every region.

- You want NVMe, dedicated vCPUs, High Frequency cores, Bare Metal, or GPUs — none of which Lightsail offers.

- You want a managed Kubernetes control plane at zero additional cost.

- You want the largest free-credit trial to actually load-test before committing.

**Pick Lightsail if:**

- You want a one-click WordPress / Magento / Node.js blueprint with a managed database in the same console.

- You need the integrated CDN + object storage bundle for a content site and value the year-free tier.

- You're already in the AWS ecosystem and want VPC peering, IAM, and CloudFront integration later.

- You want a Windows instance with the license baked in — Lightsail's Windows pricing is simpler than Vultr's BYOL model.

- You specifically need a 512 GB memory-optimized bundle and don't care about the GPU/Bare Metal tiers Vultr has.

**Pick neither if:** you need auto-scaling, full VPC integration, managed Fargate containers, or any of the deep AWS service catalog. Both Vultr and Lightsail are deliberately simplified products; when you outgrow them, you graduate to EC2 (or Vultr Optimized Cloud Compute + Kubernetes Engine), not to a bigger Lightsail plan.

## Frequently Asked Questions

**Is Vultr really cheaper than Lightsail?** At most comparable price points Vultr gives you more RAM, more storage, more bandwidth, or more vCPU for the same money — particularly at the $24, $40, and $48 tiers. The bigger savings come from behaviors rather than sticker price: Vultr's hourly billing stops when you destroy an instance, and Vultr doesn't halve the transfer allowance in AP regions the way Lightsail does. Lightsail can be cheaper if you specifically want the integrated first-year-free CDN and object storage, or if you need a Windows license bundled into the plan price.

**Which has better performance, Vultr or Lightsail?** Independent benchmarks from VPSBenchmarks give Vultr a higher consistency score (61 vs 50) and better letter grades at the popular $24 price tier. Vultr also offers NVMe SSD, dedicated vCPUs, and High Frequency 3 GHz+ cores — categories Lightsail has no equivalent for. Lightsail provisions instances faster (45s vs 85s average) and offers burst-capable vCPUs that can help with spiky workloads.

**Does Lightsail charge for stopped instances?** Yes. Stopping a Lightsail instance does not pause billing — only deletion does. The workaround is to snapshot the instance and delete it, then restore from snapshot when you need it again. Vultr's hourly billing stops automatically when you destroy an instance, with no snapshot-and-restore dance required.

**Can I get free credit on Vultr?** Yes. Vultr's coupon page lists a $300 free credit offer (code FLY300VULTR, 30-day validity) and a $200 offer (FLYTWOHUNDRED) for new accounts. Signing up through an affiliate link auto-applies the credit. Use it to load-test before committing to a paid tier. 👉 [Claim the $300 credit here](https://www.vultr.com/?ref=9738262-9J).

**Does Vultr have a managed Kubernetes service?** Yes — the Vultr Kubernetes Engine (VKE) is fully managed and the control plane is free. You only pay for the worker nodes at standard Cloud Compute rates. Lightsail does not offer a managed Kubernetes product at any tier.

**How many data centers does each provider have?** Vultr has 31 data center locations across 5 continents; Lightsail has 13 across 4 continents. Vultr covers South Africa, Chile, Sweden, Poland, and Israel, none of which Lightsail reaches.

**Can I run WordPress on either provider?** Yes, on both. Lightsail has a one-click WordPress blueprint with the database, CDN, and storage preconfigured — easier for non-technical users. Vultr has a one-click WordPress app and gives you more flexibility on instance size and region, plus the $300 free credit makes the first month effectively free. For a hands-on WordPress deploy on Vultr, the High Performance 2 GB at $12/mo with a managed MySQL starter is a solid baseline that benchmarks well above the equivalent Lightsail Small.

---

If you came here trying to decide between a $5 Vultr box and a $5 Lightsail box, the honest summary is this: they're close enough on sticker price that the decision should be made on the secondary terms — billing behavior, region availability, data transfer rules, and whether you need NVMe or dedicated vCPUs. On most of those secondary terms, Vultr's pricing model is more flexible and more forgiving. The $300 free credit removes the risk of finding out the hard way. 👉 [Start with the credit and run your own comparison](https://www.vultr.com/?ref=9738262-9J) — both platforms let you cancel inside a week if the numbers don't work for your workload.
