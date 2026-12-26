# velocity_smoother（速度の平滑化）のパラメータ

`velocity_smoother` は、`controller_server` が出した速度指令に加速度などの制限をかけ、急発進や急停止を抑えるノードです。ロボットに届く最後の速度を決めるので、**`controller_server` の設定と必ず組で調整します。**

```text
controller_server ──(cmd_vel_nav)──> velocity_smoother ──(cmd_vel)──> ロボット
```

## パラメータの説明（[参考：Velocity Smoother](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_velocity_smoother/)）

*default* は ROS 2 Humble のソースコードの初期値です。配列は `[前後, 左右, 回転]` の順です。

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
#### `deadband_velocity`
- **意味**: これより小さい速度を 0 にする *(default: [0.0, 0.0, 0.0])*

---

## パラメータ調整/設定

- `max_velocity`, `max_accel`, `max_decel`  
❗ `controller_server` より厳しい値にすると、ローカルプランナーの計算どおりに走れません。パスから外れたり、動きがぎこちなくなったりする原因になります。**次の組を同じ値にそろえるのが基本です。**

| velocity_smoother | controller_server (`FollowPath`) |
| :--- | :--- |
| `max_velocity[0]` | `max_vel_x` |
| `max_velocity[2]` | `max_vel_theta` |
| `max_accel[0]` / `max_accel[2]` | `acc_lim_x` / `acc_lim_theta` |
| `max_decel[0]` / `max_decel[2]` | `decel_lim_x` / `decel_lim_theta` |

- `max_decel`  
小さくしすぎると、止まるまでの距離が延びます。目安は `速度^2 / (2 × 減速度)` です。実際には、これに反応の遅れの分が加わります。

| 速度 | 減速度 0.5 | 減速度 1.0 | 減速度 2.0 |
| :--- | :--- | :--- | :--- |
| 0.6 m/s | 0.36 m | 0.18 m | 0.09 m |
| 1.0 m/s | 1.00 m | 0.50 m | 0.25 m |

- `smoothing_frequency`  
`controller_frequency` 以上にします。

- `feedback`  
まず `OPEN_LOOP` を使います。`CLOSED_LOOP` は、オドメトリが正確で、遅れが小さい場合に限って試してください。

### 調整の手順
1. `max_accel` を小さめ（例: 前後 `0.5`）にして、`controller_server` 側も同じ値にする。
2. 直線を走らせ、発進と停止で車体が揺れないか見る。
3. 遅く感じたら `0.2` ずつ上げ、揺れたり車輪が滑ったりしたら1つ前の値に戻す。
4. 次の3つを `rqt_plot` で重ねて、指令と実際の速度を比べる。

```bash
ros2 run rqt_plot rqt_plot /cmd_vel_nav/linear/x /cmd_vel/linear/x /odom/twist/twist/linear/x
```

| グラフの様子 | 考えられること |
| :--- | :--- |
| `cmd_vel_nav` がギザギザしている | ローカルプランナー側の問題。[controller_server.md](controller_server.md) へ |
| `cmd_vel` が `cmd_vel_nav` に大きく遅れる | 加速度の値が両者でずれている |
| `odom` が `cmd_vel` に大きく遅れる | 設定した加速度が、実機の限界を超えている |

### 合格の目安
- 発進・停止で車体が大きく揺れない。
- `odom` の速度が、`cmd_vel` に少し遅れてほぼ同じ形で追いつく。

<!-- TODO(画像): カクカクするときと調整後の rqt_plot（3本の線を重ねたもの） -->

---

他の調整↓
- [controller_server のパラメータ](controller_server.md)
