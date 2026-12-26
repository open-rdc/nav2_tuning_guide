# waypoint_follower（waypoint 走行）のパラメータ

`waypoint_follower` は、受け取った waypoint の列（`/follow_waypoints`）を、1つずつゴールとして順番に走らせるノードです。

## パラメータの説明（[参考：Waypoint Follower](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/waypoint_follower/)）

*default* は ROS 2 Humble のソースコードの初期値です。

#### `stop_on_failure`
- **意味**: 1つの waypoint に失敗したら、全体を中止するかどうか *(default: true)*
#### `loop_rate`
- **意味**: 状態を確認する周波数(Hz) *(default: 20)*
#### `waypoint_task_executor_plugin`
- **意味**: waypoint に着いたときに実行するプラグインの名前 *(default: "wait_at_waypoint")*

以下は、プラグインの名前（例: `wait_at_waypoint`）の下に書きます。
#### `enabled`
- **意味**: プラグインを使うかどうか *(default: true)*
#### `waypoint_pause_duration`
- **意味**: waypoint に着いてから待つ時間(**ms**) *(default: 0)*

---

## パラメータ調整/設定

- 到達の判定は、ここでは変えられません  
「どこまで近づいたら到達とするか」は、`controller_server` の `goal_checker` で決まります（[controller_server.md](controller_server.md)）。すべての waypoint に同じ値が使われます。

- `stop_on_failure`  
`true` だと、1つ失敗しただけで残りも走りません。`false` にすると、失敗した waypoint を飛ばして次へ進みます。  
❗ `false` では、飛ばした waypoint と次の waypoint の間を、想定していない経路で走ることがあります。一時停止など、**必ず通る必要がある waypoint がある場合は注意してください。**

- `waypoint_pause_duration`  
単位はミリ秒です。3秒待つなら `3000` と書きます。**すべての waypoint で待つ**ので、一部だけで止まりたい場合は、waypoint のファイルをそこで分けて、別々に送る方法があります。

- waypoint の置き方  
パラメータよりも、置き方で直ることがよくあります。

| 場所 | 置き方 |
| :--- | :--- |
| 直線 | 間隔を広めにする |
| 曲がり角 | 角の手前と、曲がった後に置く。角の内側には置かない |
| 細い道 | 入口の前に、道と同じ向きで置く |
| 止まりたい場所 | 止まる位置そのものに置き、`xy_goal_tolerance` を小さくする |
| 壁の近く | コストの低い場所まで離す |

  間隔は `xy_goal_tolerance` より十分に広くしてください。狭いと、着いた瞬間に次の waypoint も到達と判定されます。

### 調整の手順
1. RViz で global costmap に waypoint を重ね、すべてコストの低い場所にあるか確認する。
2. `stop_on_failure: true` で走らせ、失敗する waypoint を見つける。
3. waypoint の位置を直し、直らなければコストマップを調整する。
4. すべて通れるようになってから、本番に合わせて `stop_on_failure` を決める。

### 合格の目安
- 同じコースを3回続けて、1つも飛ばさずに完走する。

<!-- TODO(画像): global costmap に waypoint を重ねた RViz（良い置き方と悪い置き方） -->
<!-- TODO(動画): 完走した走行の早送り -->

---

他の調整↓
- [controller_server のパラメータ](controller_server.md)
- [bt_navigator のパラメータ](bt_navigator.md)
