# costmap のパラメータ

`costmap` は、ロボットの周囲の「通りやすさ」をコストで表した地図です。Nav2 の調整の中でも、実機の挙動に大きく影響する部分です。

## local と global の違い

同じ名前のパラメータが両方にあります。**どちらを変えるのかを、必ず確認してから調整してください。**

| | `local_costmap` | `global_costmap` |
| :--- | :--- | :--- |
| 範囲 | ロボットの周囲だけ | 地図全体 |
| 使うノード | `controller_server` | `planner_server` |
| 影響するもの | 目の前の障害物の避け方 | どの道を通るか |
| 主なレイヤー | obstacle, inflation | static, obstacle, inflation |

| 実機での様子 | まず見る方 |
| :--- | :--- |
| 目の前の障害物への反応が遅い、ぶつかりそうになる | local |
| 細い道を避けて、遠回りのルートを選ぶ | global |
| パスは引けているのに、細い道の途中で止まる | local |

## パラメータの説明（[参考：Costmap 2D](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/costmap_2d/)）

*default* は ROS 2 Humble のソースコードの初期値です。

### local / global 共通
#### `footprint`
- **意味**: ロボットの輪郭を表す頂点の座標(m) *(default: "[]"。未指定なら `robot_radius` の円になる)*
#### `robot_radius`
- **意味**: ロボットを円とみなすときの半径(m) *(default: 0.1)*
#### `update_frequency`
- **意味**: コストマップを更新する周波数(Hz) *(default: 5.0)*
#### `publish_frequency`
- **意味**: RViz などへ配信する周波数(Hz) *(default: 1.0)*
#### `resolution`
- **意味**: 1セルの大きさ(m) *(default: 0.1)*

### local_costmap
#### `width` / `height`
- **意味**: コストマップの幅/高さ(m) *(default: 5 / 5)*
#### `rolling_window`
- **意味**: ロボットに合わせてコストマップを動かすかどうか *(default: false)*
#### `global_frame`
- **意味**: コストマップの基準座標系 *(default: map)*

### obstacle_layer
#### `min_obstacle_height` / `max_obstacle_height`
- **意味**: レイヤー全体で、障害物とみなす高さの範囲(m) *(default: 0.0 / 2.0)*

以下は、`observation_sources` で指定したセンサ名（例: `scan`）の下に書きます。
#### `min_obstacle_height` / `max_obstacle_height`
- **意味**: そのセンサで、障害物とみなす高さの範囲(m) *(default: 0.0 / 0.0)*
#### `obstacle_max_range`
- **意味**: 障害物として書き込む最大距離(m) *(default: 2.5)*
#### `raytrace_max_range`
- **意味**: 障害物が無くなった場所を消す最大距離(m) *(default: 3.0)*
#### `marking` / `clearing`
- **意味**: 障害物を書き込むか/消すか *(default: true / false)*
#### `inf_is_valid`
- **意味**: LiDAR の値が Inf のとき「何もない」とみなすかどうか *(default: false)*

### inflation_layer
#### `inflation_radius`
- **意味**: 障害物の周りにコストを広げる半径(m) *(default: 0.55)*
#### `cost_scaling_factor`
- **意味**: 障害物から離れたときに、コストが下がる速さ *(default: 10.0)*

---

## パラメータ調整/設定

次の順に調整するのがお勧めです。RViz に local と global の両方のコストマップを表示して、見ながら進めてください。

1. `footprint` を実機に合わせる
2. 障害物が正しく載り、正しく消えるようにする（obstacle_layer、`update_frequency`）
3. 通りたい道を通れるようにする（inflation_layer）

### 1. footprint
原点は `base_link` で、**x は前が正、y は左が正**です。頂点は輪郭に沿って順番に書きます。

```yaml
footprint: "[ [-0.3, -0.3], [-0.3, 0.3], [0.6, 0.3], [0.6, -0.3] ]"
```

```text
                 前 (+x)
   [0.6, 0.3] ┌─────────┐ [0.6, -0.3]
      左前    │         │   右前
              │         │
左 (+y)       │    ●    │        右 (-y)
              │base_link│
  [-0.3, 0.3] └─────────┘ [-0.3, -0.3]
      左後                  右後
```

| 変えたいこと | 変える値 |
| :--- | :--- |
| 前を伸ばす | 0.6 を大きくする（2か所） |
| 後ろを伸ばす | x の -0.3 をさらに小さくする（2か所） |
| 幅を広げる | y の 0.3 と -0.3 を、両方とも外側へ（4か所） |

`base_link` から前後左右の端までを実測して、値を決めてください。荷物やセンサのはみ出しも含めます。
<!-- TODO(写真): 実機を真上から撮り、base_link・x/y 軸・4頂点の座標を書き込んだ図 -->
<!-- TODO(画像): RViz での footprint 表示 -->

### 2. 障害物の反映
- `update_frequency`  
大きくすると障害物が早く反映されますが、CPU 負荷が増えます。小さくすると、飛び出してきた人などへの反応が遅れます。**特に local の値は、実機で何度も調整した重要なパラメータです。**
  - 調整の手順: local は `5.0` から始め、反応が遅ければ `10.0` 程度まで上げます。global は経路を引き直すためのものなので、local より低くて構いません。
  - ターミナルに `Map update loop missed its desired rate` が出たら、上げすぎです。
<!-- TODO(動画): local の update_frequency を 2 / 10 にして、人が横切ったときの比較 -->

- `width`, `height`  
大きくすると遠くの障害物も早めに考慮できますが、計算量が増えます。ロボットが中心なので、前方に見えるのは**半分の距離**です（8 なら前方 4 m）。`obstacle_max_range` がそれより短いと、広げても障害物は載りません。
<img src="images/local_costmap_size.png" width="400">

- `raytrace_max_range`, `clearing`  
`clearing` を `true` にしないと、通り過ぎた人などが障害物として残り続けます。`raytrace_max_range` は `obstacle_max_range` より少し大きくします。

- `min_obstacle_height`, `max_obstacle_height`  
**標高差のある場所を走る場合は、必ず確認してください。**
  - ❗ 何が起きたか？  
  3次元自己位置推定を使った走行で、場所によって global costmap に障害物が載らなくなりました。
  - 原因  
  2次元の `/scan` でも、内部で点群に変換され、高さで選別されています。しかも、判定に使われるのはロボットからの高さではなく、**コストマップの `global_frame`（global なら `map`）での Z 座標**です。そのため、地図の原点より低い場所では `min_obstacle_height: 0.0` を下回り、高い場所では `max_obstacle_height: 2.0` を超えて、障害物が捨てられます。
  - 対策  
  走行範囲の標高差より広くします。高さの判定は**センサごとの設定とレイヤー全体の設定の2段階**なので、両方を広げてください。片方だけでは、もう片方で捨てられます。

```yaml
obstacle_layer:
  min_obstacle_height: -10.0   # レイヤー全体
  max_obstacle_height: 10.0
  scan:
    min_obstacle_height: -10.0 # センサごと
    max_obstacle_height: 10.0
```

  値は例です。3次元点群を直接入力する場合は、広げると地面や天井も障害物になるので注意してください。
<!-- TODO(写真): 変更前（障害物が載らない）と変更後（載る）の global costmap -->

### 3. inflation_layer
- `inflation_radius`  
障害物に近い場所を「通りにくい」と表す範囲です。大きくすると障害物から離れて走りますが、大きすぎると細い道全体のコストが上がり、**通れるはずの道を避けて別ルートに進む**ことがあります。
どんな場所でも走れるようにするには、「ロボットがギリギリ通れる」ところまで詰める必要があると、実機で感じました。
  - 調整の手順  
    1. コースで一番細い道の幅を測る。
    2. その道で RViz を見て、道の中央にコストの低い部分が残るか確認する。
    3. 残らなければ、`inflation_radius` を 0.1 ずつ下げる。
    4. 広い場所にも戻り、障害物に近づきすぎないか確認する。
  - ❗ global だけ下げると、壁際にパスが引かれ、local 側で避けようとして進めなくなることがあります。**local と global は組で確認してください。**  
<img src="images/inflation_layer.gif" width="400">
<!-- TODO(画像): 同じ細い道で inflation_radius を 小 / 適正 / 大 にしたときのグローバルパス（シミュレータ） -->

- `cost_scaling_factor`  
大きくすると、障害物から少し離れただけでコストが下がり、障害物の近くも通るようになります。小さくすると、`inflation_radius` の範囲いっぱいまで高いコストが残り、離れて走ります。

| 1.0 | 10.0 | 20.0 |
| :---: | :---: | :---: |
| <img src="images/cost_scaling_1.png" width="200"> | <img src="images/cost_scaling_10.png" width="200"> | <img src="images/cost_scaling_20.png" width="200"> |

### 合格の目安
- RViz の footprint が、実機の大きさと一致している。
- 人が前に立つとすぐに載り、離れると消える。
- コースの一番高い場所と低い場所の両方で、障害物が載る。
- 一番細い道の中央にコストの低い部分が残り、グローバルパスが通る。

---

## 実機で困ったこと

- **坂道を障害物と判断して、別ルートに進む**  
坂が一瞬見えただけで「通れない」と判断され、経路が引き直されることがありました。2次元 LiDAR では、坂の面が壁のように見えるためと考えられます。global の `obstacle_max_range` を短くすると、遠くの坂を早い段階で障害物にしにくくなります。
<!-- TODO(確認): 実際に効いた対策 -->
<!-- TODO(動画): 坂道で別ルートに再計算する様子（YouTube） -->

- **地図のゴミが膨らみ、細い道を通れない**  
地図に小さなゴミが残っていると、その周りにもコストが広がり、細い道がふさがります。`inflation_radius` を下げる前に、地図のゴミを消してください。地図とオドメトリが合っていない場合も、壁の位置がずれて同じことが起こります。
<!-- TODO(画像): ゴミを消す前と後の global costmap -->

- **落ち葉を避けない（未解決）**  
溜まった落ち葉は避けられず、踏んでしまいます。LiDAR の高さより低いものは、コストマップに載らないためと考えられます。
<!-- TODO(写真): 落ち葉と LiDAR の高さの関係 -->

---

他の調整↓
- [controller_server のパラメータ](controller_server.md)
- [planner_server のパラメータ](planner_server.md)
- [behavior_server のパラメータ](behavior_server.md)
