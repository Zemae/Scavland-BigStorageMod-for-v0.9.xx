# BigStorageMod for Scavland v0.9.xx

A lightweight, configurable quality-of-life mod for **Scavland** that expands stash space, increases player backpack capacity, raises item stack limits, and allows stacking empty gun attachments.

[English](#english) | [中文说明](#中文说明)

---

## English

### Features
- **Larger Stash**: Expands single-tab stash grid to **80 rows × 11 columns** (vanilla: 27 rows, vertically scrollable) and unlocks **4 stash tabs** by default.
- **Larger Backpack**: Increases base player backpack rows to **25** (vanilla: 10 → 25×12 = 300 slots, scrollable). Works on both existing and new saves, and stacks with quest reward rows.
- **Higher Stack Limits**: Multiplies vanilla item stack limits by **10x** by default (with an optional `minStackLimit` floor and safe network cap at `65535`).
- **Stackable Gun Attachments**: Empty sights, suppressors, grips, stocks, lasers, and empty magazines become stackable. Loaded magazines or rails with sub-attachments will not falsely merge, and attaching from a stack consumes only 1. (Guns, armor, masks, and durability tools remain non-stackable.)
- **Hot-configurable**: Edit `config.json` anytime with Notepad.

### Installation (1-Click)
1. Download the latest `BigStorageMod_Nexus.zip` from **Releases**.
2. Close **Scavland** completely.
3. Extract the `BigStorageMod` folder anywhere (recommended: `<GameRoot>\Mods\BigStorageMod\`).
4. Double-click `Install_Mod.bat`:
   - Automatically detects your Steam installation path (or drag & drop the game root folder into the console).
   - Backs up vanilla `managed\Scavland.Gameplay.dll` to `Scavland.Gameplay.dll.orig`.
   - Patches the game assembly (compatible with `MapTeleportMod` & `CombatAssistMod`).
5. After a Steam game update, simply run `Install_Mod.bat` again.

### Default Configuration (`config.json`)
| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master switch (`false` disables the mod without uninstalling) |
| `stashRows` | `80` | Stash rows per tab (vanilla: `27`) |
| `stashColumns` | `11` | Stash columns (matches vanilla UI width) |
| `stashMinUnlockedTabs` | `4` | Minimum unlocked stash tabs (`1` keeps vanilla unlock cost) |
| `backpackRows` | `25` | Base backpack rows (vanilla: `10`) |
| `minStackLimit` | `1` | Minimum stack cap floor (e.g. set `999` for at least 999) |
| `stackMultiplier` | `10` | Vanilla stack limit multiplier |
| `maxStackCap` | `65535` | Hard safety cap (do not exceed `65535`) |
| `stackAttachments` | `true` | Allow stacking empty gun attachments |

### Uninstallation
> [!WARNING]
> **Read before uninstalling!**
> - In vanilla, gun attachments cannot stack. On load without this mod, only 1 stays in the original slot and extra split copies require free slots in the same tab — **if the tab has no free space, extra split attachments are lost** (they do not drop on the ground).
> - Items placed outside vanilla stash bounds are auto-repacked if space exists, or dropped on the ground if the vanilla grid is full.
> - **Recommended steps**: Launch the game with the mod enabled, manually unstack/split all stacked attachments (`count > 1`) and move overflow items back into vanilla grid bounds, save, exit, then run `Uninstall_Restore.bat` (or verify game files on Steam).

> - > **Compatibility / 适用版本**: Built & tested for **Scavland v0.9.23 (Experimental)**  
> *(Uses dynamic IL patching — usually still works across minor game updates; just re-run `Install_Mod.bat` after Steam updates.)*

---

## 中文说明

### 主要功能
- **大仓库 (Stash)**：单页默认扩展至 **80 行 × 11 列**（支持滚轮/拖动滚动），并默认解锁 **4 页**仓库页签。
- **大背包 (Backpack)**：基础背包默认扩展至 **25 行**（25×12 = 300 格），新旧存档均生效，任务奖励行在此基础上叠加。
- **物资堆叠上限提升**：默认按原版上限乘以 **10 倍**，也可配置保底堆叠下限 `minStackLimit`（联机协议安全上限 `65535`）。
- **枪械配件堆叠**：瞄具、消音器、握把、枪托、激光、空弹匣等配件可堆叠；带子弹的弹匣或已挂子配件的导轨不会误合并，装枪时自动只消耗 1 个。

### 一键安装与卸载
1. 前往右侧 **Releases** 下载压缩包并解压出 `BigStorageMod` 文件夹（建议放在 `游戏根目录\Mods\BigStorageMod\`）。
2. **先完全关闭游戏**，双击运行 `Install_Mod.bat` 即可自动识别 Steam 路径、备份原版 `Scavland.Gameplay.dll` 并打好补丁（若游戏更新后失效，重新双击一次即可）。
3. 修改参数请用记事本编辑 `Mods\BigStorageMod\config.json` 并重启游戏生效；将 `"enabled"` 改为 `false` 可临时停用。
4. 卸载时先关闭游戏并双击 `Uninstall_Restore.bat`（或在 Steam 验证游戏完整性）。

> [!WARNING]
> **卸载前必看**：请先开着 MOD 进游戏，把所有**堆叠数量 > 1 的枪械配件**手动拆分/装枪/卖掉，并尽量把超出原版格子的物品移回原版范围，保存后再退出卸载；否则原版空位不足时拆开的堆叠配件会直接丢失，超格物品会掉在地上。

> **适用版本**：基于 **Scavland v0.9.23 (Experimental)** 编译与实测（采用动态 IL 注入，通常也兼容相邻小版本；游戏更新后重新双击一次 `Install_Mod.bat` 即可）。
