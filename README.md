# TrunkMaster — GTA VI 1.0.2.1 后备箱容量（Kerosene 与 VISE）

**简体中文**

两款独立、仅运行期生效的后备箱容量插件，不修改存档：Kerosene 原生版 K 与 VISE 原生版 V。默认把游戏原版 2／4／6／8／10／16 六档容量提高到每车 **200袋**，并可按车型独立配置 **1–200袋**。不要同时启用 K 和 V。

- **Kerosene K：** 把 `K/TrunkMasterK.asi`、`K/TrunkMasterK.ini` 放入 `mods/Kerosene/addons/local.trunkmaster.k/`。需要 Kerosene 0.15.0-alpha、ViceHook 0.34.0。
- **VISE V：** 把 `V/TrunkMaster-V.asi`、`V/TrunkMaster-V.ini` 放入 VISE 插件目录。它是原生 VISE ABI 1.10 插件。
- **按车型配置：** 编辑 INI 的 `[Models]`，用车型名、车型ID或 `0x` 64位模型键设 1..200；`default_bags = 200` 设默认。配置注释、说明、日志和提示均为中英双语。
- **安全回滚：** 改动后必须完整退出并冷启动，不支持热重载。停用或移除插件前，先取出每车超过原版容量的袋子并正常保存，否则这些物品可能隐藏或丢失。先备份并用复制存档测试。
- **验证范围：** Kerosene 宿主离线 mock 244项通过；VISE 静态64项、mock 35场景／1,213断言、ZIP烟测145断言通过。200袋和按车型低档覆盖尚未真实游戏逐格验收。

---

# TrunkMaster — GTA VI 1.0.2.1 runtime trunk capacity (Kerosene & VISE)

Two independent plugins, runtime-only (no save editing), default 200 bags for six native tiers with per-vehicle 1..200 overrides in bilingual INI.

- **Kerosene K**: `K/TrunkMasterK.asi`, `K/TrunkMasterK.ini`, `K/README.md`; install under `mods/Kerosene/addons/local.trunkmaster.k/`. Requires Kerosene 0.15.0-alpha / ViceHook 0.34.0.
- **VISE V**: `V/TrunkMaster-V.asi`, `V/TrunkMaster-V.ini`, `V/README.zh-CN.md`, `V/README.en-US.md`; native VISE ABI 1.10 plugin. Requires VISE 0.9.8.

## 中文
两款独立成品，不修改存档。默认所有车型六档后备箱200袋；在 INI 的 `[Models]` 按车型名/车型ID或0x64位模型键将每款车改为1..200。修改后必须完整退出冷启动，不支持热重载；停用前先取出超原版上限的袋子并保存。200袋与部分按车型逻辑仅离线/mock验证，尚未实机验收，先备份并用复制存档分级测试。不要同时启用 K 和 V。

## Verification
K: Kerosene host mock 244 checks PASS. V: static 64, mock 35 scenarios / 1,213 assertions, ZIP smoke 145 PASS. See product reports. Upstream-derived memory code GPL-3.0-or-later; notices bundled. No live-game warranty.
