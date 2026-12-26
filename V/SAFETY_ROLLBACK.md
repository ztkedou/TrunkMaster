# 安全回滚与故障注入 / Safe rollback and fault injection

本文档说明 TrunkMaster-V 1.0.0 的回滚状态机、已验证故障点、以及没有覆盖的边界。  
This document describes the rollback state machine, exercised fault points, and uncovered boundaries. All tests are synthetic/offline.

## 1. 视图与写入顺序 / Views and write ordering

| 状态 / State | 目标钩子行为 / Behavior of target detours |
|---|---|
| `Passive` | 未装钩子或已全部撤销；一切透明透传原函数 / no hook or fully removed; transparent to originals |
| `Old` | 对六个目标类别返回已校验的原版槽表与容量；其它类别透传。raw 发布/回滚期间对外遮蔽中间态 / serves verified vanilla target tables while raw headers are staged or restored |
| `New` | 六档 raw 目标均已字节级校验；按模式默认 K 或 GUID 绑定计算有效袋数 E，槽视图 E+1，容量扣除 200-E / per-GUID views live |

原始类别头三个字段，发布顺序：`capacity(+0x22,u16) → slots pointer(+0x18,u64) → count(+0x20,u16)`。这样 `count` 永远不会先于足够大的数组；回滚顺序：`count → capacity → pointer`，先缩小可见计数，再指回较小的原版数组。视图 `Old` 在写入前固定，直到全部恢复验证通过或被更上层清理。

## 2. 启动事务 / Startup transaction

1. 校验 host ABI ≥1.6 与 `hooks` 能力；校验 target build/timestamp；不匹配时零写入零钩子。
2. `enabled=0`：零钩子、零内存写；可选 HUD 停用提示。
3. 通过 VISE `register_hook` 注册五个 detour。任何一次拒绝，已注册的钩子全部 `unregister_hook` 撤销；未写任何 raw 字段。
4. 六档只读预检：类别存在、hash 正确且非武器柜、slots 指针对齐非空、count=capacity=原版值、逐条原始 12 字节槽与 fixture/已知布局一致。任一档失败：尚未发布任何 raw，撤销五钩子并退出；只释放未发布的临时页。
5. 固定 `Old`，对六档依次写原始头三字段并逐字段核对成功。
6. 六档逐档回读：hash、新指针、count=cap=201、2412 字节 canonical 表完全相同。任一失败进入失败回滚。
7. 通过后一次性 release-store `New`。

## 3. 失败回滚 / Failure rollback

- 逆序遍历已触碰（`published=true`）的六档，写回原始 count/capacity/pointer。
- 再正向逐档回读类别头 hash/原始指针/count/capacity，并读取原版槽数组逐条与布局比较（原版槽数组从未被修改，这项验证同时也确认指针与原内容）。
- 全部恢复成功：释放未发布页，撤销所有仍属本插件的钩子；若全部撤销则 `operational=false, view=Passive`。任何钩子 `UNAVAILABLE` 则保留 `operational=true, view=Old`，让未撤钩子仍只回答原版；VISE 负责后续重试。
- 若 raw 恢复有任何失败：**不撤销钩子**，保持 `Old` 安全视图遮蔽中间 raw，记录 `raw restore incomplete: keeping VISE hooks on safe OLD view`。不谎报回滚成功。

## 4. 正常停用 / Normal shutdown

1. 隐藏 HUD toast；摘除 HUD 注册。
2. 固定 `Old`，先恢复六档原始 raw 并逐档验证。
3. 恢复成功后 `unregister_hook` 五个钩子。`VISE_OK` 或 `VISE_ERR_NOT_FOUND` 都按已撤销；`VISE_ERR_UNAVAILABLE` 保留该钩子并让它继续只答原版。
4. 全部撤销：`operational=false, Passive`，日志 `shutdown complete: hooks=0, raw tables restored and verified, no save touched`。
5. 仍有待回收项：保留 `operational=true, Old` 与永久映射页，记录 `shutdown left pending items on safe OLD view`；VISE 后续会再移除/解除武装。模块不释放自身代码/数据。

VISE 0.9.8 文档与源码对“shutdown 前还是后移除钩子”的表述并不一致；上述顺序两种都兼容。mock 分别测试了“回调前钩子仍在”和“宿主先自动移除，回调得到 NOT_FOUND”。

## 5. 已执行的故障注入 / Exercised faults

生产 ASI 不包含故障注入代码；下表 `write_fail_n` 用单独编译的 `-DTRUNKMASTER_TEST_HOOKS` 变体，仅该变体导出测试设置函数。每次调用注入恰好让第 n 次内部 `WriteBytes` 返回失败。发布共有 18 次写（六档 × 三字段）：

| 场景类别 / Scenario | 覆盖 / Coverage | 结果 |
|---|---|---|
| `write_fail_1` … `write_fail_18` | 对每档 capacity、pointer、count 每个失败点逐一注入；包括已完整发布前几档、以及当前档只写出一部分字段的情况 | 18/18 PASS：全部恢复原始头并通过逐条回读，五钩子撤销，进程内记录 `startup failed and rolled back` |
| `preflight_bad` | 第 6 档原始槽 maxCount 被污染 | PASS：五钩子先注册但零发布；预检拒绝、撤销钩子、六档 raw 头仍为原始 |
| `register_reject_1/3/4_notfound/5` | VISE register_hook 第一次/第三次/第四次返回 NOT_FOUND/第五次返回 ALREADY_REGISTERED | PASS：只在已接受的钩子上部分安装；全部撤销，零 raw 写入 |
| `shutdown_auto_removed` | 宿主在 shutdown 回调前把所有钩子设为非活动 | PASS：NOT_FOUND 当作已移除；raw 恢复验证 |
| `shutdown_unavailable` | mock 对 HasSlotCount 的 unregister 一直返回 UNAVAILABLE | PASS：raw 仍恢复；一个钩子保留在 Old 安全视图，拒绝越界槽；日志警告不谎报全清 |
| `host_old` | 宿主 ABI 1.5 | PASS：返回 ABI_MISMATCH，零钩子/写入 |
| `no_hooks_cap` / `wrong_ts` / `wrong_build_string` / `target_unavailable` | 无 hooks 能力、错误时间戳/版本字符串、无匹配镜像 | PASS：零钩子/写入，日志/双语 HUD 失败提示 |
| `enabled0` | INI 停用 | PASS：零钩子/写入，HUD 显示中英停用提示 |
| `default`, `shipped_config`, `overrides`, `default50` | 正常启用、配置/上下文/回滚全链 | PASS |

**未注入/未验证**：真实 Windows 进程其他线程同时在 detour 中执行时的停用并发压力、系统调用本身失败后的恢复重试、VISE 核心 fault-quarantine 跳过 `vise_plugin_shutdown` 的行为、以及真实游戏在 raw 分步写入的毫秒级窗口内绕开目标 detour 直接读取类别的路径。代码使用原子视图、detour 在途调用原子计数和保守恢复顺序；该计数只作跟踪，当前没有强制等待或并发压力实机数据。

## 6. 玩家侧安全操作 / Operator checklist

- 保留原始 ASI/INI 备份；最好保留上一版可用 Trunk200/TrunkMaster-V 作为回退。
- 不要在存袋、交易或保存进行中重载/退出插件。
- 改低某车型前先取出超过新上限的袋子；虽然 `used` 保留逻辑防止立即隐藏，不能替代实机存档测试。
- 出现启动失败：查看 `vise.log` 中 `[失败/failed]`、`[回滚/rollback]`；若日志称 `raw restore incomplete`，直接退出游戏。进程退出会清除所有进程内修改。
- `TrunkMaster-V.asi` 与 `TrunkMaster-V.ini` 同目录；不要在 `mods\` 里再放一份同名假包，不要与其它后备箱扩容同时启用。
