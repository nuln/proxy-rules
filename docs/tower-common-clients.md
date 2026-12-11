# Tower：common / clients 拆分改造任务书

> 交给实现方（另一个 AI）的完整任务说明。
>
> **状态：已完成（2026-12-11）**
> - `common/`、`clients/` 已推送 `master`；
> - tower 已实现客户端识别、合并与白名单，并先于仓库文件上线（带回退）；
> - 根目录旧 `mihomo.yaml` / `mihomo.lite.yaml` / `mihomo.headless.yaml` / `stash.yaml`
>   已删除，`shadowrocket.conf` 保留；
> - tower 侧的旧文件回退已移除，直接读取 `common/*` 与 `clients/*`。

## 1. 目标

把 tower 从：

```
拉取一份规则模板（mihomo.yaml / mihomo.lite.yaml / shadowrocket.conf）
+ buildFullConfig 里硬编码客户端配置
```

改为：

```
common/base.yaml | common/lite.yaml
        +
clients/<client>.yaml
        +
订阅节点
        ↓
按客户端类型合并、白名单过滤
        ↓
输出一份正确的单文件配置
```

职责划分：

- `common/*`：规则顺序、`rule-providers`、默认基础参数（`mixed-port` / `allow-lan` / `mode` / `log-level`）；
- `clients/*`：客户端运行态（TUN / DNS / sniffer / geo / profile / controller 等）；
- tower：注入 `proxies`、构建 `proxy-groups`、合并 common + client、按目标做白名单过滤。

## 2. 仓库侧文件（本地，未提交）

```text
common/base.yaml
common/lite.yaml
clients/sparkle.yaml
clients/android.yaml
clients/stash.yaml
clients/nas.yaml
```

约束：

- `common/*` 不包含 `proxies`、`proxy-groups`；
- `common/*` 只负责 `rules` / `rule-providers` / 基础默认值；
- `clients/*` 不包含 `rules` / `rule-providers` / `proxies` / `proxy-groups`；
- `clients/stash.yaml` 不含任何 mihomo 扩展；
- `clients/nas.yaml` 是唯一允许 `tun.enable: true` 的客户端文件。

## 3. 功能清单

### F1. 客户端类型

新增：

```ts
type ClientKind = "sparkle" | "android" | "stash" | "nas" | "legacy";
```

建议放在新文件 `src/render/client-configs.ts`：

```ts
const CLIENT_FILES: Record<Exclude<ClientKind, "legacy">, string> = {
  sparkle: "clients/sparkle.yaml",
  android: "clients/android.yaml",
  stash: "clients/stash.yaml",
  nas: "clients/nas.yaml",
};
```

`legacy` 表示保持当前行为，不加载 `clients/*.yaml`。

### F2. 客户端识别

优先级：

1. 显式 query 参数 `?client=sparkle|android|stash|nas`
2. User-Agent
3. 默认 `legacy`

UA 规则：

| UA 包含 | client |
|---|---|
| `stash` | `stash` |
| `sparkle` | `sparkle` |
| `clashmetaforandroid` / `clash for android` / `flclash` | `android` |
| `clash-verge` / `mihomo` / `clash` | `legacy`（或按产品决定 `sparkle`） |
| 未知 / 空 | `legacy` |

NAS 必须使用 `?client=nas`，因为 NAS 与桌面 Sparkle 都是 mihomo 系 UA，无法只靠 UA 区分。

非法 `client` 参数建议返回 400，并列出允许值。

### F3. 规则模板来源

`src/render/rule-templates.ts`：

```ts
TEMPLATE_FILES = {
  full: "common/base.yaml",
  lite: "common/lite.yaml",
  shadowrocket: "shadowrocket.conf",
};
```

> 历史：上线过渡期曾回退 `mihomo.yaml` / `mihomo.lite.yaml`。
> 这两个文件已删除，tower 的 fallback 也已移除，现在只读取 `common/*`。

`parseMihomoRuleTemplate` 需要额外解析 `basics`：

```ts
basics: {
  "mixed-port"?: number;
  "allow-lan"?: boolean;
  mode?: string;
  "log-level"?: string;
  ipv6?: boolean;
}
```

并纳入 template revision。

### F4. client 配置加载器

`src/render/client-configs.ts`：

```ts
interface ClientSnapshot {
  kind: ClientKind;
  config: Record<string, unknown>;
  revision: string;
  source: "remote" | "builtin";
  sourceUrl?: string;
  fetchedAt: number;
  stale?: boolean;
}

function detectClient(ua: string | null, explicit: string | null): ClientKind;
async function getClientConfig(kind: ClientKind, ctx: ExecutionContext): Promise<ClientSnapshot>;
async function getClientConfigStatus(): Promise<ClientConfigStatus[]>;
async function refreshClientConfigs(kinds?: ClientKind[]): Promise<ClientConfigStatus[]>;
```

拉取顺序：

```text
https://cdn.jsdelivr.net/gh/nuln/proxy-rules@<sha>/clients/<kind>.yaml
https://raw.githubusercontent.com/nuln/proxy-rules/master/clients/<kind>.yaml
https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/clients/<kind>.yaml
```

复用 `rule-templates.ts` 的 commit SHA 解析、内存缓存、Cache API、SWR 刷新策略。

要求：

- 上游失败不返回 500，回退内置默认；
- 记录 `stale`；
- revision 用配置内容的 hash。

### F5. 合并基础配置

`src/render/full-config.ts`：

```ts
interface FullConfigOptions {
  // 现有字段...
  client?: ClientKind;
  clientConfig?: Record<string, unknown> | null;
}
```

优先级：

```text
client 文件
  > 全局 settings（后台管理）
  > common/base 或 lite 的 basics
  > 内置默认
```

规则与 providers 仍来自 common；`proxies` / `proxy-groups` 仍由 tower 注入/构建。

需要 deep merge 的字段：

- `dns`
- `tun`
- `sniffer`
- `profile`
- `geox-url`
- 其他对象型字段

标量 / 数组直接覆盖。

### F6. 字段白名单

合并后、输出前过滤。

#### sparkle / android / legacy（mihomo）

允许：

```text
mixed-port, allow-lan, mode, log-level, ipv6,
unified-delay, tcp-concurrent, profile, dns, geox-url,
tun, sniffer, bind-address, lan-allowed-ips,
find-process-mode, geo-auto-update, geo-update-interval
```

禁止：

```text
external-controller, external-ui, secret, authentication
```

强制：

- `tun.enable` 必须为 `false`，即使 client 文件写了 `true`；
- 不输出 `external-controller` / `secret`。

#### stash

只允许：

```text
mixed-port, allow-lan, mode, log-level, ipv6, dns
```

必须剔除：

```text
tun
sniffer
geox-url
profile
unified-delay
tcp-concurrent
fake-ip-range6
proxy-server-nameserver
external-controller
secret
authentication
```

`dns` 内部也要剔除 Stash 不支持的子字段。

#### nas

允许完整 mihomo 配置：

```text
tun.enable: true
external-controller
secret
authentication
find-process-mode
dns / sniffer / geox-url / profile / unified-delay / tcp-concurrent
```

`tun.enable` 由 `clients/nas.yaml` 决定。

#### shadowrocket

完全走现有 `.conf` 路径，不加载 `clients/*.yaml`。

### F7. base / lite 选择

| client | 规则集 |
|---|---|
| `stash` | `lite` |
| `android` | `lite` |
| `sparkle` | `base` |
| `nas` | `base` |
| `legacy` | 沿用现有 `useLite`（`mobileLite` + UA） |

支持 `?lite=1|0` 显式覆盖。

`lite` / `base` 只影响 `rules` + `rule-providers`，不影响 `clients/*.yaml`。

### F8. ETag / 缓存

`buildSubscriptionEtag` 必须包含：

- `client` kind
- client revision
- common template revision
- `lite` / `base`
- target（mihomo / stash / shadowrocket）

否则修改 client 文件或 common 文件后，客户端会继续命中旧 ETag。

### F9. 失败回退

client 文件拉取失败、YAML 解析失败、字段非法时：

- 记录 warning；
- 使用内置默认 client 配置；
- 订阅仍返回 200；
- 不允许因 client 文件 404 让整个订阅 500。

内置默认应对齐当前 `buildFullConfig` 行为，保证 `legacy` 不变。

### F10. 管理 API / 状态

新增：

```text
GET  /admin/api/client-configs
POST /admin/api/client-configs/refresh
```

返回示例：

```json
{
  "kind": "stash",
  "source": "remote",
  "revision": "...",
  "keys": ["dns", "allow-lan"],
  "fetchedAt": 0,
  "stale": false
}
```

要求：

- `secret` 必须脱敏；
- 支持按 kind 刷新；
- UI 可选。

### F11. 安全边界

client 文件是供应链输入：

- 只接受 `.yaml`，最大 128 KB；
- 只接受顶层对象；
- 拒绝 `proxies`、`proxy-groups`、`rules`、`rule-providers`；
- 拒绝未知顶层 key（或忽略并记录）；
- 限制字符串长度，拒绝 CR/LF 注入；
- 非 `nas` 不允许 `external-controller` / `secret` / `authentication`；
- 非 `nas` 不允许 `tun.enable: true`；
- Stash 目标强制剔除所有 mihomo 扩展。

### F12. 测试

#### unit

- `detectClient`：Sparkle / Stash / CMFA / FlClash / Clash Verge / 未知 / `?client=nas`；
- 非法 `?client=xxx` → 400；
- client YAML 解析、超限、非法类型、禁止 key；
- `tun.enable` 强制规则。

#### integration

- `sparkle`：full rules + TUN off + 无 controller + client DNS/geo 生效；
- `android`：lite rules + TUN off + 无 controller；
- `stash`：lite rules + 无 tun/sniffer/geox/profile/unified-delay/tcp-concurrent/fake-ip-range6/proxy-server-nameserver；
- `nas`：full rules + TUN on + controller/secret/find-process；
- `legacy`：输出与改造前等价；
- `shadowrocket`：行为不变；
- ETag：client revision / common revision / lite vs base / target 变化都会改变 ETag；
- client 拉取失败：回退内置，不 500。

### F13. 发布顺序 / 兼容

1. ~~tower 先实现并部署，带 fallback~~（已完成，fallback 已移除）；
2. ~~推送 `common/` / `clients/` 到 proxy-rules master~~（已完成）；
3. ~~移除旧的 `mihomo.yaml` / `mihomo.lite.yaml` / `mihomo.headless.yaml` / `stash.yaml`~~
   （已完成，`shadowrocket.conf` 保留）。

当前状态：tower 与 proxy-rules 均已切换完成。

### F14. 需要改动的文件

tower：

```text
src/render/client-configs.ts        新增
src/render/rule-templates.ts        模板路径、basics 解析、fallback
src/render/full-config.ts           合并、白名单、client 选项
src/routes/download.ts              client 识别、加载、ETag
src/routes/admin.ts                 状态/刷新 API（可选）
src/ua.ts                           detectClient（或放 client-configs）
test/unit/...                       新增
test/integration/...                新增/更新
```

proxy-rules：

```text
common/base.yaml
common/lite.yaml
clients/sparkle.yaml
clients/android.yaml
clients/stash.yaml
clients/nas.yaml
```

### F15. 验收标准

- Sparkle：full rules、TUN off、无 controller、client DNS/geo 生效；
- Stash：lite rules、无任何 mihomo 扩展；
- Android：lite rules、TUN off；
- NAS（`?client=nas`）：full rules、TUN on、controller/secret；
- 旧订阅（无参数、未知 UA）行为与改造前一致；
- Shadowrocket 行为不变；
- typecheck + unit + integration 全部通过；
- client/common 文件 404 或格式错误时不返回 500。

## 4. 给实现方的额外提醒

- 不要修改 `common/*` 里 `rules` 的策略组名；tower 现有解析会把 `Select` 替换成 `Default`。
- `common/*` 里没有 `proxies` / `proxy-groups`，这是有意设计；tower 必须继续注入节点并构建组。
- `clients/*` 里的 `dns` 是默认值；Sparkle / Stash 等 App 仍可能覆盖，文档中已注明。
- `nas` 是唯一允许开 TUN 和 controller 的目标；不要把它的配置泄漏给其他客户端。
- 当前 proxy-rules 的 `common/`、`clients/` 只是本地未提交文件；推送前先确认 tower 已兼容。
