# slam_toolboxを用いた地図作成

## 概要

このページでは、実機で取得した rosbag を使って、slam_toolbox で2D地図を作る手順を説明します。  
作った地図は、Nav2 で使う地図ファイルとして保存します。

---

## 使用するもの

- 実機で取得したrosbag
- slam_toolbox
- nav2_map_server

---

## 1. slam_toolboxのインストール

slam_toolbox をインストールします。

```bash
sudo apt install ros-humble-slam-toolbox
```

地図の保存には `nav2_map_server` を使います。

```bash
sudo apt install ros-humble-nav2-map-server
```

---

## 2. rosbagの確認

取得した rosbag に、地図作成に必要なトピックが入っているか確認します。

```bash
ros2 bag info <rosbag名>
```

主に確認するトピックは次のとおりです。

| トピック | 内容 |
|---|---|
| `/scan` | LiDARのLaserScanデータ |
| `/tf` | 座標変換情報 |
| `/tf_static` | 静的な座標変換情報 |
| `/odom` | オドメトリ情報 |

<!-- ここに ros2 bag info のスクリーンショットを入れる -->

---

## 3. slam_toolbox用パラメータファイル

slam_toolbox の起動には、パラメータファイルを使います。  
以下は、今回使ったパラメータの一部です。

```yaml
slam_toolbox:
  ros__parameters:
    odom_frame: odom
    map_frame: map
    base_frame: base_link
    scan_topic: /scan
    mode: mapping
    resolution: 0.1
    min_laser_range: 0.5
    max_laser_range: 28.0
    use_scan_matching: true
    do_loop_closing: true
```

主に確認する項目は次のとおりです。

| パラメータ | 内容 |
|---|---|
| `odom_frame` | オドメトリ座標系 |
| `map_frame` | 地図座標系 |
| `base_frame` | ロボット本体の座標系 |
| `scan_topic` | slam_toolboxに入力するLaserScanトピック |
| `mode` | 地図作成を行うため `mapping` に設定する |
| `resolution` | 作成する地図の解像度 |

<!-- ここに slam_toolbox_params.yaml のスクリーンショットを入れる -->
[slam_toolbox_params.yaml](./slam_toolbox_params.yaml)

---

## 4. slam_toolboxの起動

次のコマンドで slam_toolbox を起動します。

```bash
ros2 launch slam_toolbox online_async_launch.py slam_params_file:=<slam_toolbox_params.yamlのパス>
```

---

## 5. rosbagの再生

別のターミナルで rosbag を再生します。

```bash
ros2 bag play <rosbag名> --clock --topics /scan /tf /tf_static
```

`--clock` を付けると、rosbag に記録された時刻で再生します。

---

## 6. RViz2で地図を確認

RViz2 を起動します。

```bash
rviz2
```

RViz2 では次のように設定します。

1. `Fixed Frame` を `map` にする
2. `Add` を選択する
3. `By Topic` から `/map` を追加する

地図が正しく作られると、RViz2 に地図が表示されます。

---

## 7. 地図の保存

地図ができたら、slam_toolbox を起動したまま、次のコマンドで地図を保存します。

```bash
ros2 run nav2_map_server map_saver_cli -f <保存先>/<地図名>
```

保存に成功すると、次の2つのファイルができます。

```text
<地図名>.pgm
<地図名>.yaml
```

`.pgm` は地図の画像、`.yaml` は地図の解像度や原点などを書いた設定ファイルです。

<!-- ここに保存された地図画像を入れる -->
![作成した地図](./images/generated_map.png)

---

## 8. 地図の手直し（ゴミの消し方）

作った地図には、通行人や一時的に置かれた物などが、黒い点（ゴミ）として残ることがあります。  
ゴミが残っていると、costmap でその周りにもコストが広がり、細い道を通れなくなります。走行前に画像編集ソフトで消しておいてください。

GIMP を使う場合の手順は次のとおりです。

```bash
sudo apt install gimp
cp <地図名>.pgm <地図名>_backup.pgm   # 元の地図を残しておく
gimp <地図名>.pgm
```

1. ツールボックスの背景色を白にします（消しゴムは背景色で塗るため）
2. 消しゴムツールで、ゴミを消します
3. 最後に、ロボットが通るルートを消しゴムでなぞり、ルート上にゴミが残らないようにします
4. `ファイル` → `名前を付けてエクスポート` で、同じ `.pgm` 形式で保存します

| 色 | 意味 |
| :--- | :--- |
| 白 | 通れる場所 |
| 黒 | 障害物 |
| 灰色 | 未知領域 |

画像の拡大縮小や切り抜きはしないでください。`.yaml` の解像度や原点と合わなくなります。  
壁や柱など、実際にある物まで消さないように注意してください。

| 消す前（赤丸がゴミ） | 消した後 |
| :---: | :---: |
| <img src="images/map_cleanup_before.png" width="350"> | <img src="images/map_cleanup_after.png" width="350"> |

---

## 9. 作成した地図の使用先

作った地図は、次の工程で使います。

- オフライン自己位置推定
- costmap用地図の作成
- waypoint配置
- 実機でのNav2走行

---

## まとめ

slam_toolbox を使うと、box3 で取得した rosbag から2D地図を作れます。  
作った地図は `.pgm` と `.yaml` で保存し、このあとの Nav2 の走行で使います。
