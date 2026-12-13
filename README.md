# tvbox-zhizi · 智子TV 免费看电视配置（v1.5）

- **点播配置**：`zhizi_core.json`（95 个站源，其中 22 个直连采集站已测活）
- **直播配置**：`live.txt`（119 个频道 / 349 条线路，分 央视频道 / 卫视频道 / 地方频道）
- **spider**（配置里引用）：`jar/spider.jar`（jsdelivr 请用 `jar/spider.bin`，jsdelivr 拦 .jar）

## 直接可用的地址

| 用途 | 地址 |
|---|---|
| 点播（主） | https://ghfast.top/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/zhizi_core_v13.json?v=20261213 |
| 直播（主） | https://ghfast.top/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/live_v13.txt?v=20261213 |
| 点播（备用） | https://cdn.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.5/zhizi_core.json?v=20261213 |
| 直播（备用） | https://cdn.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.5/live.txt?v=20261213 |

其它可用镜像：`fastly.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.5/…`、`gh-proxy.com/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/…`。
国内网络不要直连 raw.githubusercontent.com（会超时）。

> 注意：ghfast.top 会按**路径**缓存，同名文件更新后可能仍返回旧内容 —— 更新配置请换新文件名或改 tag。

## 客户端

TVBoxOSC（j4Uq/TVBoxOSC release 20261111-1518）(`TVBoxOSC_智子版_开箱即用.apk`）已把上面两个地址写死在程序里，装完直接用。

## 目录

- `zhizi_core.json` / `zhizi_core_v13.json` — 点播配置（95 站）
- `zhizi_core_jsd.json` — 备用配置（lives 指向 jsdelivr）
- `live.txt` — 直播清单（FongMi 文本格式，客户端分组显示更好）
- `live_v13.txt` / `live_v14.txt` — 同内容的冻结文件名版本（避免镜像缓存）
- `live.m3u` — m3u 格式直播清单
- `使用说明.md` / `配置地址.txt` — 完整说明与可复制地址
