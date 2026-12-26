# bt_navigator（ナビゲーション全体の流れ）のパラメータ

`bt_navigator` は、「経路を引く → 走る → 失敗したら復帰する」という全体の流れを管理するノードです。流れは **Behavior Tree（BT）** という XML ファイルに書きます。

## パラメータの説明（[参考：BT Navigator](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_bt_navigator/)）

*default* は ROS 2 Humble のソースコードの初期値です。

#### `default_nav_to_pose_bt_xml`
- **意味**: 1つのゴールへ走るときに使う BT のファイル *(default: Nav2 付属の XML)*
#### `default_nav_through_poses_bt_xml`
- **意味**: 複数の点を通って走るときに使う BT のファイル *(default: Nav2 付属の XML)*
#### `always_reload_bt_xml`
- **意味**: ゴールを受け取るたびに XML を読み直すかどうか *(default: false)*
#### `bt_loop_duration`
- **意味**: BT を評価する周期(ms) *(default: 10)*
#### `default_server_timeout`
- **意味**: 各サーバーの応答を待つ時間(ms) *(default: 20)*
#### `plugin_lib_names`
- **意味**: BT で使うノードのライブラリ名 *(default: Nav2 標準のもの一式)*

---

## BT の読み方

```xml
<RecoveryNode number_of_retries="6">            <!-- 失敗したら復帰し、6回までやり直す -->
  <PipelineSequence>
    <RateController hz="1.0">                   <!-- 1秒に1回、経路を引き直す -->
      <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
    </RateController>
    <FollowPath path="{path}" controller_id="FollowPath"/>   <!-- 経路に沿って走る -->
  </PipelineSequence>
  <ReactiveFallback>
    <GoalUpdated/>                              <!-- 新しいゴールが来たら復帰をやめる -->
    <Wait wait_duration="5"/>                   <!-- 復帰動作 -->
  </ReactiveFallback>
</RecoveryNode>
```
説明のために簡略化しています。実際には、標準の XML をコピーして変更してください。

---

## BT の例（orne-box の2つのブランチ）

同じ orne-box でも、目的によって BT が違います。右は、先輩がつくばチャレンジで使ったものです。`humble-devel` にも同じ BT が入っています。

| | `humble/tsudanuma0925_sakai` | `humble/tsukuba2026` |
| :--- | :--- | :--- |
| ファイル | `navigate_w_replanning_and_recovery.xml` | `navigate_to_pose_w_replanning_and_recovery.xml` |
| 経路の引き直し | 1秒に1回（`hz="1.0"`） | 1秒に2回（`hz="2.0"`） |
| パスの平滑化 | なし | あり（`SmoothPath`） |
| 走行に失敗したとき | local costmap を消して1回やり直してから、復帰動作へ | すぐに復帰動作へ |
| 復帰動作 | コストマップを消す → 5秒待つ | コストマップを消す → 5秒待つ → 0.30 m 後退 |
| 復帰の回数 | 6回まで | 999999回（実質無制限） |

`humble/tsukuba2026` の後退には、決められた範囲の中では後退しないという条件も付いています。これは標準の Nav2 にはない、自作の BT ノードです。

## こうしたいときは、こう変える

使う BT のファイルは、`play_waypoints_nav.launch.py` の `bt_file_name` で選びます。

- **道がふさがったとき、早く別の道に切り替えたい**  
`RateController` の `hz` を大きくします。その分 CPU 負荷が増え、一瞬映った障害物でも経路が変わりやすくなります。経路が頻繁に変わって困るときは、逆に小さくします。

```xml
<RateController hz="2.0">
```

- **途中で諦めずに、走り続けてほしい**  
一番外側の `RecoveryNode` の回数を増やします。

```xml
<RecoveryNode number_of_retries="999999" name="NavigateRecovery">
```

- **待っても進めないとき、後退してほしい**  
復帰動作の最後に `BackUp` を足します。`ForceSuccess` で囲むと、後ろに障害物があって下がれなくても、走行をやり直します。

```xml
<Sequence name="RecoveryActions">
  <ClearEntireCostmap name="ClearLocalCostmap-Subtree" service_name="local_costmap/clear_entirely_local_costmap"/>
  <ClearEntireCostmap name="ClearGlobalCostmap-Subtree" service_name="global_costmap/clear_entirely_global_costmap"/>
  <Wait wait_duration="5"/>
  <ForceSuccess>
    <BackUp backup_dist="0.30" backup_speed="0.05"/>
  </ForceSuccess>
</Sequence>
```

- **パスを滑らかにしたい**  
`ComputePathToPose` の後に `SmoothPath` を足します（[smoother.md](smoother.md)）。

- **問題がないのに、復帰動作に入ってしまう**  
PC の負荷が高く、サーバーの応答が間に合っていないことがあります。`humble/tsukuba2026` では、`default_server_timeout` を `20` から `200` に増やして対処しています。

### 変更するときの注意
- BT に新しいノードを足したら、yaml の `plugin_lib_names` にも追加します。足りないと、BT を読み込めずエラーになります。
- `/home/ユーザー名/...` のような絶対パスを書くと、別の PC で動きません。launch から `get_package_share_directory()` を使って渡してください。

<!-- TODO(画像): 2つの BT を Groot で開いて並べた図 -->

---

他の調整↓
- [behavior_server の紹介](behavior_server.md)
- [smoother のパラメータ](smoother.md)
- [waypoint_follower のパラメータ](waypoint_follower.md)
