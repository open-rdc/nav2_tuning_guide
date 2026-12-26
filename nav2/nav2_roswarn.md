# 警告・エラーが出たときの対処

走行中に止まったり、動きがおかしくなったりしたら、まずターミナルを確認してください。文言は ROS 2 Humble のものです。

## 計算が間に合っていない
```
Control loop missed its desired rate of 20.0000Hz
Costmap2DROS: Map update loop missed its desired rate of 5.0000Hz... the loop actually took 0.3000 seconds
Planner loop missed its desired rate of 1.0000 Hz. Current loop rate is 0.8000 Hz
```

| 警告 | 影響 | 下げるもの |
| :--- | :--- | :--- |
| `Control loop` | 速度指令が遅れ、カクカクする | `controller_frequency`、`vx_samples`、`vtheta_samples`、`sim_time` |
| `Map update loop` | 障害物の反映が遅れる | `update_frequency`、`width` / `height`。または `resolution` を粗くする |
| `Planner loop` | 経路の引き直しが遅れる | global の `resolution` を粗くする、`use_astar: true` を試す |

### 値の決め方
かかった時間から、出せる周波数の上限を計算し、その8割程度にします。  
例: `actually took 0.3000 seconds` → 1 ÷ 0.3 ≒ 3.3 Hz → `2.5` 程度にする

たまに1回出るだけなら、問題ないことが多いです。続けて出るときに対処してください。`top` などで、他のプログラムが CPU を使っていないかも確認します。

## 進めない
```
Failed to make progress
```
決めた時間内に、決めた距離を進めませんでした。まず RViz で、障害物に囲まれていないか確認します。人を待っているだけなら、`movement_time_allowance` を大きくします（[controller_server.md](controller_server.md)）。

```
No valid trajectories out of 400!
```
ローカルプランナーの候補が、すべて使えないと判断されました。`FollowPath` の `debug_trajectory_details` を `true` にすると、原因になった Critic の名前と割合が続けて表示されます。

| 手がかり | 確認すること |
| :--- | :--- |
| `BaseObstacle` が多い | `footprint` が障害物と重なっていないか、local の `inflation_radius` が大きすぎないか |
| それ以外 | グローバルパスが local costmap の中を通っているか、自己位置がずれていないか |

```
Collision Ahead - Exiting Spin
Collision Ahead - Exiting DriveOnHeading
```
復帰動作の先に障害物があり、中止されました（[behavior_server.md](behavior_server.md)）。

## 経路が引けない
```
GridBased: failed to create plan with tolerance 0.50.
```
ゴールまでの道が見つかりませんでした。RViz の global costmap で、次の順に確認します。
1. 自己位置が、障害物の中に入っていないか。
2. ゴール（waypoint）が、障害物と重なっていないか。
3. 途中の道が、地図のゴミや膨らんだコストでふさがっていないか（[costmap.md](costmap.md)）。

## 起動しない
```
Waiting for service smoother_server/get_state...
```
`lifecycle_manager` が、起動していないノードを待っています。launch の `node_names` にある名前と、実際に起動しているノードが一致しているか確認してください。

```
Timed out waiting for transform from base_link to map to become available
```
自己位置推定が `map` からの座標変換を出していません。初期位置を与えたか、自己位置推定が動いているかを確認します。

## 警告が出ないのにおかしい
次の場合は、**警告もエラーも出ません。**
- パラメータ名の書き間違い、古いバージョンの名前（例: `recovery_plugins`）。
- 高さの範囲外で、障害物が捨てられている（[costmap.md](costmap.md)）。
- `xy_goal_tolerance` が大きく、手前で到達と判定されている（[controller_server.md](controller_server.md)）。

書いた値が使われているかは、`ros2 param get` で確認してください。ただし、ノードによっては、読まれない名前でも値が表示されます。パラメータ名は、使っているバージョンの資料でも確認してください。

<!-- TODO(画像): 実機で出た警告のターミナルのスクリーンショット -->
