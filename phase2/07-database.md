# 07　MySQL 数据库设计 V1.2

配套 [需求](../01-product.md) 与 [事务边界](../02-architecture.md)。下文保留规划模型。当前实际结构以 Askwise 迁移为准，已实现 14 张 aw_ 表。微信令牌独立存储在 aw_sessions，试答以版本号校验。aw_quota_policy 存全局限额和版本，aw_usage 以 turn_id 唯一记账，aw_feedback 每轮仅一条带版本号的评价。运营统计使用现存问答，不依赖独立事件表。

## 关系

```mermaid
erDiagram
  USERS ||--o{ CONVERSATIONS : owns
  ADVISORS ||--o{ RELEASES : publishes
  RELEASES ||--o{ RELEASE_TESTS : verifies
  RELEASES ||--o{ CONVERSATIONS : pins
  CONVERSATIONS ||--o{ TURNS : contains
  TURNS ||--o{ TURN_SOURCES : cites
  SOURCES ||--o{ TURN_SOURCES : supports
  RELEASES ||--o{ RELEASE_SOURCES : includes
  SOURCES ||--o{ RELEASE_SOURCES : maps
  USERS ||--o{ EVENTS : triggers
  USERS ||--o{ CLEANUP_JOBS : requests
  USERS ||--o{ REQUEST_KEYS : deduplicates
```

## 字段约定

MySQL InnoDB、utf8mb4。各表 id BIGINT 自增主键，created_at、updated_at 为 UTC DATETIME(3) 由服务写入，version INT 默认 1。运营维护表另带 created_by、updated_by BIGINT，来自后台主体。下文 ID 均 BIGINT，时间后缀 _at 均为 UTC DATETIME(3)，状态 VARCHAR(24)，V(n) 为 VARCHAR(n)，H 为 BINARY(32) 摘要，? 表示可空且默认 NULL。其他字段非空，无默认值时创建必须提供。布尔用 TINYINT(1)。外部标识和唯一编码按大小写敏感排序。唯一约束记 U，普通索引记 I。ID 与 DECIMAL 对外用字符串。

### 身份与会话

| 表 | 业务字段 | 约束与查询 |
|---|---|---|
| aw_users | appid V(64)、openid_cipher VARBINARY(512)?、openid_hash H?、upstream_alias V(64)、notice_version V(32)、accepted_at、status 默认 active、deleted_at? | U(appid,openid_hash)，U(upstream_alias)，I(status,id)。active / disabled / deleting / deleted，清理后抹除身份映射 |
| aw_conversations | user_id、release_id、app_ref V(64)、remote_id V(128)?、title V(30)、status 默认 open、active_turn_id?、last_at、deleted_at? | U(app_ref,remote_id)，I(user_id,deleted_at,last_at,id)，I(release_id,status)，I(last_at,id)。open / readonly / deleted |
| aw_turns | user_id、conversation_id、client_request_id CHAR(36)、query TEXT、answer MEDIUMTEXT?、status 默认 queued、snapshot_seq INT 默认 0、lease_token CHAR(36)?、lease_until_at?、attempted_at?、task_ref V(128)?、message_ref V(128)?、first_text_at?、ended_at?、error_code V(48)?、input_tokens INT?、output_tokens INT?、cost DECIMAL(18,8)?、currency CHAR(3)? | U(user_id,client_request_id)，I(conversation_id,id)，I(user_id,status)，I(status,lease_until_at,id)，I(created_at,status)。状态机见架构第 3 节，成本按币种分组，金额未知时两字段均空 |
| aw_request_keys | user_id、request_id CHAR(36)、payload_hash H、turn_id?、expires_at | U(user_id,request_id)，I(expires_at)。保存去重信息，不留问题明文。已删除轮次的指针置空，窗口内拒绝重建 |

### 顾问、发布与资料

| 表 | 业务字段 | 约束与查询 |
|---|---|---|
| aw_advisors | code V(32)、current_release_id?、status 默认 paused、reason V(300)? | U(code)。active / paused。首版一条，公开名称和说明来自发布快照 |
| aw_releases | advisor_id、release_no V(32)、display_name V(40)、intro V(200)、examples JSON、app_ref V(64)、credential_ref V(100)、dsl_hash H、config_hash H、model_spec JSON、dataset_revision V(64)、status 默认 draft、published_at?、published_by? | U(advisor_id,release_no)，U(app_ref)，I(advisor_id,status,id)。draft / published / blocked。examples 恰好三条，model_spec 含模型与插件版本，仅存凭据别名 |
| aw_release_tests | release_id、config_hash H、status 默认 queued、report JSON?、finished_at? | I(release_id,config_hash,id)。queued / running / passed / failed。只存测试项与脱敏结果 |
| aw_sources | source_code V(64)、revision INT、title V(200)、publisher V(100)、published_on DATE、url V(2048)、evidence_type V(24)、usage_scope V(300)、status 默认 pending、reviewed_by?、reviewed_at?、reason V(300)? | U(source_code,revision)，I(status,id)。pending / approved / disabled。来源原文或转述需标记，已审核变更新建修订 |
| aw_release_sources | release_id、source_id、dataset_ref V(128)、document_ref V(128) | U(release_id,dataset_ref,document_ref)，I(source_id,release_id)。来源修订由 source_id 固定 |
| aw_turn_sources | turn_id、source_id、fragment_hash H、excerpt V(500)、rank_no INT | U(turn_id,source_id,fragment_hash)，I(source_id,turn_id)，I(turn_id,rank_no)。只存获准展示的摘录，查询再校验来源状态 |

### 观测与清理

| 表 | 业务字段 | 约束与查询 |
|---|---|---|
| aw_events | event_id CHAR(36)、user_id、release_id、turn_id?、event_type V(32)、occurred_at、example_no TINYINT? | U(event_id)，I(release_id,occurred_at,event_type)，I(user_id,occurred_at)。仅存白名单属性，服务完成等以轮次表为事实依据 |
| aw_cleanup_jobs | user_id、target_type V(24)、target_id BIGINT、destination V(24)、status 默认 queued、attempts INT 默认 0、next_run_at、last_error V(48)?、finished_at? | U(target_type,target_id,destination)，I(status,next_run_at,id)。user / conversation，local / dify，queued / running / retry / done / manual |

## 一致性与生命周期

1. 关联 ID 采用同类型，普通外键 RESTRICT，禁止级联删除历史。顾问当前版本、会话活动轮次等回指在同事务验证归属。清理任务的多态目标由应用维护。新增 BIGINT 按唯一键回读，无自然键使用框架已验证的同连接方式。
2. 受理先锁用户，再锁本人会话，校验未删除及版本，锁内复查请求键与活动轮次。将去首尾空白的 query、会话 ID 或空值和版本规范化后计算 HMAC 摘要。一次事务落请求键、会话、轮次和活动指针。重复请求回读，出站调用在提交后。请求键至少保留至终态后 24 小时，轮次仍存时不得提前清理。
3. 执行器按租约和原状态条件更新。终态同时递增快照序号、清空活动指针并更新时间。停止与完成只允许一个成功。消息和活动状态分离，版本冲突不得在已出站后重发。发布时锁定顾问与目标版本，验证映射、测试哈希、审核状态及应用归属，更新指针并同事务审计。
4. 删除先隐藏并插入清理任务。先确认上游删除，再清摘录、事件、正文、会话及临时映射。上游缺少标识或失败时进入人工核对，不能无限保留明文；隔离必要引用，按留存策略清除正文。注销先撤销会话、终止任务，所有上游清理后抹除身份标识，保留无身份占位以维持关联。删除后实时报表按现存数据重算，历史统计可能下降。
5. 索引验证覆盖同用户并发 10 次、历史游标翻页、过期任务扫描、来源撤回关联查询和版本时间窗聚合。迁移按用户与顾问、发布与资料、会话与轮次、关联与任务顺序建立，回指最后添加。回滚先停写备份、切回兼容版本，再逆序处理依赖。真实数据表不得直接删除。上线前在隔离 MySQL 验证字符集、ID 精度、并发、清理和恢复。
