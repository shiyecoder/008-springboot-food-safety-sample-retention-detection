# 食品安全留样与检测管理系统

**项目编号** `008`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 008，食品安全留样与检测管理系统」。具体材料以回复为准。

## 项目简介

系统面向学校食堂、集体配餐或餐饮企业，管理食品批次、留样任务、留样称重、存放位置、保留时限、检测记录、不合格处置和到期销毁。系统不接入温度传感器，温度数据人工录入。

#### 适用角色

- **留样员**　接收任务、录入样品、重量、照片、容器和存放位置。
- **检测员**　登记抽检、检测项目、结果和报告附件。
- **食品安全主管**　维护标准、复核留样、处置不合格并审批销毁。
- **系统管理员**　组织、仓位、用户、角色、字典和日志管理。

#### 核心功能

**批次与留样任务**

管理菜品/食品分类、供应单位、加工档口、冷藏柜和仓位。按餐次或生产批次建立批次，记录名称、加工时间、负责人和供应源。系统根据留样规则生成任务，给出最低重量、存储条件和保留时长。留样员录入实际重量、容器编号、存放仓位、当前温度和现场照片。

**复核、检测与异常**

主管复核重量、容器密封、标识和仓位，不合格时驳回重新留样。支持随机或指定样品检测，录入感官、微生物、添加剂等检测项目。检测结果可为合格、不合格或待复检，待复检需新增检测记录。不合格自动生成事件，记录封存、停供、排查同批次和跟进结论。

**到期与销毁**

到期前生成待销毁提醒，被检测事件锁定的样品不允许销毁。销毁记录包含时间、方式、执行人、监督人、重量和照片。主管审批后完成销毁，系统锁定全部原始留样数据。

检测记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统根据当日菜单和供餐批次自动形成应留样清单，实时比较应留与实留数量，并对重量不足、照片缺失、提前销毁和超期未处置进行规则预警。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **检测登记页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **到期处置中心**　单独呈现“留样覆盖率与到期处置校验”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与规则**

- **留样**　待执行→待复核→保留中→待销毁→已销毁。
- **检测**　待检测→检测中→待复核→已合格/已不合格。
- 实际重量低于标准、仓位被占用或留样超时时禁止通过复核。
- 已销毁数据不可删除，不合格事件未关闭不得解锁样品。

- **主流程**　待留样→已入柜→保留中→待检测/待销毁→已完成。

#### 系统设计

**技术要求**

食品图片、留样凭证、检测报告和销毁照片使用上传组件。后端定时计算留样到期时间、逾期未销毁和缺失记录。

#### 可演示的业务场景

**统计与验收**

图表包含日/月留样量、档口完成率、重量不合格率、检测结果、到期预警和事件趋势。验收覆盖任务自动生成、重量校验、复核驳回、不合格锁定、到期提醒、双人销毁和数据不可篡改。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/008/10.jpg)

### 功能要点

- 批次与留样任务

- 复核、检测与异常

- 到期与销毁

### 演示视频

原项目包含演示视频。联系时发送「领取项目 008」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
