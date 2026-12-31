# 任务接口约定：查询、SSE 续接与取消

用于路由切换、SSE 断线或浏览器刷新后，界面仍能查到任务状态和结果。这里只写前端依赖的接口事实，路径和字段名沿用项目现有契约。服务端的执行方式、持久化和并发控制见 `ai-backend-quality` 的「任务与流式响应」。

## 端点

```http
POST /api/tasks
Idempotency-Key: 4da...
Content-Type: application/json

{"conversationId":"c-1", "prompt":"..."}

202 Accepted
{"taskId":"t-1", "status":"queued"}

GET /api/tasks/t-1
200 {"taskId":"t-1", "conversationId":"c-1", "status":"running",
     "lastSeq":15, "snapshot":"已经生成的完整文字..."}

GET /api/tasks/t-1/events?after=15
Accept: text/event-stream

id: 16
data: {"taskId":"t-1","seq":16,"type":"delta","text":"后续内容"}

id: 17
data: {"taskId":"t-1","seq":17,"type":"succeeded","snapshot":"完整结果"}

POST /api/tasks/t-1/cancel
202 {"status":"cancel_requested"}
```

## 前端依赖的约定

- **创建**：立即返回稳定的 `taskId`，不等生成完成。同一次提交重试时复用原幂等键，得到同一个任务。
- **状态**：取值为 `queued`、`running`、`cancel_requested`、`succeeded`、`failed`、`cancelled`。正文增量用 `delta` 事件表示，不另设任务状态。
- **续接**：SSE 的 `id` 与 `seq` 一致，新订阅从 `after` 之后补播。浏览器自动重连时会带 `Last-Event-ID`，与 `after` 同时出现时以哪个为准由接口约定，避免重复补播。
- **快照兜底**：查询接口返回权威快照和对应的 `lastSeq`。事件过期或缺失时，先取快照再从该位置续接。
- **断开与取消**：关闭订阅不影响任务执行。取消接口只表示请求已受理，是否停止以后续终态为准；取消与完成同时发生时，以服务端返回的终态为准。
- **归属**：事件和响应按 `taskId`、`conversationId` 和序号匹配，丢弃不属于当前任务或已经过时的内容。查询、订阅和取消被拒绝时，按无权限处理。
