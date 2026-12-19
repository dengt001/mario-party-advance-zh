# 校验值（zh-hant / TC）

原版基准 ROM（只读参考）：

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| baseline.gba | 8,388,608 | 9d0d27345bf88de8b025aa24d54d6bad | 9966220a787c51f6c2e57149fd88440881a28344a7e1b024dfd8bc32ce0d343c | F094A4CB |

繁体成品：

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| MarioPartyAdvance_TC.gba | 8,388,608 | a64bd7ac25c32cd8f2cbd71f90971833 | f6615b769fef85bb36a4eeeade8ae9f3a590652ba95366829709d30fc5b49a10b | 89776799 |
| MarioPartyAdvance_TC.ips | 244,467 | 4976ddf9587bbc0756896f6e7c0cb1b6 | 6c0a177064b58aea5c88ff8183ae21c3a4ca25831fba7f0eebeb244e13710f31 | B9CC0093 |

IPS 还原：baseline.gba + MarioPartyAdvance_TC.ips => MarioPartyAdvance_TC.gba，逐字节比对一致（见 `reports/ips_report.json`）。
