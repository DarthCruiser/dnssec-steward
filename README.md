# DNSSEC Steward

Unattended DNSSEC on disposable Linux VMs, run across geo-dispersed Mac minis.

**The storyboard:** [zone-reg.com/steward](https://zone-reg.com/steward/) tells the whole story as an A0 engineering board: the threat, the adoption data, the root cause, the design, the measured results (live), the risks met and the standards they became. Its sibling, the [Smart Registrar](https://github.com/DarthCruiser/smart-registrar), has its own board at [zone-reg.com/smartregistrar](https://zone-reg.com/smartregistrar/).

**Today:** stable in production at home, signing 42 zones, eng.quest among them, with every one verified and Steward's own checks passing every minute. Six of the eleven gates to 1.0 have passed.

## Why it is possible now

Hosting is still shaped by the limits of the 1990s: slow lines and scarce, expensive data-centre space. Most of what followed has been the odd step forward and the occasional step sideways inside that shape, with "innovation" used because it is fashionable, often asked of tier 2 suppliers to cut costs.

Those limits have gone. A Mac mini on an ordinary 100 Mb/s line has more processing power, memory and storage than a pre-millennium data-centre cage, in a box about 13 cm square that uses about 5 W at idle. Few people set the two side by side, and we doubt an AI chatbot asked for hosting advice would offer this as an option.

So DNSSEC Steward starts again from a freshly registered domain and decides the best next steps for that domain: signed from the first minute, every server a disposable VM replaced rather than repaired, and two Mac minis at two sites, each able to carry everything, with no rack, no CDN and no caching layers in front. The comparison is set out on sheet 13 of the [board](https://zone-reg.com/steward/) (revision O, 16 December 2026).

## Security at both sites, owned by Steward

A risk review on 16 December 2026 found that neither site's gateway had a single per-visitor connection limit, and that ns1 and ns2 answered any source at any rate. The same day, both gateways gained:
- per-visitor limits on every cluster forward, with the two sites' own addresses exempt;
- the Spamhaus DROP list, dropping known criminal networks at the first packet.

ns1 and ns2 also gained dnsdist in front of PowerDNS for DNS from outside the cluster. It blocks query floods for five minutes, refuses to amplify attacks on others, and still passes each visitor's real address to PowerDNS.

Steward owns the checks. Every minute, each site's nameserver reports its own gateway and DNS guard, through a key that can run one report and nothing else, so no new ports were opened. Steward turns the counters into rates and learns each site's normal level. Its Gateways screen shows:
- every security application in force;
- when a site is under attack, what acted and what it dropped;
- the impact on DNS.

Each attack and each block is logged.

A rebuilt nameserver installs its own guard: Steward holds each site's guard sealed and hands it over at commissioning. Steward runs three ways:

| Steward runs | Domains managed in | Gateways and security seen in |
|---|---|---|
| On its own | Any DNS application | Steward's Gateways screen |
| With PowerDNS-Admin, its harmonious twin | The latest PowerDNS-Admin, bundled as released | Steward's Gateways screen |
| With the Smart Registrar | The registry's own PowerDNS-Admin | Steward's screen, and the registry's cluster page reading Steward's answer |

The Smart Registrar may depend on Steward, never the reverse, so there is one checker, not two.

## Next: failover by DNS

Designed on 2 December 2026, for review: when a site goes down, every name served from both sites resolves to the other within seconds, with no signer and no person involved. A small edge zone is served by ns1 and ns2 as their own copies, sharing one key; in it, each name is a PowerDNS LUA record that each nameserver answers from its own checks of both sites, signing as it answers, with a 10-second TTL. Every other zone keeps the hidden signer and presigned secondaries. Steward refuses native zones and LUA records today, so the edge zone gets its own reviewed path, and its own checks in readiness, handoffs and the build centre.

## eng.quest and the Smart Registrar

Free names under eng.quest are issued by the [Smart Registrar](https://github.com/DarthCruiser/smart-registrar), a separate project with its own design, gates and board. It gives names away on one condition, that they stay DNSSEC-signed, and checks every name every hour, however it is signed.

Steward's part, and gate 6 below, is that of a client, as with any registrar: to sign eng.quest itself, with its DS at .quest placed through Porkbun's API; for a name connected to Steward, to sign the zone and place its DS through the registrar's API; and for any zone whose parent has no API, to show the DS for pasting by hand. A zone created in PowerDNS-Admin with DNSSEC switched on is taken over by Steward automatically.

Since 1 December 2026, Steward also signs subscribers' own domains imported through the Smart Registrar (eNom and Porkbun), moving their nameservers and placing their DS; the registrar key is held only in Steward's encrypted store, for that one domain.

## Learn it: the DNSSEC Academy

The [DNSSEC Academy](https://academy.eng.quest/) explains what DNSSEC does, how Steward keeps names signed, and how to sign your own: three parts, each a video, the key points and a quiz. Pass parts 1 and 2 and you can claim an eng.quest name, signed by Steward free for three months while you build your own signing. More videos on DNSSEC, Steward and the registry are on the way, and the builds themselves are streamed on YouTube at [@e-businesshosting](https://www.youtube.com/@e-businesshosting), kept in the DNSSEC playlist.

## Why there are no release files yet

DNSSEC Steward is one end-to-end workflow, not a set of independent modules. The signer, the secondaries, the registrar, the standby and the control plane only work safely together. A part released on its own, or a whole that has not been proven end to end, risks the one failure DNSSEC does not forgive: domains that disappear.

So release 1.0 waits for the whole workflow to be proven from a clean install, under regression testing. The gates are in [`release.json`](release.json); each is ticked by a commit when it passes, so this repository's history is the record. The board at [zone-reg.com/steward](https://zone-reg.com/steward/) reads the same file live (panel 10).

| # | Gate | Passing means |
|---|---|---|
| 1 | Failover drill | Forced promotion and rejoin pass, with the time to signing measured |
| 2 | Failback | Signing returns home through the normal, receipt-based handoff |
| 3 | Open items closed | Build queue uniqueness rule aligned; the two readiness copies reconciled |
| 4 | Steward installer | A Steward builds from the image on a clean node, on either CPU architecture |
| 5 | Site data separated from code | Addresses, credentials and registrar settings are configuration; nothing of this cluster is in the repository |
| 6 | eng.quest live | eng.quest signed by Steward, with its DS at .quest placed through Porkbun's API; Steward places a child zone's DS through the eng.quest registry's API, and offers any zone's DS for pasting at its parent by hand. The registry itself (registration, the hourly DNSSEC check, notices and suspension) is a separate project with its own milestones. |
| 7 | Clean-room install | A fresh lab cluster, built only from the repository, signs lab.eng.quest end to end with a public chain of trust |
| 8 | Full regression on the lab | Build, join, swap, unpublish, rollover, handoff, failover, rejoin and failback all pass in one run |
| 9 | Documentation | Install, operate, recover, and the architecture |
| 10 | Security and licence review | No secrets in the history, dependencies pinned, licence chosen |
| 11 | Tag 1.0 | Signed release files with checksums |

## Comments

Each A3 sheet on the board has its own thread, kept here in [Discussions](https://github.com/DarthCruiser/dnssec-steward/discussions).

Zone Reg, domains and DNS since 2005.
