# Kali 与 Windows 文件共享常用命令

> 环境：Windows 11 + VMware Workstation Pro + Kali VM
> 常用共享目录：Windows `D:\CTF` ↔ Kali `/mnt/hgfs/ctf`
> 原则：**共享文件夹解决 90% 的场景**；HTTP/SCP 用于临时或大批量传输。

---

## 0. 先确认地址和网络

```bash
# Kali
ip a                          # 看本机 IP
ping -c 2 8.8.8.8             # 能否上网

# Windows（PowerShell / CMD）
ipconfig
```

注意：VMware **NAT** 模式下，Kali 能上网，但 Windows 默认**访问不到** Kali 的 IP。
要从 Windows 访问 Kali 的服务（DVWA、HTTP 服务器等），需要：
- 加一块 **Host-Only** 网卡（推荐），或
- 改用 **Bridged** 桥接，或
- VMware 虚拟网络编辑器里做 **端口转发**。

---

## 1. VMware 共享文件夹（首选）

### 1.1 一次性配置

1. VMware：**VM → Settings → Options → Shared Folders** → 选 **Always enabled**。
2. **Add**：Host path `D:\CTF`，Name `ctf`，勾选 Enable → OK。

### 1.2 Kali 里挂载

```bash
sudo apt install -y open-vm-tools open-vm-tools-desktop
vmware-hgfsclient                          # 列出共享名，应看到 ctf
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other
ls /mnt/hgfs/ctf                           # 应看到 Windows 的文件
```

只挂某一个共享：

```bash
sudo vmhgfs-fuse .host:/ctf /mnt/hgfs/ctf -o allow_other
```

卸载：

```bash
sudo umount /mnt/hgfs
# 或
fusermount -u /mnt/hgfs
```

开机自动挂载（编辑 `/etc/fstab` 加一行，然后 `sudo mount -a` 验证）：

```
.host:/ /mnt/hgfs fuse.vmhgfs-fuse allow_other,defaults 0 0
```

### 1.3 常用复制命令

```bash
cp /mnt/hgfs/ctf/file.zip ~/ctf/          # 单个文件
cp -r /mnt/hgfs/ctf/Misc ~/ctf/           # 整个目录
rsync -av /mnt/hgfs/ctf/Misc/ ~/ctf/Misc/ # 大量文件、可断点
```

### 1.4 常见坑

| 现象 | 原因/处理 |
|---|---|
| `vmhgfs-fuse: command not found` | `open-vm-tools` 没装 |
| `ls /mnt/hgfs` 为空 | 共享未启用 / 名字不对 / 未挂载 |
| 工具报权限错误 | 共享目录属主不是 kali，先 `cp` 到 `~/ctf` 再跑 |
| 脚本无法执行 | 共享目录可能 noexec，复制到本地再执行 |
| 改了 Windows 文件 Kali 看不到 | 共享是实时的；检查挂载点是否还在 |

---

## 2. 剪贴板与拖拽

```bash
sudo apt install -y open-vm-tools-desktop
# 安装后注销/重启
```

VM 设置 → Options → Guest Isolation → 勾选 **Enable drag and drop** 和 **copy and paste**。
装好后可以直接把 Windows 文件拖进 Kali 桌面，或两边互相复制粘贴。

---

## 3. Python HTTP 服务器（临时传文件，最通用）

### Windows → Kali

```powershell
# Windows，在 D:\CTF 目录下
python -m http.server 8000
```

```bash
# Kali
wget http://<Windows-IP>:8000/Misc/easyst/ex.jpg
curl -O http://<Windows-IP>:8000/CTF-Misc-入门流程.md
```

### Kali → Windows

```bash
# Kali，在 ~/ctf 目录下
python3 -m http.server 8000
```

Windows 浏览器访问 `http://<Kali-IP>:8000`（NAT 下需端口转发或 Host-Only）。

---

## 4. SCP / SSH（批量、脚本化、大文件）

### Kali 开启 SSH

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
ip a                    # 记下 IP
```

### Windows → Kali

```powershell
# PowerShell
scp .\file.zip kali@<Kali-IP>:/home/kali/ctf/
scp -r .\Misc kali@<Kali-IP>:/home/kali/ctf/
```

### Kali → Windows

Windows 默认没有 SSH 服务，一般不折腾；用共享文件夹或 Kali 起 HTTP 服务即可。
（要在 Windows 开 sshd：设置 → 系统 → 可选功能 → OpenSSH 服务器。）

---

## 5. SMB / CIFS（Windows 共享目录给 Kali）

### Windows 侧

右键文件夹 → 属性 → **共享** → 高级共享 → 勾选「共享此文件夹」，记下共享名和账号。

### Kali 侧

```bash
# 匿名/账号列举
smbclient -L //<Windows-IP> -U <用户名>

# 交互式登录（get 下载 / put 上传）
smbclient //<Windows-IP>/share -U <用户名>

# 挂载
sudo apt install -y cifs-utils
sudo mkdir -p /mnt/win
sudo mount -t cifs //<Windows-IP>/share /mnt/win -o username=<用户名>,vers=3.0
sudo umount /mnt/win
```

**坑**：Windows 防火墙要放行「文件和打印机共享」；需要账号密码；中文文件名注意编码。

---

## 6. netcat（临时点对点，无需服务）

```bash
# Kali 接收
nc -lvnp 4444 > file.zip

# Windows 发送（用 ncat，来自 nmap 工具包）
ncat <Kali-IP> 4444 < file.zip
```

NAT 下 Windows 主动连 Kali 需端口可达（Host-Only/Bridged/端口转发）。

---

## 7. 大批量与完整性

```bash
# 先打包再传，避免大量小文件慢
tar czf Misc.tar.gz Misc/

# 两边对比哈希
sha256sum file.zip
```

---

## 8. 速查表

| 场景 | 命令 |
|---|---|
| 挂载 VMware 共享 | `sudo vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other` |
| 从共享复制 | `cp -r /mnt/hgfs/ctf/xxx ~/ctf/` |
| Windows 临时 HTTP | `python -m http.server 8000`（在共享目录执行） |
| Kali 下载 | `wget http://<Windows-IP>:8000/文件` |
| Windows 上传 Kali | `scp .\文件 kali@<Kali-IP>:/home/kali/` |
| Kali 开 SSH | `sudo systemctl enable --now ssh` |
| Kali 挂 Windows 共享 | `sudo mount -t cifs //<IP>/share /mnt/win -o username=xxx` |
| 校验 | `sha256sum 文件` |

---

## 9. 排错顺序

1. **共享文件夹看不到** → `vmware-hgfsclient` 有没有 ctf → VMware 设置是否 Always enabled → 重新 `vmhgfs-fuse`。
2. **Kali ping 不通外网** → VMware 网络是否为 NAT → 虚拟网络编辑器恢复默认。
3. **Windows 访问不到 Kali 服务** → NAT 限制 → 加 Host-Only 网卡，Kali `ip a` 看新 IP。
4. **权限/执行问题** → 先复制到 `~/ctf` 再操作，不要在 `/mnt/hgfs` 里直接跑工具。
