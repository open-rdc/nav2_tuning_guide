# smoother_server（パスの平滑化）のパラメータ

`smoother_server` は、グローバルパスの角を滑らかにするノードです。名前が似ていますが、[velocity_smoother](velocity_smoother.md) は**速度**、こちらは**パス**を滑らかにします。

## パラメータの説明（[参考：Smoother Server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_smoother_server/)、[参考：Simple Smoother](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/smoother_plugins/configuring_simple_smoother/)）

*default* は ROS 2 Humble のソースコードの初期値です。以下は `simple_smoother` の下に書きます。

#### `w_smooth`
- **意味**: パスを滑らかにする重み *(default: 0.3)*
#### `w_data`
- **意味**: 元のパスの形を保つ重み *(default: 0.2)*
#### `do_refinement`
- **意味**: 平滑化を繰り返して、さらに滑らかにするかどうか *(default: true)*
#### `max_its`
- **意味**: 計算の最大繰り返し回数 *(default: 1000)*
#### `tolerance`
- **意味**: 計算を終える変化量の基準 *(default: 1.0e-10)*

---

## パラメータ調整/設定

- ❗ 起動しただけでは、パスは滑らかになりません  
Behavior Tree に `SmoothPath` が入っていないと、`smoother_server` は呼び出されません。Humble 標準の `navigate_to_pose_w_replanning_and_recovery.xml` にも入っていません。使う場合は、`ComputePathToPose` の後に追加します。

```xml
<Sequence name="ComputeAndSmoothPath">
  <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
  <SmoothPath unsmoothed_path="{path}" smoothed_path="{path}" smoother_id="simple_smoother"/>
</Sequence>
```

  `plugin_lib_names` を yaml に書いている場合は、`nav2_smooth_path_action_bt_node` も追加してください。

- ❗ 使わない場合は、launch の2か所を直します  
実機で一度 `smoother_server` を外したところ、外さない方がよいという結果になりました。ただし、原因は記録できていません。  
考えられる原因の1つは、`lifecycle_manager` の `node_names` に名前が残っていたことです。この場合、存在しないノードを待ち続け、Nav2 が起動しません。外すときは、ノードの起動と `node_names` の両方から消してください。
<!-- TODO(確認): SmoothPath あり/なしで同じコースを走らせ、結果を追記する -->

- `w_smooth`, `w_data`  
`w_smooth` を上げると滑らかになりますが、角の内側を通りやすくなります。壁に近づきすぎたら `w_data` を上げます。

### 調整の手順
1. `SmoothPath` を入れずに走らせ、曲がり角での動きを記録する。
2. `SmoothPath` を入れ、初期値のまま同じコースを走らせる。
3. 改善しなければ入れない。改善したが壁に寄るなら `w_data` を 0.1 ずつ上げる。

### 合格の目安
- 曲がり角でパスが壁に近づきすぎず、ロボットの向きの変化が滑らかになる。

<!-- TODO(画像): 同じ角での、平滑化の前後のグローバルパス（RViz、シミュレータでよい） -->

---

他の調整↓
- [planner_server のパラメータ](planner_server.md)
- [bt_navigator のパラメータ](bt_navigator.md)
