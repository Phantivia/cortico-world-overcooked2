# 胡闹厨房 2 · Overcooked! 2

[中文](#中文) · [English](#english)

Coo 作为第二个本地玩家加入《Overcooked! 2》,和你在同一个厨房里做菜。
Coo joins *Overcooked! 2* as the second local player and cooks next to you in the same kitchen.

## 中文

游戏里的 BepInEx 插件给 Coo 接上一个虚拟手柄，让 Coo 操作自己的厨师，并把厨房的状态和事件实时推给 Coo。你是 1 号玩家，负责选关和菜单;Coo 是 2 号玩家，和你分工切菜、煮饭、洗盘子、上菜。适合直播或两人一起玩本地合作。

这是在 CortiV 直播里验证过的参考实现，和别的 Persona、非直播场景的兼容性没有测试过。

### 功能

- Coo 一次排好一串动作，厨师在后台照着做：拿、放、切、洗、上菜、扔、灭火、按开关(`oc2_do`)。目标可以写站点标签，也可以写「最近的空台面」「煮好的锅」这类条件，走到那一步时再挑。做完、卡住或被撤掉都会回报。
- Coo 可以盯着一件事，条件成立的那一刻自动排上动作，比如锅里的饭一煮好就去盛(`oc2_arm`)。也能撤掉任务或全部停下(`oc2_stop`)。
- 厨房现状随每次唤醒推给 Coo:回合剩余时间和得分、订单、两个厨师在哪、手里拿着什么、各站点上有什么。平时只写变了的部分，换关、回合开始和每隔一段时间附带地图的完整版。你刚做过的事也写在里面。
- 关键事件会唤醒 Coo:任务结果、条件成立、着火、锅快糊、接住扔来的食材、订单快超时、回合开始和结束，以及 Coo 的厨师闲着太久。
- 战役关开场的黑板说明(标题、说明、做法图的内容)连同截图推给 Coo。
- Coo 可以截图看画面并读带地图的完整现状(`oc2_look`)。游戏回到主菜单时自动加入为 2 号玩家，也可手动加入(`oc2_join`)。

### 安装前准备

装完这个包还不能直接用，需要准备游戏、BepInEx 和游戏内插件。

1. **游戏**:在 Steam 安装《Overcooked! 2》。Steam 版是 32 位的 Unity 2017.4 Mono 程序，下一步要用 **x86** 版 BepInEx。
2. **BepInEx 5**:从 [BepInEx 的 GitHub Releases](https://github.com/BepInEx/BepInEx/releases) 下载 5.4.23.x 的 `BepInEx_win_x86` 包，解压到游戏目录，和 `Overcooked2.exe` 放在一起。启动一次游戏，目录里出现 `BepInEx/LogOutput.log` 就说明装好了。
3. **编译插件**:插件源码在仓里的 [`plugin/`](https://github.com/Phantivia/cortico-world-overcooked2/tree/main/plugin),npm 包里也带着源码，不带编译好的 DLL。需要 [.NET SDK](https://dotnet.microsoft.com/download)。编译要引用游戏自己的程序集和 BepInEx:先把 `plugin/Overcooked2Plugin.csproj` 里的 `GameDir` 改成你的游戏目录(已经装好 BepInEx 的那份),然后在仓目录运行：
   ```sh
   dotnet build plugin -c Release -o dist/plugin
   ```
   仓里的 `pnpm build:plugin` 跑的是同一条命令(经 `scripts/build-plugin.sh`,要 sh;用环境变量 `DOTNET` 指定 dotnet 的路径，不设时用的是作者本机路径)。产物是 `dist/plugin/CorticoOvercooked2.dll`。
4. **放入插件**:把 `CorticoOvercooked2.dll` 复制到 `<游戏目录>/BepInEx/plugins/`。照常从 Steam 启动游戏,`BepInEx/LogOutput.log` 里出现 `listening on 127.0.0.1:47640`,进到标题画面后出现 `patched; focus gates: 4`,就说明插件在工作。端口是 `BepInEx/config/ai.cortico.overcooked2.cfg` 里的 `Port`,要和配置 `worlds.overcooked2.port` 一致。
5. **(可选)语音**:想边玩边跟 Coo 说话，另外装一个语音识别 World(如 `cortico-world-asr`),识别结果会以 `[语音]` 送给 Coo。不装也能玩。

插件不写游戏文件，也不碰存档(玩过的关照常由游戏自己存档)。删掉游戏目录里的 `winhttp.dll`、`doorstop_config.ini` 和 `BepInEx/` 就回到原版。

### 安装

在 Cortico 或 Coopanion 的扩展页搜 `cortico-world-overcooked2` 安装，重启后在 World 总览里启用。

命令行：在扩展目录运行 `corepack pnpm add cortico-world-overcooked2`,再在配置里把 `worlds.overcooked2.enabled` 设为 `true`。

### 使用

1. 在配置里把 `partnerName` 设成你的称呼(和语音识别 World 里对你的称呼一致),Coo 会这样叫你。
2. 照常从 Steam 启动游戏，在标题画面按 A 或空格。你是 1 号玩家，所有菜单由你操作。
3. 回到主菜单时,Coo 的手柄自动加入为 2 号玩家。游戏只在主菜单接受新的本地玩家，之后再加入要先回主菜单。World 页的「游戏插件」和「本地玩家」两个指示灯都在线，就是连上并加入了;「关卡」标签显示当前关卡。
4. 照常选关。两人各控制一个厨师。开局时和 Coo 说好谁负责什么。

游戏窗口不在前台时 Coo 的手柄照样能用;你的键盘和手柄只在游戏窗口在前台时有效，和原版一样。

### 配置

| 键 | 默认 | 说明 |
|---|---|---|
| `port` | `47640` | 插件端口，和游戏里 `ai.cortico.overcooked2.cfg` 的 `Port` 一致 |
| `partnerName` | `队友` | Coo 对你的称呼，写进事件和厨房描述 |
| `botGameName` | 空 | 游戏里 Coo 那位玩家显示的名字;空着用游戏给的 |
| `partnerGameName` | 空 | 游戏里 1 号玩家(你)显示的名字;空着用游戏给的 |
| `botFirstColour` | `true` | Coo 用蓝色厨师，你用红色;关掉就按加入顺序 |
| `autoJoin` | `true` | 游戏在主菜单时自动加入 |
| `idleNudgeSec` | `10` | 回合中 Coo 的任务队列空了这么多秒就提醒,0 关闭 |
| `orderWarnSec` | `20` | 订单剩下这么多秒时提醒一次 |
| `endTurnOnDo` | `true` | `oc2_do` 排上就结束这一轮，少请求一次模型 |

键都在 `worlds.overcooked2` 下。其余见 [`src/config.ts`](https://github.com/Phantivia/cortico-world-overcooked2/blob/main/src/config.ts)。

### 限制与常见问题

- 只在 Windows 版 Steam 游戏上验证过。
- 只支持本地合作:Coo 是同一台电脑上的 2 号本地玩家。
- 厨房现状随每次唤醒送给模型，回合中唤醒频繁,token 用量高。
- 需要一直用摇杆驾驶的控制台(太空 6-5 这类)Coo 开不了，留给你。
- 插件实现、工具细节与协议：[docs/internals.md](https://github.com/Phantivia/cortico-world-overcooked2/blob/main/docs/internals.md)、[docs/protocol.md](https://github.com/Phantivia/cortico-world-overcooked2/blob/main/docs/protocol.md)。

## English

A BepInEx plugin in the game gives Coo a virtual gamepad to control its own chef, and pushes the kitchen's state and events to Coo as they happen. You are player 1 and handle level select and menus. Coo is player 2 and splits the chopping, cooking, washing and serving with you. It suits streams or two people playing local co-op.

This is a reference implementation verified on CortiV live streams. Compatibility with other Personas and non-streaming setups has not been tested.

### Features

- Coo queues a chain of actions and the chef carries them out in the background: take, put, chop, wash, serve, throw, extinguish, press switches (`oc2_do`). A target can be a station label or a condition such as "the nearest empty counter" or "a cooked pot", picked when that step runs. Coo hears when a task finishes, gets stuck or is cancelled.
- Coo can watch for something and have actions queued the moment it happens, such as plating rice as soon as it is cooked (`oc2_arm`). Tasks can be cancelled, or everything stopped (`oc2_stop`).
- The kitchen state rides along with every wake-up: time left and score, orders, where both chefs are, what they hold, and what is on each station. Usually only the changes; a full version with the map comes on a new level, at round start and at intervals. What you just did is included.
- Key events wake Coo: task results, watched conditions, fire, a pot about to burn, a caught ingredient, an order about to expire, round start and end, and Coo's chef idling too long.
- The chalkboard a campaign level opens with (title, text, and what the picture shows) reaches Coo with a screenshot.
- Coo can take a screenshot and read the full state with the map (`oc2_look`). Coo joins as player 2 automatically on the main menu, or on request (`oc2_join`).

### Before you install

The package does not work on its own. You need the game, BepInEx and the in-game plugin.

1. **Game**: install *Overcooked! 2* on Steam. The Steam build is a 32-bit Unity 2017.4 Mono player, so the next step needs the **x86** BepInEx.
2. **BepInEx 5**: download the 5.4.23.x `BepInEx_win_x86` build from [BepInEx's GitHub Releases](https://github.com/BepInEx/BepInEx/releases) and extract it into the game directory, next to `Overcooked2.exe`. Start the game once. `BepInEx/LogOutput.log` appears when BepInEx works.
3. **Build the plugin**: its source is in [`plugin/`](https://github.com/Phantivia/cortico-world-overcooked2/tree/main/plugin). The npm package ships the source, not a built DLL. You need the [.NET SDK](https://dotnet.microsoft.com/download). The build references the game's own assemblies and BepInEx, so first set `GameDir` in `plugin/Overcooked2Plugin.csproj` to your game directory (the one with BepInEx installed), then run in the repo:
   ```sh
   dotnet build plugin -c Release -o dist/plugin
   ```
   The repo's `pnpm build:plugin` runs the same command (through `scripts/build-plugin.sh`, which needs sh; set the `DOTNET` environment variable to your dotnet, since the default is the author's path). The output is `dist/plugin/CorticoOvercooked2.dll`.
4. **Install the plugin**: copy `CorticoOvercooked2.dll` to `<game>/BepInEx/plugins/`. Start the game from Steam as usual. When `BepInEx/LogOutput.log` shows `listening on 127.0.0.1:47640`, and `patched; focus gates: 4` once the title screen is up, the plugin is running. The port is `Port` in `BepInEx/config/ai.cortico.overcooked2.cfg` and must match `worlds.overcooked2.port`.
5. **(Optional) Voice**: to talk to Coo while playing, add a speech recognition World (such as `cortico-world-asr`). What it hears reaches Coo as `[语音]`. The game works without it.

The plugin never writes to the game's files or save data (the levels you play are saved by the game as usual). Deleting `winhttp.dll`, `doorstop_config.ini` and `BepInEx/` from the game directory restores the unmodified game.

### Install

Search for `cortico-world-overcooked2` on the extensions page of Cortico or Coopanion, install it, restart, and enable it in the World overview.

From the command line: run `corepack pnpm add cortico-world-overcooked2` in the extensions directory, then set `worlds.overcooked2.enabled` to `true` in the config.

### Usage

1. Set `partnerName` to what Coo should call you (the same name your speech recognition World uses for you).
2. Start the game from Steam as usual and press A or Space on the title screen. You are player 1 and drive all menus.
3. On the main menu, Coo's pad joins as player 2 automatically. The game accepts new local players only on the main menu, so a later join needs a trip back there. When the 游戏插件 (game plugin) and 本地玩家 (local player) lamps on the World page are both online, Coo is connected and in; the 关卡 (level) badge shows the current level.
4. Pick a level as usual. Each of you controls one chef. Agree on who does what at the start.

Coo's pad works while the game window is in the background. Your keyboard and pads work only while the game window has focus, as in the unmodified game.

### Configuration

| Key | Default | Meaning |
|---|---|---|
| `port` | `47640` | Plugin port; matches `Port` in the game's `ai.cortico.overcooked2.cfg` |
| `partnerName` | `队友` | What Coo calls you in events and kitchen descriptions |
| `botGameName` | empty | Name the game shows for Coo's player; empty keeps the game's |
| `partnerGameName` | empty | Name the game shows for player 1 (you); empty keeps the game's |
| `botFirstColour` | `true` | Coo gets the blue chef and you the red one; off follows join order |
| `autoJoin` | `true` | Join automatically when the game is on the main menu |
| `idleNudgeSec` | `10` | Nudge Coo after its task queue has been empty this many seconds in a round; 0 turns it off |
| `orderWarnSec` | `20` | Warn once when an order has this many seconds left |
| `endTurnOnDo` | `true` | End the turn once `oc2_do` is queued, saving one model call |

All keys live under `worlds.overcooked2`. The rest are in [`src/config.ts`](https://github.com/Phantivia/cortico-world-overcooked2/blob/main/src/config.ts).

### Limits and FAQ

- Verified only with the Windows Steam build.
- Local co-op only: Coo is the second local player on the same PC.
- The kitchen state goes to the model with every wake-up, and wake-ups are frequent during a round, so token use is high.
- Terminals that need the stick held the whole time (such as Space 6-5) are refused; leave piloting to you.
- Plugin internals, tool details and the protocol: [docs/internals.md](https://github.com/Phantivia/cortico-world-overcooked2/blob/main/docs/internals.md), [docs/protocol.md](https://github.com/Phantivia/cortico-world-overcooked2/blob/main/docs/protocol.md).

## 开发 · Development

```sh
corepack pnpm install
corepack pnpm typecheck
corepack pnpm test
dotnet build plugin -c Release -o dist/plugin   # the plugin; needs the .NET SDK and GameDir
```

`tests/fixtures/` holds a state frame and events recorded in level 1-3.

## 许可 · License

MIT
