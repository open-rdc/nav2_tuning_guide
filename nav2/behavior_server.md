# behavior_server（リカバリ動作）のパラメータ

`behavior_server` は、ロボットが動けなくなったときの動作（後退、その場回転、待機など）を実行するノードです。

**どの動作を、どの順番で行うかは Behavior Tree で決まります。** `behavior_server` に登録しただけでは実行されません（[bt_navigator.md](bt_navigator.md)）。

## 提供されている動作

| 動作 | 説明 | BT での書き方 |
| :--- | :--- | :--- |
| `Spin` | その場で回転する | `<Spin spin_dist="1.57"/>` |
| `BackUp` | 後退する | `<BackUp backup_dist="0.30" backup_speed="0.05"/>` |
| `Wait` | 待つ | `<Wait wait_duration="5"/>` |
| `DriveOnHeading` | まっすぐ進む | `<DriveOnHeading dist_to_travel="0.3" speed="0.1"/>` |

コストマップの消去（`ClearEntireCostmap`）は `behavior_server` ではなく、コストマップのサービスを BT から呼び出します。

## パラメータの説明（[参考：Behavior Server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_behavior_server/)）

*default* は ROS 2 Humble のソースコードの初期値です。

#### `behavior_plugins`
- **意味**: 使う動作の名前のリスト *(default: ["spin", "backup", "drive_on_heading", "wait"])*
#### `cycle_frequency`
- **意味**: 動作を実行する周波数(Hz) *(default: 10.0)*
#### `simulate_ahead_time`
- **意味**: 衝突しないかを、何秒先まで確認するか(s) *(default: 2.0)*
#### `max_rotational_vel` / `min_rotational_vel`
- **意味**: 回転するときの最大/最小速度(rad/s) *(default: 1.0 / 0.4)*
#### `rotational_acc_lim`
- **意味**: 回転するときの加速度の上限(rad/s^2) *(default: 3.2)*
#### `transform_tolerance`
- **意味**: 座標変換の遅れを許す時間(s) *(default: 0.1)*

---

## パラメータ調整/設定

- `behavior_plugins`  
❗ 古い資料にある `recovery_plugins` は、Humble では読まれません。間違えて書いてもエラーは出ず、初期値の4つが登録されます。

- どの動作を使うか  
環境に合わせて BT で選びます。

| 環境 | お勧めの順番 |
| :--- | :--- |
| 人が多い屋外 | コストマップの消去 → 待つ |
| 動かない障害物が多い | コストマップの消去 → 待つ → 後退 |
| 広くて、周りに余裕がある | コストマップの消去 → 回転 → 待つ → 後退 |

  人の多い場所では、まず待つのが安全です。後退は、後ろが LiDAR の死角になっていないことを確認してから使ってください。  
  `Spin` は、`base_link` から一番遠い角までの距離が回転半径になります。前に長い機体では、思ったより大きく振れます。  
  例: 角が `[0.6, 0.3]` なら √(0.6² + 0.3²) ≒ 0.67 m

- `simulate_ahead_time`  
大きくすると早めに衝突を予測できますが、狭い場所では動作がすぐ中止されます。`Collision Ahead` と出て動けないときは、周りに本当に余裕があるかを確認してから下げてください。

### 調整の手順
1. 広い場所で走らせ、進路を人がふさぐ。
2. BT に書いた順番どおりに動くか、ターミナルと RViz で確認する。
3. 人がどいた後、自分で走り出すか確認する。
4. 走り出さなければ、障害物がコストマップに残っていないか確認する（[costmap.md](costmap.md) の `clearing`）。

### 合格の目安
- 道をふさいだ人がどいた後、操作なしで走行を再開する。
- リカバリ動作の途中で、周りのものに触れない。

<!-- TODO(動画): 人が道をふさぐ → 待つ → どいたら再開、の流れ（実機） -->

---

他の調整↓
- [bt_navigator のパラメータ](bt_navigator.md)
- [costmap のパラメータ](costmap.md)
