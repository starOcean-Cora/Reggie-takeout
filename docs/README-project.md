# 瑞吉外卖 Reggie Takeout

> 仓库结构说明：GitHub 仓库根目录为当前外层目录，Spring Boot 项目代码保留在 `reggie_take_out-master/` 子目录。执行本地运行命令前，请先进入该子目录。

瑞吉外卖是一个 Java Web 全栈练习项目，定位为基于 Spring Boot 的餐饮外卖系统。项目包含后台管理端 `backend` 和普通用户移动端 `front`，用于练习从数据库、后端接口、业务分层到前端页面联调的完整开发流程。

> 说明：本项目来源于黑马程序员/瑞吉外卖课程练习，主要用于个人学习记录和阶段性成果展示，不是原创商业系统，也不是生产级项目。

## 项目定位

- Java Web 全栈练习项目
- Spring Boot 餐饮外卖系统
- 课程资料跟练、手写代码、手动调试、页面验证的学习成果
- 当前重点是本地运行、截图整理、README 完善和 GitHub 展示

## 技术栈

- 后端：Spring Boot、MyBatis-Plus、Lombok
- 数据库与缓存：MySQL、Redis
- 构建工具：Maven
- 前端：静态页面、Vue、Axios、Element UI、移动端 H5、Vant
- 开发环境：JDK 11、MySQL、Redis、Maven、IDEA

## 功能模块

### 后台管理端

- 后台登录与退出
- 登录校验
- 员工管理：新增、分页查询、启用/禁用、编辑
- 分类管理：菜品分类、套餐分类、新增、分页查询
- 菜品管理：新增菜品、图片上传、口味规格、分页查询、编辑
- 套餐管理：套餐维护、套餐菜品关联
- 订单管理：订单列表与订单状态相关操作

### 移动用户端

- 用户手机号登录与验证码流程
- 菜品与套餐浏览
- 分类切换
- 菜品规格选择
- 购物车添加、查看、清空
- 地址簿维护与默认地址设置
- 订单确认与下单相关流程

## 学习过程说明

这个项目不是一次性生成的演示项目，也不是为了包装成商业成品而编写的项目。它是我半年前跟随课程资料逐步手写、运行、调试完成的 Java Web 全栈练习项目。

开发过程中主要采用“古法手搓 + 手动调试 + 页面验证”的方式：按照课程步骤补全 Controller、Service、Mapper、实体类和前端交互流程；通过 IDEA 控制台、浏览器 DevTools、Network 请求、数据库记录和页面操作结果来确认功能是否跑通。

AI 只用于报错排查、理解问题和辅助 debug，例如定位 Lombok 与 JDK 版本不兼容、Redis 未启动导致登录异常、下单流程中的空值问题等，并没有代替完成主体开发。

## 运行环境

- JDK 11
- MySQL
- Redis
- Maven
- IntelliJ IDEA

数据库名称：

```text
db_reggie
```

Redis 默认连接：

```text
127.0.0.1:6379
database 1
```

## 配置说明 / 本地路径说明

- `reggie_take_out-master/src/main/resources/application.yml` 是当前本机运行配置。
- `reggie_take_out-master/src/main/resources/application-example.yml` 是给读者参考的示例配置，不包含真实本机密码和绝对路径。
- 读者运行前需要根据自己的 MySQL 账号、数据库名、Redis 地址和图片目录修改 `application.yml`。
- 下载 ZIP 或 clone 仓库后，本机文件夹路径可能不同，必须检查 `reggie.path`。
- 图片目录位于仓库外层 `reggie-images/`，`reggie.path` 建议填写该目录的绝对路径，并使用正斜杠，例如 `D:/your/path/reggie-images/`。
- SQL 脚本位于 `reggie_take_out-master/db_reggie.sql`。

## 本地运行

1. 启动 MySQL，并导入 `reggie_take_out-master/db_reggie.sql`。
2. 启动 Redis。
3. 使用 IDEA 打开项目。
4. 检查 `src/main/resources/application.yml` 中的数据库、Redis 和 `reggie.path` 配置是否符合本机环境。
5. 启动项目入口：

```text
com.itheima.reggie.ReggieApplication
```

项目默认端口：

```text
8080
```

## 访问入口

后台管理端：

```text
http://localhost:8080/backend/page/login/login.html
```

移动用户端登录页：

```text
http://localhost:8080/front/page/login.html
```

移动用户端首页：

```text
http://localhost:8080/front/index.html
```

特别说明：前台是移动端 H5 页面，建议使用 Chrome 打开后按 `F12`，再按 `Ctrl+Shift+M` 切换手机模拟模式查看。

## 常见问题

### Lombok 与 JDK 版本不兼容

如果启动时报 Lombok 相关异常，例如 `NoSuchFieldException: com.sun.tools.javac.code.TypeTag :: UNKNOWN`，通常是 Lombok 与当前 JDK 版本不兼容。该项目本机验证时使用 JDK 11。

### Redis 未启动

Redis 未启动时，验证码、登录、缓存相关功能可能异常，移动端登录可能出现一直加载或请求失败。运行项目前请先启动 Redis。

### 菜品图片不显示

菜品图片依赖 `application.yml` 中 `reggie.path` 指向的本地图片目录。如果图片无法显示，需要检查该路径是否存在、文件是否完整，以及上传目录是否和数据库中的图片字段匹配。

### 前台页面显示比例不正常

前台是移动端 H5 页面，不建议直接用桌面宽屏模式查看。请使用 Chrome 手机模拟模式查看菜品列表、购物车和下单页面。

## 项目截图

### 后台管理端

后台登录页，管理员登录后进入后台管理系统。

![后台登录](docs/screenshots/01-backend-login.png)

后台首页，展示管理端登录后的主界面。

![后台首页](docs/screenshots/02-backend-dashboard.png)

菜品管理列表，用于查看和维护菜品信息。

![菜品管理](docs/screenshots/03-backend-dish-list.png)

套餐管理列表，用于查看和维护套餐信息。

![套餐管理](docs/screenshots/04-backend-setmeal-list.png)

### 移动用户端

以下前台截图来自 Chrome 手机模拟模式。

移动端登录页，用于手机号登录流程。

![移动端登录](docs/screenshots/05-front-login-mobile.png)

移动端首页，展示分类、菜品和购物车入口。

![移动端首页](docs/screenshots/06-front-home-mobile.png)

菜品详情页，展示规格选择和加入购物车操作。

![菜品详情](docs/screenshots/07-front-dish-detail-mobile.png)

地址选择页，用于下单前选择收货地址。

![订单地址](docs/screenshots/08-order-address.png)

订单详情页，展示下单后的订单信息。

![订单详情](docs/screenshots/09-order-detail.png)

### 数据库与运行验证

数据库表结构截图，用于确认 `db_reggie` 导入结果。

![数据库表](docs/screenshots/10-database-tables.png)

IDEA 启动成功截图，用于确认 Spring Boot 项目已正常运行。

![IDEA 启动成功](docs/screenshots/11-idea-run-success.png)

## GitHub 上传前检查

上传前应避免提交以下内容：

- `target/`
- `.idea/`
- `*.iml`
- 日志文件
- 临时文件
- 本机绝对路径下的图片上传目录
- 包含本机隐私路径、账号、密码、Token 的配置或记录

如果需要展示配置，建议新增 `application-example.yml` 或在 README 中说明配置项，不直接破坏当前可运行的 `application.yml`。

## 学习收获

通过这个项目，我对 Java Web 全栈项目的基本开发流程有了更完整的理解，包括：

- 前后端交互与接口联调
- RESTful 接口设计
- Controller、Service、Mapper 分层结构
- MyBatis-Plus 基础 CRUD 与分页查询
- 登录校验与用户状态维护
- Redis 在验证码、登录和缓存场景中的使用
- 图片上传、下载和本地路径配置
- 后台管理端与移动端 H5 的页面联调
- 使用浏览器 DevTools 查看请求、响应和页面状态
- 通过控制台日志、数据库记录和页面结果综合定位问题

这个仓库更适合作为个人 Java Web 学习里程碑展示：记录一个课程实战项目从能跑、能调、能查问题，到能整理成 GitHub 项目说明的过程。
