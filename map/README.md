# 地図の作り方

ロボットを安定して自律移動させるためには, **正確な地図の作成が不可欠**です.  

ここでは, 代表的な地図作成手法を紹介します.  

## 方法1: 二次元地図の作成
例: [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)  
- 比較的簡単に2D地図を作成できます
- オンライン（実ロボットで走行しながら）・オフライン（rosbagから）どちらにも対応
- 2D-LiDARまたは3D-LiDAR(`pointcloud_to_laserscan`あり)を使用  

詳細は[こちら](./slam_toolbox.md)  

## パラメータ調整について
slam_toolboxの設定値を調整したい場合は、以下のページを参照してください。

- [slam_toolboxのパラメータ調整](./slam_toolbox_tuning.md)
- [チューニング用パラメータ例](./slam_toolbox_tuning_params.yaml)

