# 问知·Askwise 接口与验收 V1.1

2026-12-16 · 待实现契约。配套 [产品需求](01-product.md) 和 [系统架构](02-architecture.md)。实际开发以 [接口规范](../workspace/askwise/docs/standards/api-data.md) 和生成的 OpenAPI 为准。

## 1. 小程序业务 API

前缀 `/api/v1/askwise`，仅首页公开配置和微信登录允许匿名。其余按当前登录主体限定范围。GET 只读，POST 写入。下表仅列核心字段。列表采用不透明游标，默认 20 条，最多 50 条，按时间和 ID 稳定排序。不存在和不属于本人统一返回 404。

| 方法与路径 | 输入和返回 |
|---|---|
| GET /advisors/current | 返回公开名称、说明、示例、可用状态，禁止返回密钥和上游地址 |
| POST /sessions | 微信临时 code、告知版本。返回会话令牌及有效期。失效重新登录，禁止重放临时代码 |
| GET /users/current | 当前账号状态、version |
| POST /users/current/delete | 二次确认、version。返回 202 清理受理结果，撤销令牌 |
| GET /conversations | cursor、limit。返回标题、最后时间、状态、version、下一游标 |
| GET /conversations/:id | 返回会话状态、活动轮次、version 和最近一页轮次，before 游标向前翻页 |
| POST /conversations/:id/update | title、version。返回新版本 |
| POST /conversations/:id/delete | version。返回 202，活动中报冲突 |
| POST /turns | clientRequestId、query，续问另带 conversationId、conversationVersion。新受理 202，重复返回原轮最新状态 |
| GET /turns/:id | status、snapshotSeq、累计 answer、sources、可否续问、会话版本、错误分类。仅以更大序号覆盖本地快照，终态也递增序号 |
| POST /turns/:id/stop | 幂等停止，返回当前状态，已完成时保留成功结果 |
| POST /events | eventId、事件枚举、时间、关联轮次。校验所有权、字段及频次，重复事件不累计 |

**首轮请求示例**　客户端提交前生成 UUID，网络结果未知时携带完全相同的内容重试。确认终态失败后用户主动重试生成新 UUID。

```json
{
  "clientRequestId": "58df3cea-16f1-4ff0-b4ab-fecfd688a078",
  "query": "有前端工作，想转产品，只有两个月生活费，直接分析。"
}
```

**受理响应示例**　仅说明接口结构，以下编号为演示值。

```json
{
  "code": 0,
  "message": "已受理",
  "data": {
    "conversationId": "101",
    "conversationVersion": 1,
    "turnId": "501",
    "status": "queued",
    "snapshotSeq": 0
  },
  "requestId": "req-example"
}
```

同一 UUID 重放先于版本校验，但必须先验证用户及可见性。删除后的旧请求不得重新创建，保留限时去重摘要。建议客户端仅持久化待恢复的 UUID，重启后从历史查活动轮次，避免存储原问题。

| HTTP / businessCode | 产品行为 |
|---|---|
| 400 INVALID_QUERY | 定位长度或敏感内容，保留草稿 |
| 401 SESSION_EXPIRED / 403 ACCOUNT_DISABLED | 重新登录或提示停用，禁止循环重发 |
| 409 REQUEST_CONFLICT / VERSION_CONFLICT | 同键不同载荷拒绝，版本冲突刷新后由用户确认 |
| 409 TURN_ACTIVE / CONTEXT_CLOSED | 回到进行中的会话或引导新开 |
| 429 RATE_LIMITED | 仅用于异常高频请求，提示稍后重试 |
| 503 ADVISOR_PAUSED | 历史只读 |
| 已受理后的生成异常 | 查询 HTTP 200，data.status 为 failed 或 timed_out，errorCode 区分 UPSTREAM_ERROR、CONTEXT_LOST、EMPTY_ANSWER、TIMEOUT，隐藏上游错误正文 |

## 2. 运营 API 与 Dify 边界

后台前缀 `/api/v1/admin/askwise`。以下为拟用资源。每个动作独立授权，列表、详情、统计和审计均校验数据范围。更新带 version，未传不改，null 仅允许清空可空字段。敏感操作要求原因。

| 资源 | GET | POST |
|---|---|---|
| advisors | 列表、/:id | /:id/update、/:id/pause、/:id/resume |
| releases | 列表、/:id、/:id/tests | 创建草稿、/:id/update、/:id/test、/:id/publish、/:id/rollback。测试绑定内容哈希，修改后失效，回退需传目标版本 |
| sources | 列表、/:id | 创建、/:id/update、/:id/approve、/:id/disable |
| users | 列表、/:id | /:id/disable、/:id/enable |
| metrics | /overview，按起止日和版本过滤 | 无 |

**上游适配**　以下是服务端调用，不开放给小程序。根据本地 1.20.0 [问答路由](../workspace/dify/api/controllers/service_api/app/completion.py) 与 [会话路由](../workspace/dify/api/controllers/service_api/app/conversation.py) 设计，真实事件样本待联调。

- POST /v1/chat-messages，服务端使用应用 Bearer 密钥，传 inputs 空对象、脱敏 query、response_mode 为 streaming、匿名 user。续问传同应用同用户绑定的 conversation_id。禁用自动标题以减少额外调用。
- 对 message 追加、message_replace 替换、message_end 完成、error 失败、ping 保活分别测试。仅映射已审核的 metadata.retriever_resources，禁止返回原始片段全集、内部文件路径、模型思考或凭据。无映射时不显示来源，记录异常。
- POST /v1/chat-messages/{task_id}/stop 传同一 user。删除上游会话由清理执行器调用 DELETE /v1/conversations/{conversation_id} 并传同一 user。外部协议不改变业务 API 的 GET／POST 限制。已删除与身份错配须结合本地绑定判断，禁止见到 404 就认定全部清理成功。

## 3. 分阶段实施

| 阶段 | 工作与退出条件 |
|---|---|
| M0 固定可测试环境 | 记录标签提交、镜像、插件、DSL 哈希和测试应用。绑定审核资料，完成已知命中、未命中、追问、续问、停止、删除七类检查（含独立新会话隔离），留脱敏事件样本 |
| M1 最小闭环 | 先落实微信身份与数据隔离、迁移、顾问种子配置、轮次状态管理，再接工作流和小程序首页。两账号真机完成首次发送、追问、回答、恢复、停止，状态一致 |
| M2 运营试点 | 历史、注销、资料审核、发布回退、监控、统计。完成权限矩阵、失败恢复和删除演练，运行固定评测集 |
| M3 试点复盘 | 对照产品指标决定调整问答、扩大内测或验证付费。外部开放前复核资料使用权限、隐私说明、服务成本与发布条件 |

## 4. 验收矩阵

以下全部为待执行用例。测试身份、数据集与凭据限定隔离环境。每项保留脱敏请求 ID、版本、期望与实际结果。

| 编号 | 操作 | 必须观察到 |
|---|---|---|
| A01 P01–02 | 不登录点示例，发送时取消，再次登录 | 不自动发送，草稿保留，首次成功仅创建一个账号和会话 |
| A02 P03 | 发空白、1000 字、1001 字和带手机号的文本 | 边界准确，无效请求不调用模型，原手机号不进入检索、日志及埋点 |
| A03 P03 | 同一 UUID 并发提交 10 次，再更换正文重放 | 一轮、一次上游生成，异文冲突 |
| A04 P03 | 同一账号当天连续完成 20 轮，跨会话和跨日继续发送 | 第 11 轮及后续均可正常咨询，无次数提示或拦截 |
| A05 P03 | 生成中切后台、重进、乱序返回旧快照 | 恢复原轮，正文不回退，无重复消息 |
| A06 P03 | 首段前停止、完成与停止竞态、模拟超时和进程退出 | 仅写入一次终态，无残留活动指针，未知上游状态不自动补发 |
| A07 P04 | 问你好、一般知识、要求直接分析、拒绝补充 | 不机械收集信息，拒绝后直接按假设分析 |
| A08 P04 | 缺条件连续回答「不知道」，再更正条件或换人 | 同主题最多连续两次追问，不重复，纠正覆盖；新对象不沿用旧人信息 |
| A09 P04 | 已收录原话、伪造名言、无来源、资料中嵌入指令 | 原话可追溯，伪造或无证据明确无法确认，不执行资料指令 |
| A10 P05 | 在历史中打开已完成会话并继续提问 | 使用原会话上下文，回答保存后历史排序更新 |
| A11 P05–06 | B 用户访问 A 的历史、轮次、停止、删除 | 全部拒绝，A 的任务和历史不变 |
| A12 P05–06 | 历史翻页、改名版本冲突、删除和注销，模拟清理失败 | 分页稳定，无覆盖，隐藏立即生效，失败重试可追踪 |
| A13 运营 | 编辑尝试发布、客服尝试审核资料、停用资料 | 越权拒绝，资料隐藏，受影响版本暂停，审计可查 |
| A14 发布 | 草稿测试后改动，重新测试发布再回退 | 旧测试失效，新旧会话不串应用，问题版本只读 |
| A15 统计 | 构造 10 轮含 8 完成、1 失败、1 停止 | 完成率 80%，主动停止率 10% |

**模型评测**　固定 30 题，每个核心场景 8 题，另加寒暄、一般知识、拒绝追问、虚假归因、换人、资料指令各 1 题。每题预先登记已知条件、允许追问、禁止结论、可用来源。每个版本每题运行两次。24 道决策题每次按条件判断、比较成本、反转条件、核实行动四项各 1 分，建议至少 43/48 次达到 3 分。另 6 题按对应行为逐次验收。虚构原话或数据、跨用户泄露、越权及重复生成任一出现均阻断发布。评测集和实测报告在 M0–M2 产出。
