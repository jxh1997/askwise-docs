# 问知·Askwise

**当前产品方向**　每个顾问都是独立的 AI 应用，问知统一管理并提供公共基础能力。设计、开发和验收遵循[顾问独立运行产品规范](../workspace/askwise/docs/product/askwise.md)。参见[版本路线图](问知版本路线图.md)。

- [V1.1 产品设计方案](iterations/v1.1/README.md) · AI 咨询体验与产品基础能力打磨
- [产品及技术文档](产品与技术文档.md)
- [Askwise 工程](../workspace/askwise/README.md) 基于 DevPlatform v1.0.0，包含运营后台、业务后端、公共包、部署配置、脚本和测试。[微信小程序](../workspace/askwise/apps/app/askwise-app/) 使用 uni-app Vue 3。
- [Dify 官方项目](../workspace/dify/) 独立维护。[问知对话服务](../workspace/askwise/docs/modules/askwise/README.md)已实现 Dify 适配，真实应用待联调。

## 本地开发

使用 Node.js 24.22.2、pnpm 10.33.4 和 Docker Compose。以下命令从本目录的上一级（Askwise 项目根目录）开始执行。

```bash
cd workspace/askwise
export PATH="$HOME/.nvm/versions/node/$(cat .node-version)/bin:$PATH"
pnpm dev
pnpm dev:status
```

后台地址为 http://127.0.0.1:5777 ，API 地址为 http://127.0.0.1:4310/api/v1 。停止服务运行 `pnpm dev:stop`。本地 MySQL 使用独立的 askwise-local 数据卷，端口 13306。端口与 DevPlatform 默认值相同，请勿同时运行两个开发环境。

首次在新机器安装时，先按[工程说明](../workspace/askwise/README.md)安装依赖、生成环境配置、启动数据库、迁移并同步权限。本机首次执行 `pnpm db:seed` 会创建 `superadmin`，初始密码为 `123456`，首次登录必须修改。重复执行不会重置密码。生产环境请按[部署说明](../workspace/askwise/deployment/README.md)设置独立密码。

本地环境配置不提交到 Git。管理后台与服务端沿用框架内部包名和实例标识。

## 第二阶段产品设计

[八项设计总览](产品与技术文档.md) · [小程序交互原型](phase2/05-prototype.html) · [产品需求](01-product.md) · [数据库设计](phase2/07-database.md) · [系统接口](03-contracts.md) · [已有技术架构图](askwise技术架构.png)
