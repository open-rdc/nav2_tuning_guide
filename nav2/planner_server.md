# planner_server（グローバルプランナー）のパラメータ

`planner_server` は、global costmap をもとに、ゴールまでの経路（グローバルパス）を計算するノードです。

## プランナーの種類

経路の計算方法は、プラグインとして選べます。ここでは、標準でよく使われる **NavFn** を前提に説明します。

NavFn は、地図をマス目として扱い、ゴールからの距離とコストをもとに、通りやすくて短い経路を探すプランナーです。ROS 1 の `navfn` を引き継いだもので、探索にはダイクストラ法か A\* を使います。

| プラグイン | 特徴 |
| :--- | :--- |
| `nav2_navfn_planner/NavfnPlanner` | 標準的で設定が少ない。ロボットの形や向きは考えない |
| `nav2_smac_planner/SmacPlanner2D` | A\* で探索する。コストの効き方などを細かく設定できる |
| `nav2_smac_planner/SmacPlannerHybrid` | 最小旋回半径と向きを考える。車のように、その場で回れないロボット向け |
| `nav2_smac_planner/SmacPlannerLattice` | あらかじめ用意した動きの組み合わせで経路を作る。特殊な形や動きのロボット向け |
| `nav2_theta_star_planner/ThetaStarPlanner` | マス目の向きに縛られず、直線の多い経路を作る |

その場で回転できる orne-box のようなロボットなら、まず NavFn で十分です。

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

基本的に、大きな変更は必要ないと思います。通る道を変えたいときは、[costmap.md](costmap.md) の global 側を調整する方が効果的です。

- `expected_planner_frequency`  
警告を出す基準の値です。上げても、経路の引き直しは速くなりません。引き直しの周期は Behavior Tree で決まります（[bt_navigator.md](bt_navigator.md)）。

- `use_astar`  
A\* の方が計算量は少なくなります。広い地図で計算が間に合わないときに `true` にします。

- `allow_unknown`  
地図の外側など、未知領域を通る経路が引かれるときは `false` にします。

- `tolerance`  
デフォルト値で問題ありません。ゴールが障害物と重なって経路が引けないときは、この値を大きくするより、waypoint の位置を直してください。

パスの位置は、プランナーのパラメータよりも global costmap の `inflation_radius` で大きく変わります。下はシミュレータで、同じ曲がり角を `inflation_radius` だけ変えて走らせたときのパスです。`0.2` では壁の角のすぐ横を斜めに抜けますが、`1.0` では道の中央を通ってから曲がります。ただし、大きくしすぎると細い道を避けて別ルートに進みます（[costmap の inflation_layer](costmap.md#3-inflation_layer)）。

| `inflation_radius: 0.2` | `inflation_radius: 1.0` |
| :---: | :---: |
| <img src="images/global_inflation_0.2.png" width="350"> | <img src="images/global_inflation_1.0.png" width="350"> |

起動したまま値を変えて試せます。

```bash
ros2 param set /global_costmap/global_costmap inflation_layer.inflation_radius 1.0
```

---

他の調整↓
- [costmap のパラメータ](costmap.md)
- [controller_server のパラメータ](controller_server.md)
- [bt_navigator のパラメータ](bt_navigator.md)
