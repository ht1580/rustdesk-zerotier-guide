# RustDesk 通过 ZeroTier 直连与连接质量优化指南

通过 **ZeroTier 异地组网 + RustDesk 直接 IP 访问（Direct IP Access）**，可以让远程桌面流量绕开 RustDesk 公共中继服务器，显著降低延迟、突破公共中继带宽限制，并提升画面清晰度与流畅度。

> **隐私提示**：本文档所有网络 ID 与 IP 均已脱敏为占位符（如 `<ZEROTIER_NETWORK_ID>`、`10.x.x.155`），实际使用时请替换为你的真实值。

---

## 一、在被控端启动并连接 ZeroTier（Windows）

### 1. 确认并启动 ZeroTier 系统服务
ZeroTier 的核心连接由 Windows 后台服务 `ZeroTierOneService` 负责。**即使右下角系统托盘没有显示 ZeroTier 图标，只要该服务处于 `Running` 且虚拟网卡已连接，ZeroTier 实际上已经在后台正常工作。**

以**管理员身份**打开 PowerShell，检查并启动服务：

```powershell
# 查看服务状态
Get-Service ZeroTierOneService

# 如未运行，启动并设为开机自启
Set-Service ZeroTierOneService -StartupType Automatic
Start-Service ZeroTierOneService
```

### 2. 打开系统托盘图标（可选，方便图形化查看）
如果任务栏右下角看不到 ZeroTier 图标，可直接运行桌面托盘程序：

```powershell
Start-Process "C:\Program Files (x86)\ZeroTier\One\zerotier_desktop_ui.exe"
```

也可以在「开始菜单」搜索 **ZeroTier** 打开。

### 3. 加入 ZeroTier 网络并完成授权
以**管理员身份**运行 PowerShell（`zerotier-cli` 读取 `C:\ProgramData\ZeroTier\One\authtoken.secret` 需要管理员权限）：

```powershell
# 加入指定网络
zerotier-cli join <ZEROTIER_NETWORK_ID>

# 查看节点在线状态（末尾应为 ONLINE）
zerotier-cli info

# 查看已加入网络的状态（status 应为 OK，并显示分配的 10.x.x.x/24 IP）
zerotier-cli listnetworks
```

接着打开 [ZeroTier Central (my.zerotier.com)](https://my.zerotier.com/)：
1. 进入对应的 Network。
2. 在 **Members** 列表中勾选该设备的 **Auth（授权）**。
3. 记下系统分配给被控端的 **Managed IP**（例如 `10.x.x.155`）。

---

## 二、配置被控端 RustDesk（开启系统服务与 IP 直连）

### 1. 启动 RustDesk Windows 系统服务
建议将 RustDesk 安装为 Windows 系统服务运行（而不是仅以普通用户进程运行），否则遇到 UAC 弹窗、锁屏界面时容易无法操作或断开：

- 在 RustDesk 主界面点击 **启动服务 / 安装服务** 并同意 UAC 提示；或
- 以**管理员身份**运行：

```powershell
"<RustDesk安装目录>\rustdesk.exe" --install-service
```

验证服务已运行：

```powershell
Get-Service RustDesk
```

### 2. 开启「允许直接 IP 访问」
1. 打开被控端 RustDesk → **设置（Settings）** → **安全（Security）**。
2. 解锁安全设置，开启 **启用直接 IP 访问（Enable direct IP access）**（默认端口为 `21118`）。
3. 建议同时设置固定访问密码，方便无人值守连接。

> 如果此前点击过「停止服务」，检查 `%APPDATA%\RustDesk\config\RustDesk2.toml`，确保其中有 `direct-server = 'Y'` 且**没有** `stop-service = 'Y'`。

### 3. 确认端口监听与防火墙放行
在 PowerShell 中检查 `21118` 端口和连通性：

```powershell
# 确认 21118 端口处于 Listen 状态
Get-NetTCPConnection -LocalPort 21118

# 在本机测试通过 ZeroTier IP 访问 21118 端口
Test-NetConnection -ComputerName <被控端ZeroTier_IP> -Port 21118
```

**防火墙注意事项**：
- 确认 Windows 防火墙已放行 `RustDesk Service` 与 `RustDesk Remote Desktop` 入站规则。
- ZeroTier 虚拟网卡在 Windows 中常默认被识别为 **公用网络（Public）**；如装有第三方安全软件/防火墙，请手动放行 TCP/UDP `21118` 端口，或在管理员 PowerShell 中将 ZeroTier 网卡设为专用网络：

```powershell
Set-NetConnectionProfile -InterfaceAlias "ZeroTier One [<ZEROTIER_NETWORK_ID>]" -NetworkCategory Private
```

---

## 三、主控端通过 ZeroTier 直连 RustDesk

在你的**另一台电脑或手机（主控端）**上执行：

1. 安装并开启 ZeroTier，加入**同一个** `<ZEROTIER_NETWORK_ID>`，并在 [my.zerotier.com](https://my.zerotier.com/) 勾选 **Auth（授权）**。
2. 先测试虚拟内网连通性：
   ```bash
   ping <被控端ZeroTier_IP>
   ```
3. 打开主控端 RustDesk，**不要输入 9 位数字 ID**（填 9 位 ID 仍会经过公共中继）。
4. 直接在「控制远程桌面」输入框中填写被控端的 ZeroTier IP：
   ```text
   <被控端ZeroTier_IP>
   ```
   （如修改过默认端口，写 `<被控端ZeroTier_IP>:21118`）
5. 输入密码即可建立直连；连接成功后可添加到收藏/地址簿方便下次一键连接。

---

## 四、进一步提升连接质量与画质

### 1. 检查 ZeroTier 是否真正 P2P 直连
在管理员 PowerShell 中运行：

```powershell
zerotier-cli peers
```

- 查看对方节点路径为 **`DIRECT`** 表示已 P2P 直连（延迟最低、带宽最稳）。
- 如果长期显示 **`RELAY`**（走了 ZeroTier 公共中继，延迟通常 150~300ms+）：
  - 在路由器开启 **UPnP**、将 NAT 类型改为 **Full Cone（全锥形）**，并开启 **IPv6**；
  - 或在离自己较近的云服务器上部署一个 **ZeroTier Moon** 节点辅助打洞与中继。

### 2. 编解码与画质设置（控制端顶部工具栏 → 显示器图标）
- **硬件编解码**：两端都在设置中开启 **硬件编解码**（NVIDIA NVENC / Intel QSV / AMD VCE）。
- **编码格式**：优先选 **H.265 (HEVC)**（同等带宽画质更清晰、占用更低）；若老设备不兼容或追求极低编码延迟，选 **H.264**。
- **画质模式**：
  - 看代码/文字办公：选 **画质优先** 或 **自定义画质**，视图选 **原始比例（1:1）** 避免缩放发虚。
  - 追求流畅/高帧率：在 **自定义画质** 中提高 FPS（如 60fps）并按实际带宽调节码率。
- **无显示器/息屏防掉帧**：若被控端经常关闭显示器远程，可在 RustDesk 显示设置中启用虚拟显示器，避免显卡休眠导致掉帧。

---

## 五、常见问题排查

| 现象 | 常见原因 | 解决方法 |
| --- | --- | --- |
| 托盘看不到 ZeroTier，以为没启动 | `ZeroTierOneService` 在后台运行，但 `zerotier_desktop_ui.exe` 未随开机拉起 | 检查 `Get-Service ZeroTierOneService` 与 `ipconfig`；需要图标时手动运行 `zerotier_desktop_ui.exe` |
| 运行 `zerotier-cli` 提示 `authtoken.secret not found or readable` | 普通用户终端无权读取 `C:\ProgramData\ZeroTier\One\authtoken.secret` | 改用**管理员身份**打开 PowerShell 再执行 `zerotier-cli` |
| 能 `ping` 通 ZeroTier IP 但 RustDesk 连不上 | 被控端未开「直接 IP 访问」或防火墙拦截了 `21118` | 检查被控端 `direct-server` 设置与防火墙 TCP/UDP `21118` 入站规则 |
| 已用 ZeroTier IP 连接但依然有 200ms+ 延迟 | ZeroTier 两端 NAT 打洞未成功，走了 `RELAY` 中继 | 用 `zerotier-cli peers` 核查，开启路由器 UPnP/IPv6 或部署国内 Moon 节点 |
