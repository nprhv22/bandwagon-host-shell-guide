# 搬瓦工 shell 使用完全指南：三种 Shell 工具详解 + 套餐选购不踩坑

> 新手买完搬瓦工，拿到 IP 和端口之后，脑子里第一个问题往往是：我该怎么连上去？

> 第二个问题：万一 SSH 客户端用不了，还有别的办法吗？

> 这篇文章就是专门回答这两个问题的。

---

## 一、先说说什么是搬瓦工 shell

简单来说，"shell"就是一个让你跟服务器说话的接口。你敲一行命令，服务器执行，然后把结果返回给你——就这么个事情。

对于搬瓦工 VPS 用户来说，访问服务器 shell 主要有两条路：

**第一条路：SSH 客户端（推荐）**  
在本地装一个 SSH 工具，比如 Windows 下的 Xshell、FinalShell，或者 macOS / Linux 系统自带终端，然后用 `ssh root@你的IP -p 端口号` 连进去。这是绝大多数人用的方式，稳定、功能完整、复制粘贴随意。

**第二条路：搬瓦工 KiwiVM 控制面板内置 Shell（救急用）**  
这是搬瓦工自己开发的 VPS 管理面板 KiwiVM 提供的功能，无需任何外部工具，直接在浏览器里操作。对新手来说，这个往往是被忽视的宝藏功能。

---

## 二、新手入门：先搞清楚三样东西

不管你打算用哪种方式连接搬瓦工 shell，都需要提前拿到三样信息：

- **IP 地址**
- **SSH 端口号**（搬瓦工默认是随机端口，不是 22）
- **root 密码**

这三样都在 KiwiVM 控制面板里。购买 VPS 后登录搬瓦工后台，进入 Services → My Services，点击对应 VPS 后面的 KiwiVM Control Panel 按钮，在首页就能看到 IP 和端口。

关于密码——购买后需要手动重置一次。进入 KiwiVM，先把 VPS **关机**，然后点左边菜单的 **Root password modification** → Generate and set new root password。密码只显示这一次，一定要记下来。

👉 [点击进入搬瓦工购买 VPS，开启你的第一台服务器](https://bwh81.net/aff.php?aff=77528)

---

## 三、KiwiVM 内置的三种 Root Shell 详解

这是很多人搞不清楚的地方。搬瓦工 KiwiVM 面板的左侧菜单里，有三个长得很像的选项：

- Root shell – basic
- Root shell – advanced
- Root shell – interactive

它们看起来都是命令行，但实际上差别很大。

### Root Shell – Basic（基础模式）

最简单的一种。你输入一条命令，它执行，给出结果，就这样。**不支持任何交互**，就是说如果你的命令中间需要你再输入内容（比如安装脚本弹出"是否继续？"），它会直接挂掉。

适合做什么：查看磁盘空间（`df -h`）、查看内存（`free -h`）、看看文件列表（`ls`）这类一句话就能搞定的命令。

适合谁：只需要查个数据，不想折腾的用户。

### Root Shell – Advanced（高级模式）

比 Basic 稍微进化一点，支持实时显示执行结果，而且结果会保存在文件里。但**同样不支持交互式命令**。

据实际体验来看，这个模式用起来比较别扭，Basic 能做的它都能做，但 Interactive 能做的它又做不了，有点尴尬。

### Root Shell – Interactive（交互式，救命神器）

这才是真正的在线 Shell。它本质上是一个 VNC 控制台，功能和你本地用 Xshell、PuTTY 几乎一样——支持交互、支持实时输入输出、可以运行复杂脚本。

使用方法：在 KiwiVM 左侧菜单点击 **Root shell – interactive**，然后点击 **Launch** 按钮，会弹出一个网页版终端窗口。输入用户名 `root`，再输入你的密码（输入时屏幕不显示，这是正常的），回车就进去了。

有一个小缺点：这个界面**不支持复制粘贴**，需要一个字一个字手敲，体验比本地 SSH 客户端差一些。但好处是：**完全不需要本地安装任何软件**，手机、公共电脑都能用，特别是在 SSH 连不上的紧急情况下，这是你唯一的救命稻草。

**使用场景举例：**
- SSH 端口被改错了，连不上了 → 用 Interactive 进去改回来
- VPS 迁机房后 IP 变了 → 进 Interactive 查新 IP
- 半夜改服务器配置，身边没有电脑只有手机 → 手机浏览器开 Interactive 救场

---

## 四、普通 SSH 连接怎么操作（Windows / macOS / Linux）

拿到 IP、端口和密码之后，连接其实很简单。

**Windows 用户：**  
推荐用 Xshell（免费版够用）或者 FinalShell。新建连接，填入 IP、端口（注意不是 22），用户名填 `root`，认证方式选密码，连接就行了。

**macOS / Linux 用户：**  
打开系统自带终端，输入：
bash
ssh root@你的IP地址 -p 你的SSH端口

回车后输入密码即可。

**Android 用户：**  
推荐 JuiceSSH，免费好用。

**iOS 用户：**  
Termius 是个不错的选择。

---

## 五、搬瓦工有哪些套餐可以选

用搬瓦工 shell 的前提，当然是先买一台搬瓦工 VPS。下面是目前搬瓦工在售的主要常规套餐，整理如下：

| 套餐系列 | 内存 | 硬盘 | 月流量 | 带宽 | CPU | 价格 | 购买 |
|---------|------|------|--------|------|-----|------|------|
| KVM 套餐 A | 1 GB | 20 GB SSD RAID-10 | 1 TB | 1 Gbps | 2 核 Intel Xeon | $49.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=57) |
| KVM 套餐 B | 2 GB | 40 GB SSD RAID-10 | 2 TB | 1 Gbps | 3 核 Intel Xeon | $52.99/半年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=58) |
| KVM 套餐 C | 4 GB | 80 GB SSD RAID-10 | 3 TB | 1 Gbps | 4 核 Intel Xeon | $19.99/月 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=59) |
| KVM 套餐 D | 8 GB | 160 GB SSD RAID-10 | 4 TB | 1 Gbps | 5 核 Intel Xeon | $39.99/月 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=60) |
| KVM 套餐 E | 16 GB | 320 GB SSD RAID-10 | 5 TB | 1 Gbps | 6 核 Intel Xeon | $79.99/月 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=61) |
| CN2 GIA-E 套餐 A | 1 GB | 20 GB SSD | 1 TB | 2.5 Gbps | 2 核 | $49.99/季 / $169.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=87) |
| CN2 GIA-E 套餐 B | 2 GB | 40 GB SSD | 2 TB | 2.5 Gbps | 3 核 | $89.99/季 / $299.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=88) |
| 香港 CN2 GIA 套餐 A | 2 GB | 40 GB SSD | 500 GB | 1 Gbps | 2 核 | $89.99/月 / $899.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=104) |
| 香港 CN2 GIA 套餐 B | 4 GB | 80 GB SSD | 1 TB | 1 Gbps | 4 核 | $155.99/月 / $1559.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=105) |

> **套餐说明：**
> - KVM 套餐是搬瓦工入门首选，价格最便宜，可选多个欧美机房
> - CN2 GIA-E 套餐是性价比之王，支持包括 DC6 CN2 GIA-E、DC9 CN2 GIA、日本大阪软银、荷兰 EUNL_9 等 12+ 个机房随意切换
> - 香港 CN2 GIA 套餐延迟最低、速度最快，适合对延迟极度敏感的用户，价格也最高

---

## 六、新手常犯的几个错误

**1. 不知道 SSH 端口不是 22**  
搬瓦工的 SSH 端口是随机分配的，不是默认的 22。很多新手直接用 22 端口连，当然连不上。去 KiwiVM 首页查你自己的端口号。

**2. 密码忘记记录，或者以为会发邮件**  
现在搬瓦工购买后不一定发密码邮件了，需要自己在 KiwiVM 里重置。重置后页面上的密码关掉就没了，务必及时记录。

**3. 重置密码不关机**  
重置 root 密码前需要先把 VPS 关机，否则会报错 "Failed to reset root password"。记住步骤：先 Stop → 再重置 → 记录密码 → 再 Start。

**4. 以为 Root Shell Basic 可以跑安装脚本**  
很多人看到 KiwiVM 有 Shell 功能就直接开始跑 one-click 脚本，但 Basic 和 Advanced 都不支持交互，脚本一旦需要你输入确认就会卡死。需要用 Interactive 或者本地 SSH 客户端。

**5. SSH 连不上就以为是 VPS 出问题了**  
SSH 连不上的原因有很多：端口写错了、防火墙拦了、IP 被封了……先用搬瓦工 KiwiVM 的 Root Shell Interactive 进去看看情况，再排查问题，不要上来就慌着联系客服。

---

## 七、搬瓦工 shell 进阶小技巧

用熟了基本的连接方式之后，可以试试这几个：

**SSH 密钥登录**  
搬瓦工 KiwiVM 面板支持上传 SSH 公钥，配置好之后连接时不需要输密码，安全性也更高。

**修改默认 SSH 端口**  
如果你想自己指定一个端口，可以编辑 `/etc/ssh/sshd_config`，改 Port 行，然后重启 SSH 服务。改之前先确保防火墙放行了新端口，改完之后再关闭旧端口。

**用 Fail2ban 防暴力破解**  
VPS 暴露在公网上，每天会有大量的自动化扫描尝试爆破你的密码。装一个 Fail2ban，设置连续错误次数超过阈值就自动封 IP，能大幅降低被爆破的风险。

**切换机房**  
搬瓦工 CN2 GIA-E 套餐支持在 KiwiVM 面板里自由切换机房（Migrate to another DC），如果当前机房网络不好，换一个试试，操作非常简单，而且不需要重新购买。

---

## 八、选哪个套餐？一句话建议

- **预算有限，想学习 Linux / 建个小网站**：选 KVM 套餐，$49.99/年，便宜够用
- **想要国内访问速度快、稳定建站**：选 CN2 GIA-E 套餐，$169.99/年，可以用 DC6 CN2 GIA-E 或日本软银机房，性价比最高
- **预算充足、对延迟极度敏感**：选香港 CN2 GIA 套餐，月付 $89.99 起，速度天花板

👉 [查看搬瓦工所有在售套餐，支持支付宝付款](https://bwh81.net/aff.php?aff=77528)

---

## 总结

搬瓦工 shell 这件事，说复杂不复杂，说简单也有几个地方新手容易踩坑。

核心逻辑就一条：**日常操作用 SSH 客户端，出了问题用 KiwiVM 内置的 Interactive Shell 救场**。这两个工具配合起来，基本上没什么事情搞不定。

买 VPS 只是第一步，能顺畅地连上 shell、能熟练地在命令行里操作，才算真正把这台服务器用起来了。从 `ls` 开始，慢慢来，总会熟的。
