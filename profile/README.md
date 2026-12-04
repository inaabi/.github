<p align="center">
  <img src="banner.png" alt="inaabi — Linux servers, looked after." width="100%">
</p>

<h3 align="center">Open-core security and hardening for Linux fleets.</h3>

<p align="center">
  <a href="https://inaabi.com">inaabi.com</a> ·
  <a href="https://x.com/inaabilabs">@inaabilabs</a> ·
  <a href="mailto:hello@inaabi.com">hello@inaabi.com</a>
</p>

---

**inaabi** looks at a Linux server, works out what its job actually needs, and takes the rest off — carefully, on your say-so, with a record of every change and a way back.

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
| Ubuntu 22.04 / 24.04 | Supported |
| Debian stable | Next |
| Enterprise Linux 10 | Refused on purpose until ported |
| Every other major distro | On the way, one at a time, each tested before it ships |

---

<sub>inaabi is made by MinakiLabs LLC, Illinois, USA. Research by PacketPaper LLC. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.</sub>
