# FlapJax Series 3 — Q106 audit (2026-11-11 to 2026-11-25 COT)

> **⚠️ DRAFT — INCOMPLETE — DO NOT SUBMIT.** This audit covers **2026-11-19 to
> 2026-11-25 only (7 of the 15 days)**. The 2026-11-11 to 2026-11-18 slice was
> not scanned — no archive `eth_getLogs` source was reachable from this VM at
> audit time (see `audit.md` Limitations). Totals below are partial.

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-19 to 2026-11-25
COT, and the first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0xec16c551eebc61b7477ff85a8e08a2130cc6dbb4901c7ad1ea9f8e6bd65b43df`.
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result (covered slice, Nov 19–25): 71 transfers, 3,625,000 FLAPJAX, 41 distinct
recipients, 8 distinct first-BNB-funders evidenced. The treasury itself
pre-funded 10 recipients (0.0005 BNB each); 23 recipients never received any
BNB (2,385,000 FLAPJAX). Uncovered tx:
`0xfe88cb2b7a65e39738af1452f88459182c3c50b2f2c8bbe4c97506d4624a0603`.
