# 版本进展（繁体 zh-hant 分支）

## v0.1.0-preview（2026-12-19，内部 TC v1）

- 独立分支：与简体 main / CN 分支隔离，译文、字体、ROM、IPS、校验与审计均在 `v10_trad_work` 内完成，未写回简体 main，未覆盖 v9/v10 交付物。
- 译文：4963 条唯一文本经 OpenCC s2t 转为繁体；token/控制码逐段比对一致；转换未引入新的行宽/两行违规，未产生宽度增加。
- 字库：1773 个已用繁体 CJK/全角字符；主字体 Fusion Pixel 12px proportional（zh_hant），cmap 覆盖 1773/1773，0 fallback，0 tofu。Ark Pixel 12px zh_hant 缺 99 字（清单见 `reports/font_coverage.json`），故未用作主字体。
- 成品 ROM：`MarioPartyAdvance_TC.gba`，MD5 `a64bd7ac25c32cd8f2cbd71f90971833`，SHA256 `f6615b769fef85bb36a4eeeade8ae9f3a590652ba95366829709d30fc5b49a10b`，CRC32 `89776799`。
- IPS：`MarioPartyAdvance_TC.ips`，45 条记录，244,467 字节；从原版应用后逐字节还原通过，MD5 `4976ddf9587bbc0756896f6e7c0cb1b6`，SHA256 `6c0a177064b58aea5c88ff8183ae21c3a4ca25831fba7f0eebeb244e13710f31`，CRC32 `B9CC0093`。
- 审计：静态字节差异审计 PASS，13 个差异段全部落在已知流水线区域，0 处意外差异。
- 冒烟：隐藏桌面 mGBA 冷启动，进程稳定、出帧 3 张（`screenshots/`）。
- 未继承项：简体分支位图 UI 汉化与 v10 H&S 冷启动修复均未带入本分支；H&S 页保留原版。游戏内菜单/对话定点截图与实机回归待后续补做。
