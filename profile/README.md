<p align="center">
  <img src="banner.png" alt="inaabi — Make any Linux server enterprise-grade." width="100%">
</p>

<h3 align="center">One agent to scan, tune, harden and run your whole Linux fleet, on the distro you already use.</h3>

<p align="center">
  <a href="https://inaabi.com">inaabi.com</a> ·
  <a href="https://inaabi.com/#how">How Tune works</a> ·
  <a href="https://inaabi.com/#distros">Distros</a> ·
  <a href="https://inaabi.com/#pricing">Pricing</a> ·
  <a href="https://inaabi.com/support/">Support</a> ·
  <a href="https://inaabi.com/privacy/">Privacy</a> ·
  <a href="https://x.com/inaabilabs">@inaabilabs</a>
</p>

<!-- EXAMPLES-LINK: when https://github.com/inaabi/examples is public, add it beside inaabi.com. https://inaabi.com/guides returned 404 on 2026-12-04, so this page does not link there. -->

**inaabi** makes any Linux server enterprise-grade. You keep the distro you already run.

Scan is a read-only check. Tune shows a plan first. Apply runs only on a staging copy, and only after you type `APPLY`. Rollback runs only on a staging copy, and only after you type `ROLLBACK`. The command cannot check that the machine really is a copy. Reporting stays off until a fleet turns it on.

```
inaabi scan
inaabi doctor
inaabi tune plan --workload web
inaabi tune apply --workload web --staging-copy APPLY
inaabi tune rollback --staging-copy ROLLBACK
```

`web` is a name you give the job. A plan changes nothing. `inaabi doctor` says whether Tune will accept the machine, and it changes nothing.

### Where Tune runs

Tune is supported on Ubuntu 22.04 x86_64 only; 24.04 support is in progress; EL10 is refused.

Scan can still run where Tune refuses.

### Pricing

Free tier includes apply/rollback on the single machine the operator is logged into. Pro is $20/server/month.

Fleet pricing is on the [pricing section](https://inaabi.com/#pricing).

### Read next

- [How Tune works](https://inaabi.com/#how), including the staging copy and the audit log
- [Where Tune runs](https://inaabi.com/#distros)
- [Support](https://inaabi.com/support/)
- [The longer product note](https://minakilabs.com/inaabi/)

<sub>inaabi is made by MinakiLabs LLC, Illinois, USA. Research by PacketPaper LLC. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.</sub>
