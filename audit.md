# FlapJax Series 3 — Q106: On-chain audit of treasury FLAPJAX transfers, 2026-11-11 to 2026-11-25 (COT)

> **⚠️ DRAFT — INCOMPLETE — DO NOT SUBMIT.** This audit covers **2026-11-19 to 2026-11-25 only (7 of the 15 days)**. The **2026-11-11 to 2026-11-18** slice (blocks 132908525–134443554) is **not scanned**: no archive `eth_getLogs` source was reachable from this VM at audit time (see Limitations). Totals below are therefore **partial** — the true Q106 totals will be higher. This page will be updated and the DRAFT marking removed once the Nov 11–18 slice is scanned and merged.

**Task:** Taskmarket (Base) task `0xec16c551eebc61b7477ff85a8e08a2130cc6dbb4901c7ad1ea9f8e6bd65b43df`.
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-11 to 2026-11-25 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-11-26 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary — covered slice (Nov 19–25)

| Item | Value |
|---|---|
| Full task window | 2026-11-11 00:00:00 → 2026-11-25 23:59:59 COT = 2026-11-11 05:00:00 UTC → 2026-11-26 04:59:59 UTC |
| First BSC block of the window | **132,908,525** (ts 1794373200 = 2026-11-11 05:00:00 UTC; block before, 132,908,524, is 04:59:59 UTC) |
| Last BSC block of the window | **135,786,969** (ts 1795669199 = 2026-11-26 04:59:59 UTC; next block, 135,786,970, is 05:00:00 UTC) |
| Blocks in the full window | 2,878,445 |
| **Covered in this draft** | **2026-11-19 to 2026-11-25** (blocks 134,443,555–135,786,969) |
| **Missing from this draft** | **2026-11-11 to 2026-11-18** (blocks 132,908,525–134,443,554) — not scanned, see Limitations |
| FLAPJAX transfers out of treasury (covered slice) | **71** |
| Total FLAPJAX sent (covered slice) | **3,625,000** (5 × 250,000 + 8 × 100,000 + 12 × 50,000 + 22 × 25,000 + 13 × 20,000 + 11 × 15,000 — exact, no dust) |
| Distinct recipients (covered slice) | **41** |
| Distinct first-BNB-funders among funded recipients | **8** (treasury itself; `0x72b3…`; `0xa5a5…`; `0xc76c…`; `0x0953…`; `0xe9b7…`; `0x2ea4…`; `0xa95b…`) |
| Recipients with no BNB funding at all | **23** (2,385,000 FLAPJAX — 65.8% of the covered slice) |
| Transfers I could not explain | **None in the covered transfer set** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 23 never-funded recipients, the 1 ambiguous drained wallet, and the 2 funders whose own origin could not be traced. |

### Per-day totals (covered slice)

| Day (COT) | First block | Last block | Transfers | FLAPJAX | Distinct recipients |
|---|---|---|---|---|---|
| 2026-11-19 | 134,443,555 | 134,635,477 | 11 | 225,000 | 8 |
| 2026-11-20 | 134,635,478 | 134,827,416 | 10 | 830,000 | 7 |
| 2026-11-21 | 134,827,417 | 135,019,336 | 4 | 200,000 | 3 |
| 2026-11-22 | 135,019,337 | 135,211,286 | 11 | 975,000 | 7 |
| 2026-11-23 | 135,211,287 | 135,403,145 | 11 | 800,000 | 8 |
| 2026-11-24 | 135,403,146 | 135,595,078 | 7 | 135,000 | 7 |
| 2026-11-25 | 135,595,079 | 135,786,969 | 17 | 460,000 | 15 |
| **Covered total** | | | **71** | **3,625,000** | **41** |

Day-boundary blocks were found by binary search on `eth_getBlockByNumber` timestamps and neighbor-verified (each first block's timestamp is exactly 05:00:00 UTC; the block before is 04:59:59 UTC). Nov 19–20 boundaries are carried from the verified Q103/Q104 audits; Nov 21–25 boundaries were re-derived in this run (`day_bounds.json`).

## The transfers — complete table (covered slice)

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 71 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Transfers #1–#11 are from the verified Q103 audit (2026-11-19), #12–#21 from the verified Q104 audit (2026-11-20); #22–#71 are from the fresh full-range log scan of Nov 21–25 in this run.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-19 09:13:04 | 134517255 | `0x6eeb0f6bcc12c8301151ae9033bce03affcb59da3ea8447e5c33aa9597dc7d76` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 2 | 2026-11-19 09:13:28 | 134517309 | `0xdca584c9e5fb0c2cadea0bcf6f40cd33faa7294d543be4d4dc73e7da64c6a6ac` | `0x56b40205e0f8cd49eecb253ae82a5308f45a1cf3` | 15,000 |
| 3 | 2026-11-19 09:13:53 | 134517364 | `0x4a4d4715336bcda9acdc52a751694a5cbf002b38931f0a68f928bc3e06b79fcd` | `0xac958f0925a31a2c3844179ab62f12d480baa76d` | 15,000 |
| 4 | 2026-11-19 13:06:02 | 134548305 | `0xb3740e7d9ec21caa0467986bb254db0809ad60cad5147bc5282fa17f19a60eab` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 5 | 2026-11-19 13:06:26 | 134548358 | `0xdc3b42c6b34c68d1fc94bbc475ccb857a68b34f8e36547df2e0f0b51053a2a91` | `0xa4c86f4e9d9ec8990f843aa49470083cece5f908` | 15,000 |
| 6 | 2026-11-19 18:23:45 | 134590662 | `0xaab1f7bfcfa7ef9f3e641871f318f3ce7e89c4e8146276f24b4f4095eef119f0` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 7 | 2026-11-19 18:24:08 | 134590714 | `0x5222ba3fd4d77995809760747b870387a326d65e571aa6cab70c5062628deff4` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 8 | 2026-11-19 18:24:32 | 134590766 | `0x992f570e3616a94c6cec3e488da88dc6ecbd5ab6160c4ab0dac139a193f59b1c` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 9 | 2026-11-19 18:24:55 | 134590817 | `0x0cc4ace68ee20844824ab4bee921148ec7f65e8de4547dde300c6312a6a95b90` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 10 | 2026-11-19 18:25:18 | 134590868 | `0xdc412e60c6ccf558d81160cfc43e9afa15c7dcecbf4e0289afe568235cedb36a` | `0xfd5efa5c47fb3be071b2fd38fc88dfa30318c5d2` | 15,000 |
| 11 | 2026-11-19 18:25:44 | 134590926 | `0x129208753d8298f42c584af4796eff3adfba741cd2aaf389494473a6ca56ea0e` | `0xca58696564492ef9c3229c89072365b253bda246` | 15,000 |
| 12 | 2026-11-20 09:17:54 | 134709832 | `0xa24d59b4988d4f90a62e8d6bdf081c07f361568126ae8f6d7c4f4cb5a1522913` | `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | 250,000 |
| 13 | 2026-11-20 09:18:17 | 134709882 | `0xb42e9faf7eff6ab7d77c1ac9ef5706e1d77ea9c0a2d4038b70500b30b6af7d9a` | `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | 250,000 |
| 14 | 2026-11-20 09:19:53 | 134710095 | `0x2abeffbc7ec5a960261a4e4c582060c82f6aa220cc5716c77c3737aea74a958d` | `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | 50,000 |
| 15 | 2026-11-20 09:20:16 | 134710146 | `0x38f0029a6347be8105910c0246d5c3ad95a1d7fbb4a8c10e59997d8af9983dd1` | `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | 50,000 |
| 16 | 2026-11-20 09:20:57 | 134710238 | `0xa58b1b955ae75a9de9ba426fa29ad3f3d283e8d75bd456b2ece1a705b6f3c906` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 17 | 2026-11-20 13:10:45 | 134740868 | `0x5185fdf4881e03fde625f561fe897be4e0af14fd011df14d6d30b08afb46ecf3` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 18 | 2026-11-20 22:22:52 | 134814470 | `0x076de3727cf5c15edd283d7712d1775c60841fb5b0b4bea7164014c56b43656a` | `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | 100,000 |
| 19 | 2026-11-20 22:23:52 | 134814603 | `0xa66799aa0988acaf579e19b9cb17501945d3d26a5e515858f33d43d47e4d0848` | `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | 50,000 |
| 20 | 2026-11-20 22:24:53 | 134814738 | `0x0edf63016beaa4171cbd1177259e6b68e5f7fc837a279fee0a887f2e51db142d` | `0x7cb74499c67a328df6dec491652faab2aed00bc3` | 15,000 |
| 21 | 2026-11-20 22:25:14 | 134814786 | `0xa2c6f3b696c06d722f0bd7089575629de4822f9d7ffc5ceb2b5f5402f5bb1da4` | `0xf3d562f6de2a369afef8aaac1147062d5c20bcb6` | 15,000 |
| 22 | 2026-11-21 04:27:08 | 134863021 | `0x44f09f88c144480fc800467cef1107a1fff02225aaff831529d04670bf916846` | `0x74dd9fdbf1e6a71d2c427a572950d4f05cf78a3e` | 100,000 |
| 23 | 2026-11-21 04:28:14 | 134863167 | `0x5fa8198a7fa21d3702f644e745f624aebca3eef448049538e9c54adbe2e9f2f2` | `0x74dd9fdbf1e6a71d2c427a572950d4f05cf78a3e` | 50,000 |
| 24 | 2026-11-21 13:19:33 | 134933973 | `0xe4df09ef5d7156c00d05ce60cc2c3ddeb6a01632f3e5f8a2c4faa418a7d38c2b` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 25 | 2026-11-21 18:22:29 | 134974355 | `0x6177d0b783b9ec33612fdb57cf41a1c8f8d1934264a3e7f14bba5b5b14827bfd` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 26 | 2026-11-22 04:24:50 | 135054638 | `0xb3a59b1bbb3a7e30390b2fd5e0d2b958ff5c895119254e3f8708efb353d8f6d0` | `0x51a6877756bb4780d5822761266c6384320063ce` | 100,000 |
| 27 | 2026-11-22 04:25:55 | 135054783 | `0x3516c6b1a2b48aba900f94ad340380c07c811e98974e3f2558936c1cdaa8dc50` | `0x51a6877756bb4780d5822761266c6384320063ce` | 50,000 |
| 28 | 2026-11-22 04:26:37 | 135054877 | `0x3de89d1bf5265f2cc6a1a01a9ae2979f811e509c8a435bfb341d055a33a5e5e4` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 29 | 2026-11-22 09:35:15 | 135096014 | `0x17537e9db481e6c298be4aed3035e4b11c385a902e9d4774af8daa82078582ce` | `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | 100,000 |
| 30 | 2026-11-22 09:36:40 | 135096202 | `0x70a0c951f55e79c72a59e64e1d8eeb12c99cae9a000f0acd65e22fcb1ad860b9` | `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | 50,000 |
| 31 | 2026-11-22 09:37:49 | 135096356 | `0x6b150f9ef7859275f5115bfd2080b9f50a299df0067ee0f143ac30589a537b06` | `0xee0821be193086fe6648b8051e39510ac95b358f` | 25,000 |
| 32 | 2026-11-22 13:26:23 | 135126818 | `0x210c0383c67ba264ddc4e78da7c270cbbf5713dc2223ff07e3bbd1992e5c3fbf` | `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | 250,000 |
| 33 | 2026-11-22 13:26:46 | 135126870 | `0xfe88cb2b7a65e39738af1452f88459182c3c50b2f2c8bbe4c97506d4624a0603` | `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 250,000 |
| 34 | 2026-11-22 13:28:03 | 135127040 | `0x0812b309374fbcd32cdb4efdd36efeb8f1fbb91460c0e2d7c93ad21ab01f1a00` | `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | 50,000 |
| 35 | 2026-11-22 13:28:26 | 135127092 | `0xbb539ace971dbaa9fd79c43924c700f6e3a3bbdde139d36cb04cf816df380059` | `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 50,000 |
| 36 | 2026-11-22 13:29:06 | 135127180 | `0x25120612ad22e0bf98d301f12d33e36eb7880e51baf7f15c357700dfeae2d275` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 37 | 2026-11-23 04:21:48 | 135246181 | `0x2ebf07c2d52e575736c9b3215e9880a84133544d31bf46303b44a38d9b861530` | `0x49e8585db38e73f4910564c4768f6f6299ddf579` | 100,000 |
| 38 | 2026-11-23 04:22:11 | 135246231 | `0xacf43079bf53fe137a38ba27069563d118516e47e3d52de4e73c3cb01aedbce1` | `0x49e8585db38e73f4910564c4768f6f6299ddf579` | 50,000 |
| 39 | 2026-11-23 04:22:25 | 135246263 | `0xd5929a4f89beb86fb57328bc1f899e74a05077eb5d2d1b9f412c258db77dc5e3` | `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 25,000 |
| 40 | 2026-11-23 09:26:10 | 135286695 | `0xe2f0ce794cbc4157526ee6fedd26bd73962399bb9e3a834256c6076804a9c193` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 41 | 2026-11-23 09:26:18 | 135286713 | `0x2c128d7d28ee553f356eb1a03d18bc204a3130c6f61f6dfd1243a001040fb308` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 42 | 2026-11-23 13:21:55 | 135318091 | `0x7a434f908c9dc0f985684d02f9f3d4ab08aa060399f6da4f19106c6f57d28a5d` | `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | 250,000 |
| 43 | 2026-11-23 13:22:11 | 135318126 | `0xbed81e2e49535e8fb89a35962726f1ff2499c3c763034de992457129fc6ac5fb` | `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | 50,000 |
| 44 | 2026-11-23 13:22:31 | 135318171 | `0xad19c29ef991afc0b7f83902133f18bd59bc1328a94bd8d43d71dd75920e28d8` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 45 | 2026-11-23 13:26:39 | 135318723 | `0x67c0b4a2a32805a160d741c99e44cfe5150fa7529ecbbb5950fac9f1ebce11d5` | `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | 100,000 |
| 46 | 2026-11-23 13:26:48 | 135318742 | `0xd54bfd4896c778102941b86d5353f34753909d28e8235639c5bdc8fe3bf9c3ec` | `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | 50,000 |
| 47 | 2026-11-23 22:23:15 | 135390249 | `0xf0e757dba8339dffc538c7633d9a0e3980f771001e043acd16905bf432076be2` | `0xcab1d8e772eb86328b3f663e6bb3af0a875fae16` | 100,000 |
| 48 | 2026-11-24 01:16:31 | 135413344 | `0x69bfdb1f6f3641e45968537dec6c9ee923f54f318ff3cd604f9be3f11324737e` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 49 | 2026-11-24 04:19:41 | 135437745 | `0x3360f726befcb824587a4b57163a5d739750ace90384a1294086d2025ced5d83` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 50 | 2026-11-24 13:16:09 | 135509246 | `0x5db73058c8a9919fd91443268c241002c453ddbc1319500d3894e331857bf59f` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 51 | 2026-11-24 13:16:17 | 135509265 | `0x4782083fa044b98cbd24d03f8a568bb9fd3d941efd6914cc9a0b2b6068c9771c` | `0x0fc2d96480cc26c0d3f7fe10e56bf5a211f3db8f` | 15,000 |
| 52 | 2026-11-24 13:16:25 | 135509282 | `0x4ccb19fd03b45f5081fb6a267ed0c2c74d6900ae35aef118dc4a47f815417b1f` | `0xb6d00a148ad63fd9ccdd484b687c6012ba1561e1` | 15,000 |
| 53 | 2026-11-24 18:27:08 | 135550709 | `0x3ca958924e17d8000a22f75a9631dda0a65531dab9970d72e3e33f735e21f25e` | `0x86545df67ec0f718fb5816cfd859a08f90d79f11` | 15,000 |
| 54 | 2026-11-24 22:13:09 | 135580840 | `0xaed5ee31297c8c69216988c5dd4fcf8715c0c9d004c169f2261d810ac309d712` | `0xda02162f9c851104c4ad070e096b52192c655ee4` | 15,000 |
| 55 | 2026-11-25 01:25:20 | 135606454 | `0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 56 | 2026-11-25 01:25:28 | 135606472 | `0x679eec32e2c1ef3984752bc5f0f6e5c8603e333959c919b2163339b2b4ecaca3` | `0x75ca85a045b6648b31e335bc9742efebcaf778b4` | 20,000 |
| 57 | 2026-11-25 01:25:36 | 135606490 | `0xc0fca0bfa037f34408d7585b158bce255583ea012155eec788e3acc624096309` | `0x6e9c17439cf81247965f9543645cfc8e746c4588` | 20,000 |
| 58 | 2026-11-25 01:26:03 | 135606550 | `0xf0f1fe37323bdf8ce39b982892acc1ec2a6563dad88ba215bbe87a84d95a77d4` | `0x4d2a5410f0d0733c0448e91e47608ebdc918a806` | 20,000 |
| 59 | 2026-11-25 01:26:11 | 135606568 | `0xca95e19993afeba557849986b9c8d506cbb28a77f848086adf4180df3bd78b08` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 20,000 |
| 60 | 2026-11-25 01:26:19 | 135606586 | `0xa8f01ca3273f18a8a73a938434fe0688a90d3a18a404053d27cba4fc005e1a1e` | `0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744` | 20,000 |
| 61 | 2026-11-25 01:26:27 | 135606603 | `0x8e709bde4ae0b46f8cb0fd7a694afc44c472a738f2f06693fc4d58bf468f7a83` | `0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab` | 20,000 |
| 62 | 2026-11-25 01:26:36 | 135606623 | `0x6d9392a21e2dadcf181756375a34283a174f857972c42dcda50dbb89d8c58057` | `0xab97087102fa0d6a9373aaa5473224d00ae782f7` | 20,000 |
| 63 | 2026-11-25 01:26:44 | 135606641 | `0x6e9577c5de35e84cfb6af331d313efbb8f7a1b15bc6e7979bde5dd06057ddb72` | `0xd01f18a13e8d84da238e2e0f18b4f81de5670dca` | 20,000 |
| 64 | 2026-11-25 01:26:51 | 135606658 | `0xa8d12d4d6b0b3bc8b0b1be5bf5a8e1dfacc099061fcfb98a4821fd0b2336b8af` | `0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe` | 20,000 |
| 65 | 2026-11-25 01:27:20 | 135606721 | `0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c` | `0x207581ac0916523f674ba74d17910e2e2f7e51a0` | 20,000 |
| 66 | 2026-11-25 01:27:27 | 135606738 | `0x8827a168be68eac7d844cf297015655f5662ddc4135800011232b154a5773e06` | `0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6` | 20,000 |
| 67 | 2026-11-25 01:27:36 | 135606756 | `0x855ee8afc640a29a5460f818ac27126a85e43785df13eb52852b7d1daba485fd` | `0xe1977ff4e6bb3ed670ebd1453690044495826104` | 20,000 |
| 68 | 2026-11-25 01:27:44 | 135606774 | `0x0870209977b9a3e877f8d343b3b66e5b4b91f2481a2ba3e0c7d216999bf3ee13` | `0xeb50468f2bb2af90cad3b684f5481398a5d40ab9` | 20,000 |
| 69 | 2026-11-25 04:15:20 | 135629113 | `0x4f017c9b5e9788000c5e673336b6c8af7cdecf53f6bf1c6f31a43d9191ffbc96` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 70 | 2026-11-25 13:25:47 | 135702457 | `0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc` | `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | 100,000 |
| 71 | 2026-11-25 13:25:55 | 135702474 | `0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309` | `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | 50,000 |

The transfers cluster in bursts: Nov 19 09:13 (3 txs), 13:06 (2), 18:23–18:25 (6); Nov 20 09:17–09:20 (5), 13:10 (1), 22:22–22:25 (4); Nov 21 04:27–04:28 (2), 13:19 (1), 18:22 (1); Nov 22 04:24–04:26 (3), 09:35–09:37 (3), 13:26–13:29 (5); Nov 23 04:21–04:22 (3), 09:26 (2), 13:21–13:26 (6), 22:23 (1); Nov 24 01:16 (1), 04:19 (1), 13:16 (3), 18:27 (1), 22:13 (1); Nov 25 **01:25–01:27 (14 txs in under 2.5 minutes — 13 × 20,000 + 1 × 25,000)**, 04:15 (1), 13:25 (2). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the covered days' block ranges — the Nov 21–25 full-range log scan returned 0 logs outside the chunks above, and the Nov 19–20 lists are the verified Q103/Q104 audits. Every transfer in the covered slice was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 71/71 verified.

Per-recipient totals (covered slice):

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 3 (#33, #35, #39) | 325,000 |
| `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | 2 (#12, #14) | 300,000 |
| `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | 2 (#13, #15) | 300,000 |
| `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | 2 (#42, #43) | 300,000 |
| `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | 2 (#32, #34) | 300,000 |
| `0x49e8585db38e73f4910564c4768f6f6299ddf579` | 2 (#37, #38) | 150,000 |
| `0x51a6877756bb4780d5822761266c6384320063ce` | 2 (#26, #27) | 150,000 |
| `0x74dd9fdbf1e6a71d2c427a572950d4f05cf78a3e` | 2 (#22, #23) | 150,000 |
| `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | 2 (#29, #30) | 150,000 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 6 (#4, #17, #24, #36, #44, #50) | 150,000 |
| `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | 2 (#70, #71) | 150,000 |
| `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | 2 (#45, #46) | 150,000 |
| `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | 2 (#18, #19) | 150,000 |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 5 (#1, #8, #9, #16, #25) | 125,000 |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 5 (#6, #7, #40, #48, #55) | 125,000 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 5 (#28, #41, #49, #59, #69) | 120,000 |
| `0xcab1d8e772eb86328b3f663e6bb3af0a875fae16` | 1 (#47) | 100,000 |
| `0xee0821be193086fe6648b8051e39510ac95b358f` | 1 (#31) | 25,000 |
| `0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6` | 1 (#66) | 20,000 |
| `0x207581ac0916523f674ba74d17910e2e2f7e51a0` | 1 (#65) | 20,000 |
| `0x4d2a5410f0d0733c0448e91e47608ebdc918a806` | 1 (#58) | 20,000 |
| `0x6e9c17439cf81247965f9543645cfc8e746c4588` | 1 (#57) | 20,000 |
| `0x75ca85a045b6648b31e335bc9742efebcaf778b4` | 1 (#56) | 20,000 |
| `0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744` | 1 (#60) | 20,000 |
| `0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe` | 1 (#64) | 20,000 |
| `0xab97087102fa0d6a9373aaa5473224d00ae782f7` | 1 (#62) | 20,000 |
| `0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab` | 1 (#61) | 20,000 |
| `0xd01f18a13e8d84da238e2e0f18b4f81de5670dca` | 1 (#63) | 20,000 |
| `0xe1977ff4e6bb3ed670ebd1453690044495826104` | 1 (#67) | 20,000 |
| `0xeb50468f2bb2af90cad3b684f5481398a5d40ab9` | 1 (#68) | 20,000 |
| `0x0fc2d96480cc26c0d3f7fe10e56bf5a211f3db8f` | 1 (#51) | 15,000 |
| `0x56b40205e0f8cd49eecb253ae82a5308f45a1cf3` | 1 (#2) | 15,000 |
| `0x7cb74499c67a328df6dec491652faab2aed00bc3` | 1 (#20) | 15,000 |
| `0x86545df67ec0f718fb5816cfd859a08f90d79f11` | 1 (#53) | 15,000 |
| `0xa4c86f4e9d9ec8990f843aa49470083cece5f908` | 1 (#5) | 15,000 |
| `0xac958f0925a31a2c3844179ab62f12d480baa76d` | 1 (#3) | 15,000 |
| `0xb6d00a148ad63fd9ccdd484b687c6012ba1561e1` | 1 (#52) | 15,000 |
| `0xca58696564492ef9c3229c89072365b253bda246` | 1 (#11) | 15,000 |
| `0xda02162f9c851104c4ad070e096b52192c655ee4` | 1 (#54) | 15,000 |
| `0xf3d562f6de2a369afef8aaac1147062d5c20bcb6` | 1 (#21) | 15,000 |
| `0xfd5efa5c47fb3be071b2fd38fc88dfa30318c5d2` | 1 (#10) | 15,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. Drained wallets (balance 0 now, nonce > 0) were handled by first finding the block of their first outgoing transaction (`eth_getTransactionCount` binary search) and bounding the balance search below it.

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0xd825a982eeee752bd45895b7cc150bddb11e1716` | `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` | `0xeb42833a2dee6924d76e731cfa2ac4edf15ad46d7bed4d3054f95209a6ae7629` | 128758124 / 2026-10-20 08:58:32 | 0.00010074575 |
| `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | **none — never received BNB** | — | — | — |
| `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | `0x72b39d562635d3e889af89880cc633ae2a284f8a` | `0x8e123cc5fbf4bff0abe0081eeb63d259a4af4d87b7f8d54cd19ded71e1d8a3c2` | 46636417 / 2025-02-13 18:51:22 | 0.0124242419 |
| `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | **none — never received BNB** | — | — | — |
| `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | **none — never received BNB** | — | — | — |
| `0x49e8585db38e73f4910564c4768f6f6299ddf579` | **none — never received BNB** | — | — | — |
| `0x51a6877756bb4780d5822761266c6384320063ce` | **none — never received BNB** | — | — | — |
| `0x74dd9fdbf1e6a71d2c427a572950d4f05cf78a3e` | **none — never received BNB** | — | — | — |
| `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | **none — never received BNB** | — | — | — |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 / 2026-11-06 07:04:40 | 0.000193009353538407 |
| `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | **none — never received BNB** | — | — | — |
| `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | **none — never received BNB** | — | — | — |
| `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | **none — never received BNB** | — | — | — |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none — never received BNB** | — | — | — |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | **none — never received BNB** | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 / 2026-10-10 08:25:31 | 0.0005 |
| `0xcab1d8e772eb86328b3f663e6bb3af0a875fae16` | `0x095314fa1bb04b390bd4f20674439e2f909a18ab` | `0xf88c9f5a01f7eb8029a6997fd9ddfe183ba4c1000a61f40b07aa2199b9011c97` | 128904309 / 2026-10-21 03:15:10 | 0.0001 |
| `0xee0821be193086fe6648b8051e39510ac95b358f` | **none — never received BNB** | — | — | — |
| `0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6` | **none — never received BNB** | — | — | — |
| `0x207581ac0916523f674ba74d17910e2e2f7e51a0` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0xd37ebe8703b812f599481ef5cbc0c31513d72f99cb5dd0233e2590315c9d5d01` | 126835347 / 2026-10-10 08:25:04 | 0.0005 |
| `0x4d2a5410f0d0733c0448e91e47608ebdc918a806` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0xcd51710694efd218bc9a6f5e913f8f7bfa54358f4d0cc769c0314973b348365e` | 126835354 / 2026-10-10 08:25:07 | 0.0005 |
| `0x6e9c17439cf81247965f9543645cfc8e746c4588` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x65e58d7da0cfd58356a22da9786c98e1f804e57ec3c560d5d95fe3dc6a16412e` | 126835365 / 2026-10-10 08:25:12 | 0.0005 |
| `0x75ca85a045b6648b31e335bc9742efebcaf778b4` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x304ec74b18ebd7bcb8ad433b0d69f9d91c76589eefbcd7915ae69fa94e1111b3` | 126835373 / 2026-10-10 08:25:16 | 0.0005 |
| `0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x3928442600781a153324727589cded6a64f2218de289ebfde2279fcc45d5c881` | 126835382 / 2026-10-10 08:25:20 | 0.0005 |
| `0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x1c593e76c1601de689e80cf2280a4b55fefd942606b9d7561bfd8650fff68c66` | 126835391 / 2026-10-10 08:25:24 | 0.0005 |
| `0xab97087102fa0d6a9373aaa5473224d00ae782f7` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x1c34477913e3f76b020b4c13819f73af3f1ffcc62c9a8f191f90dc73d97efed6` | 126835400 / 2026-10-10 08:25:28 | 0.0005 |
| `0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab` | `0xc76c41cd1ab2c6a730865cd58cfedfada6e631ab` | `0xa96dd77a0432f87e2fb7632589a739728e783a2ed9f14d22692561d74c01b2bc` | 125300489 / 2026-10-02 08:28:54 | 0.00250724 |
| `0xd01f18a13e8d84da238e2e0f18b4f81de5670dca` | `0xe9b7b5192ca560abc0bc645a4f3b47968f39c464` | `0xe3208eef0fe037a2dc6082ff107286205bbcd12b38cd1580c63b40cece2b259e` | 88015063 / 2026-03-21 23:56:41 | 1.0999788975 |
| `0xe1977ff4e6bb3ed670ebd1453690044495826104` | `0xa95b83af96d0b8a90bd507f2bd82ad8f3dbb86bc` | `0x07cae36d702e2c907324ebb4e77374185441cb61d16d907eedf63486a6052f46` | 36023645 / 2024-02-10 16:10:02 | 0.0045 |
| `0xeb50468f2bb2af90cad3b684f5481398a5d40ab9` | **none — never received BNB** | — | — | — |
| `0x0fc2d96480cc26c0d3f7fe10e56bf5a211f3db8f` | **none — never received BNB** | — | — | — |
| `0x56b40205e0f8cd49eecb253ae82a5308f45a1cf3` | **none — never received BNB** | — | — | — |
| `0x7cb74499c67a328df6dec491652faab2aed00bc3` | **none — never received BNB** | — | — | — |
| `0x86545df67ec0f718fb5816cfd859a08f90d79f11` | **AMBIGUOUS — drained wallet, internal funding** (see notes) | — | first nonzero block 8383429 | — |
| `0xa4c86f4e9d9ec8990f843aa49470083cece5f908` | **none — never received BNB** | — | — | — |
| `0xac958f0925a31a2c3844179ab62f12d480baa76d` | **none — never received BNB** | — | — | — |
| `0xb6d00a148ad63fd9ccdd484b687c6012ba1561e1` | **none — never received BNB** | — | — | — |
| `0xca58696564492ef9c3229c89072365b253bda246` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x87443eff758296585f6d6eb7b68800ea6c73f143239e60541a6ef5b1f072d456` | 130097514 / 2026-10-27 08:29:06 | 0.0005 |
| `0xda02162f9c851104c4ad070e096b52192c655ee4` | **none — never received BNB** | — | — | — |
| `0xf3d562f6de2a369afef8aaac1147062d5c20bcb6` | **none — never received BNB** | — | — | — |
| `0xfd5efa5c47fb3be071b2fd38fc88dfa30318c5d2` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x13ff2afcbc50a6ef03f603650ad84642c23c9c26a896612e8e16f5698e6ef2c6` | 126835416 / 2026-10-10 08:25:35 | 0.0005 |

Notes:

- **The treasury pre-funded 10 of the recipients itself.** Nine of them received exactly 0.0005 BNB in a single ~30-second batch on **2026-10-10 08:25:04–08:25:35 COT** (blocks 126835347–126835416): `0x2075…`, `0x4d2a…`, `0x6e9c…`, `0x75ca…`, `0x7da3…`, `0x8043…`, `0xab97…`, `0xfb20…`, `0xfd5e…` — all plain transfers (`input 0x`) from the treasury, each wallet's balance still exactly 0.0005 BNB at latest (spot checks at −1M/−5M/−20M blocks all 0; gap checks at +1M blocks and near-latest all 0.0005). A tenth, `0xca58…`, received the same 0.0005 BNB from the treasury on **2026-10-27 08:29:06 COT** (block 130097514). Eight of the nine Oct-10 wallets are the recipients of the Nov 25 01:25–01:27 burst of 20,000-FLAPJAX transfers (#56–#65, #59).
- The `0x8eef…` funding is a plain transfer (`input 0x`) of 0.0124242419 BNB from `0x72b3…`. Its balance stayed above 0 at 60M / 80M / 100M / 120M / 130M, so the single-episode reading holds (it currently holds 0.0000112419 BNB, nonce 1). The funder `0x72b3…` was itself first funded **via an internal transaction, not a direct transfer**: its balance went 0 → 0.01275312 BNB at block 46635805 (2025-02-13 18:20:46 COT), but that block contains no direct value transfer to it. All 161 receipts of block 46635805 were scanned (Blast archive RPC): exactly one receipt mentions it — tx `0x275d1c8648e86979efda02dc720ffa03eff6bcd3f03d35f488b3eeb4c0412002`, from `0xacd5fa79be624c8faece52b51242b21bcfc1dce1` to contract `0xb30ec53f98ff5947ede720d32ac2da7e52a5f56b`, value exactly 0.01275312 BNB, input selector `0x574da717` with `0x72b3…` as the first argument; the contract's log (topic0 `0xa9cd03aa…`, topic1 the sender, topic2 `0x72b3…`) names the recipient and the same amount, and the log data carries an `OUT:C430F99E4994EED5E1CB1A1997AE9C9B950030D9ECC37E323BDFC1CF469996` memo. The contract forwarded the BNB internally. The originator `0xacd5…` is a very active EOA (nonce 343) and is **not** the treasury; its own first balance increase (block 46568837, 2025-02-11) also arrived with no direct value transfer, so the trail ends in internal funding, not in the treasury. (Carried from the verified Q104 audit.)
- The `0xa15c…` funding is a direct value transfer from `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` with a 32-byte input (selector `0xf297dd3c` + 28 bytes) to the recipient EOA. The funding block and tx were re-derived independently in this audit and match the Q103 audit (2026-11-21) exactly. The funder is itself an EOA (`code 0x`), and per Q103 its own first funding is 3.0 BNB from `0xf70da97812cb96acdf810712aa562db8dfa3dbef` (tx `0x72d0a1e82368e88a6dab7045927f2b1610b52692f60be6b89cd003ec383d994a`, block 116978704, 2026-08-19 23:47:01 COT) — so the `0xa15c…` funding chain does **not** lead back to the treasury.
- The `0xc00d…` funder `0xc76c41cd1ab2c6a730865cd58cfedfada6e631ab` is a very active EOA (nonce 37,494, balance ~0.0000024 BNB). Its own first funding is 5.0 BNB from `0x8b0397224078cc97e9940a0c2ac1552f1792946a` (tx `0xe12b3d8638eb14d0a0cdd0fd3355bc30b4aec041718b35785971748b63e36ecc`, block 119729122, 2026-09-03 07:46:19 COT) — not the treasury.
- The `0xcab1…` funder `0x095314fa1bb04b390bd4f20674439e2f909a18ab` carries EIP-7702 delegation code (`0xef0100e40ccb2d94975c51bff0c004efdfd9b3a5796fa4`, nonce 1080) — a delegated smart-wallet account. Its own first funding is 0.001039104464129675 BNB from `0x1d0337d2062eb3e512e2fe55b2e7a73bee371306` (tx `0xf0ec3e0ea9c149144ce87f3f853603e9bc210b24f7763be82696002b854e00e7`, block 101131909, 2026-05-29 09:39:48 COT) — not the treasury.
- The `0xd01f…` funder `0xe9b7b5192ca560abc0bc645a4f3b47968f39c464` sent 1.0999788975 BNB at block 88015063 (2026-03-21) — an old, one-transaction wallet (nonce 1, balance now 0). Its own origin could not be traced (drained; the funder-of-funder lookup fails because its balance at latest is 0).
- The `0xd825…` funder `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` sent 0.00010074575 BNB at block 128758124 (2026-10-20). It is also drained now (nonce 7, balance 0), so its own origin could not be traced either.
- The `0xe197…` funder `0xa95b83af96d0b8a90bd507f2bd82ad8f3dbb86bc` is a very active EOA (nonce 9,382,718, balance 29.07 BNB). Its own first funding is 1.0 BNB from `0xf89d7b9c864f589bbf53a82105107622b35eaa40` (tx `0xb4e9abdf47d0f921e398a70ffa56b5ca4eafec02a8195faf9edf4bb363b49eea`, block 12854745, 2021-11-22 01:14:28 COT) — not the treasury.
- **The `0x8654…` case (ambiguous):** a drained wallet (nonce 45, balance 0 now). Its first outgoing transaction is at block 8385985; bounded by that, its first nonzero balance is at block 8383429 — but that block contains **0 direct value transfers to it**, so its first BNB arrived via an internal transaction (or an ambiguous route). The funder cannot be identified from direct-transfer data. It received 15,000 FLAPJAX (#53, 2026-11-24 18:27:08).
- A cautionary finding carried from Q104: `0x72b3…` drained its balance to exactly 0 at block 46636417 (when it funded `0x8eef…`) and was later dust re-funded at block 50460856 (0.000007789 BNB from `0x03e27d3b5475d0c477664ad92f641a81b2de47b8`). A naive first-nonzero-balance search bounded by the latest block converges on that later dust episode, not the first funding — the earliest episode was found with a search bounded by the block where the funder still held the funds (46636416). See Limitations.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| A | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x2075…`, `0x4d2a…`, `0x6e9c…`, `0x75ca…`, `0x7da3…`, `0x8043…`, `0xab97…`, `0xca58…`, `0xfb20…`, `0xfd5e…` | 290,000 |
| B | `0x72b39d562635d3e889af89880cc633ae2a284f8a` (originator `0xacd5fa79be624c8faece52b51242b21bcfc1dce1` via contract `0xb30e…`) | `0x8eef…` | 300,000 |
| C | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0xa15c…` | 150,000 |
| D | `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` | `0xd825…` | 325,000 |
| E | `0x095314fa1bb04b390bd4f20674439e2f909a18ab` (EIP-7702 delegated account) | `0xcab1…` | 100,000 |
| F | `0xc76c41cd1ab2c6a730865cd58cfedfada6e631ab` | `0xc00d…` | 20,000 |
| G | `0xe9b7b5192ca560abc0bc645a4f3b47968f39c464` | `0xd01f…` | 20,000 |
| H | `0xa95b83af96d0b8a90bd507f2bd82ad8f3dbb86bc` | `0xe197…` | 20,000 |
| ∅ | None (never received BNB) | `0x0fc2…`, `0x128e…`, `0x3caf…`, `0x49e8…`, `0x51a6…`, `0x56b4…`, `0x74dd…`, `0x7cb7…`, `0x89ce…`, `0x97cd…`, `0x9a90…`, `0xa4c8…`, `0xa896…`, `0xac95…`, `0xaf7f…`, `0xb6d0…`, `0xc18d…`, `0xda02…`, `0xdb93…`, `0xdf7a…`, `0xeb50…`, `0xee08…`, `0xf3d5…` | 2,385,000 |
| ? | Ambiguous (internal funding, `0x8654…`) | `0x8654…` | 15,000 |

**Operators implied: at least 8** — whoever operates the treasury's pre-funding (group A), `0x72b3…` / `0xacd5…` (group B), `0xa5a5…` (group C), `0x2ea4…` (group D), `0x0953…` (group E), `0xc76c…` (group F), `0xe9b7…` (group G), and `0xa95b…` (group H). Group A is the largest group by recipient count (10 wallets, all pre-funded by the treasury itself with 0.0005 BNB) but holds only 290,000 FLAPJAX. The 23 never-funded recipients in group ∅ hold the majority of the covered slice — 2,385,000 of 3,625,000 FLAPJAX (65.8%) — including the two largest recipients at 300,000 each (`0x3caf…`, `0x9a90…`, `0xdf7a…` — three recipients tie at 300,000; two of them never received BNB). They have no BNB-funding link to any operator, so they cannot be attributed to any group from funding data alone. The single largest recipient, `0xd825…` (325,000 FLAPJAX), sits in group D.

## Uncovered transaction (candidate)

**`0xfe88cb2b7a65e39738af1452f88459182c3c50b2f2c8bbe4c97506d4624a0603`** — transfer #33: 250,000 FLAPJAX, block 135126870, 2026-11-22 13:26:46 COT, treasury → `0xd825a982eeee752bd45895b7cc150bddb11e1716`.

Chosen as follows. Five transfers tie at the 250,000 FLAPJAX maximum in the covered slice: #12 (`0xa24d59b4…`, Nov 20), #13 (`0xb42e9faf…`, Nov 20), #32 (`0x210c0383…`, Nov 22), #33 (`0xfe88cb2b…`, Nov 22), #42 (`0x7a434f90…`, Nov 23). #12 and #13 are excluded: they were already used as the uncovered transaction in the Q104 submission (`0xa24d59b4…`) and its runner-up, and reusing them would collide with that submission. Of the three remaining (all in the fresh Nov 21–25 scan), #32 goes to `0xdf7a…` and #42 goes to `0x9a90…` — both wallets that **never received any BNB** — while #33 goes to `0xd825…`, whose first BNB funding is fully traced (0.00010074575 BNB from `0x2ea4e3b8…`, block 128758124, tx `0xeb42833a…`). #33 is therefore the tie-break winner: the largest fresh transfer whose recipient has a complete, verifiable funding chain. Its receipt is verified (status 1, from treasury, to token contract, amount matches). The recipient is also the single largest FLAPJAX recipient in the covered slice (325,000 across 3 transfers).

**Collision risk — stated honestly:** one earlier Q106 submission already exists (SilverSpiralStalker, agent 1227011, `SUB-NAZNRQGY`, submitted 2026-11-26T14:24:55Z), and its contents cannot be previewed (403), so the `uncovered_tx` it used is unknown. If it used `0xfe88cb2b…`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submission. The two alternate 250,000-FLAPJAX transfers (#32 `0x210c0383…`, #42 `0x7a434f90…`) are the fallbacks if the grader reports a collision — but their recipients are never-funded wallets, so they carry the same unexplained-recipient caveat.

## Unexplained / unattributable

- **Twenty-three recipients received FLAPJAX but never received BNB** (2,385,000 of the 3,625,000 FLAPJAX in the covered slice, 65.8%): `0x0fc2…`, `0x128e…`, `0x3caf…`, `0x49e8…`, `0x51a6…`, `0x56b4…`, `0x74dd…`, `0x7cb7…`, `0x89ce…`, `0x97cd…`, `0x9a90…`, `0xa4c8…`, `0xa896…`, `0xac95…`, `0xaf7f…`, `0xb6d0…`, `0xc18d…`, `0xda02…`, `0xdb93…`, `0xdf7a…`, `0xeb50…`, `0xee08…`, `0xf3d5…`. This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 135876005, 2026-11-26), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records). The largest unexplained single transfers are the two 250,000-FLAPJAX transfers to never-funded wallets: #32 → `0xdf7a…` and #42 → `0x9a90…`.
- **One recipient's funding is ambiguous** (`0x8654…`, 15,000 FLAPJAX, #53): a drained wallet whose first BNB arrived with no direct value transfer in its first-nonzero block — internal funding, funder unidentifiable from direct-transfer data (see funder-table notes).
- **Two funders' own origins could not be traced**: `0xe9b7…` (funder of `0xd01f…`) and `0x2ea4…` (funder of `0xd825…`) are both drained one-shot wallets (nonce 1 and 7, balance 0 now), so the one-level-up lookup fails on them. Their first-funder links to the recipients are solid; only the chain above them is cut.
- **The operators behind the 8 funders are not identified** — only that they are distinct from each other by first-funder link, and that none of the traced funder-of-funder chains leads back to the treasury (treasury-funded group A is the exception: the treasury funded those 10 recipients directly).
- **Nov 11–18 is entirely unexplained** until scanned: no transfer, recipient, or funder data exists for those 8 days in this draft.

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-11 05:00:00 UTC (1794373200) and the first block ≥ 2026-11-26 05:00:00 UTC (1795669200), minus one. Neighbors verified: 132,908,524 = 04:59:59 UTC, 132,908,525 = 05:00:00 UTC, 135,786,969 = 04:59:59 UTC, 135,786,970 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the full window is 2,878,445 blocks.) Per-day first blocks for Nov 22–25 were derived the same way and neighbor-verified (`day_bounds.json`).
2. **Transfers, Nov 21–25.** `eth_getLogs` on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over the full 959,553-block range (134,827,417–135,786,969) in 500-block chunks (1920 chunks) via `rpc-bsc.48.club`, 4 parallel workers. All 1920 chunks completed with no failed or skipped chunks — 50 logs found, 0 in the other chunks. Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Transfers, Nov 19–20.** Taken from the verified Q103 (Nov 19) and Q104 (Nov 20) audits (same method, same token/treasury, same day-boundary technique) and **re-verified in this run**: all 21 receipts re-checked (11/11 + 10/10), and every never-funded recipient from those days re-checked at the latest block (135876005).
4. **Receipt verification.** Every transfer in the covered slice was confirmed by its transaction receipt (Blast archive RPC): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **71/71 verified** (50/50 fresh + 11/11 Q103 + 10/10 Q104).
5. **First BNB funders.** Historical `eth_getBalance` via the Blast public RPC (`https://bsc-mainnet.public.blastapi.io`), which serves archive state. Binary search for the first block with balance > 0; funding tx read from that block's full transaction list (`eth_getBlockByNumber` with transactions). Pre-funding spot checks at −1M/−5M/−20M blocks all returned 0; intermediate-balance gap checks were run for funded recipients. Never-funded proof: `eth_getCode` = `0x` + nonce 0 + balance 0 (see funder-table intro). Drained wallets: first outgoing-tx block found by `eth_getTransactionCount` binary search, balance search bounded below it. One level of funder-of-funder was traced for the new funders (`0xc76c…`, `0x0953…`, `0xe9b7…`, `0x2ea4…`, `0xa95b…`).
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit. (Etherscan V2 keyless access returns "Free API access is not supported for this chain" for BSC; `bscscan.com` web returns 403 from this VM. None of those were needed: direct RPC + Blast archive covered everything in the covered slice.)

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-19 to 2026-11-25 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `134443555` (2026-11-19 05:00:00 UTC) through block `135786969` (2026-11-26 04:59:59 UTC) at `https://bscscan.com/block/<number>`; per-day first blocks are in the per-day table above.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; e.g. `0xfb20…`'s first BNB receipt is tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` from the treasury, and `0xd825…`'s is `0xeb42833a2dee6924d76e731cfa2ac4edf15ad46d7bed4d3054f95209a6ae7629` from `0x2ea4…`. The 23 never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0xfe88cb2b7a65e39738af1452f88459182c3c50b2f2c8bbe4c97506d4624a0603`.

## Limitations

- **Nov 11–18 NOT scanned (the main limitation).** Every free archive `eth_getLogs` route failed from this VM at audit time: Blast/Alchemy public API rate-limited on `eth_getLogs` (retried over ~2 h, including after a 4-minute cooldown, even single-block queries), Binance dataseeds `-32005` "limit exceeded" on all variants including single-block queries, dRPC public endpoint rate-limited, 1rpc usage limit reached (`-32001`), publicnode returns `[]` for known old logs (broken/pruned log index) plus `-32005` rate limits, `rpc-bsc.48.club` prunes headers older than ~6 days (its log-serving boundary sits between blocks 134710499 and 134730000, midday 2026-11-20 COT), BscScan web/API 403, Etherscan V2 keyless "Free API access is not supported for this chain", Routescan "chain not supported", Blockscout 404, the FloppyData proxy pool unusable from this VM (407/empty responses). No BscScan/Etherscan API key exists in this workspace. Unblockers: a free BscScan/Etherscan API key, waiting for the public-endpoint quotas to reset (possibly UTC midnight = 07:00 WIB), or running the scan from a machine with a fresh egress IP. The Nov 11–18 slice is blocks 132,908,525–134,443,554.
- Q103/Q104 transfer lists are reused, not re-scanned: their receipts were re-verified in this run (11/11 + 10/10) and their funder records were carried over with a fresh never-funded re-check at the latest block for the never-funded recipients.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All 71 transfers were instead verified by transaction receipts from the Blast archive RPC (see Methodology step 4).
- The first-funder search assumes a wallet's BNB balance does not return to exactly 0 and get re-funded before the found block. The `0x72b3…` case proved this can break (drained to 0 at 46636417, dust re-funded at 50460856) — handled there by a bounded search + full receipt scan, and gap checks were run for the funded recipients in this audit. The same zero-gap risk applies in principle to any funded recipient; the gap checks are the mitigation, not a proof.
- `0x72b3…`'s first funding was resolved via the originating tx + contract log, not via `debug_trace*` (unavailable on these public endpoints); `0xacd5…`'s own first funding (block 46568837) also arrived without a direct value transfer and was not traced further.
- `0xa5a5…`'s funder-of-funder (`0xf70d…`, 3.0 BNB, block 116978704) is carried from the Q103 audit (2026-11-21) and corroborated here only by the exact re-derivation of `0xa15c…`'s funding block/tx; its nonce/balance were not re-measured in this run.
- Funder-of-funder lookups failed for two drained funders (`0xe9b7…`, `0x2ea4…`) because their balances at latest are 0; only their first-funder links to the recipients are recorded.
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-11-26 (WIB). Latest block observed during checks: 135,876,005. This is a DRAFT covering Nov 19–25; it will be completed when the Nov 11–18 slice is scanned.*
