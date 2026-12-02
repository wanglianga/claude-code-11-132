# 条件登记表设计与填写平台

业务人员自行设计一份**会随答案变化的登记表**：填写者改动前面的选项后，后面不再适用的答案不会继续生效。
React + TypeScript 前端、FastAPI 后端、PostgreSQL 存储，自带虚构登记样例、本地账号与提交列表，**不连接任何外部政务系统**。

---

## 1. 功能与语义（实现要点）

### 字段与条件
- 字段类型：`text` 文本、`boolean` 布尔、`single_select` 单选、`decimal` 十进制定点数（声明 `scale` 小数位）。
- 每个字段有**稳定身份 `id`**（发布后不可改语义）、顺序 `position`、类型、`required`、显示条件 `condition`。
- 条件表达式只允许：`equals` 相等、`num` 数值大小（`lt/le/gt/ge`）、`isEmpty` 为空、`and/or/not`。**不执行任何脚本**。
- `condition = null` 表示始终显示。

### 显示状态计算
- 依赖图按**拓扑顺序**求值：字段只在它引用的字段求值之后才计算。排序键为 `(position, id)`，前端与后端一致。
- 被隐藏字段**视为空值**参与下游条件：`isEmpty(隐藏字段)` 为真，`equals` / `num` 与该字段比较为假。
- 被隐藏字段**不进入当前有效答案集合**，**不触发必填校验**。

### 空值语义（关键）
- **空 ≠ 0 ≠ false ≠ ""**。空（未填写 / 隐藏）是一个独立状态。
- 仅 `isEmpty` 对空成立；`equals`、`num` 遇空一律为 `false`（`and`/`or`/`not` 照常组合）。
- 隐藏前的输入可暂存在本机（localStorage），重新显示时可一键恢复；但**服务端正式提交只接受提交当时显示且通过校验的字段**。

### 十进制（拒绝二进制浮点）
- 值以**整数 minor units + 声明 scale** 保存（例如 `0.10` @ scale=2 → `10`），前后端都用整数/BigInt 运算。
- 输入小数位超过声明精度直接**拒绝**（错误码 `decimal_precision`），绝不静默舍入；输入浮点数或指数表示同样拒绝。
- 呈现时按 scale 还原为 `"0.10"` 这样的精确字符串。

### 求值策略（解释 vs 编译）
- **解释模式**：每次填写重新遍历条件定义求值，易跟随新定义，但大表反复解析。
- **编译模式**：发布时把每个字段的条件编译成后缀指令序列（`ISEMPTY/EQ/NUM/AND/OR/NOT`），同版复用；发布或引擎语义变化（`ENGINE_VERSION` / 定义哈希变化）时自动判定计划过期并需重建。
- 发布时同时用**随机 + 边界探针**对照解释语义核对编译计划，不一致则拒绝发布。
- **设计预览、填写、服务端复核三处使用同一引擎语义**，产出相同有效集合。

### 版本与提交
- 发布生成**不可变表单版本**（`form_version`），草稿绑定其 `version_id`；设计改稿不影响已填记录。
- 提交携带：`requestNo` 请求号、`draftRevision` 草稿修订、`versionId`。
  - **同请求号同内容**重试 → 返回原提交结果（`idempotentReplay: true`）。
  - **同请求号不同内容** → `409 request_conflict`。
  - 草稿版本已非最新发布版 → `409 stale_version`（旧版提交被拒）。
  - 草稿修订号过期 / 两端同时保存 → `409 draft_conflict`（乐观锁）。

---

## 2. 目录

```
backend/
  app/
    core/model.py        # 定义校验：id/类型/操作数类型/未知引用/环检测/拓扑
    core/decimal_util.py # 精确定点解析（整数 minor units）
    core/engine.py       # 解释求值 + 编译计划 + 探针核对
    core/seed.py         # 虚构样例“家用辅助器具登记表”
    services/            # forms / drafts / submissions / bench
    main.py              # FastAPI 路由（API + 可选托管前端）
    openapi.py           # OpenAPI 3.1 标签化文档 + Swagger UI
  tests/test_api.py      # 18 个后端/Python 语义测试
  scripts/gen_parity.py  # 生成跨引擎一致性夹具
frontend/
  src/engine.ts          # 与后端逐字对齐的 TS 引擎（解释 + 编译）
  src/decimal.ts         # BigInt 精确定点
  src/pages/             # 总览 / 设计 / 填写 / 提交列表 / 验证实验室
  src/__tests__/         # 9 个引擎语义测试 + 264 条跨引擎夹具
shared/parity-fixtures.json
Dockerfile / docker-compose.yml
```

---

## 3. 本地启动（容器内已预装运行时）

### 方式 A：Docker Compose（评审环境含 Docker 时）
```bash
docker compose up --build
# 前端+API: http://localhost:8000   Swagger: http://localhost:8000/docs
```
Compose 会起 PostgreSQL 18 与单服务（FastAPI 同时托管构建后的 SPA）。
> 说明：当前开发容器内没有 docker CLI，因此 Compose 镜像构建未在本轮实测；本轮实测走的是方式 B 的直接运行与完整测试。

### 方式 B：本机直接运行（本仓库默认预装了 PG）
```bash
# 1) 后端
cd backend
/opt/python-3.12/bin/python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
DATABASE_URL=postgresql://ccdev:ccdev@127.0.0.1:5432/ccdev FORMS_SCHEMA=forms_dev \
  .venv/bin/python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
# 表结构在启动时自动建立；样例表单自动 seed 并发布 v1

# 2) 前端（开发热更新，代理 /api 到 8000）
cd frontend
/opt/node-22/bin/npm install
/opt/node-22/bin/npm run dev   # http://localhost:5173
```
> 只跑单服务也可：`cd frontend && npm run build` 后，FastAPI 会托管 `frontend/dist`，直接访问 `http://localhost:8000`。

---

## 4. 本地账号（虚构）

| 用户名 | 密码 | 角色 |
| --- | --- | --- |
| `admin` | `admin123` | 设计者（建表/发布） |
| `clerk` | `clerk123` | 填写员 |
| `reviewer` | `review123` | 复核员 |

页面左下角可切换身份（通过 `X-User` 请求头传递）。所有数据为虚构样例。

---

## 5. 验证方式

### 自动化测试（已实际执行通过）
```bash
# 后端 18 个测试（使用隔离 schema forms_test，自动重建）
cd backend
FORMS_SCHEMA=forms_test .venv/bin/python -m pytest tests -q
# 实测 => 18 passed

# 前端 274 个测试（9 语义 + 264 跨引擎一致性夹具 + 1 夹具计数自检）
cd frontend
/opt/node-22/bin/npm test        # 实测 vitest run => 274 passed
/opt/node-22/bin/npm run typecheck
```
跨引擎一致性夹具由 `backend/scripts/gen_parity.py` 生成，后端与前端同一组 264 个用例逐一比对 `visible/effective/errors/ignoredHidden`，确保三处（预览/填写/复核）语义一致。

### 已实测验证的结论（本轮）
- 后端 pytest：18 passed；前端 vitest：274 passed；`tsc -b` 无错误。
- 浏览器实测（Playwright，Chromium）：样例填写 → 设备改“否”后隐藏并暂存 → 恢复成功；`0.100` 被拒、`0.10` 保留；提交后有效答案不含设备号；同请求号重放返回原结果、同号异内容 409；旧版草稿 409 `stale_version`。
- 20 分支 × 5000 次填写：解释 391ms、编译 136ms（约 2.9×），两模式结果一致。
- Swagger UI `/docs` 与 `/openapi.json` 返回 200。

### 手工验证脚本（浏览器中）
打开 `http://localhost:8000`，按下列步骤复现题目要求：

1. **“先填设备再改否”**：进入样例“填写”页 → 开始填写 → “是否携带设备”选“是”，填设备编号与类别 → 改回“否”。
   → 设备字段隐藏，输入进入右侧“本机草稿暂存”；提交后“已丢弃的隐藏字段”含 `device_no/device_kind`，正式有效答案中不含设备号。
2. **金额 0 / 空 / false / 0.10**：`设备数量=0` 或留空都会让“申请补贴金额”隐藏；数量=2 时填 `0.100` 会被拒绝（精度），`0.10` 原样保留。
3. **设计预览**：设计页切到“预览”，与填写页、服务端复核得到相同有效集合。
4. **验证实验室**（左侧导航）一键运行全部：
   - 客户端伪造隐藏值 → 服务端丢弃；
   - 循环条件 → 发布被拒（`a → b → a`）；
   - 未知字段 / 类型不符 → 被拒（`unknown_ref`、`operand_type`）；
   - 旧版草稿提交 → `409 stale_version`；
   - 两端同时保存 → 一方成功、一方 `409 draft_conflict`；
   - 20 分支重复填写性能对照（解释 vs 编译）。

### OpenAPI / Swagger UI
- 文档：`http://localhost:8000/docs`（OpenAPI 3.1，按 `meta/forms/engine/drafts/submissions` 分组，含本地账号安全方案 `X-User`）。

---

## 6. 关键 API 速览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/forms` · `/api/forms/{id}` | 列表 / 详情（含依赖图与版本） |
| PUT | `/api/forms/{id}/draft` | 保存设计草稿（校验失败 422） |
| POST | `/api/forms/{id}/validate` | 仅校验定义，返回依赖图 |
| POST | `/api/forms/{id}/publish` | 发布不可变版本 + 编译并核对条件计划 |
| POST | `/api/forms/{id}/preview` | 用当前定义（解释语义）预览有效集合 |
| POST | `/api/versions/{vid}/evaluate` | 服务端复核任意答案的有效集合 |
| POST | `/api/versions/{vid}/plan/rebuild` | 重建并核对编译计划 |
| POST | `/api/drafts` | 基于版本创建草稿 |
| PUT | `/api/drafts/{id}` | 乐观锁保存（`expectedRevision`） |
| POST | `/api/drafts/{id}/submit` | 正式提交（幂等请求号 + 版本 + 修订） |
| GET | `/api/submissions` | 提交列表（服务端复核快照） |
| POST | `/api/versions/{vid}/bench` | 20 分支解释/编译性能对照 |

---

## 7. 设计取舍说明

- **发布即编译**：每次发布同时编译条件计划并用解释引擎对拍，保证两者一致后才可发布；引擎版本或定义哈希变化时计划自动失效。
- **三处同源**：前端 `engine.ts` 与后端 `engine.py` 采用相同的数据形状与拓扑排序，264 条夹具用例逐条比对锁定一致性。
- **十进制无浮点**：全链路整数 minor units（Python `int` / TS `BigInt`），超精度拒绝而非舍入。
- **隐藏值不可伪造**：服务端以自身求值结果为准，客户端塞入的隐藏字段一律丢弃并记录于 `ignoredHidden`。
