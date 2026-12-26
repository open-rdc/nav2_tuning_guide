# nav2_tuning_guide

ロボットのナビゲーションを調整するためのドキュメント。以下の一部ファイル名およびコマンドは、[orne-box](https://github.com/open-rdc/orne-box)のROS 2環境を基準にしています。

## 目次

* [パッケージ別パラメータ調整](#パッケージ別パラメータ調整)
  * [icart（オドメトリ調整）](#icart-オドメトリ調整)
  * [emcl2_ros2（自己位置推定）](#emcl2_ros2-自己位置推定)
  * [Nav2（経路計画・ナビゲーション）](#nav2-経路計画ナビゲーション)
* [地図作成](#地図作成)

---

## パッケージ別パラメータ調整

### icart（オドメトリ調整）

まずオドメトリの調整を。

* [icart_1.md](icart/icart_1.md): オドメトリ調整の手順

### emcl2_ros2（自己位置推定）

rosbagを活用してパラメータを調整します。

* [README.md](emcl2_ros2/README.md): emcl2_ros2の基本設定
* [emcl2_1.md](emcl2_ros2/emcl2_1.md): 主要パラメータの調整
* [emcl2_2.md](emcl2_ros2/emcl2_2.md): その他パラメータの調整

### Nav2（経路計画・ナビゲーション）

まず [nav2/README.md](nav2/README.md) で、調整の順番と合格の目安を確認してください。

* [costmap.md](nav2/costmap.md): コストマップ（local / global）のパラメータ調整
* [planner_server.md](nav2/planner_server.md): グローバルプランナーのパラメータ調整
* [controller_server.md](nav2/controller_server.md): ローカルプランナーのパラメータ調整
* [velocity_smoother.md](nav2/velocity_smoother.md): 速度の平滑化のパラメータ調整
* [smoother_server.md](nav2/smoother_server.md): パスの平滑化のパラメータ調整
* [behavior_server.md](nav2/behavior_server.md): リカバリ動作のパラメータ調整
* [bt_navigator.md](nav2/bt_navigator.md): ナビゲーション全体の流れ（Behavior Tree）の調整
* [waypoint_follower.md](nav2/waypoint_follower.md): waypoint 走行のパラメータ調整
* [nav2_roswarn.md](nav2/nav2_roswarn.md): 警告・エラーが出たときの問題と対処法

---

## 地図作成

地図作成の手順とパラメータ。

* [map_1.md](map/map_1.md): 地図作成方法に関して
* [slam_toolbox.md](map/slam_toolbox.md): slam_toolboxでの地図作成方法
