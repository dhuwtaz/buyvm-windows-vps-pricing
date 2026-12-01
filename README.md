# Cheap Windows VPS: Is the Licence Included, Which Plans Can Actually Run Windows, and What the Monthly Price Leaves Out (Full Plan Table)

Two Windows VPS plans at $10 a month can end up $200 apart over a year, and the difference is almost always the licence. Contabo bundles Windows Server 2016 through 2025 into an 8 GB VPS at €5.50/month for the first 24 months. OVHcloud starts at $8.50/month for 8 GB with Windows pre-installed. BuyVM, the budget brand operated by FranTech, sells a 2 GB KVM slice at $10/month, and the Windows licence its own FAQ advertises is Server 2012 R2, which left extended support in October 2023.

That single detail decides most of the buying question, so this piece starts there: what each plan includes, what the sticker hides, and which slice is worth paying for if you already hold a key.

> **Quick answer.** If the Windows licence has to sit inside the monthly fee, a bundled 8 GB plan costs less per gigabyte than anything BuyVM sells. If you already have a Windows Server key, or you need unmetered bandwidth and cheap attachable storage more than you need RAM, start at the 2 GB slice ($10/month) and move to 4 GB ($20) as soon as you plan to run a browser and an IDE on the same desktop. 👉 [See the current BuyVM KVM slice list and prices](https://my.frantech.ca/aff.php?aff=7343)

## The full BuyVM slice list, at the prices new orders pay

BuyVM announced a price adjustment in October 2026. New orders pay more than existing customers, and both numbers matter when you line these up against a promo running somewhere else.

| Plan | RAM | CPU | Price/month (new orders) | Order |
| --- | --- | --- | --- | --- |
| KVM Slice 512 | 512 MB | Shared | $3 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 GB | Shared | $5 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2 GB | Shared | $10 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 4 GB | 1 dedicated core | $20 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8 GB | 2 dedicated cores | $38 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12 GB | 3 dedicated cores | $56 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16 GB | 4 dedicated cores | $75 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20 GB | 5 dedicated cores | $95 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24 GB | 6 dedicated cores | $115 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28 GB | 7 dedicated cores | $130 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32 GB | 8 dedicated cores | $145 | [Order](https://my.frantech.ca/aff.php?aff=7343) |

Disk sizes appear only on the three smallest slices in that announcement: 10 GB, 20 GB and 40 GB of SSD. The larger plans don't publish a storage figure there, so check the order page before you assume one. All prices are monthly USD rates.

If you have been reading about "$2 BuyVM" for years, that plan now starts at $3, and the 2 GB slice that used to cost $7 is $10 for a new account. Existing customers were moved to $8.50 on that same slice, which tells you something about how the brand treats renewals: the increase was announced in advance, applied at the next renewal, and grandfathered nobody at the old rate.

## Is a Windows licence included? What BuyVM's own documentation says

BuyVM's wiki is the only official statement on the subject, and it says the company includes a Windows Server 2012 R2 licence free with its services. Windows Server 2012 R2 reached the end of extended support on 10 October 2023. Running it on a public IP in 2026 means no security patches for the operating system itself, which is a hard sell for anything other than an isolated test box.

So the practical position is: treat BuyVM as a bring-your-own-licence platform for any current Windows Server build, and confirm the details with support before you pay. Two things are worth asking in the ticket. First, whether you can mount a current Windows Server ISO and activate it with your own key. Second, whether the 2012 R2 image is still provisioned at all, because a licence line in a wiki can outlive the template it refers to.

The rest of the FAQ is unusually blunt and useful. Setup is not automated: expect one to three hours during business hours, up to 24 hours for a new account because of fraud checks, and nothing over the weekend if no staff are on. Upgrades go through the client portal and are processed manually at the same speed. Every service is unmanaged, so nobody is going to configure IIS or harden RDP for you. Refunds are discussed only in the context of accounts removed for policy breaches, and no money-back window is advertised. Popular slices sell out, which is a side effect of the company limiting overselling.

None of that is a reason to avoid the platform. It is a reason to arrive with a checklist instead of a support ticket. 👉 [Check which BuyVM slices are in stock and what they cost today](https://my.frantech.ca/aff.php?aff=7343)

## Why a Windows VPS costs more than the same slice running Linux

IONOS puts the reason in one sentence on its own Windows VPS page: Linux "doesn't have licensing fees", and the company recommends it outright when cost is the concern. Every host that sells both operating systems is pricing the same CPU, RAM and disk twice, with a Microsoft licence stapled to one of them.

Where a host bundles Windows, that cost is amortised into the monthly rate whether you can see it or not. Contabo ships 2016, 2019, 2022 and 2025 images at the same headline price as its Linux plans. OVHcloud delivers Windows pre-installed on VPS-2 through VPS-4 at $8.50 to $23.37. Liquid Web includes Windows Server 2025 plus Plesk Obsidian in a $119/month plan. Where a host doesn't bundle it, as with BuyVM, you supply the key and the host charges only for the machine.

That is the honest trade. A bundled plan is cheaper if you have no licence. A BYOL plan is cheaper if you do, sometimes dramatically, because you are paying for 2 GB of RAM and a slice of a CPU rather than for a Microsoft SKU with hosting attached.

One caveat about bundled Windows: it isn't bundled everywhere. OVHcloud's own footnote says Local Zones don't offer Windows at all, along with pre-installed apps, additional storage and monitoring. Check the region before you check the price.

## Three promo structures, three different real monthly prices

The "cheap" in cheap Windows VPS almost always refers to a first-term price. Here is what the three most common structures actually do to your bill.

**Fasthosts, three months at the promo rate.** VPS 2 (2 vCPU, 4 GB RAM, 120 GB NVMe) is advertised at £14/month, down from £22, for three months, with a 1 or 12-month contract. On a rolling monthly contract the first year works out at £42 for the promo quarter plus £198 for the remaining nine months, or £240. That is £20/month on average against an advertised £14. The RAM-optimised line follows the same pattern: RAM VPS 2 drops from £27 to £22 for three months, then returns to £27.

**Contabo, 24 months at the promo rate.** Cloud VPS 4 (4 vCPU, 8 GB RAM, 100 GB SSD, 200 Mbit/s port) is €5.50/month "for the first 24 months". The page does not state what the rate becomes at month 25, so a two-year comparison is the only one you can make with confidence. The same page shows a second euro figure for each plan, and the relationship between the two isn't explained clearly enough to quote as a discount percentage.

**Liquid Web, two years paid up front.** The 4 GB plan is $119/month "with a 2-year plan", and you pay $2,856 today. The monthly figure only exists if you hand over the whole term at once. For reference, $119/month for 2 vCPU, 4 GB and 80 GB is roughly twelve times BuyVM's 4 GB slice, and what you get for it is Windows Server 2025, Plesk Obsidian, 100 GB of Acronis backups and a choice of managed tiers.

A fourth structure is the one BuyVM just used: raise the rate and tell existing customers first. No promo, no countdown, just a higher number at renewal. 👉 [See how BuyVM's current rates compare with the old $7 slice](https://my.frantech.ca/aff.php?aff=7343)

## Limits that only appear after you have chosen a plan

Four of these are buried in footnotes or in a second page, and each one can invalidate a purchase you thought you had already made.

- **OVHcloud's unlimited traffic excludes its Asia-Pacific datacentres.** The asterisk on "unlimited traffic" is doing real work, and it sits next to the bandwidth figure rather than near the plan cards.
- **IONOS won't let a Windows VPS become a Linux VPS.** Its FAQ states plainly that you cannot switch the operating system later and would have to place a new order; customers who want that flexibility are pointed at Cloud Server plans instead.
- **Fasthosts gives two different uptime figures on the same page.** The specification table says SLA 99.999%, and the FAQ further down says a 99.99% uptime guarantee. Nobody has published a correction, so pick the lower number when you're planning around it.
- **BuyVM's 99.9% is a network, power and service guarantee, not a per-application one.** Credits are available if you ask within a week of an outage, and the exclusions list includes scheduled maintenance announced 24 hours ahead, upgrades you ordered and errors on your side.

## Which slice fits which job

Windows changes the sizing math because the operating system itself is heavy. Microsoft's own floor for the desktop experience is 2 GB of RAM, which means the 512 MB and 1 GB slices are Linux-only in practice.

- **One person, one RDP session, light Office or a test environment.** KVM Slice 2048 at $10. It clears Microsoft's minimum, and 40 GB of disk is enough for Windows plus a couple of applications, barely.
- **A desktop you actually work on, with a browser open next to an IDE.** KVM Slice 4096 at $20. The dedicated core matters more than the extra 2 GB here, because a shared core under a Windows GUI feels worse than a slow CPU on Linux.
- **IIS plus SQL Server Express for .NET or ASP.NET staging.** 8 GB at $38, or 4 GB at $20 if the database is small and nothing else runs. SQL Server is the reason to jump a tier.
- **Several concurrent RDP users or a line-of-business app.** 16 GB and up, where the per-core price starts making sense: $75 for four dedicated cores, $145 for eight.
- **Disk is your real constraint.** Attach block storage rather than buying a bigger slice. Slabs are sold in 256 GB units at $1.25/month each, mount as local-feeling storage, and can be detached from one slice and attached to another in the same datacentre without a reboot. That is a cheaper way to get 500 GB than jumping from the 2 GB slice to the 8 GB one.
- **You need Windows for four weeks and have no licence.** Don't BYOL. Take a bundled plan at OVHcloud or Contabo, where the licence is inside the monthly price, and skip the key hunt entirely.

## Questions that decide the purchase

**How do I connect to it?** Remote Desktop on port 3389, using the IP, administrator username and password. Restrict 3389 to your own IP at the firewall before you install anything else; an open RDP port is the single most-scanned service on the internet.

**Do I need to buy a Windows Server licence separately?** On BuyVM, plan on it for any current version. Its documented free licence is 2012 R2, which stopped receiving security updates in October 2023. On Contabo, OVHcloud and Liquid Web, the licence is included.

**Can I pay month to month?** The BuyVM prices above are monthly rates; the order page shows which billing terms are open to you. Fasthosts offers a 1 or 12-month contract with monthly or upfront payment, and Liquid Web's headline rate requires the full two years.

**Can I switch to Linux afterwards?** On an unmanaged KVM slice the operating system is something you install, which is the structure you want if your needs might change. On IONOS, a Windows VPS cannot be converted later.

**How much bandwidth do I get?** BuyVM sells unmetered bandwidth on a 1 Gbps port, which is the reason many people end up there in the first place: a Windows box doing backups or serving files won't hit a transfer cap.

## Before you place the order

Three rules cover most of the decision. If the licence must be bundled and you want the lowest number on the page, compare Contabo's 24-month rate against OVHcloud's $8.50 and read the renewal terms before either. If you hold a key and care about bandwidth, storage or dedicated cores, buy the smallest BuyVM slice that clears 2 GB of RAM and add block storage instead of upgrading tiers. If you need managed Windows with Plesk and backups handled, Liquid Web is the product and the price reflects it.

Two things to confirm before you pay on any of them: whether the Windows licence is inside the monthly price, and what the rate becomes when the promo term ends. On BuyVM specifically, open a ticket and ask which Windows images are available and whether you can use your own key, then decide. 👉 [Start with the BuyVM slice list and confirm current availability](https://my.frantech.ca/aff.php?aff=7343)
