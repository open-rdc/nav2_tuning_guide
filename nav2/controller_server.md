# controller_server（ローカルプランナー）のパラメータ

`controller_server` は、グローバルパスに沿って走るための速度指令（`cmd_vel`）を計算するノードです。ROS 1 の `move_base` でいうローカルプランナーにあたります。

Nav2 では、ローカルプランナーをプラグインとして選べます。DWB のほかに、Regulated Pure Pursuit や MPPI などがあります。ここでは **DWB**（`dwb_core::DWBLocalPlanner`）を使うことを前提に説明します。他のプランナーを使う場合は、`FollowPath` の中のパラメータが変わります。

## パラメータの説明（[参考：Controller Server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/controller_server/)、[参考：DWB](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/controller_plugins/dwb_controller/)）

*default* は ROS 2 Humble のソースコードの初期値です。初期値のままでは走れないものは、Nav2 付属の `nav2_params.yaml`（Humble 版）の値を *サンプル* として併記します。

### controller_server 全体
#### `controller_frequency`
- **意味**: 速度指令を計算する周波数(Hz) *(default: 20.0)*
#### `failure_tolerance`
- **意味**: 有効な速度指令を計算できない状態を、何秒まで許すか(s) *(default: 0.0, サンプル: 0.3)*

### progress_checker（スタック判定）
#### `required_movement_radius`
- **意味**: 「進んでいる」とみなすために必要な移動距離(m) *(default: 0.5)*
#### `movement_time_allowance`
- **意味**: 上の距離を進むまでに許す時間(s) *(default: 10.0)*

### goal_checker（ゴール到達判定）
#### `xy_goal_tolerance`
- **意味**: ゴールに到達したとみなす、距離の許容誤差(m) *(default: 0.25)*
#### `yaw_goal_tolerance`
- **意味**: ゴールに到達したとみなす、向きの許容誤差(rad) *(default: 0.25)*
#### `stateful`
- **意味**: 一度距離の条件を満たしたら、その後は向きだけを判定するかどうか *(default: true)*

### FollowPath（DWB）
#### `max_vel_x` / `min_vel_x`
- **意味**: 前後方向の最大/最小速度(m/s) *(default: 0.0, サンプル: 0.26 / 0.0)*
#### `max_speed_xy`
- **意味**: 並進速度の大きさの上限(m/s) *(default: 0.0, サンプル: 0.26)*
#### `max_vel_theta`
- **意味**: 最大回転速度(rad/s) *(default: 0.0, サンプル: 1.0)*
#### `acc_lim_x` / `decel_lim_x`
- **意味**: 前後方向の最大加速度/減速度(m/s^2)。減速度は負の値で書く *(default: 0.0, サンプル: 2.5 / -2.5)*
#### `acc_lim_theta` / `decel_lim_theta`
- **意味**: 回転方向の最大加速度/減速度(rad/s^2)。減速度は負の値で書く *(default: 0.0, サンプル: 3.2 / -3.2)*
#### `sim_time`
- **意味**: 軌道を何秒先までシミュレーションするか(s) *(default: 1.7)*
#### `vx_samples` / `vtheta_samples`
- **意味**: 前後速度/回転速度の候補をいくつ試すか *(default: 20 / 20)*
#### `critics`
- **意味**: 軌道の候補を採点する評価関数（Critic）のリスト
#### `<Critic名>.scale`
- **意味**: 各 Critic の重み *(default: 1.0)*

| Critic | 何を評価するか | サンプルの重み |
| :--- | :--- | :--- |
| `PathDist` | グローバルパスに近いか | 32.0 |
| `PathAlign` | グローバルパスに向きが沿っているか | 32.0 |
| `GoalDist` | ローカルの目標に近いか | 24.0 |
| `GoalAlign` | ローカルの目標の方を向いているか | 24.0 |
| `BaseObstacle` | コストの高い場所を避けているか | 0.02 |
| `RotateToGoal` | ゴール付近で、止まってから向きを合わせるか | 32.0 |
| `Oscillation` | 前後・左右の往復を繰り返していないか | （指定なし） |

---

## パラメータ調整/設定

次の順に調整するのがお勧めです。一度に変えるのは1つだけにして、同じコースで比べてください。

1. 速度・加速度を機体に合わせる
2. `critics` と重みで、パスへの追従と障害物回避のバランスを決める
3. `goal_checker` で、止まり方を決める

### 1. 速度・加速度
- `max_vel_x`, `max_speed_xy`, `max_vel_theta`  
初期値は 0 なので、**必ず yaml に書いてください。** `max_vel_x` だけを上げても、`max_speed_xy` が小さいままだと速くなりません。2つを一緒に変えます。

- `acc_lim_x`, `decel_lim_x`, `acc_lim_theta`, `decel_lim_theta`  
実機が出せる値に合わせます。実機より大きくすると、計算どおりに動けず、パスから外れやすくなります。

- `sim_time`  
大きくすると先まで見て滑らかに動きますが、計算量が増えます。また、狭い場所では先の軌道が障害物に当たり、選べる軌道が減ります。小さくすると細かく動けますが、障害物への反応が遅れます。
シミュレータで `sim_time` だけを変えたときのローカルパス（青い線）です。緑の四角がロボットです。値を大きくするほど、先まで軌道を予測しています。

| 0.5 | 1.7（default） | 3.0 |
| :---: | :---: | :---: |
| <img src="images/sim_time_0.5.png" width="250"> | <img src="images/sim_time_1.7.png" width="250"> | <img src="images/sim_time_3.0.png" width="250"> |

### 2. critics と重み
**どの Critic を使うかで、ロボットの挙動が決まります。** Critic はプラグインなので、`critics` のリストに名前を書けば追加でき、消せば外せます。まず上の表の7つで走らせ、足りない動きに合わせて重みや組み合わせを変えてください。

DWB には、ほかにも次の Critic が用意されています。

| Critic | 何を評価するか |
| :--- | :--- |
| `ObstacleFootprint` | `footprint` の形で、障害物に当たらないかを見る。`BaseObstacle` はロボットの中心のコストだけを見る |
| `PreferForward` | 後退や、大きな旋回を避ける |
| `Twirling` | 余計な回転を避ける |

```yaml
critics: ["RotateToGoal", "Oscillation", "BaseObstacle", "GoalAlign", "PathAlign", "PathDist", "GoalDist", "PreferForward"]
PreferForward.scale: 5.0   # 追加した Critic の重みも書く（値は例）
```

用意されたものだけでなく、`dwb_core::TrajectoryCritic` を継承して自作した Critic や、他のパッケージの Critic を読み込むこともできます。

重みの調整の例です。

| 実機での様子 | 試すこと |
| :--- | :--- |
| グローバルパスから外れる | `PathDist.scale`, `PathAlign.scale` を上げる |
| パスにこだわり、障害物を避けない | `PathDist.scale`, `PathAlign.scale` を下げる |
| 障害物に近づきすぎる | `BaseObstacle.scale` を少しずつ上げる（例: 0.02 → 0.04） |
| 細い道に入りたがらない | `BaseObstacle.scale` を下げる |

ただし、障害物の避け方はコストマップの影響も大きく受けます。重みを大きく変える前に、[costmap.md](costmap.md) の `inflation_radius` を確認してください。

- ❗ ロボットがカクカク動く  
実機では、調整が足りないと動きがカクカクすることがありました。次の順に確認してください。
  1. ターミナルに `Control loop missed its desired rate` が出ていないか。出ていれば計算が間に合っていないので、`controller_frequency`、`vx_samples`、`vtheta_samples`、`sim_time` のどれかを下げます。
  2. `velocity_smoother` の加速度と、`acc_lim_x`、`acc_lim_theta` がそろっているか（[smoother.md](smoother.md)）。
  3. 加速度の設定が、実機に対して大きすぎないか。

### 3. goal_checker
- `xy_goal_tolerance`, `yaw_goal_tolerance`  
waypoint を通過点として走るだけなら、大きめにすると止まらずに進めます。
**つくばチャレンジの一時停止のように、決まった場所で止まりたい場合は、`xy_goal_tolerance` を小さくしてください。**
  - ❗ 何が問題か？  
  たとえば `2.0` にすると、waypoint の 2 m 手前でも「到達した」と判定されます。最後の waypoint ならそこで止まり、途中の waypoint なら次へ進みます。
  - 調整の手順  
  `0.5` 程度から始め、停止位置を測りながら小さくします。小さくしすぎると、自己位置推定の誤差で到達と判定されず、ゴール付近で動き続けることがあります。
  - `FollowPath` の中にも同じ名前の `xy_goal_tolerance` がありますが、こちらは `RotateToGoal` が使う別の値です。到達判定を変えるときは `goal_checker` 側を変更します。  
シミュレータで、どちらも「到達した（reached）」と判定された位置です。`2.0` では、ゴールまでのパスがまだ前に残っている位置で止まっています。

| 2.0 | 0.5 |
| :---: | :---: |
| <img src="images/goal_tolerance_2.0.png" width="350"> | <img src="images/goal_tolerance_0.5.png" width="350"> |

### 4. progress_checker
- `required_movement_radius`, `movement_time_allowance`  
`movement_time_allowance` の間に `required_movement_radius` 以上進まないと、スタックと判定されます。人が通り過ぎるのを待つような場面で失敗と判定される場合は、`movement_time_allowance` を大きくします。

---

他の調整↓
- [costmap のパラメータ](costmap.md)
- [planner_server のパラメータ](planner_server.md)
- [smoother のパラメータ](smoother.md)
- [警告・エラーの対処](nav2_roswarn.md)
- [behavior_server のパラメータ](behavior_server.md)
