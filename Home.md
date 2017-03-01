### 使用方法
1. 运行`python config.py` 保存常用配置，优先级：手动参数 > config > 默认参数
1. iOS真机连接后需先运行`python start_ios.py`
1. 然后iOS与安卓操作相同


### 自动
手动前往探索地图，运行`python auto.py`
 - 可带参数-d -c -t -l

### 刷探索
手动前往探索地图，运行`python explore.py`
 - 可带参数-d -c -t

### 刷组队
两人都在组队中之后，队员运行`python group.py`，队长运行`python group.py -l`
 - 可带参数-d -l

### 刷结界
手动前往探索地图，运行代码，如`python break.py`
 - 可带参数-d -l -t -a