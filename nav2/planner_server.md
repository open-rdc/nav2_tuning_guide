# プランナーサーバー (planner_server)

プランナーサーバーは、グローバルコストマップの情報を元に、スタート地点から目標地点（ゴール）までの全体的な経路（グローバルパス）を生成するノードです。

現在 ORNE-box では、プラグインとして `NavfnPlanner` を使用しています。

> **※ グローバルパス（全体経路）の生成イメージ**
> **※ここにRVizでスタートからゴールまで線（パス）が引かれているスクショを貼る※**
> ![global_path_example](./images/global_path_example.png)

## 基本パラメータ

`nav2_params.yaml` 内の `planner_server` 名前空間で定義されています。

### 🌟 経路生成に関わる重要なパラメータ（調整の頻度：中）

ここでは `planner_plugins` で設定された `GridBased` (NavfnPlanner) の設定を解説します。

*   **`use_astar`** (デフォルト値: true)
    *   意味: `true` の場合、A*（エースター）アルゴリズムを利用して経路を探索します。`false` の場合はダイクストラ法を利用します。
*   **`allow_partial_planning`** (デフォルト値: false)
    *   意味: ゴール地点が障害物などで完全に塞がれていて到達不可能な場合でも、行けるところまでパスを生成するかどうか。
*   **`tolerance`** (デフォルト値: 0.5)
    *   意味: プランナーがパスを生成する際の、目標地点に対する許容誤差(m)。

### 🔧 その他の基本パラメータ

設定の中核を担いますが、一度設定したらあまり変更しないパラメータ群です。

*   **`allow_unknown`** (デフォルト値: true)
    *   意味: 未知の領域を通る経路生成を許可するかどうか。
*   **`expected_planner_frequency`** (デフォルト値: 20.0)
    *   意味: プランナーがパスを再計算する期待周波数(Hz)。
*   **`planner_plugins`** (デフォルト値: ["GridBased"])
    *   意味: 読み込むプランナーのプラグイン名を指定します。
*   **`plugin`** (デフォルト値: "nav2_navfn_planner/NavfnPlanner")
    *   意味: `GridBased` という名前でどのアルゴリズムを使用するかを指定します。
*   **`use_sim_time`** (デフォルト値: False)
    *   意味: シミュレーション内の時間（Gazebo等）を使用するかどうか。実機を動かす場合は必ず `False` にします。

---
※ 次の調整項目
- [ローカルプランナー (controller_server) のパラメータ](controller_server.md)
- [リカバリー動作 (behavior_server) のパラメータ](behavior_server.md)