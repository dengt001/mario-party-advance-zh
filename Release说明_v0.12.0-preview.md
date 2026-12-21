# v0.12.0-preview — 双 GBA 单卡联机真中文（从机字库/渲染 + 介绍页同步）

- 补丁：`MarioPartyAdvance_CN_v12.ips`（基于原版 ROM；305118 bytes；MD5 `4aca939a2d6455c962f93133dd2d2600`；SHA256 `5a13a92fb0292354796277f62c99196bffbe5b14a5e6eacab1ba39d099c30015`）
- 应用后 ROM MD5：`b0ac0c8fa62012666215816e27510600`
- SHA256：`bd147c5d5695a538148ce135e61ec173678e60929698936e57af327b6513fb00`
- CRC32：`3CE0E7BC`
- SRAM 存档版（当前 GBFLASH 卡带可烧录）：MD5 `8ab6e528e139540df11d5c15ee3a9d14`，SHA256 `38531061b305d5d397fee358744f74cec0a8488d4d279df3dc89ea69a4c2bab8`，CRC32 `6743FAE4`
- 变更：
  - 恢复 v10 中文 block 53（小游戏介绍页标题/按键说明/描述），主机显示简体中文；
  - 改造从机 multiboot 基础镜像：追加 959 个 1bpp 紧凑中文字形、展开表与宿主 glyph 映射表，并补丁从机 plain 与 markup 两套文本渲染/测量路径，使从机可直接渲染主机送来的扩展双字节中文；
  - 从机基础提示中文化：`Linking...` → `连接中 / 请稍候。`、`You won!` → `你赢了！`、`You lost...` → `你输了。`、`Link complete.` / `It's a tie...` / `Turn the power OFF...` / `Link error...` 同步中文化。
- 验证：
  - 离线从机直启镜像显示 `连接中 / 请稍候。`；把从机文本指针临时指向 block 53 record 134..138 后，从机正确显示 `蓄力打出超级重拳！`、`移动 出拳 蓄力` 等中文；
  - 主机普通版与 SRAM 版隐藏 mGBA 冷启动冒烟 PASS；IPS 回套原版自测 PASS；
  - **双 GBA 真机联机复测待用户实机反馈**（mGBA 不能模拟 multiboot 双机，真机为最终验收）。
- 保留：v11 过渡版普通/SRAM ROM、v11 IPS 与 v0.11.0-preview Release 资产全部保留；v10 及更早版本同样保留。
- 历史挂账不变：8 条 ODD、真实 F12“当然！”/“绿色骰子格”、小游戏底部英文位图、10 款小游戏完整回归继续挂账。