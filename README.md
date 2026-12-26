# TrunkMaster — GTA VI 1.0.2.1 runtime trunk capacity (Kerosene & VISE)

Two independent plugins, runtime-only (no save editing), default 200 bags for six native tiers with per-vehicle 1..200 overrides in bilingual INI.

- **Kerosene K**: `K/TrunkMasterK.asi`, `K/TrunkMasterK.ini`, `K/README.md`; install under `mods/Kerosene/addons/local.trunkmaster.k/`. Requires Kerosene 0.15.0-alpha / ViceHook 0.34.0.
- **VISE V**: `V/TrunkMaster-V.asi`, `V/TrunkMaster-V.ini`, `V/README.zh-CN.md`, `V/README.en-US.md`; native VISE ABI 1.10 plugin. Requires VISE 0.9.8.

## 中文
两款独立成品，不修改存档。默认所有车型六档后备箱200袋；在 INI 的 `[Models]` 按车型名/车型ID或0x64位模型键将每款车改为1..200。修改后必须完整退出冷启动，不支持热重载；停用前先取出超原版上限的袋子并保存。200袋与部分按车型逻辑仅离线/mock验证，尚未实机验收，先备份并用复制存档分级测试。不要同时启用 K 和 V。

## Verification
K: Kerosene host mock 244 checks PASS. V: static 64, mock 35 scenarios / 1,213 assertions, ZIP smoke 145 PASS. See product reports. Upstream-derived memory code GPL-3.0-or-later; notices bundled. No live-game warranty.
