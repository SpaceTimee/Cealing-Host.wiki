## 如何伪造 Youtube 视频资源 (*.googlevideo.com)
0. 确保你的网络环境支持访问 ipv6
1. 进入 **里 Sheas Cealer**
2. 点击 **更新上游规则** 来获取最新内置规则
3. 点击 **编辑 Nginx 配置** 并把本存储库的 [nginx.conf](https://github.com/SpaceTimee/Cealing-Host/blob/main/nginx.conf) 文件中包括空 Server 块在内的所有内容完整复制进打开的文件中 (如果 Sheas Cealer 闪退了就重新打开一下，好像是有点 Bug) (如果你的伪造规则数量大于 100 条，请临时删去部分规则)
4. 长按 **启动全局伪造** 来启动全局伪造
5. 点击或长按 **启动伪造** 来启动浏览器
6. 此时你就可以在打开的浏览器中播放 Youtube 视频了
7. 使用完别忘了点击 **停止全局伪造**，Enjoy!