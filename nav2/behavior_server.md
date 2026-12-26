# behavior_server（リカバリ動作）の紹介

`behavior_server` は、ロボットが動けなくなったときの動作（リカバリ動作）を実行するノードです。**どの動作を、どの順番で行うかは Behavior Tree に書きます**（[bt_navigator.md](bt_navigator.md)）。

## 提供されている動作

| 動作 | 説明 | BT での書き方 |
| :--- | :--- | :--- |
| `Wait` | 待つ | `<Wait wait_duration="5"/>` |
| `BackUp` | 後退する | `<BackUp backup_dist="0.30" backup_speed="0.05"/>` |
| `Spin` | その場で回転する | `<Spin spin_dist="1.57"/>` |
| `DriveOnHeading` | まっすぐ進む | `<DriveOnHeading dist_to_travel="0.3" speed="0.1"/>` |

このほかに、コストマップを消す `ClearEntireCostmap` も、BT からリカバリ動作としてよく使われます。

## つくばチャレンジでの使い方

つくばチャレンジのように人が多い場所では、まず待って、人がどくのを待つのが基本です。それでも進めないときの最後の手段として、後退が役に立ちます。ロボットの後ろに人（オペレーター）がついて歩くので、後方の安全を確認しながら下がれます。

つくばチャレンジで使われた orne-box の `humble/tsukuba2026` ブランチも、次の順番になっています。

1. コストマップを消す
2. 5秒待つ
3. 0.30 m 後退する

`Spin` は使われていません。前に長い機体では、回転すると角が大きく振れるので、人の近くでは注意が必要です。

## 主なパラメータ（[参考：Behavior Server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_behavior_server/)）

基本的にデフォルト値で問題ありません。*default* は ROS 2 Humble のソースコードの初期値です。

#### `behavior_plugins`
- **意味**: 使う動作の名前のリスト。古い資料にある `recovery_plugins` は、Humble では読まれない *(default: ["spin", "backup", "drive_on_heading", "wait"])*
#### `simulate_ahead_time`
- **意味**: 動作中に衝突しないかを、何秒先まで確認するか(s) *(default: 2.0)*

<!-- TODO(動画): 障害物が道をふさぐ → 待つ → 後退、の流れ（シミュレータ） -->

---

他の調整↓
- [bt_navigator のパラメータ](bt_navigator.md)
- [costmap のパラメータ](costmap.md)
