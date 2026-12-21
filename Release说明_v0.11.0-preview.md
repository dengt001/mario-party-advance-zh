# v0.11.0-preview — 双 GBA 单卡联机介绍页乱码过渡修复

- 补丁：`MarioPartyAdvance_CN_v11.ips`（基于原版 ROM；272026 bytes；MD5 `0b790fe3703696b631ffbfdf77a6d646`；SHA256 `e2b759d13220edd7ee7bc97e4c6a2f2833a4a8430e93c8e2fdde753521c457f2`）
- 应用后 ROM MD5：`36bd4baa79aa92d356e0287592a8e755`
- SHA256：`0492c565bb91ae3f79b038c5dc40deb98d4601ec33a47b078fb3402981288b66`
- CRC32：`818BCD57`
- 修复：保留 v10 中文基线，仅将 block 53（小游戏介绍页标题/按键/描述）回退为原版英文，解决双 GBA 单卡联机时从机介绍页乱码。
- 根因：主机使用扩展双字节中文编码，从机 multiboot 基础镜像仍用原版单字节 ASCII 文本渲染器；主机送出的中文编码低字节被从机渲染成重复 ASCII 字符。不是随机损坏，也不是单纯缺字。
- 过渡说明：小游戏介绍页在主机和从机均显示原版英文；其余 v10 中文保留。`Linking...` / `You lost...` 等从机基础镜像自带英文本次未中文化。
- 验证：仅 block 53 与 block 表 4 字节变化的差异审计 PASS；IPS 自测还原 PASS；v11 隐藏 mGBA 冷启动冒烟 PASS。双 GBA 实机复测待反馈，真机为最终验收。
- 历史版本与旧发布资产继续保留；8 条 ODD 与未完成小游戏回归仍挂账。