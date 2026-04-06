# 搬瓦工关闭防火墙：三步搞定，端口通了服务也顺了

> 买了搬瓦工VPS，装好了服务，SSH连得上，但服务的端口就是死活连不上？

> 大概率是防火墙在搞事情。

这个问题在搬瓦工用户群里被问烂了。每次都有新人踩。原因其实不复杂，搞清楚了五分钟就能解决，但不搞清楚能折腾你一下午。

本文就是一篇实操教程，目标就一个：教你把搬瓦工VPS上的防火墙处理好，让端口正常通行。

---

## 先说清楚一件事：搬瓦工默认有没有防火墙？

很多人一上来就去找防火墙设置，其实可以先冷静一下——

**搬瓦工所有系统，默认是没有开启防火墙的。**

所以如果你装的是 Ubuntu 或 Debian，基本上可以直接跳过防火墙这个问题。端口连不上，更可能是你的服务没有启动，或者服务没有监听那个端口，跟防火墙没什么关系。

CentOS 就不同了。CentOS 系统自带防火墙，而且分两种：

- **CentOS 6**：用的是 `iptables`
- **CentOS 7 及以上**：换成了 `firewalld`

搬瓦工目前已经不再提供 CentOS 6 镜像了，但如果你是老用户，或者自己装过 CentOS 6，还是得知道怎么处理。

---

## 准备工作：用 SSH 连上你的 VPS

操作防火墙必须要先 SSH 连上服务器。如果你还没开始用搬瓦工，可以先 👉 [购买搬瓦工VPS](https://bwh81.net/aff.php?aff=77528)，然后在 KiwiVM 控制面板找到 SSH 端口和 root 密码，用 Xshell 或终端连上去。

连上去之后，先确认一下你的系统版本：

bash
cat /etc/os-release


看清楚是 CentOS、Ubuntu 还是 Debian，再决定走哪条路。

---

## 第一步：确认防火墙当前状态

不同系统，检查方式不同。

### CentOS 7 / AlmaLinux / Rocky Linux（firewalld）

bash
systemctl status firewalld


如果看到 `Active: active (running)`，说明防火墙在运行。  
如果看到 `inactive (dead)`，说明没有在运行，不用管它。

### CentOS 6（iptables）

bash
service iptables status


### Ubuntu / Debian（ufw，如果安装了的话）

bash
ufw status


大多数搬瓦工 Ubuntu/Debian 系统根本没装 ufw，直接提示 `command not found` 就说明没有防火墙，不用动。

---

## 第二步：关闭防火墙或者开放端口

这里分两个思路：一是**直接关掉防火墙**（简单粗暴，测试环境可以，生产环境不推荐）；二是**只开放需要的端口**（更稳妥的做法）。

### 方法 A：CentOS 7 直接关闭 firewalld

bash
# 立即停止防火墙（重启后恢复）
systemctl stop firewalld

# 禁止开机自启（永久生效）
systemctl disable firewalld


执行后用 `firewall-cmd --state` 检查，显示 `not running` 就成功了。

### 方法 B：CentOS 7 只开放指定端口（推荐）

bash
# 开放 8080 端口（TCP协议），永久生效
firewall-cmd --zone=public --add-port=8080/tcp --permanent

# 重新加载规则（不用断开连接）
firewall-cmd --reload

# 查看已开放端口
firewall-cmd --list-ports


### 方法 C：CentOS 6 操作 iptables

bash
# 立即关闭（重启后失效）
service iptables stop

# 永久关闭开机自启
chkconfig iptables off

# 如果只想开放某个端口，比如 8080
iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
service iptables save
service iptables restart


### 方法 D：Ubuntu / Debian 清空 iptables 规则

bash
# 清空所有规则（慎用，会放开所有端口）
iptables -F
iptables -X
iptables -Z


---

## 第三步：验证端口是否通了

改完防火墙之后，记得验证一下，不然还不知道哪一步没搞对。

**方法一：在服务器本地查看端口监听**

bash
ss -tunlp | grep 8080


或者

bash
netstat -tunlp | grep 8080


能看到对应端口在监听，说明服务跑起来了。

**方法二：从外部扫描端口**

可以用在线工具，比如 [tool.chinaz.com](https://tool.chinaz.com) 里的端口检测，输入你的VPS IP和端口号，如果提示"开放"就说明通了。

---

## 常见问题：防火墙关了还是连不上？

这是很多人被坑的地方。关了防火墙之后，如果还是连不上某个端口，大概率不是防火墙的问题，而是：

1. **服务根本没启动**，或者启动失败了。用 `systemctl status 服务名` 检查一下。
2. **服务监听的不是 0.0.0.0，而是 127.0.0.1**，这种情况只有本地能访问，外部访问不到。检查服务的配置文件，改成监听 `0.0.0.0` 或者 `::` 就行。
3. **搬瓦工的 KiwiVM 控制面板**本身没有"安全组"功能——跟阿里云、腾讯云不同，搬瓦工不需要在控制面板里设置端口白名单，直接在系统内设置就行。

---

## 搬瓦工在售套餐对比（2026年最新）

讲到这里，如果你还没有搬瓦工的 VPS，或者在考虑升级，下面是 2026 年搬瓦工当前在售的主要常规套餐对比：

| 套餐系列 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 可选机房 | 购买链接 |
|---|---|---|---|---|---|---|---|---|
| **KVM 入门套餐 A** | 2核 | 1 GB | 20 GB SSD | 1 TB | 1 Gbps | $49.99/年 | 洛杉矶DC8等 CN2 GT |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=57) |
| **KVM 入门套餐 B** | 2核 | 1 GB | 20 GB SSD | 2 TB | 1 Gbps | $52.99/半年 / $99.99/年 | 洛杉矶DC8等 CN2 GT |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=58) |
| **CN2 GIA-E 套餐 A** | 2核 | 1 GB | 20 GB SSD | 1 TB | 2.5 Gbps | $49.99/季 / $169.99/年 | DC6/DC9/日本软银/荷兰等12+机房 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=87) |
| **CN2 GIA-E 套餐 B** | 2核 | 2 GB | 40 GB SSD | 2 TB | 2.5 Gbps | $89.99/季 / $299.99/年 | DC6/DC9/日本软银/荷兰等12+机房 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=88) |
| **香港 CN2 GIA 套餐 A** | 2核 | 2 GB | 40 GB SSD | 500 GB | 1 Gbps | $89.99/月 / $899.99/年 | 香港 CN2 GIA |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=104) |
| **香港 CN2 GIA 套餐 B** | 4核 | 4 GB | 80 GB SSD | 1 TB | 1 Gbps | $155.99/月 / $1559.99/年 | 香港 CN2 GIA |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=105) |

**套餐选购建议：**
- 预算有限、初学者：选 KVM 套餐，$49.99/年入门，能跑大多数轻量级服务
- 性价比优先：CN2 GIA-E 套餐是公认的首选，12个以上机房随意切换，三网 CN2 GIA 高端线路，$49.99/季起
- 追求极致：香港 CN2 GIA 套餐，延迟最低，速度最快，价格也最贵

购买时如有可用优惠码可尝试输入 **NODESEEK2026** 享受 6.77% 循环折扣（优惠码状态随时变化，以官网为准）。

👉 [前往搬瓦工官网查看所有套餐](https://bwh81.net/aff.php?aff=77528)

---

## 进阶技巧：用宝塔面板可视化管理防火墙

如果你用命令行不太顺手，可以在搬瓦工 VPS 上安装宝塔面板。宝塔有图形化的防火墙管理界面，可以直接用鼠标点击开放或关闭端口，对新手非常友好。

安装宝塔（CentOS 7）：

bash
yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh ed8484bec


装好之后登录宝塔面板，进入「安全」→「防火墙」，就能直接管理端口规则了。

---

## 总结

搬瓦工关闭防火墙这件事，说难不难，说简单也要分情况：

- Ubuntu/Debian 系统：默认没有防火墙，端口连不上不要往防火墙上想
- CentOS 7：用 `systemctl stop/disable firewalld` 关闭，或者 `firewall-cmd` 开放指定端口
- CentOS 6：用 `service iptables stop` 和 `chkconfig iptables off`
- 防火墙关了还不通：检查服务是否启动、是否监听正确地址

搬瓦工 VPS 本身在这方面配置还是比较干净的，不像一些云服务商还要额外搞安全组。把系统层面的防火墙处理好，基本上就没什么大问题了。

如果还没有搬瓦工 VPS，可以点击下面的链接查看最新套餐：

👉 [搬瓦工 VPS 官网购买入口](https://bwh81.net/aff.php?aff=77528)
