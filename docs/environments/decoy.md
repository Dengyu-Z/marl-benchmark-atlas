# DECOY (CS:GO)

[Environment index](../environment-index.md) · [中文入口](../../README.zh-CN.md)

Two teams play a Counter-Strike: Global Offensive round through waypoint-level movement only. / 只用路径点级别的移动决策来进行 CS:GO 回合的双队对抗环境。

## 先看懂这个环境

| 你要知道什么 | 直观解释 |
| --- | --- |
| 智能体是谁 | 进攻方（T）和防守方（CT）的队员，每队人数可配置 |
| 要完成什么 | 进攻方要安放炸弹或消灭对手，防守方要阻止安放、拆除炸弹或拖到时间结束。 |
| 每一步做什么 | 从当前路径点向八个方向之一移动，或停在原地。 |
| 动作到底是哪类 | 离散，共 9 个动作；info["action_mask"] 标出当前路径点的合法方向。 |
| 奖励何时出现 | 默认包含回合胜负、击杀与阵亡、伤害、安放与拆除炸弹以及很小的时间惩罚；朝目标前进的塑形项默认关闭。 |
| 可先比较的算法 | 官方代码自带 IPPO（队内共享参数、动作掩码）。这是双队对抗任务，合作类算法要先固定对手策略或使用自博弈。 |

适用范围：DECOY 官方代码，de_dust2 地图；射击和伤害由在职业比赛数据上训练的模型决定，智能体不控制瞄准。

这里的算法名称表示**可检查的候选接口**，不是性能排名，也不代表已经跑通。动作类型只是第一道筛选；继续看[算法适配指南](../algorithm-fit.zh-CN.md)。

## Implementation and evidence

| Field | This entry |
| --- | --- |
| Resource type | online |
| Actions | discrete |
| Implementations | Panda3D + DECOY |
| Observations | own position and health, bomb position and status, teammate positions and healths |
| Reward | configurable team and individual terms |
| Evidence | Literature checked · 2027-01-01 |
| Runtime | Not run in this repository |

Checked against upstream commit `78f0b96`:

- **API:** PettingZoo AEC. Agents act asynchronously: a new decision is requested when an agent reaches its waypoint, so `agent_selection` follows the engine's queue (README, "Using the environment"; paper, "Waypoint Discretization").
- **Actions:** `Discrete(9)`, eight directions on the waypoint graph plus stop, with an `int8` mask in `info["action_mask"]`.
- **Observations:** a `Box` of `12 + 4 * (num_team_agents - 1)` floats. Opponent state is not part of the vector.
- **Default reward terms:** win/lose ±1.0, kill/death ±0.5, damage dealt +0.01 and taken -0.005 per HP, bomb plant or defuse +0.3, time penalty -0.001 per decision (`env/rewards.py`).
- **Termination:** an agent terminates when its health reaches zero or the round ends. A round ends by elimination, bomb detonation, defusal or a 115-second time limit. A plant resets the clock to 40 seconds. `truncations` stay `False` (`env/config.py`, `env/game_engine.py`, `env/csgo_environment.py`).

## What changes comparability

Team size, RewardConfig and opponent policy all change the task. The default config leaves objective_progress at 0, while the bundled IPPO baseline turns it on. The paper lists view direction among the actions, and the released environment exposes Discrete(9) movement plus stop, so cite the code commit together with the paper.

## What to measure

Report team win rate with the win reason (elimination, bomb detonated, bomb defused or timeout), team size and the opponent. Upstream reports that random 2v2 play ends in a CT timeout win in all 12 measured episodes, which makes T win rate against a fixed random CT a readable first signal.

## Getting started

Download the de_dust2 map with the upstream script, then start at 2v2 with the README loop and sample actions from info['action_mask']. Panda3D allows one environment per process, so parallel rollouts need subprocesses.

Hardware costs are not measured here. The paper reports 966 ticks per second at 5v5 (section "Simulation Speed"), which is a paper-reported value. A recipe or upstream link does not establish a successful installation or baseline reproduction. See [verification levels](../verification.md).

## Primary sources / 官方入口

- [Official DECOY](https://github.com/HATS-ICT/decoy)
- [Paper (WSC 2025)](https://arxiv.org/abs/2509.06355)

Tags: `competitive`, `combat`, `navigation`, `long-horizon`
