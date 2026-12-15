# 基于SpringBoot+Vue的校园二手书籍购物网站

**项目编号** `A-149`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-149，基于SpringBoot+Vue的校园二手书籍购物网站」。具体材料以回复为准。

## 项目简介

**项目名称**　基于Web的校园二手书籍购物网站。

**开发工具**　Visual Studio Code（前端）、IntelliJ IDEA（后端）、Navicat Premium（数据库）。

**系统角色**　管理员、用户（兼具买家/卖家双重身份）。

为管理员提供换货、图书、公告、订单、角色、仪表盘等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **发布二手书籍**　填写书籍名称、作者、价格、成色、描述、图片等详情并上架销售。
- **咨询回复管理**　查看买家对自己书籍的咨询提问，并进行答复。
- **销售发货管理**　查看订单信息，处理订单发货状态。
- **评价查看**　查看买家对已售书籍的评价信息。
- 支持模糊搜索（按书名、关键词等）。
- **书籍咨询**　向卖家发起商品咨询，询问书籍相关问题。
- 查看订单发货状态/物流信息。
- **书籍评价**　基于交易体验对购买的书籍进行评价。

#### 核心功能

**网站信息管理**

- **网站介绍管理**　维护平台简介信息，支持编辑和更新网站介绍内容。
- **联系我们管理**　维护平台联系信息（如联系电话、邮箱、地址等），支持编辑更新。

**公告管理**

- **公告类型管理**　对公告进行分类管理，支持增删改查公告类型。
- **公告信息管理**　发布、编辑、删除公告内容，公告与类型关联。

**用户管理**

- **用户信息查看**　查询已注册用户的资料信息（用户名、联系方式等）。
- **用户反馈回复**　查看用户提交的反馈/问题，并进行回复处理。

**书籍管理**

- **书籍类型管理**　维护书籍分类体系，支持增删改查书籍类型/分类。
- **书籍信息审核**　查看用户发布的书籍信息，进行审核管理。

**交流社区管理**

- **交流类型管理**　维护交流板块与话题分类，支持增删改查交流类型。
- **交流信息审核**　查看用户发布的交流帖子，可删除不当内容。
- **交流回复审核**　查看用户的回复信息，可删除不当回复。

浏览网站介绍、联系我们等基础公共信息。

**注册与登录**

- **用户注册**　填写用户名、密码、联系方式等信息完成账户创建。
- **用户登录**　通过用户名和密码登录平台。

**个人中心**

- **个人信息管理**　查看和修改个人资料信息。
- **问题反馈**　向管理员提交问题反馈，可查看管理员的回复。

**交流社区功能**

- **发布交流信息**　发布求购信息、读书心得、学习讨论等帖子。
- **浏览交流信息**　浏览其他用户发布的交流帖子内容。
- **回复交流信息**　参与讨论，对帖子进行留言回复。

**书籍库存可视化**

生成直观的可视化图表（如柱状图、饼图等）。帮助管理者快速了解库存状态，优化库存管理。

**销售数据可视化**

生成销售趋势图等可视化图形。为制定市场推广策略和库存调整方案提供数据支持。

- **展示列**　订单编号 / 买家ID / 卖家ID / 订单总价 / 状态 1-待付款 2-待发货 3-已发货 4-已收货 5-已完成 6-已取消 / 收货地址 / 收货人姓名 / 收货人电话。

#### 系统设计

**协同过滤推荐算法**

基于用户的历史行为数据和相似用户的偏好进行分析。为用户个性化推荐可能感兴趣的书籍。提升用户体验和购买转化率。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/01.jpg)
[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-149/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-149」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
