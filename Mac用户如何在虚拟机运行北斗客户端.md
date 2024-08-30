# 虚拟机选择

目前测试成功的虚拟机（待补充）：

* Parallels Desktop

# 设置主程序兼容性

1. 更改所有用户的设置
<img src="https://github.com/user-attachments/assets/ba3be723-c9c6-49d3-a30b-67421686d63f" width="512">


2. 设置兼容模式为`Windows XP`
<img src="https://github.com/user-attachments/assets/4c4a9f22-5429-493f-b51d-eb83baa5c5e7" width="512">


3. 使用高级设置，并勾选`其他轻型防震保护`，`严格的自修改代码支持`，`禁用RWM页面性能优化`
<img src="https://github.com/user-attachments/assets/5437ba15-ed61-46df-aff5-1aba14675d86" width="512">

# 游戏分辨率

如果游戏运行失败，请先将游戏分辨率改为800x600再做其他尝试，待运行成功后再修改成别的分辨率

# 服务器IP

如果北斗服务端部署在宿主机中，然后在虚拟机中运行北斗客户端，请确保：

* 北斗服务端能被局域网访问

* 北斗客户端启动时所填的服务器IP为服务端所在机器的局域网IP
