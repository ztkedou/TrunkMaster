# TrunkMaster-V 1.0.0（中文说明）

**真正由 VISE 原生加载的 C++ `.asi` 后备箱容量插件**，面向 GTA VI `1.0.2.1`（Windows x64）。不是 ViceHook 插件，不导入 `ViceHook.dll`，不导出 `hookInstall`，也不是用 `.vmod`/Luau 外壳伪装的插件。

> 验证级别：已完成交叉编译、PE/配置静态审计和 35 个离线 mock 场景、1213 条断言；**本交付没有启动游戏，也没有在真实游戏里做过存袋/重载/前备箱回归测试**。下面把已证事实与实机边界分开写。

## 1. 交付物与安装

发布 ZIP 解压后得到本目录。安装只涉及玩家自行复制文件，本产品制作过程没有改真实 `mods`、没有发布到任何地方。

1. 完全退出游戏。
2. 备份存档，以及 runner 的 `plugins` 目录（或至少现有的 `TrunkMaster-V.asi/.ini` 与其它后备箱 Mod）。
3. 把 `TrunkMaster-V.asi` 和 `TrunkMaster-V.ini` **复制到同一个目录**：VISE runner 根目录下的 `plugins\`（与 `vise_core.dll`、`vise-menu.asi` 同一套 VISE 安装）。INI 放在 ASI 旁边，插件从自身模块目录读取它。
4. 不要同时启用 Trunk200、Trunk20、Realistic Trunks 或其它修改同一批 trunk category/hook 的插件。VISE 对同一目标只允许一个原生 hook；若目标已被占用，本插件会记录错误并回滚，不会叠加写入。
5. 正常启动游戏。VISE 日志 `vise.log` 应出现 `loaded plugin 'TrunkMaster-V.asi'`，以及 `[就绪/READY] TrunkMaster-V`。
6. 若 `TrunkMaster-V.ini` 不存在，插件首次加载会在同目录生成带中英注释与 327 款车型示例的默认模板。

## 2. 功能与默认值

- 修改六个**真实存在**的后备箱物品类别，原始类别定义统一发布为 canonical 201 槽：**1 个非袋槽 + 200 个袋槽**。每个槽 12 字节，按 `slotHash` 升序、唯一，前 21 个逻辑槽保持 Trunk20 的兼容顺序。
- **每辆车默认 200 袋**（`default_bags = 200`，同时适用于 `storage_2`）。
- `[Vehicles]` 可按车型独立覆盖 **1..200** 袋：键可以是车型 ID（如 `coquette4`）或 `0x` 开头的 64 位 `modelKey`（如 `0x96F79E5E3405B7E9`）。内部通过 `[model+0x60]` 读取运行时 modelKey，并用内置的 327 条目录把 ID 解析为同一 64 位键。
- 配置 K 袋的车辆得到 `K + 1` 个逻辑槽（含非袋槽）和容量 `K`。例如 `coquette4 = 20` → 21 槽 / 20 袋；`akane = 1` → 2 槽 / 1 袋；`vectre = 199` → 200 槽 / 199 袋。
- **不隐藏已存放的袋子**：若车内已用袋数 `used` 大于当前配置，实际生效袋数临时为 `max(K, min(used, 200))`，直到玩家取出超出部分。容量钩子与三个槽查询/兼容列表钩子使用同一规则，避免配置调低后已存袋子被 UI 或引擎“吃掉”。
- 启动/停用/失败/回滚提示和日志为中英双语；`notify=1` 时通过 VISE 官方 HUD draw API 显示 7 秒双语 toast，不调用任何游戏 native。

| 真实档位（游戏名） | itemHash | categoryHash | 原版总槽 | 发布后原始总槽 |
|---|---:|---:|---:|---:|
| `vehicle_trunk_storage_2` | `0x37055C7C` | `0x57BD8300` | 3（2 袋） | 201 |
| `vehicle_trunk_storage_4` | `0x53511513` | `0x7A36C7FA` | 5（4 袋） | 201 |
| `vehicle_trunk_storage_6` | `0xD9F82267` | `0x5DB00EED` | 7（6 袋） | 201 |
| `vehicle_trunk_storage_8` | `0x151E18AE` | `0x40DB5544` | 9（8 袋） | 201 |
| `vehicle_trunk_storage_10` | `0xC6986959` | `0x402E7771` | 11（10 袋） | 201 |
| `vehicle_trunk_storage_16` | `0x700FBC49` | `0xDDF4B2FF` | 17（16 袋） | 201 |

武器柜 `0x48958D06` / `0x7A2BBA25` 被明确排除，所有非目标类别、非目标物品查询都直接透传原函数。没有后备箱的载具（如摩托）不会被凭空赋予容器。

## 3. 配置

默认配置随包提供，UTF-8（BOM 可有可无，CRLF/LF 均可）。INI 里已列出全部 327 款目录车型的注释示例；它们默认都被 `;` 注释，所以不改配置时所有车都是 200。直接取消某行行首的 `; ` 即可覆盖。

```ini
[General]
enabled = 1          ; 1=启用，0=停用（停用不装 hook、不写游戏内存）
default_bags = 200   ; 未单独配置车型的默认袋数，1..200
notify = 1           ; 1=VISE HUD 双语提示；0=只写 vise.log

[Vehicles]
coquette4 = 20                       ; 车型 ID，不区分大小写
0x96F79E5E3405B7E9 = 2               ; 同一车型也可用 0x64 位 modelKey；后出现者覆盖前者
akane = 1                            ; 支持低于原版的 1 袋（有效槽=2）
banshee = 200
; 未列出的车型使用 default_bags
```

解析规则：

- 键名、段名、开关和车型 ID 不区分大小写；开关接受 `1/0/on/off/true/false/yes/no`。
- 袋数必须是十进制整数 `1..200`；`default_bags` 同样只接受 `1..200`。
- `;` 或 `#` 后为行内注释。未知 General 键、未知车型、非法袋数、超限值都会在 `vise.log` 中以中英双语记录并忽略；该行不会改成别的数值。
- 同一车型重复配置时**最后一行为准**。未知段忽略。纯十六进制请写成 `0x...`；目录中未收录的未来车型可直接用其原始 `0x` modelKey。
- 修改 INI 后重开游戏最稳妥。VISE 触发热重载时，旧模块的停用回调会先恢复原始类别；但实机热重载未验证，不建议在存袋过程中改配置。
- 配置保存在内存中，运行期不写任何存档文件，也不修改 INI 本身。

**前备箱（frunk）重要边界**：`storage_2` 同时服务前备箱跑车与普通两袋后尾厢车。旧 Trunk200 在本机观察到：把 `storage_2` 全局扩到 21 槽后，`coquette4`（Coquette D10）的前备箱交互提示消失。本产品按“默认全车型 200”的规格统一默认，因此**默认配置也包括前备箱车，可能复现该回归**。需要保留原生前备箱时，请按车型调回原版袋数，例如：

```ini
[Vehicles]
coquette4 = 2   ; Coquette D10，原版 2 袋
comet7 = 2      ; Comet S2
thrax = 2       ; Truffade Thrax
```

这不会影响其它车型默认 200。

## 4. 安全回滚与卸载

- **写入前全量预检**：六档逐一核对 live categoryHash、类别头、槽指针、原版 count/cap、每一条原始 12 字节槽记录与已知原版布局。任一条不符（其它后备箱 Mod 已改、版本不符、指针不可读）就不写任何原始类别。
- **先挂钩、再事务发布**：通过 VISE `register_hook` 注册 5 个原生 detour；写原始类别期间所有目标查询都由 `OLD` 视图返回已验证的原版表，原始内存只按 `capacity → slots 指针 → count` 顺序发布，绝不出现“新 count 配旧小数组”。六档全部回读校验成功后一次性切到 `NEW` 视图。
- **启动失败自动回滚**：任一 `register_hook` 被拒绝、预检失败、原始字段写入失败或回读不一致，都恢复已触碰的字段（`count → capacity → slots 指针`），回读原始条目并校验，再 `unregister_hook` 撤销已装钩子。日志明确记录 `startup failed and rolled back` / `已执行回滚`。
- **正常停用回滚**：先钉住 `OLD` 安全视图，恢复六档原始指针/计数/容量并逐档校验原始字节，再通过 VISE 移除 HUD 与钩子；完成后日志 `shutdown complete: hooks=0, raw tables restored and verified`。如果真实 VISE 在调用停用回调前已经移除钩子（文档描述的顺序），`NOT_FOUND` 也按“已移除”处理。
- **平台暂时忙碌**：若某钩子 `unregister_hook` 返回 `VISE_ERR_UNAVAILABLE`，原始表仍恢复，未卸下的钩子留在 `OLD` 视图继续只回答原版数据，由 VISE 后续清理；若回滚写本身失败，则保留钩子与 `OLD` 视图遮蔽中间态并记录错误，不谎报成功。进程退出会丢弃全部进程内修改。
- **手动卸载**：退出游戏 → 删除或移走 `plugins\TrunkMaster-V.asi`（以及不再需要的 INI）→ 恢复你此前备份的其它后备箱 Mod。若运行时回滚因异常失败，最可靠的回滚是退出游戏后移除插件再启动，游戏原始类别定义会重新加载。

**存档安全**：因插件生成的类别只存在于进程内，超出原版上限的袋子依赖插件在每次启动/读档时重新发布槽表。调低袋数、设 `enabled=0`、卸载或更换 Mod 前，先在游戏里取回超过目标数的袋子并正常保存；建议始终使用复制存档测试。超过原版 16 袋以及借用槽的保存/重载/UI 滚动尚未实机验证，不能宣传为“脱离插件永久保留”。

## 5. VISE ABI 与实现边界（必须读）

详细证据见 `docs/RESEARCH_VISE_ABI.md`。

- 目标宿主：VISE `v0.9.8`，其官方 `sdk/include/vise.h` 为 **ABI 1.10**（主机 vtable 28 个槽）。插件只要求 **ABI major 1、minor ≥ 1.6** 且 `host->size` 覆盖 `unregister_hook`；上报自身 `abi_minor = 6`。启动查询 `"hooks"` capability，并同时核对 `target_image` 的 `build == "1.0.2.1"` 与 COFF `0x6AF783D4`。
- 导出：`vise_plugin_init`、`vise_plugin_shutdown`（`extern "C" __declspec(dllexport)`，官方 `VISE_PLUGIN_ENTRY/SHUTDOWN` 宏），x64 DLL 重命名 `.asi`。生产 ASI 的导出表只有这两项；没有 `hookInstall`、`scriptRegister` 等 ViceHook 导出，也不导入 `ViceHook.dll`。
- 原生钩子：调用 VISE 官方 `host->register_hook` 五次，目标用相对镜像基址的 RVA 表示，每次带 16 字节 `expected` 保护、类型正确的 detour 与 `original` 输出。撤销走 `host->unregister_hook`。这是真正的 ABI 1.6 native hook 路径，不是模拟导出。
- **内存读写边界**：VISE 0.9.8 的公开主机 vtable 只有日志/HUD/原生调用/事件/生命周期/钩子等槽，**没有通用 `read_memory`/`write_memory`/`patch_memory` 主机 API**。要改游戏类别定义，本插件作为受信任的进程内原生 `.asi`，用自身代码通过 Win32 `VirtualQuery` 检查可读页、`VirtualProtect` 临时放开写保护后仅写六个 category 头字段并恢复页保护。这是**插件侧进程内存操作**，不是 VISE 提供的“内存 API”；本报告不把二者混称。钩子本身则完全由 VISE 管理，插件没有自行 inline patch 游戏函数入口。
- 运行期只读的辅助函数（类别查找、脚本数组写槽、trunk 容器获取）同样由原生代码按镜像 RVA 直接调用。没有调用游戏 native、没有脚本注入、没有 `.vmod` 包。

### 按车型视图如何工作

1. 原始六档表始终是 canonical 201 槽。
2. 容量 detour 收到实际车辆：经 trunk 容器→item→category 识别档位（无容器时走原版 classHash 默认分支），读取 `[model+0x60]` 64 位 modelKey 和容器已用数，得到配置 K 与有效袋数 `E=max(K,min(used,200))`，把该 trunk GUID→配置 K 记入有界注册表，返回原容量减去 `200-E`。
3. 查槽函数只接收 categoryHash/itemHash，不接收车辆。因此 `GetInventoryItem` detour 在游戏读取后备箱记录时，从 `guid[1]` 捕获当前线程的具体 trunk GUID（与公开 Realistic Trunks 的上下文机制同源）。随后 `HasSlotCount`、`HasSlotInfo`、`CompatibleSlots` 根据该 GUID 查回该车的配置 K，只暴露逻辑序前 `E+1` 项，并把兼容数组 count 改成 `E+1`。容量与槽视图使用同一 E。
4. 若调用完全没有可关联的 GUID 上下文，槽查询回退 `default_bags`（默认 200），不会套用其它车的低配覆盖值。**按车型低配依赖游戏正常先经过容量/物品读取链**；这一上下文顺序在公开上游中有先例，但本交付只用合成调用顺序验证过，未在实机逐调用点跟踪。其它线程不继承 TLS。

## 6. 已验证与未验证

已执行并通过（全部离线、可复现）：

- **编译**：Zig 0.17.1 `-target x86_64-windows-gnu -std=c++17 -O2 -Wall -Wextra -Werror`，生产 ASI 200,704 字节；另有仅测试用的故障注入变体（不进入发布包）。
- **静态 64/64 项**：PE32+ x64 DLL/ASLR/NX/HighEntropyVA；导出恰为 `vise_plugin_init`、`vise_plugin_shutdown`；导入仅 `KERNEL32.dll` 与 UCRT api-set，无任何 ViceHook 导入；官方 `vise.h` SHA-256 与 VISE 0.9.8 源一致；六档 JSON 不变量；模板中英注释、默认值和 327 条车型目录。
- **mock 35/35 场景、1213 条断言**：见 `docs/TEST_REPORT.md`。包括默认 200、随包 INI、独立覆盖（1/2/5/17/33/64/120/150/199/200）、`default_bags=50`、已用袋数保留、同线程切换 GUID、跨线程隔离、六档 raw 201 字节精确、非目标透传、中英 HUD 文本、通知关闭、低版本/无 hooks 主机、错误构建、签名不匹配、第 1/3/4/5 次 hook 注册被拒绝、原始槽损坏预检拒绝、停用正常/宿主先移除/钩子暂时无法移除、以及**逐一在 18 个原始字段写入点注入失败后的完整恢复**。

未验证（不能由 mock 推出）：

- 未加载进真实 `vodka.exe`/VISE runner 游戏进程；未实机确认游戏内 UI 状态、翻页、实际存入第 17..200 袋、卖出/归还、保存后重载、与其它 Mod 共存。
- 未验证所有 327 款车都有后备箱或属于六档；目录只用于名字到 modelKey 的解析，未列车型仍可用原始 `0x` modelKey 配置。无 container 的 `storage_16` 原版 class 默认分支不存在，只能按原生已有容器路径工作，与原版一致。
- 未证明 `storage_2` 前备箱提示问题已被解决；默认 200 下已知风险仍在，请用按车型配置规避。
- 未验证实际游戏内 VISE HUD 字体覆盖全部中文；若中文字形缺失，英文行与 `vise.log` 仍完整。

## 7. 从源码复现

```bash
python tools/gen_assets.py --check
python -I tests/run_all.py          # Zig 交叉编译两个 ASI + mock 宿主，跑 35 场景
python -I tools/verify_artifact.py  # PE/导入导出/模板/布局静态审计
python -I tools/package_release.py  # 生成发布 ZIP、双语文件与校验和
```

默认使用本机 `D:\Personal\Temp\toolchain\zigdist\zig-x86_64-windows-0.17.1\zig.exe`，可用环境变量 `ZIG` 覆盖。测试只加载到测试进程内；不会打开游戏 PID，不会访问真实 `mods` 目录。
