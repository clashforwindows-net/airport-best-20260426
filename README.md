# 机场备选方案与容灾手册 · 2026-04-26 专题

> 所有机场都会出问题——节点被封、域名被墙、机房故障、突然跑路。本篇不讨论"哪家最好"，只讨论一件事：**当你的主力机场挂了，如何在 3 分钟内恢复上网。**

**本仓库定位**：A 类机场推荐系列中的「备选方案 / 容灾」分册。核心理念：**单点依赖是最大的风险，不是省钱。**

## 目录

- [一、为什么必须有备选方案](#一为什么必须有备选方案)
- [二、故障分级与响应时间](#二故障分级与响应时间)
- [三、三层容灾架构设计](#三三层容灾架构设计)
- [四、多订阅源管理](#四多订阅源管理)
- [五、故障自动切换配置](#五故障自动切换配置)
- [六、紧急切换 SOP](#六紧急切换-sop)
- [七、订阅备份与离线兜底](#七订阅备份与离线兜底)
- [八、机场跑路的预警信号](#八机场跑路的预警信号)
- [九、健康检查与监控脚本](#九健康检查与监控脚本)
- [十、成本控制：备选不等于翻倍花钱](#十成本控制备选不等于翻倍花钱)
- [十一、主力机场推荐](#十一主力机场推荐)
- [十二、演练清单](#十二演练清单)
- [十三、FAQ](#十三faq)
- [十四、相关资源](#十四相关资源)

---

## 一、为什么必须有备选方案

### 真实故障场景统计（社区反馈归纳）

| 故障类型 | 发生频率 | 平均影响时长 | 用户可控性 |
|---------|---------|------------|-----------|
| 单节点抽风 | 每周 | 几分钟-几小时 | 高（切节点） |
| 晚高峰拥堵 | 每天 | 2-3 小时 | 中（切地区） |
| 订阅域名被墙 | 每季度 | 数小时-数天 | 低（等公告） |
| 大规模节点被封 | 每季度 | 1-3 天 | 低 |
| 机房故障 | 半年 | 数小时 | 无 |
| 支付通道失效 | 不定 | 影响续费 | 中 |
| 机场跑路 | 不定 | 永久 | 无 |
| 敏感时期整体收紧 | 每年 1-2 次 | 数天-数周 | 低 |

**关键洞察**：上表里**你能自己解决的只有前两项**。其余全部需要"另一条路"才能解决。

### 单点依赖的三个隐性代价

1. **续费议价权丧失**：只有一家可用时，涨价你只能接受
2. **判断力丧失**：没有对比就不知道现在的速度是正常还是异常
3. **恢复时间不可控**：完全依赖机场方的响应速度

---

## 二、故障分级与响应时间

建立分级意识，避免"一卡就慌乱地重装客户端"。

### P0：完全无法上网（目标恢复 < 3 分钟）

**症状**：所有节点均超时，代理开关无效

**排查顺序**（不要跳步）：
1. 关掉代理，看直连能否访问国内网站 → 不能则是本地网络问题
2. 检查订阅是否到期/流量是否耗尽
3. 检查系统时间（偏差过大会导致部分协议认证失败）
4. 切换到备用订阅
5. 仍不行 → 走离线兜底节点

### P1：能连但完全不可用（目标恢复 < 10 分钟）

**症状**：延迟正常但打不开网页，或速度 < 1Mbps

**处理**：切地区 → 切协议（TCP↔QUIC）→ 切备用订阅 → 检查 DNS

### P2：体验下降（目标恢复 < 30 分钟）

**症状**：晚高峰卡顿、偶发丢包、流媒体降清晰度

**处理**：换低负载地区（如香港→大阪）、调 tolerance、临时改用备用机场

### P3：功能性问题（可当天处理）

**症状**：某个特定服务不可用（Netflix 报错、AI 服务被拒）

**处理**：换落地地区、换固定节点、走专用分组

---

## 三、三层容灾架构设计

```
┌─────────────────────────────────────────────┐
│  第一层：主力机场（付费，日常 95% 流量）        │
│  要求：稳定、地区全、售后好                    │
├─────────────────────────────────────────────┤
│  第二层：备用机场（低档月付/年付，冷备）         │
│  要求：与主力不同供应商、不同域名、不同机房       │
├─────────────────────────────────────────────┤
│  第三层：离线兜底（自建 VPS 节点，最后防线）      │
│  要求：IP 直连、不依赖任何第三方域名             │
└─────────────────────────────────────────────┘
```

### 三层的关键差异

| 层级 | 月成本参考 | 使用频率 | 核心作用 | 选择要点 |
|------|-----------|---------|---------|---------|
| 主力 | 25-45 元 | 日常 | 体验 | 节点多、售后好、地区全 |
| 备用 | 10-15 元 | 应急 | 可用性 | **必须与主力技术栈无关联** |
| 兜底 | 15-30 元（VPS） | 极端情况 | 生存 | IP 直连、自己掌控 |

### 为什么备用机场不能选"同门"

很多机场是同一批人运营的马甲站，共用后端节点和域名解析。主站被封时马甲站同时挂掉，备用变成无效备用。

**辨别方法**：

```powershell
# 对比两家机场订阅域名的解析 IP 与 ASN
$domains = @("sub.airport-a.com","sub.airport-b.com")
foreach ($d in $domains) {
  try {
    $ips = (Resolve-DnsName $d -Type A -ErrorAction Stop).IPAddress
    Write-Host "$d -> $($ips -join ', ')" -ForegroundColor Cyan
    foreach ($ip in $ips) {
      try {
        $geo = Invoke-RestMethod "https://api.ip.sb/geoip/$ip" -TimeoutSec 8
        "    $ip  $($geo.country)  ASN:$($geo.asn) $($geo.asn_organization)"
      } catch { "    $ip  查询失败" }
    }
  } catch { Write-Host "$d 解析失败" -ForegroundColor Yellow }
}
```

**如果两家的订阅域名解析到同一 ASN、甚至同一 IP 段 → 它们不是相互独立的备份。**

### 第三层：自建兜底节点的价值

自建节点的意义不在速度，而在**不依赖任何第三方**：

- 用 IP 直连，不受域名污染影响
- 你自己掌控，不会跑路
- 可作为中转跳板抢救主力机场
- 极端时期作为唯一通道

推荐配置：最低档 VPS（1C1G 即可）+ Trojan 或 VLESS+Reality。VPS 选购可参考 https://vpsvip.net。

**注意**：自建节点 IP 被封的概率高于机场（机场有 IP 池轮换能力），所以它是**兜底**而非主力。

---

## 四、多订阅源管理

### 4.1 方式一：多 Profile 手动切换（最简单）

在 Clash Verge / Mihomo Party 中导入多个订阅，各自独立。切换只需点一下。

**优点**：零配置成本，互不干扰
**缺点**：切换后分组选择、规则定制不共享

**优化**：把定制规则写在 **Merge/Script 覆写文件**里，对所有 Profile 生效，这样切换 Profile 不丢定制（见高级定制篇）。

### 4.2 方式二：单配置合并多机场（推荐）

用 `use` 引用多个 provider，一份配置里同时含多家机场节点：

```yaml
proxy-providers:
  main:
    type: http
    url: "https://主力机场订阅链接"
    path: ./providers/main.yaml
    interval: 3600
    health-check:
      enable: true
      url: http://www.gstatic.com/generate_204
      interval: 300
    override:
      additional-prefix: "[主] "

  backup:
    type: http
    url: "https://备用机场订阅链接"
    path: ./providers/backup.yaml
    interval: 3600
    health-check:
      enable: true
      url: http://www.gstatic.com/generate_204
      interval: 600
    override:
      additional-prefix: "[备] "

proxies:
  # 第三层：自建兜底，直接写死在配置里，不依赖任何订阅
  - name: "[兜底] 自建-JP"
    type: trojan
    server: 1.2.3.4
    port: 443
    password: your-password
    udp: true
    sni: your-domain.com

proxy-groups:
  - name: PROXY
    type: select
    proxies: [智能容灾, 主力自动, 备用自动, "[兜底] 自建-JP", DIRECT]

  # 核心：三层自动降级
  - name: 智能容灾
    type: fallback
    proxies: [主力自动, 备用自动, "[兜底] 自建-JP"]
    url: http://www.gstatic.com/generate_204
    interval: 120
    timeout: 3000

  - name: 主力自动
    type: url-test
    use: [main]
    filter: "^(?!.*(试用|到期|官网|剩余|x[3-9])).*$"
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 80

  - name: 备用自动
    type: url-test
    use: [backup]
    filter: "^(?!.*(试用|到期|官网|剩余)).*$"
    url: http://www.gstatic.com/generate_204
    interval: 600
    tolerance: 100

rules:
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

### 4.3 provider 的三个坑

| 坑 | 后果 | 解决 |
|----|------|------|
| 备用订阅域名也被墙 | provider 更新失败 | 保留 `path` 本地缓存，内核会用旧文件继续跑 |
| 两家节点名重复 | 分组混乱、选择错乱 | 用 `additional-prefix` 加前缀区分 |
| health-check 间隔过密 | 大量测速请求，浪费流量 | 备用设 600s 即可，主力 300s |

### 4.4 方式三：自建 subconverter 统一出口

在 VPS 上跑 subconverter，把多家订阅合并成一个链接，所有设备只填这一个地址。

**优点**：一处修改全设备生效；机场换域名只改服务端
**缺点**：subconverter 本身成为新的单点，需要自己保障可用性

**建议**：作为进阶方案，且必须同时保留"直接填机场订阅"的应急路径。

---

## 五、故障自动切换配置

### 5.1 fallback 的正确参数

```yaml
  - name: 智能容灾
    type: fallback
    proxies: [主力自动, 备用自动, "[兜底] 自建-JP"]
    url: http://www.gstatic.com/generate_204
    interval: 120        # 检测间隔，越短切换越快但请求越多
    timeout: 3000        # 单次超时判定
    lazy: false          # 关键：false 才会持续检测所有节点
```

**`lazy` 的取舍**：
- `lazy: true`（默认）：只检测当前使用的节点，省流量，但切换时可能要多试几次
- `lazy: false`：持续检测全部，切换即时，代价是持续的测速流量

**建议**：容灾主分组用 `lazy: false`（可用性优先），其他分组用 `true`。

### 5.2 健康检查 URL 的选择

| URL | 优点 | 缺点 |
|-----|------|------|
| `http://www.gstatic.com/generate_204` | 最快，返回体极小 | 国内可能被劫持返回 200 造成误判 |
| `http://cp.cloudflare.com/generate_204` | 稳定 | 同上风险较低 |
| `https://www.google.com/generate_204` | HTTPS 无法被劫持伪造 | 略慢 |

**推荐**：容灾分组用 **HTTPS 版本**，避免"假可用"导致不切换。这是很多人配了 fallback 却不生效的真正原因。

### 5.3 分级容灾：不同用途不同策略

```yaml
  # 关键业务（远程办公/交易）：宁可慢也不能断
  - name: 关键业务
    type: fallback
    proxies: [主力自动, 备用自动, "[兜底] 自建-JP"]
    url: https://www.google.com/generate_204
    interval: 60
    lazy: false

  # 普通浏览：追求速度
  - name: 日常
    type: url-test
    proxies: [主力自动, 备用自动]
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 80

  # 流媒体：IP 要稳，不能频繁跳
  - name: 流媒体
    type: select
    proxies: [主力自动, 备用自动]
```

**为什么流媒体用 select 不用 fallback**：自动切换导致落地 IP 变化，Netflix 会中断播放并要求重新验证地区。

---

## 六、紧急切换 SOP

打印出来贴在显示器旁，或存成手机备忘录（**不要只存在需要代理才能访问的地方**）。

### 完全断网时的 5 步

```
第 1 步（10 秒）：关闭代理，访问 baidu.com
  ├─ 打不开 → 本地网络故障，重启路由器，与机场无关
  └─ 能打开 → 继续

第 2 步（20 秒）：切到 [备用自动] 分组
  ├─ 恢复 → 主力机场故障，去看机场公告/TG 群
  └─ 不恢复 → 继续

第 3 步（20 秒）：切到 [兜底] 自建节点
  ├─ 恢复 → 两家机场同时故障（可能是大环境收紧）
  └─ 不恢复 → 继续

第 4 步（30 秒）：检查本地环境
  - 系统时间是否准确（偏差 >90s 会导致认证失败）
  - DNS 是否被改（试 223.5.5.5）
  - 是否有其他 VPN/代理软件冲突
  - 防火墙是否拦截内核进程

第 5 步（60 秒）：更换协议类型
  - TCP 系不通 → 试 Hysteria2/TUIC（UDP）
  - UDP 系不通 → 试 Trojan/VLESS（443 TCP）
  - 全不通 → 大环境问题，等待或改用手机热点测试
```

### 必须提前离线保存的信息

| 信息 | 保存位置建议 |
|------|------------|
| 主力/备用机场订阅链接 | 本地加密笔记 + 手机备忘录 |
| 机场官网与备用域名 | 同上 |
| 机场 Telegram 群/公告频道 | 手机（**关键：公告通常不需要代理就能看**） |
| 自建节点的 IP、端口、密码 | 本地加密笔记，**不要只存在云端** |
| 订阅 YAML 本地备份 | 本机 + U 盘 |
| 客户端安装包 | 本机保存离线安装包 |

**最常见的致命错误**：把订阅链接只存在需要代理才能访问的服务里（如某些海外笔记应用）。断网时你打不开它。

---

## 七、订阅备份与离线兜底

### 7.1 自动备份脚本（PowerShell）

```powershell
# 定期备份订阅原文与当前配置，保留 14 天
$backupDir = "$env:USERPROFILE\Documents\proxy-backup"
New-Item -ItemType Directory -Force -Path $backupDir | Out-Null
$stamp = Get-Date -Format "yyyyMMdd-HHmm"

# 1) 备份订阅原始内容（需要能访问订阅时执行）
$subs = @{
  "main"   = "https://主力机场订阅链接"
  "backup" = "https://备用机场订阅链接"
}
foreach ($k in $subs.Keys) {
  try {
    Invoke-WebRequest $subs[$k] -OutFile "$backupDir\$k-$stamp.yaml" -UseBasicParsing -TimeoutSec 20
    Write-Host "[OK] $k 订阅已备份" -ForegroundColor Green
  } catch {
    Write-Host "[FAIL] $k 订阅拉取失败：$($_.Exception.Message)" -ForegroundColor Yellow
  }
}

# 2) 备份本地内核配置目录
$profileDirs = @(
  "$env:USERPROFILE\.config\clash-verge",
  "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev",
  "$env:USERPROFILE\.config\mihomo"
)
foreach ($d in $profileDirs) {
  if (Test-Path $d) {
    $zip = "$backupDir\config-$(Split-Path $d -Leaf)-$stamp.zip"
    Compress-Archive -Path "$d\*" -DestinationPath $zip -Force
    Write-Host "[OK] 配置已打包：$zip" -ForegroundColor Green
  }
}

# 3) 清理 14 天前的备份
Get-ChildItem $backupDir | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-14) } |
  Remove-Item -Force -ErrorAction SilentlyContinue

Write-Host "备份完成，目录：$backupDir" -ForegroundColor Cyan
```

配合计划任务每周执行一次即可。

### 7.2 离线可用的最小配置

准备一份**不依赖任何订阅**的纯本地 YAML，节点全部写死 IP：

```yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: warning
dns:
  enable: true
  enhanced-mode: fake-ip
  nameserver: [223.5.5.5, 119.29.29.29]

proxies:
  - {name: 兜底-JP, type: trojan, server: 1.2.3.4, port: 443, password: pw, udp: true, sni: your-domain.com}
  - {name: 兜底-HK, type: ss, server: 5.6.7.8, port: 8443, cipher: aes-256-gcm, password: pw, udp: true}

proxy-groups:
  - name: PROXY
    type: fallback
    proxies: [兜底-JP, 兜底-HK]
    url: https://www.google.com/generate_204
    interval: 60

rules:
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

存到 U 盘，连客户端离线安装包一起。这是**最后一道防线**。

---

## 八、机场跑路的预警信号

按危险程度排列，出现 3 项以上应立即启用备用并停止续费长期套餐。

| 信号 | 危险度 | 说明 |
|------|--------|------|
| 突然大幅降价/超低价永久套餐 | 极高 | 典型的跑路前圈钱行为 |
| 只收加密货币，撤掉支付宝/微信 | 高 | 规避追溯 |
| 客服长期不回、工单堆积 | 高 | 运营已放弃 |
| 官网频繁换域名且无提前公告 | 中高 | 可能是被封，也可能是准备消失 |
| 节点持续减少、不再补充 | 中高 | 不再投入成本 |
| 公告频道停更超过 1 个月 | 中 | 运营停滞 |
| 突然限制流量/降低倍率规则 | 中 | 成本压力 |
| 社区大量掉线投诉无回应 | 中 | - |
| 强推"终身套餐" | 高 | 收一笔就走的经典手法 |

### 保护自己的四条原则

1. **不买终身/永久套餐**：机场行业不存在"永久"
2. **优先月付试用，稳定后最多买年付**：不要一次买 3 年
3. **不在单一机场充值超过一年费用**
4. **保留付款记录与客服对话**：万一需要申诉

---

## 九、健康检查与监控脚本

### 9.1 日常巡检脚本

```powershell
# 三层容灾健康检查
$ctrl  = "http://127.0.0.1:9090"
$proxy = "http://127.0.0.1:7890"
$groups = @("主力自动","备用自动","智能容灾")

Write-Host "=== 容灾状态检查 $(Get-Date -Format 'yyyy-MM-dd HH:mm') ===" -ForegroundColor Cyan

# 1) 内核是否存活
try { $ver = (Invoke-RestMethod "$ctrl/version" -TimeoutSec 5).version; Write-Host "内核：$ver" }
catch { Write-Host "内核控制端口不可达，请检查客户端是否运行" -ForegroundColor Red; return }

# 2) 各层可用性
$all = (Invoke-RestMethod "$ctrl/proxies").proxies
foreach ($g in $groups) {
  if (-not $all.$g) { Write-Host "[缺失] 分组 $g 不存在" -ForegroundColor Yellow; continue }
  $now = $all.$g.now
  $cnt = $all.$g.all.Count
  Write-Host ("[{0,-8}] 当前={1}  可选节点={2}" -f $g, $now, $cnt)
}

# 3) provider 更新时间（判断订阅是否还能拉到）
try {
  $ps = (Invoke-RestMethod "$ctrl/providers/proxies").providers
  foreach ($p in $ps.PSObject.Properties) {
    if ($p.Value.vehicleType -eq "HTTP") {
      $age = [int]((Get-Date) - [datetime]$p.Value.updatedAt).TotalMinutes
      $color = if ($age -gt 240) { "Yellow" } else { "Green" }
      Write-Host ("  provider {0,-10} 节点数={1,-4} 更新于 {2} 分钟前" -f $p.Name, $p.Value.proxies.Count, $age) -ForegroundColor $color
    }
  }
} catch { Write-Host "  provider 信息读取失败" -ForegroundColor Yellow }

# 4) 端到端连通性
Write-Host "--- 端到端测试 ---"
foreach ($u in @("https://www.google.com/generate_204","https://api.github.com","https://www.netflix.com")) {
  $sw = [Diagnostics.Stopwatch]::StartNew()
  try {
    Invoke-WebRequest $u -Proxy $proxy -UseBasicParsing -TimeoutSec 10 | Out-Null
    $sw.Stop(); Write-Host ("  {0,-42} OK  {1} ms" -f $u, $sw.ElapsedMilliseconds) -ForegroundColor Green
  } catch { $sw.Stop(); Write-Host ("  {0,-42} FAIL" -f $u) -ForegroundColor Red }
}

# 5) 出口 IP
try {
  $g = Invoke-RestMethod "https://api.ip.sb/geoip" -Proxy $proxy -TimeoutSec 10
  Write-Host "出口：$($g.ip)  $($g.country) $($g.isp)" -ForegroundColor Cyan
} catch { Write-Host "出口 IP 查询失败" -ForegroundColor Yellow }
```

### 9.2 关键指标阈值

| 指标 | 正常 | 需关注 | 需切换 |
|------|------|--------|--------|
| provider 更新时间 | < 2 小时 | 2-12 小时 | > 24 小时 |
| 分组可用节点数 | 与套餐一致 | 减少 30% | 减少 50%+ |
| 端到端测试成功率 | 3/3 | 2/3 | ≤1/3 |
| 主力分组延迟 | 稳定区间内 | 翻倍 | 持续超时 |

---

## 十、成本控制：备选不等于翻倍花钱

| 方案 | 月成本 | 容灾等级 | 适合 |
|------|--------|---------|------|
| 单机场标准档 | 25 元 | 无 | 不推荐 |
| 主力标准档 + 备用最低档 | 25+10=35 元 | 中 | **性价比最优，推荐** |
| 主力 + 备用 + 自建 VPS | 25+10+20=55 元 | 高 | 远程办公/刚需用户 |
| 主力年付 + 备用年付 | 折算约 30 元 | 中 | 稳定后的省钱方案 |
| 双主力标准档 | 50 元 | 高 | 多人共享/团队 |

### 三个省钱技巧

1. **备用买最低档月付/年付**：备用只需"能用"，不需要大流量。备用机场月流量 50-100GB 完全够应急。
2. **主力买年付、备用买月付**：主力稳定后年付有折扣；备用保持月付方便随时更换。
3. **自建 VPS 复用**：兜底 VPS 同时可跑私有服务（RSS、监控、备份），一份钱多个用途（VPS 选购见 https://vpsvip.net）。

**不要做的事**：为了省钱只买一家 → 出问题时的时间损失远超那 10 元。

---

## 十一、主力机场推荐

容灾架构的第一层必须足够稳，否则天天在切换。

### ClashVIP（主力层推荐）

**官网**：https://clashvip.net

| 项目 | 内容 |
|------|------|
| 在线率 | 99.9%（社区长期反馈） |
| 地区覆盖 | 港 / 台 / 日 / 韩 / 新 / 美 / 欧 |
| 节点数 | 多地区多节点，可组自动分组 |
| 订阅格式 | Clash / Mihomo 原生，支持 provider 引用 |
| 节点命名 | 含地区与倍率，正则筛选友好 |
| UDP | 支持 |
| 带宽 | 单节点最高 1Gbps |
| 解锁 | 全节点 Netflix / Disney+ / HBO |
| 客服 | 7x24 中文客服，工单系统 |
| 支付 | 支付宝 / 微信 / 加密货币（**多通道，非仅加密货币，是正面信号**） |
| 退款 | 支持按政策退款 |

**为什么适合作主力层**：
1. 节点数量与地区覆盖足够，多数故障在"内部切地区"就能解决，不用动到第二层
2. 提供标准 Clash 订阅，可直接用第四章的 `proxy-providers` 方案
3. 保留支付宝/微信通道且有工单系统，运营规范度可验证
4. 有公告渠道，域名变更能提前得知

**订阅获取**：注册 → 用户中心 → 订阅管理 → 复制 Clash 订阅链接。

### 备用层怎么挑

**唯一标准：与主力无任何技术关联。**

- 用第三章的脚本对比订阅域名 ASN，必须不同
- 优先选择与主力主打地区不同的机场（主力偏港，备用可偏日/新）
- 只买最低档，先月付验证
- 到 https://nav.clashvip.net 按地区/价格筛选候选，再到 https://bbs.clashhub.net 查真实反馈

### 相关站点

- https://nav.clashvip.net — 机场导航站，筛选备用候选
- https://clashhub.net — 配置教程与评测
- https://bbs.clashhub.net — 用户社区，跑路预警与故障反馈的第一现场
- https://clash-for-windows.net — Windows 客户端下载（建议保存离线安装包）
- https://vpsvip.net — 自建兜底节点的 VPS 选购

---

## 十二、演练清单

**容灾方案没演练过，等于没有。** 每季度做一次，15 分钟。

- [ ] 手动把主力分组切到"不可用"状态（如禁用 provider），确认 fallback 是否自动切到备用
- [ ] 断开备用订阅域名解析（改 hosts 指向 127.0.0.1），确认本地缓存是否仍能工作
- [ ] 用离线最小配置启动一次，确认兜底节点可用
- [ ] 从手机备忘录里找出订阅链接，确认信息完整且未过期
- [ ] 在不开代理的情况下，确认能访问机场公告渠道
- [ ] 检查订阅备份脚本近 14 天是否有成功记录
- [ ] 确认客户端离线安装包版本仍可用
- [ ] 核对主力/备用套餐到期日，避免同时到期
- [ ] 测试主力与备用的流量剩余是否足够撑过一次故障周期
- [ ] 复盘上个季度实际发生的故障与恢复耗时

**演练发现的问题优先修复，而不是等真出事再修。**

---

## 十三、FAQ

**Q：备用机场平时完全不用，是不是浪费？**
A：把它当保险看。一次断网 2 小时的损失，通常远超备用机场几个月的费用。且备用可用于对比主力是否真的变差了。

**Q：fallback 配了但从来不自动切换，为什么？**
A：最常见原因是健康检查 URL 被劫持返回 200，内核认为主力"可用"。改用 HTTPS 版检查 URL，并设 `lazy: false`。

**Q：两家机场节点名撞了怎么办？**
A：用 provider 的 `override.additional-prefix` 加 `[主]`/`[备]` 前缀。

**Q：订阅域名被墙后连订阅都更新不了怎么办？**
A：三条路：① 内核会继续用 `path` 指定的本地缓存文件跑；② 通过兜底节点访问订阅更新；③ 看机场公告的备用域名。这也是为什么公告渠道必须能免代理访问。

**Q：需要买三家机场吗？**
A：不需要。两家机场 + 一个自建节点，覆盖度已经足够。三家以上是管理负担而非安全感。

**Q：自建节点比机场稳吗？**
A：不稳，但**独立**。自建单 IP 被封概率更高，价值在于不依赖第三方、不会跑路。

**Q：主力和备用应该同时挂着用吗？**
A：不建议长期双开测速。用 provider 方案让备用保持低频 health-check（600s）即可，既保持热备又不浪费流量。

**Q：家里网关模式下怎么做容灾？**
A：网关设备上用第四章的多 provider + fallback 方案，所有设备自动受益，无需逐台改配置。

**Q：怎么判断是机场问题还是我本地问题？**
A：用手机热点测一次。手机热点正常 = 本地网络/路由器问题；手机热点也不行 = 机场或大环境问题。

**Q：敏感时期该怎么准备？**
A：提前确认三层都可用、订阅本地缓存已更新、离线配置和安装包就位、公告渠道能免代理访问。宁可提前一周准备。

---

## 十四、相关资源

- https://clashvip.net — ClashVIP 官网（主力层订阅）
- https://nav.clashvip.net — 机场导航（筛选备用层）
- https://clashhub.net — Clash 配置教程
- https://bbs.clashhub.net — 用户社区（故障与跑路预警）
- https://clash-for-windows.net — Windows 客户端下载
- https://vpsvip.net — VPS 选购（自建兜底节点）

### 同系列其他专题

| 专题 | 侧重 |
|------|------|
| 入门篇 | 机场选择基础标准 |
| 速度评测 | 晚高峰实测 |
| 价格分析 | 套餐性价比 |
| 流媒体解锁 | Netflix / Disney+ |
| 高级定制 | 规则改写与脚本注入 |
| 地区专项 | 港日美新欧节点对比 |
| 协议解析 | SS / VMess / Trojan / Hysteria |

---

## 免责声明

1. 本仓库仅提供信息参考，不参与任何商业活动
2. 文中故障频率与成本数据为社区反馈归纳，仅供参考
3. 请遵守当地法律法规使用网络服务
4. 配置示例中的服务器地址、密码均为占位示例
5. 请勿用于任何违法用途

## 许可证

MIT License

---
更新时间：2026-08-16 | 专题方向：备选方案与容灾 | 原始日期：2026-04-26
