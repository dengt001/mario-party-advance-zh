# 版本进展（繁体 zh-hant 分支）

## v0.3.0-preview-cht（2026-12-22，内部 TC v0.3）

- **同源移植简体 v13 单卡联机修复**：以繁体 v0.2 为宿主，保留全部繁体文本、字库与位图 UI；从机 multiboot 扩展繁体紧凑字库与映射（host `0x2C1E94..0x2CB158`，961 个 glyph），从机基础提示繁体化（`連線中／請稍候。`、`連線完成。`、`你贏了！`、`你輸了。`、`平局。`、`關閉電源並拔下連接線。`、`連線錯誤。` 等）；三处 markup trail 判定放宽为 `0x80..0xFE`，公共 DBCS 解码器入口 trampoline 到新增 cave。
- **修复目标**：单卡联机客机小游戏介绍页标题、说明框与打字机行拆字乱码（简体 v13 已在真机双机实测通过，繁体 v0.3 为同源移植版）。
- **成品 ROM（普通 EEPROM 版）**：`MarioPartyAdvance_TC.gba`，8,388,608 字节，MD5 `68a08441632f7f8c53ff049da2b7a512`，SHA256 `a9299ad6c5d3ff6c90e09bc696b33618cab76ca2659dfcb88d9f8b0c60f1ab87`，CRC32 `125DC2DE`。
- **成品 ROM（SRAM 存档版）**：`MarioPartyAdvance_TC_v0.3.0-preview-cht_SRAM存档版.gba`，8,388,608 字节，MD5 `4a4948b34c14126c7e96a5384403ebf6`，SHA256 `75f4a88572407265b2e7310d198ceda7ee11227db14fb4a6e1d8a5fd3b73efdb`，CRC32 `49FEDF86`。
- **IPS**：`MarioPartyAdvance_TC.ips`，67 条记录，303,279 字节；MD5 `c6c2b41b5a9b7e9b9493db3ef8bb506d`，SHA256 `9c8dc4ee8853c801c1487dd6678c3f2735c7fd2d6e5c24468ce73bd9103c1d84`，CRC32 `D87160C8`；从原版应用后逐字节还原通过。
- **离线与模拟器验证**：从机直启镜像显示 `連線中／請稍候。`；2026-12-22 隐藏桌面 mGBA 0.10.5 完成普通版与 SRAM 版冷启动 + 开场 26 帧走查（26/26 帧非空），两版冷启动首帧一致；mGBA 自动识别 EEPROM 8192B / SRAM 32768B；参与简繁对照 1080p 最终测试视频录制。
- **截图**：`screenshots_v0.3/`（新）；`MarioPartyAdvance_TC_v0.3_screenshots.zip`。
- **未完成项（如实标注）**：繁体 v0.3 尚未在真机双 GBA 完成单卡联机复测；双卡（多卡）联机解锁放到下一阶段；10 款小游戏完整回归、底部英文按键位图、姓名输入 `OK` 等旧挂账不变。
- **归档保留**：v0.2.0-preview-cht 与 v0.1.0-preview-cht 的 ROM/IPS/文档均保留在各自归档目录，未删除。

## v0.2.0-preview-cht（2026-12-19，内部 TC v2）

- **独立分支隔离**：在 `v10_trad_work/stage2` 独立目录内完成，未写回简体 main，未覆盖简体 v9/v10 交付物；v0.1.0-preview-cht 成品与校验在本分支归档保留。
- **位图 UI 移植（繁体重绘）**：从简体 v10 移植 H&S 警告页、标题 logo/开始提示、主菜单三行、护照标签、世界选择四名、地图 HUD/提示、GO MARIO；全部以 Fusion 12px zh_hant 字体与 Windows 字体按繁体字形重绘，未直接套用简体点阵。
- **H&S 冷启动修复**：安全页位图采用 v10 的索引 15→0 修复（背景索引 0、墨色索引 1），逐帧验证早期纯黑、调色盘就绪后整页繁体原位显示，无反相/花屏中间态；安全页位图索引集合仅 {0, 1}。
- **文本（继承 v0.1）**：4963 条记录、OpenCC s2t 繁化；token/控制码逐段一致；0 新增行宽/两行违规，0 宽度增加；主字体 Fusion 12p hant 覆盖 1773/1773，0 fallback、0 tofu。
- **成品 ROM**：`MarioPartyAdvance_TC.gba`，MD5 `dd849d2035d90bffbefe42ba33796d4f`，SHA256 `95959a86913f98e442a527c1829db112174cda979d0c1ef4df35ea3417d78a89`，CRC32 `2165A1FD`，8,388,608 字节。
- **IPS**：`MarioPartyAdvance_TC.ips`，66 条记录，265,691 字节；从原版应用后逐字节还原通过，MD5 `ed758fed4cfa2843a5214932cef596ab`，SHA256 `eae6824eecf40219b6a09db2687e2aac212130ce19975f7ed55ab86d345be9f2`，CRC32 `C5F61AC3`。
- **审计**：静态字节差异审计 PASS，33 个合并差异段全部落在已知流水线区域，0 处意外差异。
- **截图**：标题/菜单/护照/世界/地图/H&S 离线渲染复核 + v0.1 对话采集（见 `screenshots/` 与 README 截图说明）。
- **未完成项（如实标注）**：
  - 10 款小游戏关键路径未在本轮隔离环境实跑回归。
  - 部分 map_hint 条目与 GO MARIO 的实机上下文显示未在隐藏桌面流程内复核；离线合成受场景 dump 几何限制。
  - 姓名输入键盘 `OK`、小游戏说明/结算样式暂保留原版。
  - 隐藏桌面按键注入不可靠，游戏内全流程定点截图待后续补做。

## v0.1.0-preview-cht（2026-12-19，内部 TC v1）

- 独立分支：与简体 main / CN 分支隔离，译文、字体、ROM、IPS、校验与审计均在 `v10_trad_work` 内完成，未写回简体 main，未覆盖 v9/v10 交付物。
- 译文：4963 条唯一文本经 OpenCC s2t 转为繁体；token/控制码逐段比对一致；转换未引入新的行宽/两行违规，未产生宽度增加。
- 字库：1773 个已用繁体 CJK/全角字符；主字体 Fusion Pixel 12px proportional（zh_hant），cmap 覆盖 1773/1773，0 fallback，0 tofu。Ark Pixel 12px zh_hant 缺 99 字（清单见 v0.1 `reports/font_coverage.json`），故未用作主字体。
- 成品 ROM：`MarioPartyAdvance_TC.gba`，MD5 `a64bd7ac25c32cd8f2cbd71f90971833`，SHA256 `f6615b769fef85bb36a4eeeade8ae9f3a590652ba95366829709d30fc5b49a10b`，CRC32 `89776799`。
- IPS：`MarioPartyAdvance_TC.ips`，45 条记录，244,467 字节；从原版应用后逐字节还原通过，MD5 `4976ddf9587bbc0756896f6e7c0cb1b6`，SHA256 `6c0a177064b58aea5c88ff8183ae21c3a4ca25831fba7f0eebeb244e13710f31`，CRC32 `B9CC0093`。
- 审计：静态字节差异审计 PASS，13 个差异段全部落在已知流水线区域，0 处意外差异。
- 冒烟：隐藏桌面 mGBA 冷启动，进程稳定、出帧 3 张。
- 未继承项：简体分支位图 UI 汉化与 v10 H&S 冷启动修复均未带入本版本；H&S 页保留原版。游戏内菜单/对话定点截图与实机回归待后续补做。
