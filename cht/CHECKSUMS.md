# 校验值（zh-hant / TC）

## 原版基准 ROM（只读参考）

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| baseline.gba | 8,388,608 | 9d0d27345bf88de8b025aa24d54d6bad | 9966220a787c51f6c2e57149fd88440881a28344a7e1b024dfd8bc32ce0d343c | F094A4CB |

## v0.2.0-preview-cht（当前版本）

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| MarioPartyAdvance_TC.gba | 8,388,608 | dd849d2035d90bffbefe42ba33796d4f | 95959a86913f98e442a527c1829db112174cda979d0c1ef4df35ea3417d78a89 | 2165A1FD |
| MarioPartyAdvance_TC.ips | 265,691 | ed758fed4cfa2843a5214932cef596ab | eae6824eecf40219b6a09db2687e2aac212130ce19975f7ed55ab86d345be9f2 | C5F61AC3 |

- IPS 记录数：66
- IPS 还原：baseline.gba + MarioPartyAdvance_TC.ips => MarioPartyAdvance_TC.gba，逐字节比对一致（见 stage2 `reports/ips_report.json`）。

## v0.1.0-preview-cht（归档保留，未被 v0.2 覆盖）

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| MarioPartyAdvance_TC.gba | 8,388,608 | a64bd7ac25c32cd8f2cbd71f90971833 | f6615b769fef85bb36a4eeeade8ae9f3a590652ba95366829709d30fc5b49a10b | 89776799 |
| MarioPartyAdvance_TC.ips | 244,467 | 4976ddf9587bbc0756896f6e7c0cb1b6 | 6c0a177064b58aea5c88ff8183ae21c3a4ca25831fba7f0eebeb244e13710f31 | B9CC0093 |

- v0.1 IPS 记录数：45，还原校验通过。
