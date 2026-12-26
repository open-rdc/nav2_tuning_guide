# Nav2 のパラメータ調整

Nav2 は、地図・自己位置・センサ情報をもとに、経路計画、経路追従、障害物回避、waypoint 走行を行うナビゲーションフレームワークです。ROS 1 の `move_base` にあたりますが、役割ごとにノードが分かれています。

ここでの説明は **ROS 2 Humble** が前提です。Nav2 は日々更新されているので、他のバージョンではパラメータ名や初期値が違うことがあります。各ページの参考リンク先は最新版（Rolling）の公式資料なので、初期値などは本ガイドの *default* と違う場合があります。状況や目的に合わせて、新しいノードやパラメータを採用することも大切です。

## move_base との対応

| ROS 1 (`move_base`) | Nav2 | ページ |
| :--- | :--- | :--- |
| costmap_2d | local_costmap / global_costmap | [costmap.md](costmap.md) |
| base_global_planner | planner_server | [planner_server.md](planner_server.md) |
| base_local_planner | controller_server | [controller_server.md](controller_server.md) |
| recovery_behaviors | behavior_server（動作）と bt_navigator（順番） | [behavior_server.md](behavior_server.md) |
| move_base 本体の流れ | bt_navigator | [bt_navigator.md](bt_navigator.md) |
| （なし） | smoother_server | [smoother_server.md](smoother_server.md) |
| （なし） | velocity_smoother | [velocity_smoother.md](velocity_smoother.md) |
| （なし） | waypoint_follower | [waypoint_follower.md](waypoint_follower.md) |

## 調整の順番

**前の段階ができてから、次に進んでください。** 土台がずれたまま後ろを調整しても、原因が分からなくなります。

| 順番 | やること | こうなれば次へ | ページ |
| :---: | :--- | :--- | :--- |
| 0 | オドメトリ、自己位置推定、地図を整える | 走らせても、RViz で LiDAR の点と地図の壁が重なり続ける | [icart](../icart/icart_1.md)、[emcl2](../emcl2_ros2/README.md)、[地図](../map/map_1.md) |
| 1 | `footprint` を合わせる | RViz の枠と実機の大きさが一致する | [costmap.md](costmap.md) |
| 2 | 障害物を正しく載せて、消す | 人が立つと載り、離れると消える | [costmap.md](costmap.md) |
| 3 | 通りたい道にパスを引かせる | 一番細い道の中央に、グローバルパスが通る | [costmap.md](costmap.md)、[planner_server.md](planner_server.md) |
| 4 | 速度・加速度を合わせる | 直線で、設定した最高速度まで滑らかに加速する | [velocity_smoother.md](velocity_smoother.md)、[controller_server.md](controller_server.md) |
| 5 | パスへの追従と回避を合わせる | 曲がり角でパスから大きく外れず、障害物に触れない | [controller_server.md](controller_server.md) |
| 6 | 止まる位置を合わせる | 止まりたい waypoint で、許容範囲内に止まる | [controller_server.md](controller_server.md)、[waypoint_follower.md](waypoint_follower.md) |
| 7 | 止まったときの復帰を決める | 道をふさいだ人がどいたら、自分で走り出す | [behavior_server.md](behavior_server.md)、[bt_navigator.md](bt_navigator.md) |

### 調整の進め方
1. 変える前に、同じコースを走らせて rosbag を取る。
2. **パラメータを1つだけ**変える。
3. 同じコースを同じ条件で、できれば3回走らせる。
4. 良くなったかを、上の表の「こうなれば次へ」と比べて判断する。
5. 変えた値と結果を記録する。悪くなったら元に戻す。

| 日付 | コース | パラメータ | 変更前 → 変更後 | 結果 |
| :--- | :--- | :--- | :--- | :--- |
| （例） | 細い道 | global `inflation_radius` | 1.2 → 0.9 | 遠回りせず通れた（3/3回） |

パラメータが実際に反映されたかは、起動後に確認できます。
```bash
ros2 param get /controller_server FollowPath.max_vel_x
ros2 param get /local_costmap/local_costmap inflation_layer.inflation_radius
```

## 症状から探す

| 実機での様子 | 最初に見るところ |
| :--- | :--- |
| 細い道を避けて遠回りする | [costmap.md](costmap.md) の `inflation_radius`（global） |
| 障害物が載らない | [costmap.md](costmap.md) の `min_obstacle_height` / `max_obstacle_height` |
| 人がいなくなっても障害物が残る | [costmap.md](costmap.md) の `clearing`, `raytrace_max_range` |
| カクカク動く | [velocity_smoother.md](velocity_smoother.md)、[controller_server.md](controller_server.md) |
| waypoint の手前で到達扱いになる | [controller_server.md](controller_server.md) の `xy_goal_tolerance` |
| 止まったまま動かない | [nav2_roswarn.md](nav2_roswarn.md)、[behavior_server.md](behavior_server.md) |
| 起動しても Nav2 が動き出さない | [nav2_roswarn.md](nav2_roswarn.md) |

## 目次
- [costmap.md](costmap.md): コストマップのパラメータ
- [planner_server.md](planner_server.md): グローバルプランナーのパラメータ
- [controller_server.md](controller_server.md): ローカルプランナーのパラメータ
- [velocity_smoother.md](velocity_smoother.md): 速度指令を滑らかにするパラメータ
- [smoother_server.md](smoother_server.md): パスを滑らかにするパラメータ
- [behavior_server.md](behavior_server.md): リカバリ動作のパラメータ
- [bt_navigator.md](bt_navigator.md): ナビゲーション全体の流れ
- [waypoint_follower.md](waypoint_follower.md): waypoint 走行のパラメータ
- [nav2_roswarn.md](nav2_roswarn.md): 警告・エラーが出たときの対処
