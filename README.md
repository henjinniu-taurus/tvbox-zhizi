# 智子TV · 免费看电视完整方案（开箱即用）

生成时间：2026-12-12　仓库：https://github.com/henjinniu-taurus/tvbox-zhizi

## 一、装哪个（三个都是已签名可直接装的 APK）

| 文件 | 作用 |
|---|---|
| `TVBoxOSC_智子版_开箱即用.apk` | **主推**：TVBoxOSC 客户端，已把下面两个地址写死在程序里，装完直接用，不用填任何东西 |
| `TVBox_j4Uq_20261111-java64.apk` | 原版 TVBoxOSC（arm64），想自己换配置时用 |
| `智子桌面_3.0.13_破解版.apk` | 你最初要的智子桌面：已免激活、已断自动升级（不会变回收费版） |

电视/盒子安装：把 APK 拷进 U 盘或用手机发送 → 打开「设置 → 应用 → 未知来源应用」允许 → 返回安装。

## 二、直接用（推荐路线）

1. 安装 `TVBoxOSC_智子版_开箱即用.apk`，启动。
2. 首页左侧选站点（默认「影视 • 星光4K」或切到「热播 • APP」内容最全），首页出现影视海报墙。
3. 看直播：首页点 **直播** → 直接播放 CCTV1。
   - 遥控器 **上下键** 换台；**菜单键(MENU)** 弹出右侧面板（源1/源2/源3、线路选择、画面比例、播放解码、超时换源、偏好设置、多源切换、配置切换）。
   - 面板里选 **线路选择** → 频道列表分三组：**央视频道 / 卫视频道 / 地方频道**，点频道即切换。
4. 节目单：直播页左侧会显示 EPG 节目表（数据源 epg.cdn.loc.cc）。

## 三、手动填地址（换配置 / 别的客户端用）

客户端 **设置 → 配置地址**（弹窗里有两个输入框：**点播** / **直播**）→

- 点播框粘贴：
  ```
  https://ghfast.top/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/zhizi_core.json?v=20261212
  ```
- 直播框粘贴：
  ```
  https://ghfast.top/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/live.txt?v=20261212
  ```
- 点 **确定** → 回首页即生效。

备用线路（主地址打不开/被限流时换这套，两个框都换成 jsdelivr）：

```
点播 https://cdn.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.2/zhizi_core.json?v=20261212
直播 https://cdn.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.2/live.txt?v=20261212
```

说明：国内网络必须用 ghfast.top 镜像，直连 raw.githubusercontent.com 在国内会超时；cdn.jsdelivr.net 对 .jar 扩展名会 403，所以仓库里 jar 另存了一份 spider.bin 走 jsdelivr。

## 四、里面到底有什么（实测数据）

- **点播 85 个站源**：15 个直连采集站（苹果 CMS 接口，逐个拉过播放列表验证存活）+ 70 个 spider/js 站源。
  直连站源包括：非凡、百度、巨量、360、155zy、糯米、模库、兔子、达达、11bat、fatherapi 等。
- **直播 108 个频道 / 333 条线路**：央视频道 17 频道（85 条线路）、卫视频道 35 频道（171 条）、地方频道 56 频道（77 条）。
  每个频道 1–7 条线路，客户端「源1/源2/源3」可手动换源，超时会自动跳下一条。
- 所有直播线路都做过 **master → variant → 首个分片** 全链路校验（可播 336/351），并剔除不可达主机，剩余线路的媒体主机在模拟器网络实测可达（85/87）。

## 五、实测取证

- 模拟器（LDPlayer9）安装预置版 → 首页自动加载配置 → 出海报墙。
- 直播页实测逐台切换成功，`epgTagName` 日志依次为 CCTV1→CCTV2→…→CCTV8，每台都真实 `setDataSource` 到本清单里的线路，画面非黑屏。
- 菜单面板里能看到「源1/源2/源3」，说明同一频道多线路被正确解析。

## 六、长期使用与维护

- 所有内容都在公开仓库 `henjinniu-taurus/tvbox-zhizi`：`main` 分支是最新版，`v1.2` 是当前稳定版快照（jsdelivr 走 tag，永久缓存不漂移）。
- 想更新：客户端里 **设置 → 配置地址 → 重新粘一次 → 确定**（地址末尾的 `?v=20261212` 就是防缓存参数，仓库更新后把它改成新的日期即可强制刷新）。
- 直播流是公开 IPTV 源，个别线路会随时间失效；任一线播不出时用菜单里的「源2/源3」或「超时换源」即可。
- 离线备份：本目录里的 `live.txt` / `live.m3u` / `zhizi_core.json` 就是同一份内容，可放到电脑或 NAS 上用 http 服务提供（**必须是 http:// 网址**，直接填手机本地路径客户端会当成域名解析失败）。

## 七、常见问题

- **首页没内容**：设置里确认点播地址填对 → 确定 → 换站点重试；或网络里把 `ghfast.top` 拦了，换 jsdelivr 那套地址。
- **直播黑屏**：多半是当前线路临时失效 → 菜单换源；或该台本来就没有可用线路。
- **直播列表打不开**：直播框地址要填 `live.txt`（FongMi 文本格式），别填 `live.m3u`（m3u 格式客户端也能读，但频道分组显示不如 txt）。
- **想换更多站源**：仓库 `zhizi_core.json` 里 `sites` 数组照格式加即可，JSON 结构在 `zhizi_core.json` 中自带注释性字段名。
