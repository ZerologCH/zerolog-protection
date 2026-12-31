# ZeroLog Protection

> **This software protects nothing yet.** It cannot detect real malware. There is no release. Keep the protection you have.

ZeroLog Protection is meant to become a self-hosted malware scanner, written in Rust, with its own detection that runs offline on the CPU. It is free, and the code of the project is meant to be under MIT.

This repository contains documents only. The code is written in a private repository.

- [STATUS.md](STATUS.md) says what exists today and what does not.
- [ROADMAP.md](ROADMAP.md) lists the steps and what each one needs.

## Release rule

Nothing is released until our own detection is part of the product and someone independent has measured how much it finds and how often it raises a false alarm.

## Related project

[ZeroLog Backup](https://github.com/ZerologCH/zerolog-backup) is our self-hosted backup tool for Proxmox VE, also before its first release. Scanning restore points with ZeroLog Protection is planned. The two are not connected today.

## Security

[SECURITY.md](SECURITY.md) says how to report a problem.

## License and names

The contents of this repository are licensed under [MIT](LICENSE). The ZeroLog name and logo are not covered by that license.
