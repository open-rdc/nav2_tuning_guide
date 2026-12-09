# パス平滑化サーバー (smoother_server)

プランナーが生成したカクカクしたグローバルパスを、ロボットが滑らかに追従できるように曲線を滑らかに補正（スムージング）するノードです。

## 基本パラメータ

`nav2_params.yaml` 内の `smoother_server` 名前空間で定義されています。

### 🌟 重要なパラメータ
*   **`smoother_plugins`** (デフォルト値: ["simple_smoother"])
    *   意味: 使用するスムーザーのプラグイン名を指定します。
*   **`simple_smoother.do_refinement`** (デフォルト値: True)
    *   意味: パスの微調整・平滑化処理を実行するかどうか。滑らかな走行のために `True` にしておきます。

### 🔧 その他の基本パラメータ
*   **`costmap_topic`** / **`footprint_topic`**: 参照するグローバルコストマップとフットプリントのトピック名。
*   **`simple_smoother.tolerance`** (デフォルト値: 1.0e-10) / **`max_its`** (デフォルト値: 1000): スムージング計算時の許容誤差と最大計算回数。
*   **`use_sim_time`**: シミュレーション時はTrue、実機時はFalse。

---
