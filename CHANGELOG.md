# 版本进展

## v0.13.0-preview（2026-12-22，内部 v13）

- 发布补丁：`MarioPartyAdvance_CN_v13.ips`（305170 bytes，72 条 IPS 记录；MD5 `bc86a5d512178a9f783bbdede615122b`；SHA256 `afc34521e833998c379ca9c3faa1037dbd0f178a800ae381ddbc784ba5b8b210`；CRC32 `5481CB76`）
- 成品 ROM（普通 EEPROM 版）：MD5 `7ebc6c49795e63e7e57f2fbeef5e5228`；SHA256 `71b8414dba6a35ec7cd62dda5664d5be19944426ceea353d69279745d0a1ee97`；CRC32 `E8016051`；8,388,608 bytes
- 成品 ROM（SRAM 存档版）：MD5 `19935d9e82f026e27d0aced0145f0a34`；SHA256 `0cb0e792ae631529e9adad97217ef4aee3de79def81791cc09e252827e364f09`；CRC32 `B3A27D09`；8,388,608 bytes
- 基于 v12 从机字库/映射基线，修复单卡联机客机小游戏介绍页标题、说明框与打字机行拆字乱码：
  - 将三处 markup trail 判定放宽到 `0x80..0xFE`；
  - 将公共 DBCS 解码器 `0x20341A8` 入口通过 trampoline 指向新增 cave8；
  - 客机小游戏介绍页标题、说明与下方按键说明均正常显示中文；v12 已中文化的连接等待提示保持不变。
- 真机验证：2026-12-21 用户以 Goodboy 32MiB 卡带烧录 v13 SRAM 存档版（MD5 `19935d9e82f026e27d0aced0145f0a34`）完成双 GBA 单卡联机实测，连接等待页、客机小游戏介绍页标题/说明/按键行均正常，判为通过。
- 模拟器最终回归（2026-12-22，隐藏桌面 mGBA 0.10.5）：简体 v13 普通版与 SRAM 版均完成冷启动 + 开场剧情 26 帧走查（26/26 非空帧）；两版冷启动首帧逐字节一致；mGBA 自动识别存档类型为 EEPROM 8192B / SRAM 32768B；录制 390 帧开场序列并合成 1080p 简繁对照视频。
- 验证截图包：`MarioPartyAdvance_v13_screenshots.zip`。
- 旧版本资产与 v0.12.0-preview 及更早 Release 全部保留，未删除。

## v0.12.0-preview（2026-12-21，内部 v12）

- 发布补丁：`MarioPartyAdvance_CN_v12.ips`
- 成品 ROM MD5：`b0ac0c8fa62012666215816e27510600`
- 成品 ROM SHA256：`bd147c5d5695a538148ce135e61ec173678e60929698936e57af327b6513fb00`
- 成品 ROM CRC32：`3CE0E7BC`
- 当前 GBFLASH SRAM 卡带版 MD5：`8ab6e528e139540df11d5c15ee3a9d14`
- 基于 v10 中文完整基线：恢复中文 block 53；从机 multiboot 基础镜像追加 959 个 1bpp 紧凑中文字形、展开表与宿主 glyph 映射表，补丁 plain 与 markup 两套文本渲染/测量路径，从机可直接渲染扩展中文 pair。
- 从机基础提示中文化：`Linking...` → `连接中 / 请稍候。`、`You won!` → `你赢了！`、`You lost...` → `你输了。`、`Link complete.` / `It's a tie...` / `Turn the power OFF...` / `Link error...`。
- 离线验证：从机直启显示中文 Linking；从机临时指向 block 53 record 134..138 后正确显示 `蓄力打出超级重拳！`、`移动 出拳 蓄力`；普通/SRAM 版隐藏 mGBA 冷启动冒烟 PASS；IPS 自测还原 PASS。
- 验证截图包：`MarioPartyAdvance_v12_screenshots.zip`。
- 双 GBA 真机联机复测待反馈；v11 过渡版与 v10 及更早资产全部保留未删除。

## v0.11.0-preview（2026-12-21，内部 v11）

- 发布补丁：`MarioPartyAdvance_CN_v11.ips`（272026 bytes；MD5 `0b790fe3703696b631ffbfdf77a6d646`；SHA256 `e2b759d13220edd7ee7bc97e4c6a2f2833a4a8430e93c8e2fdde753521c457f2`）
- 成品 ROM MD5：`36bd4baa79aa92d356e0287592a8e755`
- 成品 ROM SHA256：`0492c565bb91ae3f79b038c5dc40deb98d4601ec33a47b078fb3402981288b66`
- 成品 ROM CRC32：`818BCD57`
- 基于 v10 稳定基线，仅将 block 53（小游戏介绍页标题/按键说明/描述）回退为原版英文并重指向 `0x7F3200`，其余 81 个文本块与 v10 完全一致。
- 根因：双 GBA 单卡联机时主机送出扩展双字节中文文本，从机 multiboot 基础镜像仍用原版单字节 ASCII 渲染器，低字节被显示成重复 ASCII 字符（实拍 `CCBBEE--...` 与 v10 block 53 编码低字节精确对应）。从机 `Linking...` / `You won!` / `You lost...` 属基础镜像自带英文文本，保持正常。
- 过渡取舍：小游戏介绍页在主机与从机均显示原版英文，从机不再乱码；其余 v10 中文保留，从机文案暂未中文化。
- 验证：仅 block 53 与 block 表 4 字节变化的差异审计 PASS；IPS 回套 baseline 自测 PASS；v11 与 SRAM 版隐藏 mGBA 冷启动冒烟均为进程存活且捕获 3 帧。真机双 GBA 复测待实机反馈。
- 验证截图包：`MarioPartyAdvance_v11_screenshots.zip`（含 v10 双机问题实拍与 v11 冷启动冒烟图，不冒充 v11 真机通过）。
- 历史版本与旧发布资产继续保留；8 条 ODD 与未完成小游戏回归仍保持挂账。

## v0.10.0-preview（2026-12-19，内部 v10）

- 发布补丁：`MarioPartyAdvance_CN_v10.ips`
- 成品 ROM MD5：`1be39648840a68b6c96b2d233ffa00ad`
- 成品 ROM SHA256：`17ff2c0492a513a50fdfb44b0b199418d428d8f60c36f9415539efb6abc53cf2`
- 成品 ROM CRC32：`232F17E9`
- 基于 v9，仅修复 Health & Safety 冷启动短暂花屏：警告页 tile 不再使用 index15，白底改用 backdrop index0；启动早期调色板未就绪时保持纯黑，palette[0] 就绪后一次显示完整中文，无乱码中间态，不改变页面内容与停留时间。
- 根因：替换页依赖延迟初始化的 palette[0]；游戏早期仅 palette[15] 为白、palette[0] 为黑，导致反相轮廓乱码。压缩流解码正确，非指针/压缩损坏。
- 逐帧验证：v10 早期 f000-f003 纯黑、f004-f024 稳定完整中文；v9 原为 f002-f004 花屏、f005 正常，修复未引入额外停留/卡顿。差异审计 PASS，隐藏 mGBA 冷启动真实 F12 通过。
- 验证截图包：`MarioPartyAdvance_v10_screenshots.zip`。
- 历史版本与旧发布资产继续保留。

## v0.9.0-preview（2026-12-18，内部 v9）

- 发布补丁：`MarioPartyAdvance_CN_v9.ips`
- 成品 ROM MD5：`d5eb6b0c3196ec378e2b1b6e41c93eb3`
- 成品 ROM SHA256：`087b1b513ba855c83c35de6d97e945baeefe0b7350278b1e6d95b1f34785174f`
- 成品 ROM CRC32：`974F7585`
- 基于 v8 稳定基线，仅修改 map_hint 一条流：剩余 5 条英文提示 A…DiceBlock / A…Flag / A…All / A…Stop / A…Unflag 重绘为 掷骰子 / 标记 / 全部 / 停下 / 取消；连同 v8 已改 7 条，map_hint 12 条全部中文。
- 静态差异审计 PASS；离线 tile 条带预览确认 12 条中文；隐藏桌面 mGBA 冷启动冒烟通过并取得真实 F12 资料页截图。
- 如实保留未完成项：小游戏说明/结算独立样式 B…Back/A…Start 位图尚未定位替换；“当然！”与“绿色骰子格”真实 F12 未定点捕获；10 款小游戏关键路径未重跑；v9 新增 5 条提示尚待实机逐条复验；键盘 16×8 OK 仍保留英文。
- 验证截图包：`MarioPartyAdvance_v9_screenshots.zip`（新增 v9 冷启动 F12、离线条带预览、v8 残留 A…Stop 修复前运行截图；未把离线图冒充 F12）。

## v0.8.0-preview（2026-12-18，内部 v8）

- 发布补丁：`MarioPartyAdvance_CN_v8.ips`
- 成品 ROM MD5：`562497103d7b3f496cf120243cea26cf`
- 成品 ROM SHA256：`76478c89855e4d28cfdb248f9ef7eca33eb75bc50827a85d81df3beeea158719`
- 成品 ROM CRC32：`72A4063D`
- 修复 Ark Pixel 12px 缺少 36 个已用汉字导致的空心方框：用 Fusion Pixel 12px 回退补齐，并加入 cmap 覆盖与 tofu 检测硬校验。
- 世界选择首行 `Shroom City` 重绘为“蘑菇城”，四行统一为“蘑菇城 / 游乐岛 / 派对岛 / 挑战岛”。
- 任务列表底部更新为“滚动 / 返回”；地图菜单与角色列表底部更新为“选择 / 返回 / 确认”。
- Passport 查看页整屏验证通过：顶部“编号”“L+R 删除”正常显示。
- 继续保留 Portrait 对话框 23 cells/行、最多 2 行、行高 16px 的溢出约束。
- 进行中：小游戏说明/结算底部按键提示、10 款小游戏完整回归、个别场景定点截图。

## v0.7.0-preview（2026-12-18，内部 v7）

- 发布补丁：`MarioPartyAdvance_CN_v7.ips`
- 成品 ROM MD5：`90998bffcce0074a3e4b444383f01724`
- 修复抗锯齿字模糊成色块的问题，统一改用二值化 12px 点阵。
- 主菜单三项改为“聚会世界 / 护照 / 奖励模式”。
- 地图 HUD、部分按键提示与护照顶部标签中文化。
- 修复世界选择、护照标签等位图的错误文案。

## 更早阶段（内部 v1–v6）

- 完成 82 个文本块、5585 条记录、4963 条唯一文本的简体中文翻译与回填。
- 扩展 CJK 字库与宽度表，文本块与字库迁入扩展区域，重建为 8MiB 可运行 ROM。
- 修复主对话顶部裁切、字距过宽、多渲染路径乱码、Portrait 对话框第三行溢出。
- v5 从横向拉伸的 SimSun 12px 切换为 Ark Pixel 12px 原生点阵字体。
- v6 发现并修复 Ark 字体 36 个缺字导致的空心方框。