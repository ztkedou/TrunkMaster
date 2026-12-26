# TrunkMaster K 1.0.0 — Kerosene addon / 可升缩后备箱容量

## 中文
运行期内存修改 GTA VI 1.0.2.1 六档后备箱容量槽（2/4/6/8/10/16），不读写存档。默认每车型200袋；在 `TrunkMasterK.ini` 的 `[Models]` 按车型名或0x64位模型键设定1..200，`default_bags` 设置默认值。修改 INI 后必须完全退出游戏冷启动；不支持热重载。菜单提供中英文 Enable/Reload说明/状态。停用或卸载前先取回超过原版上限的袋子并正常保存。首次建议复制存档，从32→64→128→200分级测试；200袋尚未实机验收。

安装：解压后把 `TrunkMasterK.asi` 与 `TrunkMasterK.ini` 放入 `mods\Kerosene\addons\local.trunkmaster.k\`，不要在活动目录同时放旧Trunk200。需要 Kerosene 0.15.0-alpha、ViceHook 0.34.0、游戏1.0.2.1。日志 `TrunkMasterK.log`。

## English
Process-local runtime trunk capacity addon for GTA VI 1.0.2.1 (six native tiers 2/4/6/8/10/16). No save files are edited. Default 200 bags per vehicle; edit `[Models]` in `TrunkMasterK.ini` with model names or 0x64-bit model keys to set 1..200, and `default_bags` for the fallback. Fully exit and cold-start after editing; hot reload is unsupported. Before disabling/removing, take out bags above each vehicle's vanilla limit and save normally. Test with a copied save first (32→64→128→200); 200-bag storage is not yet live-verified.

Install: extract `TrunkMasterK.asi` and `TrunkMasterK.ini` to `mods\Kerosene\addons\local.trunkmaster.k\`. Remove other active Trunk200 ASIs. Requires Kerosene 0.15.0-alpha, ViceHook 0.34.0 and game 1.0.2.1. Log: `TrunkMasterK.log`.

## Verification / 验证
Offline Kerosene addon-host mock: 244 checks, 0 failures. Real-game save/load and 200-slot UI/transaction acceptance remain to be tested. License: MIT for this product code; bundled layout evidence from GPL-3.0-or-later Trunk200. See THIRD_PARTY_NOTICES.md.
