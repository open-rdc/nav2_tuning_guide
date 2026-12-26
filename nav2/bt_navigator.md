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

## パラメータ調整/設定

- `RateController` の `hz`（BT の中）  
グローバルパスを引き直す周期です。大きくすると、道がふさがったときに早く別の道へ切り替わります。その反面、**一瞬だけ映った障害物にも反応し、経路が頻繁に変わります。**  
坂道などを誤って障害物と判断し、別ルートに進んでしまう場合は、先に [costmap.md](costmap.md) で誤検出を減らしてください。それでも残るときに、`1.0` → `0.5` のように下げて比べます。

- `number_of_retries`（一番外側の `RecoveryNode`）  
復帰をやり直す回数です。人が多く、途中で失敗して終わってしまう場合は増やします。

- `default_nav_to_pose_bt_xml`, `default_nav_through_poses_bt_xml`  
  - ❗ `/home/ユーザー名/...` のような絶対パスを書くと、別の PC で動きません。launch ファイルで `get_package_share_directory()` を使って渡してください。
  - ❗ launch から渡した値が、yaml の値を上書きすることがあります。どのファイルが使われているかは、次のコマンドで確認できます。

```bash
ros2 param get /bt_navigator default_nav_to_pose_bt_xml
```

- `always_reload_bt_xml`  
BT を調整している間は `true` にすると、再起動せずに変更を試せます。本番では `false` に戻します。

- `plugin_lib_names`  
BT に新しいノードを足したときは、ここにも追加します。足りないと、BT を読み込むときにエラーになります。

### 調整の手順
1. 標準の BT で走らせ、止まった場面を記録する。
2. 止まった原因を分ける。

| 原因 | 変えるところ |
| :--- | :--- |
| 経路が引けない | [planner_server.md](planner_server.md)、[costmap.md](costmap.md) |
| 経路はあるが進めない | [controller_server.md](controller_server.md) |
| 復帰動作が環境に合わない | BT の復帰動作（[behavior_server.md](behavior_server.md)） |
| 復帰の途中で諦める | `number_of_retries` |

3. BT を変えるときも、1か所ずつにする。

### 合格の目安
- 障害物がない場所で、経路が何度も切り替わらない。
- 道がふさがったときに、待つか、別の道に切り替えるかが、意図どおりになる。

<!-- TODO(画像): 使っている BT を Groot で開いた図 -->

---

他の調整↓
- [behavior_server のパラメータ](behavior_server.md)
- [waypoint_follower のパラメータ](waypoint_follower.md)
