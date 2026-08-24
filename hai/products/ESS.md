


# 流程
upstream system ----- task ---->  ESS-p
- ESS creates business task 
- ESS creates system task (container-system task)
- ESS Mission Control allocates tasks to robots (mc-system task)
- ESS Path Planning plans paths for robots
ESS-p ----- action instruction -----> robots 
robots ----- action result --------> ESS-p
ESS-p ----- callback ------------> upstream system


# 设备参数 

point 点位 
location, locationType 工作位 （ESS 能和机器人交互的所有位置）
roboType, robot 机器人
container, containerType 容器
locationActor 工作站 (boundLocation 绑定的工作位): 控制工作位的行为逻辑和业务
robotActor 机器人调度单元：机器人行为的调度单元
transportTask 系统任务



## Point 点位

sourceTheta: 当前的位置
targetTheta: 目标的位置 

如果sourceTheta为90, targetTheta为180 代表这个点位机器人可以旋转，但是旋转幅度每次不超过90

## 工作位

### 工作位类型

- 允许的机器人
- 允许的行为
### 工作位
- 点位
- 工作位类型

## 容器

### 容器类型 
- 允许放的库位类型
- 容器详情信息


## 业务任务和系统任务

### 业务任务 

The smallest business semantic unit dispatched by upstream system.
上游系统 (WMS/WES) 下发的最小业务语意单元，代表容器的一次完整业务搬运示意图。业务任务只关注做什么，不涉及执行细节，常见类型包括入库业务，出库业务。


### 系统任务

It is an actionable task directly executed by a robot.
机器人可执行的行为操作任务，是分配给单个机器人的完整搬运闭环。关注“由哪个机器人执行，怎么执行”，比如有还箱任务，取箱任务，充电任务，休息任务。

