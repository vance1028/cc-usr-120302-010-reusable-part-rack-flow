# 采集资料

同一托盘在同一时刻只能有一个实际位置。reportedRange 是补登人员能确认的装卸时间边界。只有方向、峰值与持续时间均满足产品规约才进入疑似检查。reserveBoxes 是线边最低保留数量。料架回库和托盘实际清点分开记录。

每行一个传输封装。 `deliveryId` 标识投递，`receivedAtMs` 是站点接收时刻。原始 `frame` 由 `source`、`boot` 与 `seq` 标识，重传可换投递编号而保留原帧。`observedAtMs` 是来源已知或估计的观察时刻，设备载荷若包含原始 tick 或范围，应以该设备规约解释。两种时间都是场景基准之后的毫秒。区间采用左闭右开，null 代表未报告或尚无终点。

| 消息 | 载荷示例字段 |
| --- | --- |
| `impact-range` | `axis`、`check`、`durationMs`、`g`、`observedRange` |
| `load-position` | `load`、`pallet`、`position`、`rack`、`revision` |
| `material-request` | `load`、`workOrder` |
| `rack-arrival` | `claimedEmpty`、`rack` |
| `unload-position` | `load`、`pallet`、`position`、`rack`、`reportedRange`、`revision` |
