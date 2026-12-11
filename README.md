# proxy-rules

Self-hosted dual-client rule generation repository. It pulls upstream data directly and
publishes rule sets for **mihomo (Clash Meta)** and **Shadowrocket**. GitHub Actions
rebuilds the generated branches daily.

## Branch layout

| Branch | Role | Contents |
|---|---|---|
| `master` | Source and configuration | Workflows and client configuration examples |
| `individual` | Custom rule source | Flat `*.list` files shared by both clients; read-only to Actions |
| `mihomo` | Generated | Built-in sets plus `individual/*.list` in Clash classical payload format |
| `shadowrocket` | Generated | Built-in sets plus `individual/*.list` in Surge/Shadowrocket format |

Only `master` and `individual` are edited by hand. `mihomo` and `shadowrocket` are
force-pushed by CI.

## Data sources

| Generated file | Upstream source |
|---|---|
| direct/proxy/gfw/greatfire/reject.txt | [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) |
| apple/google.txt | [felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list) |
| icloud/private/tld-not-cn.txt | [Loyalsoldier/domain-list-custom](https://github.com/Loyalsoldier/domain-list-custom) |
| cncidr/lancidr/telegramcidr.txt | [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) |
| china_ip_list.txt | [17mon/china_ip_list](https://github.com/17mon/china_ip_list) |
| security.txt (malware/mining/phishing, deduped against all core sets) | [URLhaus](https://urlhaus.abuse.ch/) / [adblock-nocoin](https://github.com/hoshsadiq/adblock-nocoin-list) / [Phishing Army](https://phishing.army/) / [OpenPhish](https://openphish.com/) |
| custom-direct.txt (Tailscale, Cloudflare Tunnel/WARP, domestic AI, PT trackers, nuln.dev) | `individual` branch: `custom-direct.list` |
| custom-proxy.txt (Coding AI/agents, frontier LLMs, AI hubs, multimodal AI, PT web, crypto/web3) | `individual` branch: `custom-proxy.list` |
| custom-home.txt (home-only domains such as `pve.nuln.dev` / `unraid.nuln.dev`; empty by default) | `individual` branch: `custom-home.list` |

> Build logic is equivalent to clash-rules' run.yml (`full:` = exact match,
> `domain:`/bare domain = suffix including itself), built directly from the sources above.

## Client configurations (on this branch)

| File | Client | Purpose |
|---|---|---|
| `common/base.yaml` | shared (full) | Full rule order, `rule-providers` and base defaults (`mixed-port` / `allow-lan` / `mode` / `log-level`). No `proxies` / `proxy-groups`. |
| `common/lite.yaml` | shared (lite) | Lite rule order + core providers for mobile / Stash. |
| `clients/sparkle.yaml` | Sparkle / desktop mihomo GUI | Client runtime: DNS / TUN (TUN off) / sniffer / geo / profile. |
| `clients/android.yaml` | ClashMetaForAndroid / FlClash | Client runtime for Android GUI (app owns TUN). |
| `clients/stash.yaml` | Stash | Stash-safe runtime: no `tun` / `sniffer` / `geox-url` / `profile` / `unified-delay` / `tcp-concurrent` / `fake-ip-range6` / `proxy-server-nameserver`. |
| `clients/nas.yaml` | NAS / Docker / Linux | Headless runtime: TUN **on**, `external-controller`, `find-process-mode`. Requires `NET_ADMIN` + `/dev/net/tun`; change `secret`. |
| `shadowrocket.conf` | Shadowrocket | Multi-node standalone config: example `[Proxy]` nodes plus `Select`(default -> Fallback)/`Auto`(url-latency-benchmark)/`Fallback`(available) groups; rules reference the `shadowrocket` branch |
| `shadowrocket.rule.module` | Shadowrocket | Rules-only module referencing the `shadowrocket` branch. Requires a policy group named `Select`; modules cannot use the built-in `Proxy` policy |

> `common/*` and `clients/*` are consumed by **tower**, which injects `proxies` /
> `proxy-groups` and merges `common` + the matching `clients/<kind>.yaml`.
> They are not standalone configs and cannot be imported directly by a client.

## Import URLs

```text
shadowrocket (conf):       https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/shadowrocket.conf
shadowrocket (module):     https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/shadowrocket.rule.module

# tower 使用（不是客户端直接导入的完整配置）
common (full):             https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/common/base.yaml
common (lite):             https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/common/lite.yaml
clients (sparkle):         https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/clients/sparkle.yaml
clients (android):         https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/clients/android.yaml
clients (stash):           https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/clients/stash.yaml
clients (nas):             https://cdn.jsdelivr.net/gh/nuln/proxy-rules@master/clients/nas.yaml

rule sets (mihomo):        https://cdn.jsdelivr.net/gh/nuln/proxy-rules@mihomo/<file>
rule sets (Shadowrocket):  https://cdn.jsdelivr.net/gh/nuln/proxy-rules@shadowrocket/<file>

custom-direct (mihomo):       https://cdn.jsdelivr.net/gh/nuln/proxy-rules@mihomo/custom-direct.txt
custom-direct (Shadowrocket): https://cdn.jsdelivr.net/gh/nuln/proxy-rules@shadowrocket/custom-direct.txt
custom-proxy (mihomo):        https://cdn.jsdelivr.net/gh/nuln/proxy-rules@mihomo/custom-proxy.txt
custom-proxy (Shadowrocket):  https://cdn.jsdelivr.net/gh/nuln/proxy-rules@shadowrocket/custom-proxy.txt
custom-home (mihomo):         https://cdn.jsdelivr.net/gh/nuln/proxy-rules@mihomo/custom-home.txt
```

In Shadowrocket: Config -> Modules/Profiles -> `+` -> paste the URL.

## Rule source and build workflow

Custom rules are maintained on the `individual` branch, not on `master`. See the
[individual README](https://github.com/nuln/proxy-rules/blob/individual/README.md) for
the file format, the existing lists, and the steps for adding a new list.

- The build checks out `individual` and merges its `*.list` files into both generated branches.
- `individual/*.list` uses Surge-style rule lines without a policy.
- Empty lists are still emitted by the mihomo build as a valid empty `payload:` (used by
  the `custom-home` placeholder); the Shadowrocket build skips them.
- A new list also needs a `RULE-SET` entry in the client configuration that should consume it.
- Pushing to `individual` does not trigger a build: the workflows only exist on `master`, and a
  `push` event runs the workflow file from the pushed ref. Run `mihomo.yml` /
  `shadowrocket.yml` manually from Actions, or wait for the daily 08:00 Beijing time schedule.
- Rule/client fragments (`common/*`, `clients/*`, `shadowrocket.conf`) are served straight
  from `master` by jsDelivr, so editing them takes effect on the next subscription refresh —
  no rebuild required.
- Never edit `mihomo` or `shadowrocket` directly; CI force-pushes both branches.

## Cloudflare notes

`cloudflared` Tunnel, Zero Trust / WARP enrollment, and Cloudflare DoH must be routed
DIRECT. They live in `individual/custom-direct.list` and are published as
`custom-direct.txt`; both client configs reference `RULE-SET,custom-direct,DIRECT`
before the `gfw`/`proxy` sets.

The ordering matters and is not cosmetic: `cfargotunnel.com`, `trycloudflare.com`,
`cloudflareclient.com`, `cloudflareaccess.com`, `cloudflare-gateway.com`,
`cloudflare-dns.com`, and `one.one.one.one` all already exist on the generated
`proxy.txt`/`gfw.txt` lists. Both clients stop at the first match, so `custom-direct`
must win the race to keep tunnels and zero-trust mesh direct.

- mihomo: `RULE-SET,custom-direct,DIRECT`, plus
  `+.argotunnel.com`, `+.cfargotunnel.com`, `+.cloudflare-dns.com` in `fake-ip-filter`
  so `cloudflared` dials the real edge IP.
- Shadowrocket: `RULE-SET` for `custom-direct.txt` -> `Direct`.

The list carries the Tunnel endpoint range `198.41.128.0/17`, because Tunnel endpoints
(`region1/region2.v2.argotunnel.com`) resolve into it. That range has zero overlap with
`cncidr.txt`. General Cloudflare CDN Anycast ranges (e.g. `104.16.0.0/13`, `172.64.0.0/13`)
are intentionally excluded so websites behind Cloudflare stay on proxy routes.

Deliberately proxied, not in this list: `cloudflare.com`, `dash.cloudflare.com`,
`cloudflare.net`, `workers.dev`, `pages.dev`, `cloudflarestream.com`, `cloudflare.tv`,
`cloudflare-ipfs.com`, and marketing sites. These are web properties that route through
the proxy for speed and reliability.

## Tailscale notes

`*.ts.net` MagicDNS names and `100.64.0.0/10` must be routed DIRECT. They live in
`individual/custom-direct.list` / `custom-direct.txt`:

- mihomo: `RULE-SET,custom-direct,DIRECT` (contains `ts.net`, `100.64.0.0/10`, and
  `fd7a:115c:a1e0::/48`), MagicDNS nameserver policy (`+.ts.net -> 100.100.100.100`),
  a fake-IP filter for `+.ts.net`, and TUN `route-exclude-address`
  (`100.64.0.0/10`, `fd7a:115c:a1e0::/48`) with `mtu: 1400`.
- Shadowrocket: `RULE-SET` for `custom-direct.txt`, plus `*.ts.net` and `100.64.0.0/10`
  in `skip-proxy`.

iOS allows only one active VPN. Tailscale must be the active VPN when using `*.ts.net`;
Shadowrocket cannot be the active VPN at the same time. The rules still matter on macOS,
or when Shadowrocket runs as a local proxy.

## Self-hosted `*.nuln.dev` notes

`*.nuln.dev` is a dual-purpose namespace. Public-facing names (for example the Xray entry
`edge.nuln.dev`) live on the VPS and are reached DIRECT; self-hosted names
(`pve.nuln.dev`, `unraid.nuln.dev`, ...) are meant to be reached through a home Xray node.
`DOMAIN-SUFFIX,nuln.dev` in `individual/custom-direct.list` still provides the DIRECT
catch-all for the public entry.

The mihomo master configs deliberately do **not** put `+.nuln.dev` in `dns.fake-ip-filter`:

- fake-IP keeps the original domain on the connection, so `DOMAIN-SUFFIX,pve.nuln.dev,<group>`
  can match and send the flow to a home Xray node. The VLESS node receives the domain and
  resolves it itself (internal DNS / `hosts`), including names that have no public A record.
- if the domain were filtered, a LAN-only name would be resolved by upstream DNS (NXDOMAIN)
  and the client could not even open the connection.
- `dig`/`ping` therefore show `198.18.x.x` and `ping` may "succeed" locally; that is expected,
  not a bug. Diagnose with `curl -v https://...` and the node logs, not with `ping`.

Rule priority matters: `DOMAIN-SUFFIX,nuln.dev,DIRECT` sits at the top of `rules:` through
`custom-direct`. The mihomo configs therefore expose a dedicated `custom-home` provider
(empty by default) evaluated **before** `custom-direct`; put `DOMAIN-SUFFIX,pve.nuln.dev`
or `DOMAIN-SUFFIX,unraid.nuln.dev` in `individual/custom-home.list`, then change
`RULE-SET,custom-home,Select` to your home group when one exists. Adding the rule inline
also works, as long as it stays above `RULE-SET,custom-direct,DIRECT`.

Shadowrocket has no fake-IP mode and no `custom-home` rule set; its `skip-proxy` no longer
contains `*.nuln.dev` (custom-direct handles the public entry). Hosts that must go through
a home node need an explicit `DOMAIN-SUFFIX` rule before the `custom-direct` line.

**Pattern syntax gotcha:** mihomo wildcards are only `+.domain.com` (domain and every
subdomain) and `*.domain.com` (subdomains only). A bare `*` is a literal domain name that
matches nothing, so a `fake-ip-filter` line of `- "*"` is a silent no-op — every domain still
receives a fake-IP.

Verify after the subscription refresh:

```bash
dig +short pve.nuln.dev        # -> 198.18.x.x (fake-IP, expected)
curl -v https://pve.nuln.dev   # reaches the intended DIRECT path or home node
```

### macOS: TUN and system proxy

`mihomo.yaml` ships with `tun.enable: false`; Sparkle/Verge/ClashX toggle TUN in the app,
and `mihomo.headless.yaml` enables it for NAS/Docker. The TUN fields in the portable file
are defaults for clients that honor them.

Mihomo's `tun.route-exclude-address` (`100.64.0.0/10` and `fd7a:115c:a1e0::/48`) prevents TUN auto-routing from intercepting Tailscale mesh traffic.
Both address families are routed into TUN (`ipv6: true`, `dns.fake-ip-range6`, `tun.inet6-address`), so IPv6 traffic is not leaked around the tunnel. In pure TUN mode (system proxy disabled), all applications—including browsers and terminal utilities—reach Tailscale nodes seamlessly.

If the GUI system proxy is toggled on concurrently, HTTP requests to Tailscale addresses enter Mihomo's local proxy port (e.g. 7890) rather than the TUN adapter. Because Mihomo binds outbound direct sockets to the physical interface (`en0`), these connections cannot reach the Tailscale `utun` interface. To use both concurrently, add Tailscale domains and CIDRs to the proxy bypass list:

```bash
networksetup -setproxybypassdomains "Wi-Fi" \
  127.0.0.1/8 192.168.0.0/16 10.0.0.0/8 172.16.0.0/12 \
  localhost '*.local' '*.crashlytics.com' '<local>' '*.ts.net' 100.64.0.0/10
```

Recommended practice: keep system proxy disabled when TUN mode is active. TUN mode already intercepts all TCP/UDP traffic at Layer 3.

## PT (Private Tracker) notes

PT traffic is split between the two custom lists to separate browsing from BitTorrent
protocol traffic:

- `custom-direct`: tracker endpoints (the `DOMAIN-KEYWORD,tracker` rule plus explicit
  `tracker.m-team.cc` / `tracker.m-team.io`) and BitTorrent infrastructure. Must be DIRECT
  so client announcements carry the real home IP for green-light port forwarding and to
  avoid account bans.
- `custom-proxy`: PT web interfaces (M-Team `m-team.cc`, `m-team.io`, etc.), dedicated
  image hosting (e.g. `m-team.co`, `ptpimg.me`, `pixhost.to`), and `.torrent` downloads.
  Routed through `Select` so pages, posters, and downloads load without GFW/Cloudflare
  blocking.

The previously broad `DOMAIN-KEYWORD,announce` and `DOMAIN-KEYWORD,torrent` rules were
removed; they matched any hostname containing those words. Only `DOMAIN-KEYWORD,tracker`
remains, together with explicit tracker domains.

All active domains were verified against live DNS and HTTP endpoints on 2026-10-26. Dead or discontinued domains (e.g. `opencd.cc`, `hdchina.org`) were replaced with their active counterparts (`open.cd`, `hdchina.club`).

## Stash and mobile clients

The `tower` subscription service already detects Stash from the User-Agent and renders a
Stash-specific full config. For the Stash target, tower:

- omits the whole `tun` block — Stash does not accept mihomo's TUN fields. This does **not**
  mean Stash cannot tunnel: Stash has its own TUN switch in the app, and enabling it still
  routes traffic through the selected proxy. It only means the generated YAML does not
  configure TUN for Stash.
- omits mihomo-only keys: `include-all`, `sniffer`, `profile`, `unified-delay`,
  `tcp-concurrent`, `geox-url`, `fake-ip-range6`, and `proxy-server-nameserver`.
- still emits the same `rules` / `rule-providers` / `dns` / `proxies` / `proxy-groups`.

A standalone `stash.yaml` is provided for direct import or as a tower template source. It
contains the same rules, providers, and Stash-safe DNS, with `proxies: []` and a
`Select -> DIRECT` placeholder; add nodes or a `proxy-providers` block before using it as
a subscription.

Importing `mihomo.yaml` / `mihomo.lite.yaml` directly into Stash is not supported:
`include-all`, `tun.stack`, `sniffer`, and `geox-url` are mihomo extensions. Clash apps
built on the mihomo core accept both files as-is.

## Client ownership

Only `proxies`, `proxy-groups`, `rules`, and `rule-providers` are normally used as-is.
TUN, DNS, ports, the controller, sniffer, geo data, profile persistence, and log level are
runtime state that the client usually owns or rewrites. Verify against the client version;
the values below are defaults, not guarantees.

| Config | Sparkle | Stash | Android mihomo GUI | NAS / Docker |
|---|---|---|---|---|
| `proxies` / groups / rules / providers | ✅ | ✅ | ✅ | ✅ |
| `tun.*` | 🔁 app TUN settings | ❌ omitted | 🔁 app VPN/TUN | ✅ |
| `dns.*` | 🔁 `controlDns` | ✅ (compatible subset) | 🔁 app DNS | ✅ |
| `sniffer.*` | 🔁 `controlSniff` | ❌ | 🔁 app | ✅ |
| ports / `allow-lan` / controller / secret | 🔁 app | 🔁 app | 🔁 app | ✅ |
| `log-level` / `mode` / `ipv6` | 🔁 app | 🔁 app | 🔁 app | ✅ |
| `profile.store-*` / `geox-url` / `find-process-mode` | 🔁 app | ❌ | 🔁 app | ✅ |
| `unified-delay` / `tcp-concurrent` | 🔁 app | ❌ | 🔁 app | ✅ |
| `dns.fake-ip-range6` / `proxy-server-nameserver` | 🔁 may be dropped | ❌ | 🔁 may be dropped | ✅ |

Practical consequences:

- **Sparkle**: set TUN/MTU/`route-exclude-address`, DNS, sniffer, geo, controller, ports,
  `unified-delay`, `tcp-concurrent`, and `log-level` in Sparkle itself. A subscription
  cannot reliably change them; `controlDns` / `controlSniff` / TUN override the profile.
- **Stash**: use `stash.yaml` or tower's Stash target. Enable TUN in the app; do not put
  mihomo-only keys in the Stash config.
- **Android mihomo GUI**: the app owns the VPN/TUN service, ports, DNS, and controller;
  the profile is effectively nodes + groups + rules + providers.
- **NAS / Docker**: use `mihomo.headless.yaml`. It is authoritative and needs
  `NET_ADMIN`, `/dev/net/tun`, and `net.ipv4.ip_forward=1` when acting as a gateway.
  Change `secret` and add `authentication` before exposing the controller/proxy port.

## Client defaults

The portable mihomo configs (`mihomo.yaml` / `mihomo.lite.yaml`) keep TUN **off** so
importing a subscription cannot take over the machine; `mihomo.headless.yaml` turns it on
explicitly. They also use:

- `log-level: warning` to keep mobile logs small and battery-friendly.
- `unified-delay: true` and `tcp-concurrent: true` for comparable node latency and faster
  dual-stack connection setup.
- `profile.store-selected` / `store-fake-ip` so the selected group and fake-IP mappings
  survive restarts.
- `dns.proxy-server-nameserver` so proxy node hostnames are resolved separately from
  fake-IP domains.
- `geox-url` pointing at jsDelivr, because GitHub releases are often unreachable on
  Chinese mobile networks and in Docker before the proxy is up.
- Correct DoH paths (`https://doh.pub/dns-query`); a bare `https://doh.pub` returns a 302
  HTML page, not a DNS response.

GUI clients may override any of the above (especially Sparkle's DNS/sniffer/TUN/geo
settings); the headless file is the one that is used exactly as written.

## Notes

- `mihomo.yaml` / `mihomo.lite.yaml` / `mihomo.headless.yaml` no longer ship proxy nodes.
  Supply them through your subscription or a `proxy-providers` block; `include-all` pulls
  them into `Select`, `Auto`, and `Fallback`. Never commit real credentials.
- `mihomo.headless.yaml` contains a placeholder `secret` and a commented `authentication`
  block. Change both before exposing the controller or proxy port beyond localhost/LAN.
- The `custom-home` rule set is empty by default. It is emitted as an empty `payload:` so
  the rule-provider URL stays valid before you add home-only domains.
- mihomo `GEOIP,CN` uses its auto-managed GeoIP database by default; `geox-url` only changes
  where that database is downloaded from.
