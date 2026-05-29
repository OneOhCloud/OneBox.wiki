# 旁路由设置教程（Mac 设备）

在家庭网络环境中，可以使用 **Mac 设备** 作为旁路由网关。  
这样，局域网中的其他设备只需修改 **网关** 和 **子网掩码**，即可让网络流量通过 Mac 转发。  

## 注意事项

### 华硕路由器

存在一个已知劫持DNS返回 10.0.0.1 导致旁路由不稳定。
需要去华硕路由器进行如下操作：

> 系统管理-系统设置-开启WAN中断的浏览器导页通知

---

## 配置示例

假设 Mac 的 IP 地址为 **192.168.1.233**，则局域网设备的网络配置应为：  

- **网关（Gateway）**：`192.168.1.233`  
- **子网掩码（Subnet Mask）**：`255.255.255.0`  
- **DNS 服务器**：`192.168.1.233` 

---

注意：若是有IPv6环境，以下必须二选一否则无法正常使用。
- 请直接禁用 IPv6 DNS 服务器的功能
- 或者 IPv6 DNS 填入Mac 设备的本地IPv6地址。

说明：在现代操作系统中 DNS查询 默认优先走IPv6 出口


## OneBox 教程

1. 在设置中，打开 **Tun 模式**

<img width="320" height="570" alt="image" src="https://github.com/user-attachments/assets/43fe1109-85ff-4db9-bac6-c43156c4001d" />

2. 点击 **关于** -  滑动到底部后，点击 **开发者选项**

<img width="320" height="570" alt="image" src="https://github.com/user-attachments/assets/4f89d1dc-9957-4268-abca-bb08fa7050ac" />

3. 打开 **BRT** 开关后返回到主页点击 **启动** 即可

<img width="320" height="570" alt="image" src="https://github.com/user-attachments/assets/70efdd50-1b65-4936-9057-604f4b819ffc" />

.

<img width="320" height="570" alt="image" src="https://github.com/user-attachments/assets/ccf93c9d-6c1a-499d-83e4-1d3f17b5e231" />

4. 点击 **设置** ，其中 **局域网连接** 下方红色方框的 IP 地址应为此设备的局域网IP地址，使其作为网关。
<img width="320" height="570" alt="image" src="https://github.com/user-attachments/assets/f1a59121-8d8d-4507-9327-c4c3d13a030f" />


---

配置完成后，局域网设备即可通过 Mac 设备转发流量，实现旁路由效果。  
