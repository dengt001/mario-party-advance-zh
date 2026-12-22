# 校验值（zh-hant / TC）

## 原版基准 ROM（只读参考）

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| baseline.gba | 8,388,608 | 9d0d27345bf88de8b025aa24d54d6bad | 9966220a787c51f6c2e57149fd88440881a28344a7e1b024dfd8bc32ce0d343c | F094A4CB |

## v0.3.0-preview-cht（当前版本，2026-12-22）

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| MarioPartyAdvance_TC.gba（普通 EEPROM 版） | 8,388,608 | 68a08441632f7f8c53ff049da2b7a512 | a9299ad6c5d3ff6c90e09bc696b33618cab76ca2659dfcb88d9f8b0c60f1ab87 | 125DC2DE |
| MarioPartyAdvance_TC.ips | 303,279 | c6c2b41b5a9b7e9b9493db3ef8bb506d | 9c8dc4ee8853c801c1487dd6678c3f2735c7fd2d6e5c24468ce73bd9103c1d84 | D87160C8 |
| MarioPartyAdvance_TC_v0.3.0-preview-cht_SRAM存档版.gba | 8,388,608 | 4a4948b34c14126c7e96a5384403ebf6 | 75f4a88572407265b2e7310d198ceda7ee11227db14fb4a6e1d8a5fd3b73efdb | 49FEDF86 |
| MarioPartyAdvance_TC_v0.3_screenshots.zip | 1,556,924 | 3571db420ecea12fe51775d8e49fcebd | 3c4a82db71d0cfbe6dcf3cbb9294e8685b041b74df124a6f1f3ce47f7a8e7921 | D100493E |

- IPS 记录数：67
- IPS 还原：baseline.gba + MarioPartyAdvance_TC.ips => MarioPartyAdvance_TC.gba，逐字节比对一致，PASS。
- 说明：SRAM 存档版由 GBA Save Type Patcher SRAM 模式基于普通版生成，与普通版差 75 字节（偏移 `0xBE`、`0x70C5E-0x70C83`、`0x70D20-0x70D47`）；SRAM 成品同步发布于夸克网盘目录「马里奥聚会Advance AI汉化」。

## v0.2.0-preview-cht（归档保留，未被 v0.3 覆盖）

归档目录：`v0.2.0-preview-cht/`

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| MarioPartyAdvance_TC.gba | 8,388,608 | dd849d2035d90bffbefe42ba33796d4f | 95959a86913f98e442a527c1829db112174cda979d0c1ef4df35ea3417d78a89 | 2165A1FD |
| MarioPartyAdvance_TC.ips | 265,691 | ed758fed4cfa2843a5214932cef596ab | eae6824eecf40219b6a09db2687e2aac212130ce19975f7ed55ab86d345be9f2 | C5F61AC3 |

- v0.2 IPS 记录数：66，还原校验通过。

## v0.1.0-preview-cht（归档保留，未被 v0.2/v0.3 覆盖）

归档目录：`v0.1.0-preview-cht/`

| 文件 | 大小 | MD5 | SHA256 | CRC32 |
|---|---|---|---|---|
| MarioPartyAdvance_TC.gba | 8,388,608 | a64bd7ac25c32cd8f2cbd71f90971833 | f6615b769fef85bb36a4eeeade8ae9f3a590652ba95366829709d30fc5b49a10b | 89776799 |
| MarioPartyAdvance_TC.ips | 244,467 | 4976ddf9587bbc0756896f6e7c0cb1b6 | 6c0a177064b58aea5c88ff8183ae21c3a4ca25831fba7f0eebeb244e13710f31 | B9CC0093 |

- v0.1 IPS 记录数：45，还原校验通过。