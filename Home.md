### 使用方法
1. iOS真机连接后需先运行`python start_ios.py`
1. 然后iOS与安卓操作相同

### 刷探索
1. 手动前往探索地图，运行代码，如`python explore.py -d ios -t 10 -c 17`
  - `-d`可选`ios`或`android`
  - `-t`为刷的次数，整数即可，体力不足或出现石距会自动停止
  - `-c`为章节编号，1到18的整数

### 刷组队
1. 两人都在组队中之后，运行代码，如`python group.py -d ios -l y`
  - `-d`可选`ios`或`android`
  - `-l`为是否是队长，可选`y`或`n`

### 刷阴阳寮结界
1. 手动前往探索地图，运行代码，如`python break.py -d ios -t 2.5 -l 5`
  - `-d`可选`ios`或`android`
  - `-t`为刷的时长，以小时为单位
  - `-l`为目标等级，为`5`则表示刷`50`级以下，可选1到7