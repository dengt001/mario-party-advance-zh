# 繁体中文 v0.3.0-preview-cht — 同源移植简体 v13 单卡联机修复

- 分支：`zh-hant`（繁体独立分支，不覆盖简体 `main`）
- 补丁（Release 资产）：`MarioPartyAdvance_TC_v0.3.ips`（303279 bytes，67 条 IPS 记录；MD5 `c6c2b41b5a9b7e9b9493db3ef8bb506d`；SHA256 `9c8dc4ee8853c801c1487dd6678c3f2735c7fd2d6e5c24468ce73bd9103c1d84`；CRC32 `D87160C8`）
- 应用后 ROM（普通 EEPROM 版）：MD5 `68a08441632f7f8c53ff049da2b7a512`；SHA256 `a9299ad6c5d3ff6c90e09bc696b33618cab76ca2659dfcb88d9f8b0c60f1ab87`；CRC32 `125DC2DE`
- SRAM 存档版成品 ROM：MD5 `4a4948b34c14126c7e96a5384403ebf6`；SHA256 `75f4a88572407265b2e7310d198ceda7ee11227db14fb4a6e1d8a5fd3b73efdb`；CRC32 `49FEDF86`
- 验证截图包：`MarioPartyAdvance_TC_v0.3_screenshots.zip`

## 本版变更

- 以繁体 v0.2 为宿主，保留全部繁体文本、字库与位图 UI。
- 同源移植简体 v13 的单卡联机修复：从机 multiboot 扩展繁体紧凑字库与宿主 glyph 映射（host `0x2C1E94..0x2CB158`，961 个 glyph），基础提示繁体化（`連線中／請稍候。`、`連線完成。`、`你贏了！`、`你輸了。`、`平局。`、`關閉電源並拔下連接線。`、`連線錯誤。` 等）。
- 三处 markup trail 判定放宽为 `0x80..0xFE`，公共 DBCS 解码器 `0x20341A8` 入口通过 trampoline 指向新增 cave，修复单卡联机客机小游戏介绍页标题、说明框与打字机行拆字乱码。

## 验证

- 离线：从机直启镜像显示 `連線中／請稍候。`。
- 模拟器最终回归（2026-12-22，隐藏桌面 mGBA 0.10.5）：繁体 v0.3 普通版与 SRAM 版均完成冷启动 + 开场 26 帧走查（26/26 帧非空），两版冷启动首帧一致；mGBA 自动识别 EEPROM 8192 字节 / SRAM 32768 字节。
- IPS 还原自测：baseline + IPS 逐字节等于 v0.3 成品 ROM，PASS。
- **真机说明**：简体 v13 已由用户在 2026-12-21 以双 GBA 真机单卡联机实测通过；繁体 v0.3 为同源移植版，**繁体真机双机联机尚待实机确认**，发布文案与说明中已如实标注。

## 保留与挂账

- v0.2.0-preview-cht、v0.1.0-preview-cht 的 ROM/IPS/文档已归档保留在 `v0.2.0-preview-cht/`、`v0.1.0-preview-cht/`，未删除；旧 Release 与 asset 全部保留。
- 双卡（多卡）联机与金手指解锁放到下一阶段；10 款小游戏完整回归、底部 `B…Back / A…Start` 英文位图、姓名输入 `OK` 等继续挂账。