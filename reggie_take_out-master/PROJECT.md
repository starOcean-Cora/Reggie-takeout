Project-Guide: Reggie-Takeout-v2026-06-24

# 瑞吉外卖项目级约束

## 项目定位
- 本项目是基于黑马/瑞吉外卖课程的全栈学习练习项目。
- 当前重点是：本地运行、截图整理、README 编写、运行说明补充、上传 GitHub。
- 当前阶段不是继续扩展业务功能，不做架构升级，不做无关优化。

## 严禁事项
- 禁止 Codex 大范围重构、改架构、拆模块、迁移框架。
- 禁止修改数据库表结构、`db_reggie.sql`、实体关系或已有业务流程。
- 禁止修改 `pom.xml`、`application.yml`。
- 禁止删除图片上传目录、移动资源目录、调整静态资源路径。
- 禁止顺手格式化、重命名、清理无关代码或改动无关模块。

## 后续执行流程
每个后续任务必须小步执行：
1. 先执行 `git status`。
2. 再列出计划修改或创建的文件。
3. 只修改本次任务必须修改的文件。
4. 修改后给出本机验证方式。
5. 最后建议一条 commit message，但不自动 `git add`、不自动 commit。

## README 与截图整理范围
- 允许修改 `README.md`、`docs/`、`docs/images/` 等展示材料。
- 截图整理、运行说明、项目介绍、GitHub 展示文案只应影响文档和展示资源。
- 不得因为整理 README 或截图而修改运行代码、业务逻辑、数据库结构或运行配置。

## GitHub 上传前隐私保护
上传前必须检查并避免提交：
- `target/`
- `.idea/`
- `*.iml`
- 日志文件
- 临时文件
- 本机绝对路径下的图片上传目录
- 任何包含本机隐私路径、账号、密码、Token 的文件

## 配置展示规则
- 如果需要展示配置，只能新增 `application-example.yml` 或在 `README.md` 中说明。
- 不允许直接破坏当前可运行的 `application.yml`。
- `application.yml` 中的 `reggie.path` 当前是本机绝对路径，不得擅自改动。

## 本机运行信息
- 项目入口：`com.itheima.reggie.ReggieApplication`
- 后端端口：`8080`
- 数据库：MySQL，库名 `db_reggie`
- Redis：`127.0.0.1:6379`，database `1`
- 后台入口：`http://localhost:8080/backend/page/login/login.html`
- 前台入口：`http://localhost:8080/front/page/login.html`
- 前台首页：`http://localhost:8080/front/index.html`
- 前台是移动端 H5 页面，截图和查看必须使用 Chrome F12 + Ctrl+Shift+M 手机模拟模式。

## 验证方式
后续文档或截图整理完成后，至少按以下方式验证：
1. 启动 Redis。
2. 启动 `ReggieApplication`。
3. 访问后台入口，确认后台页面可打开。
4. 访问前台入口或前台首页。
5. 在 Chrome 手机模拟模式下查看前台图片、分类和菜品列表是否正常。
