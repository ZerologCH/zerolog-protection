# Status

As of 31 December 2026.

- Stage: internal preview. No milestone has been passed.
- Usable to protect real data: no
- Detection of real malware: not shown

The code named below is not public.

## Works in a Linux lab

- A scanner for files and folders that runs offline, with limits on size, number of entries, and time
- An isolated worker process for reading files
- Partial checks of ZIP, gzip, tar, PDF, and ELF files. Many cases end as "incomplete", which is never a clean verdict
- A few structure rules and two synthetic test rules

## Missing

- Independent test data, and a measurement of detection and false alarms
- The machine learning model and lawfully usable data to train it
- Windows support
- A background service, updates, a console, and packages
