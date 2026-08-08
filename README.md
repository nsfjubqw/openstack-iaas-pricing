# openstack iaas provider: no vendor lock-in, up to 80% cheaper than hyperscalers

If you've ever stared at an AWS invoice and tried to figure out which line item tripled this month, you already know why the search for a good **openstack iaas provider** has become a recurring ritual for a lot of engineering teams. The hyperscaler billing model is, to put it mildly, an acquired taste. And once you've been burned by an unexpected egress charge or a quiet tier upgrade, you start looking at alternatives that don't treat your monthly bill like a surprise party.

That's the space where Sharktech lives — and honestly, they've been quietly occupying it since 2003, long before "open cloud" was a marketing category. Let me walk you through what they actually offer for anyone evaluating an OpenStack-based IaaS setup, how the plans are priced, and where the real value hides once you get past the marketing copy.

## Why people go looking for an openstack iaas provider in the first place

The reasoning usually isn't romantic. It goes something like this: your team has been on a proprietary cloud for a few years, the bills have crept up, you've discovered that moving your data out costs more than keeping it in, and you've realized that "managed" sometimes means "managed into a corner." You want out — but you want out without rebuilding everything.

OpenStack, as an open-source Infrastructure-as-a-Service platform, addresses exactly this. It gives you compute, storage, and networking through a vendor-neutral set of APIs. You're not betting on a single company's roadmap; you're betting on a global community that has been refining the platform since 2010. The trade-off, historically, has been that OpenStack is harder to deploy and operate than just swiping a credit card with a hyperscaler. Which is why most teams don't build it themselves — they hire an **openstack iaas provider** to run the control plane and hand them the keys.

That's the gap Sharktech fills. They run the OpenStack infrastructure. You get the portal, the APIs, the VMs, the networking — and you keep ownership of your images and data.

## What Sharktech's OpenStack platform actually gives you

Sharktech's cloud runs on a hyper-converged, high-availability OpenStack deployment across five data centers: Los Angeles, Las Vegas, Denver, Chicago, and Amsterdam. The infrastructure is built on Virtuozzo Virtual Hybrid Infrastructure powered by OpenStack, which means you get the full open-source stack without the deployment headaches.

Here's what's genuinely useful about the way they've set it up:

- **Full RESTful APIs across the stack** — compute (Nova), storage (Cinder and Swift), networking (Neutron), and identity (Keystone). If you're coming from AWS, the API surface maps cleanly enough that migration scripts are straightforward to write.
- **A resource pool, not rigid VM presets.** Buy an allocation of vCPUs, RAM, and storage, then distribute it across as many VMs as you want. An 8-core, 8GB allocation could be one fat VM or eight tiny ones — your call.
- **Multi-tier storage.** NVMe for databases and AI workloads, SSD for general purpose, HDD for archives. You can mix them within a single deployment.
- **Private networking, virtual routers, floating IPs, load balancing, and a free integrated VPN** for hybrid cloud setups that bridge back to on-prem.
- **Weekly-updated official Linux images** from all major distros, plus full cloud-init and custom ISO/qcow2 upload support.
- **No vendor lock-in.** You can download your disk images whenever you want. Your data is yours, and migrating off the platform is a documented operation, not a hostage negotiation.

The network underneath is Sharktech's own — they operate as their own ISP (AS46844), peer at major Internet Exchange Points, and run a 40G/100G backbone between their locations. DDoS protection is included by default on every cloud resource, which is a detail that matters more than most people realize until the first time it saves them.

## Public Cloud vs. Dedicated Cloud: the only real difference is how you're billed

This is the part where Sharktech does something cleaner than most providers I've looked at. Both Public Cloud and Dedicated Cloud run on the **exact same OpenStack infrastructure**. Same features, same performance, same network. The only difference is the billing model.

**Public Cloud** is pay-as-you-go. Each plan includes a base amount of resources, and you only pay hourly for usage above that baseline. There's a maximum resource cap on most plans to prevent surprise bills — a thoughtful touch that the hyperscalers could learn from.

**Dedicated Cloud** is a prepaid fixed monthly model. You order a specific allocation, and that's what you get — no more, no less, no overages. If you pay for 16 cores, you get 16 cores every month.

For teams that value predictable budgets, Dedicated Cloud is the move. For workloads with spiky demand or experimental projects where you're not sure how much you'll need, Public Cloud handles that naturally.

## Plan comparison and pricing

Here's where the numbers actually land. Sharktech publishes hourly rates for the Public Cloud model that make it easy to estimate costs:

- CPU: $0.0025/hr per core
- RAM: $0.0035/hr per GB
- NVMe Storage: $0.000090/hr per GB
- SSD Storage: $0.000060/hr per GB
- HDD Storage: $0.000020/hr per GB
- Bandwidth: 5TB outgoing included, then $0.002/GB
- IPv4: $1.50/month each (first one is free on activation)

Below is a comparison of the Public Cloud tiers, with the starting base prices and the resource caps that keep your bill predictable.

| Plan | Max vCPU | Max RAM | Max NVMe | Max SSD | Max HDD | Outgoing Bandwidth | Starting Price | Get Started |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Small | 4 | 4 GB | 1,200 GB | 2,400 GB | 4,800 GB | 5 TB included | From $7.95/mo | [Deploy Small Cloud](https://portal.sharktech.net/cart.php?a=add&pid=771&carttpl=proxmox_cart&configoption%5B2350%5D=17766&billingcycle=monthly&aff=1611) |
| Medium | Scalable | Scalable | Scalable | Scalable | Scalable | Scalable | Custom quote | [Configure Medium](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/) |
| Large | Scalable | Scalable | Scalable | Scalable | Scalable | Scalable | Custom quote | [Configure Large](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/) |
| Enterprise | 64+ | 128+ GB | 5,000 GB SSD | — | — | 20 TB | From $499/mo | [Deploy Enterprise](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/) |
| Custom | Your spec | Your spec | Your spec | Your spec | Your spec | Your spec | Quoted | [Get a Custom Quote](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/free-consultation/) |

If you prefer fixed monthly billing, the Dedicated Cloud tiers mirror the same resource allocations and are billed as a prepaid pool. Dedicated Cloud plans run from Tiny (1 vCPU / 2 GB / 40 GB NVMe) up through Colossal (64 vCPU / 128 GB / 2,000 GB NVMe), with Huge, Giant, and Colossal tiers covering the heavy-compute end. 👉 [Explore Dedicated Cloud options here](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/).

## How the pricing compares to the hyperscalers

Sharktech's stated claim is at least 40% cost savings versus the major hyperscalers, with their public cloud pricing page putting the range between 50% and 80% depending on workload. That's a big range, so it's worth understanding where the savings actually come from.

The biggest contributor is **bandwidth**. Hyperscaler egress fees are notoriously expensive — often $0.09/GB or more. Sharktech includes 5TB of outgoing traffic and charges $0.002/GB beyond that. For a workload that moves a lot of data (CDN origins, media streaming, large dataset distribution), that single line item can be the difference between a $200 bill and a $2,000 bill.

The second contributor is **predictability**. With the resource caps on Public Cloud and the fixed monthly model on Dedicated Cloud, you're not going to wake up to a billing anomaly because someone left a test instance running or a traffic spike hit over the weekend. The third is **no proprietary licensing** baked into your unit economics — OpenStack is open-source, so the per-core and per-GB rates reflect infrastructure cost, not software markup.

For a fair comparison, run your actual workload through their cost calculator on the cloud page, then price the equivalent on AWS or Azure. 👉 [You can do that comparison here](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/).

## Current promo codes worth stacking

Sharktech isn't a flash-sale kind of company, but there are a couple of recurring discount codes that have been verified as active going into 2026:

| Discount | Code | Applies To |
| --- | --- | --- |
| 33% recurring | **WHTFALL** | Cloud Virtual Data Center (OpenStack) services |
| 10% recurring | **Y5YET1Z9EK** | Cloud Virtual Servers + Bare-Metal Dedicated Servers |
| 20% recurring | **Y5YET1Z9EK** (Amsterdam) | Amsterdam data center resources specifically |

These are recurring discounts — they apply every billing cycle, not just the first one. If you're deploying in Amsterdam, the second code is particularly attractive since it doubles the recurring percentage for that location. 👉 [Apply these at checkout when you deploy](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/).

## What kind of team fits this best

Based on the feature set and the feedback from long-term users, Sharktech's OpenStack platform tends to fit a specific profile:

- **Teams migrating off AWS, Azure, or GCP** who want to stop paying hyperscaler tax and want a clean exit path. The "download your images anytime" policy is the architectural detail that makes this work.
- **SMEs and MSPs** who need enterprise-grade infrastructure but can't justify hyperscaler pricing. Sharktech has a Cloud Accelerator Program specifically for MSPs that includes a free assessment, migration blueprint, and cloud credits.
- **Developers running hybrid deployments** who need the integrated VPN to bridge cloud VMs back to on-prem infrastructure without paying for a separate networking appliance.
- **Workloads that get attacked.** The included DDoS protection is the same system Sharktech built their reputation on for game server operators. If your application attracts adversarial traffic, this is a meaningful TCO advantage.
- **Anyone who values API-driven infrastructure.** The full OpenStack API surface is exposed, so Terraform, Ansible, Heat, and anything else that speaks OpenStack works out of the box.

Where it's probably not the right fit: if you need a one-click managed WordPress environment, or if you want a 30-day money-back guarantee as a safety net. Sharktech is unmanaged by default — their support team is technically sharp and fast, but they assume you know what SSH is.

## A note on the OpenStack-specific differentiators

If you're specifically evaluating an **openstack iaas provider**, there are a few things worth checking that separate a serious operator from a marketing-only one. Sharktech checks the boxes that matter:

- **API completeness**: They expose Nova, Cinder, Swift, Neutron, and Keystone — the full core OpenStack services, not a curated subset. This means your existing OpenStack tooling and templates port over.
- **Image portability**: You can upload your own qcow2 images or ISOs through the portal or API, and you can download your server disk images at any time. That's the literal definition of no vendor lock-in.
- **Networking depth**: Private networks, virtual routers with NAT, security groups, floating IPs, load balancing, and an integrated VPN. This is the Neutron feature set fully enabled, which some "OpenStack" providers curate down to almost nothing.
- **Storage tiers**: NVMe, SSD, and HDD are all available within a single deployment, with documented performance targets (NVMe at 1.2 GB/s and 18,000 IOPS, SSD at 350 MB/s and 6,000 IOPS). This lets you architect cost-efficiently without splitting workloads across providers.

## The bottom line

Finding a good **openstack iaas provider** usually means balancing three things: a real OpenStack API surface (not a re-skinned proprietary stack), pricing that doesn't quietly inflate, and an exit path that doesn't punish you for leaving. Sharktech hits all three, and they've been doing it long enough that the operational maturity shows — five data centers, their own network, 24/7 support staffed by people who actually understand infrastructure, and a pricing model that you can read without a spreadsheet.

The Public Cloud Small plan starting at $7.95/mo is the lowest-friction way to kick the tires. The Enterprise tier at $499/mo (64 cores, 128 GB, 5 TB SSD, 20 TB bandwidth) is where the cost gap against AWS EC2 really opens up. And with the WHTFALL code knocking 33% off Cloud Virtual Data Center services, the math gets hard to argue with.

👉 [Start with Sharktech's OpenStack cloud here](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/cloud/), or 👉 [grab a custom quote for a larger deployment](https://portal.sharktech.net/aff.php?aff=1611&url=https://sharktech.net/free-consultation/) if you're planning a migration. The infrastructure has been running since 2003. The OpenStack layer gives you the keys. The pricing doesn't change when you're not looking. That combination is rarer than it should be.
