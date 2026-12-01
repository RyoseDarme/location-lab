# 0.1.1 本机模拟器测试

设备：Android Emulator / AOSP Android 12 API 31 / ARM64，macOS Apple Silicon。

通过：APK 安装、界面启动、固定 GPS 坐标读取（31.2304,121.4737）、Mock 标记、36km/h 移动、暂停位置保持、向东路线、停止服务。系统日志记录 gps/network mock provider override 已移除。
编译与 lintDebug 通过。保留静态检查警告于报告中。

Root 限制：此 AOSP 镜像的 su 只开放给 root/shell，普通应用无法使用；测试通过 adb shell appops 授权，未将此结果当作 MuMu su 按钮验证。MuMu Android 12 兼容性仍待用户环境复测。
地图底图在本次模拟器中未成功显示；已加入离线提示，可输入坐标测试。地图联网可用性未通过，不影响直接坐标注入。

修复：开始/停止按钮移到地图前；坐标与速度保留字段名称；启动失败提示不再被停止消息覆盖。

模拟器已安装在本机，可通过 ADB 继续复测，未配置局域网或公网访问。
