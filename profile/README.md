<p align="center">
  <img src="banner.png" alt="inaabi — Make any Linux server enterprise-grade." width="100%">
</p>

<h3 align="center">One agent to scan, tune, harden and run your whole Linux fleet, on the distro you already use.</h3>

<p align="center">
  <a href="https://inaabi.com">inaabi.com</a> ·
  <a href="https://x.com/inaabilabs">@inaabilabs</a> ·
  <a href="mailto:hello@inaabi.com">hello@inaabi.com</a>
</p>

---

**inaabi** makes any Linux server enterprise-grade, no migration to an enterprise distro needed. Less attack surface, a full audit trail, and fleet-wide control. Every change is planned, approved, audited, and reversible.

```
$ inaabi scan                         # read-only check
$ inaabi tune plan --workload web     # show what would change
$ inaabi tune apply ... APPLY         # nothing changes until you type APPLY
$ inaabi tune rollback ... ROLLBACK   # put it all back
```

### How it works

- **One open core, everything else is a plugin.** Scan and Tune today; more tools as plugins.
- **Nothing happens behind your back.** Plans first, typed `APPLY` to change a real server, typed `ROLLBACK` to undo. Every run is audited.
- **Works offline.** Signed bundles for air-gapped sites. Reporting stays off until you opt in.
- **Built for fleets.** Enroll servers, roll out policy, and prove what changed across the whole fleet.

### Where it runs

| Platform | Status |
|---|---|
| Ubuntu 22.04 LTS (x86_64) | Supported |
| Ubuntu 24.04 LTS (x86_64 + arm64) | Coming soon, in lab testing |
| Debian stable | Next |
| Enterprise Linux 10 | Refused on purpose until ported |
| Every other major distro | On the way, one at a time, each tested before it ships |

---

<sub>inaabi is made by MinakiLabs LLC, Illinois, USA. Research by PacketPaper LLC. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.</sub>
