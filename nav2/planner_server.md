# planner_server（グローバルプランナー）のパラメータ

`planner_server` は、global costmap をもとに、ゴールまでの経路（グローバルパス）を計算するノードです。ここでは `nav2_navfn_planner/NavfnPlanner` を使うことを前提に説明します。

**実機では、ここのパラメータを変えても大きな違いは分かりませんでした。** 経路が思いどおりにならないときは、先に [costmap.md](costmap.md) の global 側を調整してください。

## パラメータの説明（[参考：Planner Server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_planner_server/)、[参考：NavFn](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/planners_plugins/configuring_navfn/)）

*default* は ROS 2 Humble のソースコードの初期値です。

#### `expected_planner_frequency`
- **意味**: 経路計算に期待する周波数(Hz)。間に合わないと警告が出る *(default: 1.0)*

以下は、プランナーの名前（例: `GridBased`）の下に書きます。
#### `tolerance`
- **意味**: ゴールに行けないとき、どこまで離れた点を代わりのゴールにしてよいか(m) *(default: 0.5)*
#### `use_astar`
- **意味**: true なら A\*、false ならダイクストラ法を使う *(default: false)*
#### `allow_unknown`
- **意味**: 地図の未知領域を通る経路を許すかどうか *(default: true)*

---

## パラメータ調整/設定

- `expected_planner_frequency`  
**この値を上げても、経路の引き直しは速くなりません。** 警告を出す基準に使われるだけです。引き直しの周期は、Behavior Tree の `RateController` で決まります（[bt_navigator.md](bt_navigator.md)）。

- `use_astar`  
A\* の方が計算量は少なくなりますが、経路は大きく変わりません。計算が間に合わない場合に試してください。

- `allow_unknown`  
地図の外側や、地図にない場所を通る経路が引かれるときは `false` にします。`false` にして経路が引けなくなったら、地図の通路に未知領域（灰色）が残っていないか確認してください。

- `tolerance`  
ゴールが障害物と重なって経路が引けない場合に大きくします。ただし、waypoint の位置がずれているだけなら、waypoint の方を直してください。

### 調整の手順
1. ロボットを止めたまま、RViz の `2D Goal Pose` でゴールを指定する。
2. グローバルパスが、通ってほしい道に引かれるか見る。
3. 結果に合わせて対処する。

| グローバルパスの様子 | 対処 |
| :--- | :--- |
| 通りたい道を避けて遠回りする | global の `inflation_radius` を下げる。地図のゴミを消す |
| 壁に近すぎる | global の `inflation_radius` を上げる、または `cost_scaling_factor` を下げる |
| 地図の外を通る | `allow_unknown: false` にする |
| まったく引かれない | ゴールや自己位置が障害物と重なっていないか確認する |

### 合格の目安
- 走らせる全区間で、通ってほしい道にパスが引かれる。
- 走行中、障害物がないのに経路が大きく切り替わらない。

<!-- TODO(画像): 同じゴールに対して、良いパス（道の中央）と悪いパス（遠回り）を並べた RViz のスクリーンショット -->

---

他の調整↓
- [costmap のパラメータ](costmap.md)
- [controller_server のパラメータ](controller_server.md)
- [bt_navigator のパラメータ](bt_navigator.md)
