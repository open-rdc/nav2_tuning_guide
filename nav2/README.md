# Nav2 のパラメータ調整

Nav2 は、地図・自己位置・センサ情報をもとに、経路計画、経路追従、障害物回避、waypoint 走行を行うナビゲーションフレームワークです。ROS 1 の `move_base` にあたりますが、役割ごとにノードが分かれています。

ここでの説明は **ROS 2 Humble** が前提です。Nav2 は日々更新されているので、他のバージョンではパラメータ名や初期値が違うことがあります。各ページの参考リンク先は最新版（Rolling）の公式資料なので、初期値などは本ガイドの *default* と違う場合があります。状況や目的に合わせて、新しいノードやパラメータを採用することも大切です。

## 目次
- [costmap.md](costmap.md): コストマップのパラメータ
- [planner_server.md](planner_server.md): グローバルプランナーのパラメータ
- [controller_server.md](controller_server.md): ローカルプランナーのパラメータ
- [smoother.md](smoother.md): パスと速度を滑らかにするパラメータ
- [behavior_server.md](behavior_server.md): リカバリ動作の紹介
- [bt_navigator.md](bt_navigator.md): ナビゲーション全体の流れ
- [waypoint_follower.md](waypoint_follower.md): waypoint 走行のパラメータ
- [nav2_roswarn.md](nav2_roswarn.md): 警告・エラーが出たときの対処

## 症状から探す

| 実機での様子 | 最初に見るところ |
| :--- | :--- |
| 細い道を避けて遠回りする | [costmap.md](costmap.md) の `inflation_radius`（global） |
| 障害物が載らない | [costmap.md](costmap.md) の `min_obstacle_height` / `max_obstacle_height` |
| 人がいなくなっても障害物が残る | [costmap.md](costmap.md) の `clearing`, `raytrace_max_range` |
| カクカク動く | [smoother.md](smoother.md)、[controller_server.md](controller_server.md) |
| waypoint の手前で到達扱いになる | [controller_server.md](controller_server.md) の `xy_goal_tolerance` |
| 止まったまま動かない | [nav2_roswarn.md](nav2_roswarn.md)、[behavior_server.md](behavior_server.md) |
| 起動しても Nav2 が動き出さない | [nav2_roswarn.md](nav2_roswarn.md) |
