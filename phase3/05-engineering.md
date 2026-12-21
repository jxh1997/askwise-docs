# 工程交接｜仅设计，未执行迁移或修改服务

## 用当前实现约束设计

小程序沿用 /api/v1/askwise，运营使用 /api/v1/operations/askwise。以 [模块说明](../../workspace/askwise/docs/modules/askwise/README.md) 和 [现行 OpenAPI](../../workspace/askwise/docs/api/openapi.json) 为准。保留 NDJSON 增量、快照恢复、单用户单轮、180 秒总时限。早期纯轮询、90 秒超时与 12 表草案不能用作当前运行依据。

| 顺序 | 设计变更 | 完成条件 |
|---|---|---|
| 1 | 首页从 GET /home 的 items 读取已发布名称、intro 和 examples。既有字段能覆盖先不扩表。新顾问没有示例时禁用旧分类，不影响默认顾问 | 两个顾问来回切换 5 次，问题和实际被调用的顾问一致 |
| 2 | 新增公开入口码，GET /home?entryCode=… 返回 entryStatus（none、matched、unavailable）与 matchedAdvisorId。入口码随机、不含用户身份，长度 8–32 位字母数字，大小写统一；失效时不返回停用详情 | 旧端无参数正常工作。公开入口只有顾问码，禁止携带问题、路径里的用户 ID、会话和令牌 |
| 3 | POST /turns 新会话沿用 advisorId，增加可选 expectedReleaseId，与首页公开的 releaseId 比较。旧客户端省略时按现规则。续问仅按原会话绑定。重复请求先验证归属并回读原轮 | 版本变化返回 409 ADVISOR_CHANGED，保留输入并重新确认；已受理重放不重复生成 |
| 4 | 首页现有 pending 跳转携带 query，建议改为内存草稿引用，登录完成按原顾问恢复；进程重启找不到草稿时回输入页 | 真机检查分享、跳转和日志不含问题。旧分享路径仍可打开通用首页 |
| 5 | 运营复用 advisors 草稿、试答、发布和启停。新增入口生成和撤销 POST /advisors/:id/entries、POST /entries/:id/revoke，version 条件更新，审计与变更同事务 | 入口归属逻辑顾问，发布新版本无需换码，已撤销码永久保留不可复用。只读人员无权修改 |
| 6 | 第二批增加快照可选 preparation {title,items[]}，以及 POST /preparation-events 传 eventId、turnId、type，type 仅 preview 或 copied。登录校验本人已完成轮次；版本从轮次反查 | 未开启或缺少合法结构则字段缺省。客户端只有剪贴板成功后才发 copied，失败不重试复制操作 |

## 数据与工作流增量

先手选顾问验证，再按需求迁移。新增表名为建议，实施前以实体和迁移为准。BIGINT 对外为字符串，时间 UTC，统计按北京时间。所有新增写入白名单、归属及权限校验，禁止通过前端传入 Dify 应用、凭据或知识库标识。

- aw_advisor_entries：id、advisor_id、code VARCHAR(32) 唯一、status、version、created_by、created_at、revoked_at。索引 (advisor_id,status)。逻辑顾问稳定 ID 需在实现前核实，禁止绑定易失效的单次版本 ID。
- 发布快照增加 preparation_enabled，默认关闭，纳入试答配置摘要。aw_turns 可空 JSON preparation 只存脱敏标题和 1–5 条行动，每条不超过 80 字，标题最多 30 字。删除随问答清理。资料停用后重新查询不返回清单。
- aw_preparation_events：event_id 唯一、turn_id、type、occurred_at。索引 (turn_id,type,occurred_at)。通过轮次关联主体和发布版本，不存清单文本。轮次删除时一并清理。按事件 ID 幂等，人数按用户去重。
- 先在复制的测试工作流验证是否能可靠取得独立结构化输出，同时保持原回答流。不可将模型的 JSON 直接混进气泡或通过截取 Markdown 猜测行动项。结构不合格或上游只返回文本时仅保留普通建议，不额外发起模型调用。
- 展示前仅接受纯文本，过滤联系方式、链接和可识别个人信息，结果存疑时直接隐藏。不能保证模型脱敏完全可靠，仍需用户检查。禁用对外自动发送。首次试点为公开资料，操作员代管，未来合作方自助需另做租户隔离设计。

## 发布与撤回

开发顺序为首页适配、入口解析、登录恢复、版本保护、清单结构试验、事件汇总。先部署兼容旧端的服务，再更新体验版。若入口异常，关闭入口切回手选；清单异常单独关闭，原问答保持可用。资料异常必须暂停受影响版本，不能仅隐藏前端。

验收数据用两名测试者、两个顾问、同顾问两个版本、一条撤回资料。逐项执行 PRD 的 A01–A07，再覆盖错误入口、登录期间换版本、旧分享、跨账号读事件、重复上报、取消全选、剪贴板失败、历史删除、普通问答无清单及流式断线。涉及接口和数据库的改动另走工程审查，本轮不修改代码或生产配置。
