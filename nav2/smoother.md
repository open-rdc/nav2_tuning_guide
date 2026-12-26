# smoother（平滑化）のパラメータ

Nav2 には、名前の似た平滑化のノードが2つあります。滑らかにするものが違います。

| | ノード | 滑らかにするもの | 働く場所 |
| :---: | :--- | :--- | :--- |
| 1 | `smoother_server` | **パス**（グローバルパスの角） | プランナーの後 |
| 2 | `velocity_smoother` | **速度**（急発進・急停止） | ローカルプランナーの後 |

```text
planner_server → 1. smoother_server → controller_server → 2. velocity_smoother → ロボット
```

*default* は ROS 2 Humble のソースコードの初期値です。

---

## 1. smoother_server（パスの平滑化）

### パラメータの説明（[参考：Smoother Server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_smoother_server/)、[参考：Simple Smoother](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/smoother_plugins/configuring_simple_smoother/)）
以下は `simple_smoother` の下に書きます。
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

### パラメータ調整/設定
基本的にデフォルト値で問題ありません。それよりも、**実際に使われる設定になっているか**を確認してください。

- ❗ ノードを起動しただけでは、パスは滑らかになりません  
Behavior Tree に `SmoothPath` を書いて、初めて呼び出されます。`ComputePathToPose` の後に追加します。

```xml
<Sequence name="PlanAndSmooth">
  <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
  <SmoothPath unsmoothed_path="{path}" smoothed_path="{path}"/>
</Sequence>
```

  yaml に `plugin_lib_names` を書いている場合は、`nav2_smooth_path_action_bt_node` も追加します。

- ❗ 外すときは、launch の `node_names` からも消します  
`lifecycle_manager` の `node_names` に名前が残っていると、存在しないノードを待ち続けて Nav2 が起動しません。

<!-- TODO(画像): 同じ角での、平滑化の前後のグローバルパス（RViz、シミュレータでよい） -->

---

## 2. velocity_smoother（速度の平滑化）

### パラメータの説明（[参考：Velocity Smoother](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_velocity_smoother/)）
配列は `[前後, 左右, 回転]` の順です。
#### `max_velocity` / `min_velocity`
- **意味**: 速度の上限/下限(m/s, rad/s) *(default: [0.5, 0.0, 2.5] / [-0.5, 0.0, -2.5])*
#### `max_accel`
- **意味**: 加速度の上限(m/s^2, rad/s^2) *(default: [2.5, 0.0, 3.2])*
#### `max_decel`
- **意味**: 減速度の上限。負の値で書く *(default: [-2.5, 0.0, -3.2])*
#### `smoothing_frequency`
- **意味**: 速度を出力する周波数(Hz) *(default: 20.0)*
#### `feedback`
- **意味**: 現在の速度の求め方。`OPEN_LOOP` は直前の指令、`CLOSED_LOOP` はオドメトリを使う *(default: "OPEN_LOOP")*
#### `velocity_timeout`
- **意味**: 指令が途絶えてから、減速を始めるまでの時間(s) *(default: 1.0)*

### パラメータ調整/設定
- `max_velocity`, `max_accel`, `max_decel`  
ロボットに届く最後の速度を決めるので、**`controller_server` の値とそろえるのが基本です。** こちらの方が厳しいと、ローカルプランナーの計算どおりに走れず、パスから外れたり、動きがぎこちなくなったりする原因になります。

| velocity_smoother | controller_server (`FollowPath`) |
| :--- | :--- |
| `max_velocity[0]` / `max_velocity[2]` | `max_vel_x` / `max_vel_theta` |
| `max_accel[0]` / `max_accel[2]` | `acc_lim_x` / `acc_lim_theta` |
| `max_decel[0]` / `max_decel[2]` | `decel_lim_x` / `decel_lim_theta` |

  発進や停止で車体が揺れる場合は、`max_accel` と `max_decel` の大きさを小さくします。ただし、`max_decel` を小さくしすぎると、止まるまでの距離が延びます。

- `smoothing_frequency`  
`controller_frequency` 以上にします。

- `feedback`  
デフォルトの `OPEN_LOOP` で問題ありません。

---

他の調整↓
- [controller_server のパラメータ](controller_server.md)
- [planner_server のパラメータ](planner_server.md)
- [bt_navigator のパラメータ](bt_navigator.md)
