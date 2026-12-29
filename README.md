# EldenRing-PostureBarMod

艾尔登法环架势条 Mod，在敌人头顶创建新的 UI 元素，显示敌人剩余的架势（削韧）值。

## 早期版本 - 可能存在一些 BUG

## 简介

制作这个 Mod 的初衷是把敌人的架势状态以 UI 元素的形式呈现在游戏画面中。对我来说，能看到这些信息显著提升了战斗系统的乐趣——我可以针对敌人的真实状态做出更有意识的应对，而不是盲目猜测，或者花几千小时去凭手感揣摩敌人当前的架势损伤程度。实际游玩下来我很快意识到激进进攻和多用削韧武技/武器带来的价值，我认为这最终让我玩得更好。

### 本 Mod 无意修改任何游戏数据，只用于展示数据，所以请勿提出此类修改需求。模块化是件好事；如果你想改变游戏在架势值等方面的行为，可以用另一个 Mod 实现，同时继续用本 Mod 展示数据。

### 由于不修改数据，本 Mod 应该与其他 Mod 基本兼容。只在使用了大幅改动 HUD 元素的 Mod 时可能出现问题。

![posture_bar_texture](https://user-images.githubusercontent.com/23028397/236690919-6ed2b655-0eb2-41f1-aa92-8a6eb3204207.PNG)

### 新增可选的圆形状态条

<img width="1074" height="152" alt="PostureBarMod_CircleStatusBars" src="https://github.com/user-attachments/assets/3e4edfc9-dcd4-42a9-80e2-bc368d7186af" />

## 本仓库新增特性（基于 v0.7.0）

* **玩家死亡时自动隐藏架势条**：玩家血量归零（死亡）期间不再绘制任何架势条，复活后自动恢复（默认生效，无需配置）
* **过场动画中自动隐藏架势条**：以游戏自身的 UI 可见性状态为准（`CSMenuManImp::ui_states` 直接标志）——既覆盖游戏隐藏 HUD 的完整过场（如死亡黑屏），也覆盖 Boss 转阶段过场（游戏隐藏自己 Boss 血条时同步隐藏、恢复瞬间即恢复显示，已在 2.7.2 实测验证）；语义与游戏完全一致（默认生效，无需配置）
* **稳定性增强**：所有玩家相关内存读取改为 SEH 异常保护方式，游戏更新导致偏移失效时不再崩溃
* **性能优化**：菜单状态检测节流（100ms 缓存）、架势/状态条数据由 `std::map` 改为定长数组、消除每帧冗余的游戏函数调用

## 安装

首先你要记住，使用本 Mod（或任何 Mod）时无法游玩官方服务器。
安装 Mod 需要以下步骤：
* 从 https://www.nexusmods.com/eldenring/mods/117 下载 Elden Mod Loader，并将其内容解压到游戏 .exe 所在目录
* 从 [Nexus Mods](https://www.nexusmods.com/eldenring/mods/3405)、[Github](https://github.com/Mordrog/EldenRing-PostureBarMod/releases/) 或本仓库 Actions 页面下载 Mod 的 .zip 文件，将其内容解压到游戏 .exe 所在目录的 "mods" 文件夹内，Steam 版路径类似 "steamapps\common\ELDEN RING\Game\mods"
* **关闭反作弊** - 例如可以使用 https://www.nexusmods.com/eldenring/mods/90/%EF%BB%BF
* 运行游戏

## 可能遇到的问题

安装 Mod 后你可能会遇到一些问题。首先要记住，如果游戏刚刚更新，最新版 Mod 可能还没有适配，此时它就是无法工作。如果游戏因为任何原因崩溃，尤其是在启动时，你可以尝试在 PostureBarModConfig.ini 文件中开启日志（`Log = true`），并在 git 或 Nexus 的 Mod 页面反馈问题。

以下是一些常见问题：

* ***Boss 条与血条没有对齐*** - 使用其他改动这些位置的 Mod（如 Reforged）时尤其容易出现。你需要在 .ini 文件中为第一个 FirstBossScreen 设置新的数值。你也可以使用一个特殊工具在游戏内找到合适的偏移，方法是在 .ini 文件中把 OffsetTest 设为 true
* ***条整体没有对齐*** - 很可能是 Mod 的自动定位或/和自动缩放失败了，这种情况下你可能需要自己设置。要弄清这些参数应该如何设置，可以把 OffsetTest 设为 true 并启动游戏，届时会有若干调整偏移并保存到 .ini 文件的选项。如果极端情况下一切方法都无效，请在 git 或 Nexus Mod 页面反馈
* ***条在静止时是对齐的，但移动时抖动严重*** - 很可能是位置修正算法导致的。你可以在 .ini 文件中关闭它，但那样条会始终轻微滞后于血条；或者尝试调整 PositionFixingMultiplier 的数值（.ini 文件内，或在 .ini 中把 OffsetTest 设为 true 后在游戏内调整，记得保存数值）。如果架势条倾向于落后于血条，PositionFixingMultiplier 应该调大；如果倾向于超前，则应该调小
* ***Mod 不工作 / 启动时崩溃*** - 在 git 或 Nexus Mod 页面反馈问题，最好附上日志，可以在 .ini 文件中把 Log 设为 true 生成日志

## 致谢

**[Nordgaren](https://github.com/Nordgaren)** - [ERD-Tools](https://github.com/Nordgaren/Erd-Tools) 作者\
**[ImAxel0](https://github.com/ImAxel0)** - [Elden-Menu](https://github.com/ImAxel0/Elden-Menu) 作者\
**[NightFyre](https://github.com/NightFyre)** - [ELDENRING-INTERNAL](https://github.com/NightFyre/ELDENRING-INTERNAL) 作者，我的大量源码以此为参考\
**Ingart** - 充满热情的测试员，最好的兄弟

## 更新日志

### Beta 0.8.0（本仓库更新，基于上游 Beta 0.7.0）
* 新增玩家死亡时自动隐藏所有架势条（默认生效）
* 新增过场动画期间自动隐藏架势条（默认生效，基于游戏自身 UI 可见性直接标志）：同时覆盖完整过场与 Boss 转阶段过场（如葛瑞克砍臂变身，2.7.2 实测验证）
* 玩家相关内存读取全部改为 SEH 保护，偏移失效不再导致崩溃；修复读取扫描失败地址引起的卡顿
* 菜单检测节流至 100ms，状态条数据容器 map 改定长数组，消除每帧冗余游戏调用；修复按住 Enter 导致的配置重载刷屏
* 新增 `[Debug] CutsceneProbe` 诊断选项：2Hz 采样记录 HUD/UI 元素/动画状态，便于定位过场行为
* 新增 GitHub Actions 构建工作流，直接上传 dist 目录为构件，避免 zip 套 zip

### Beta 0.7.0
* 新增由 [Mrj760](https://github.com/mrj760) 提供的可选条样式
* 新增不显示未积累进度的状态条的选项
* 新增只显示第一个存活 Boss 状态条的选项
* 新增圆形样式状态条
* 更新腐败（Blight）状态条颜色为更合适的颜色
* 发布目录结构调整，不再包含额外的嵌套文件夹
* 自定义样式条拆分为独立下载文件

### Beta 0.6.0
* 新增可选的敌人状态条（感谢 [lrbender01](https://github.com/lrbender01)）
* 修复 D3DRenderer 执行命令列表时未检查 D3D12_COMMAND_LIST_TYPE_DIRECT 的问题（感谢 [mahkoh](https://github.com/mahkoh)）
* 新增架势条数据的调试日志

### Beta 0.5.0
* 更新 1.10.1 补丁后的 AOB 及菜单打开检测逻辑（感谢 [viniciuslrangel](https://github.com/viniciuslrangel) 提供缺失 AOB 的调试日志修复）
* 菜单打开检测默认关闭
* 新增菜单样式选项：设置条从哪个对齐方向填充、设置敌人架势等级下降时条是填满还是清空、设置填充纹理是裁剪还是缩放
* 新增只狼样式条（附带对应配置）

### Beta 0.4.2
* 更新菜单打开检测的 AOB 与逻辑

### Beta 0.4.0
* 更新菜单打开检测方式，并新增在出现问题时可关闭该功能的选项
* 查找资源等方式改为基于 .dll 的相对路径
* 新增玩家架势条（默认不生效，仅配合使用玩家架势值的 Mod 时可用）

### Beta 0.3.0
* 新增 UI 条贴图
* 条的默认偏移位置移到血条下方以匹配新贴图
* 新增修改条颜色的选项
* 基本修复了菜单期间条显示的问题
* 修复了条会一直残留到游戏重置或下一场 Boss 战的问题
* 修复了 debug 版本对多数人完全不工作的问题

### Beta 0.2.0
* 增加日志量 + 提供带更详细日志的特殊调试版本
* 查找艾尔登法环窗口改用 Unicode 格式（希望修复商标符号问题）
* 新增在配置中关闭指定实体或 Boss 条绘制的选项

### Beta 0.1.0

* 初始版本，应能显示简单的 UI 条
