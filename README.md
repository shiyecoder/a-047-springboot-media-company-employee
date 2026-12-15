# 基于Spring Boot传媒公司员工管理系统的设计与实现

**项目编号** `A-047`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-047，基于Spring Boot传媒公司员工管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个面向传媒公司（主要涉及网络直播、短视频内容制作与运营）的员工管理系统。系统支持三种角色：管理员、员工（运营/经纪人）、主播，实现员工信息集中化管理、业务流程自动化和数据分析可视化。

后端由 LiveRecordController、SalaryRecordController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　系统管理员，拥有所有权限，可管理用户、角色、菜单、查看统计报表。
- **员工(employee)**　运营/经纪人角色，管理旗下主播信息、审批考勤请假、查看绩效数据。
- **主播(anchor)**　查看个人资料、直播任务、活动信息、收益明细。
- 新增角色（角色名称、角色标识、描述、状态）。
- 角色ID、角色名称、角色标识、描述、状态、创建时间。
- 分配菜单权限（弹出菜单树形选择器，勾选分配）。

#### 核心功能

新增用户（用户名、密码、姓名、手机号、邮箱、角色、头像上传、状态）。

**菜单管理**

新增菜单（菜单名称、父级菜单、路由路径、组件路径、图标、排序、类型、状态）。菜单隐藏（菜单管理项在分配菜单中隐藏）。

新增部门（部门名称、负责人、联系电话、描述、状态）。

**员工管理**

- **员工列表展示（分页、搜索**　按姓名、部门、职位筛选）。
- 新增员工（姓名、性别、手机号、邮箱、部门、职位、入职日期、合同到期日、薪资、照片上传、状态）。

**主播信息管理**

- **主播列表展示（分页、搜索**　按艺名、签约状态、负责人筛选）。
- 新增主播（艺名、真实姓名、性别、手机号、平台、签约状态、签约日期、合同到期日、负责经纪人、才艺标签、照片上传、底薪、提成比例）。

**直播记录管理**

- **直播记录列表（分页、搜索**　按主播、日期筛选）。
- 新增直播记录（主播、直播日期、开始时间、结束时间、直播时长、观看人数、礼物收入、平台流水）。

**活动管理**

- **活动列表展示（分页、搜索**　按活动名称、类型、状态筛选）。
- 新增活动（活动名称、活动类型、开始时间、结束时间、活动描述、活动图片上传、状态）。

**活动参与管理**

- **参与记录列表（分页、搜索**　按活动、主播筛选）。
- 新增参与记录（活动、主播、报名时间、参与状态、业绩金额、备注）。

**考勤记录**

- **考勤列表展示（分页、搜索**　按员工、日期、状态筛选）。
- 新增考勤（员工、考勤日期、签到时间、签退时间、考勤状态）。

- **请假列表展示（分页、搜索**　按申请人、类型、审批状态筛选）。

**薪资记录**

- **薪资列表展示（分页、搜索**　按员工/主播、月份筛选）。
- 新增薪资记录（员工/主播、薪资月份、基本工资、绩效工资、提成金额、扣款金额、实发金额）。

隐藏菜单管理和分配菜单中的菜单管理选项。

#### 业务流程与规则

**业务规则**

- **签到时间判定**　9:00之前签到为"正常"，9:00之后签到为"迟到"。
- **签退时间判定**　18:00之后签退状态不变，18:00之前签退改为"早退"。
- 只有employee角色才有打卡功能。

#### 系统设计

系统为四种角色设计了不同的首页数据看板。后端DashboardController根据当前登录用户的角色标识（roleKey），调用不同的数据构建方法返回对应的统计数据。前端Dashboard.vue根据roleKey条件渲染不同的看板布局。

## 界面截图

[![角色菜单分配页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/01.jpg)
[![员工管理列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/02.jpg)

[![主播信息管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/03.jpg)
[![员工考勤打卡页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/04.jpg)

[![薪酬管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/05.jpg)
[![活动管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/06.jpg)

[![个人中心页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/07.jpg)
[![系统登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/08.jpg)

[![管理员首页数据看板](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-047/09.jpg)

图片来自项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
