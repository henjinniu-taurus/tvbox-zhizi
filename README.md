# 智子TV · TVBoxOSC 精选配置（v1.6 净化版）

> 面向中文用户：已剔除成人/色情站源，并对保留站点做分类白名单净化。

## 直接填入客户端（TVBoxOSC）的地址

**点播配置（主）**
```
https://ghfast.top/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/zhizi_core_v14.json?v=20261214
```

**点播配置（备用 jsDelivr）**
```
https://cdn.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.6/zhizi_core.json?v=20261214
```

**直播源（主）**
```
https://ghfast.top/https://raw.githubusercontent.com/henjinniu-taurus/tvbox-zhizi/main/live_v13.txt?v=20261213
```

**直播源（备用）**
```
https://cdn.jsdelivr.net/gh/henjinniu-taurus/tvbox-zhizi@v1.6/live.txt?v=20261214
```

## 内容规模（v1.6）
- 点播站源 **83 个**：13 个中文直连 CMS（实测可拉取）+ 70 个聚合 / 4K / 短剧 APP 源
- 直播 **119 个频道 / 349 条线路**（央视 20 / 卫视 35 / 地方 64），每台 2–3 条备线
- 直播清单已剔除成人频道名；点播已剔除 11 个成人站点，13 个中文 CMS 站启用分类白名单（屏蔽 伦理片 / 写真热舞 / 三级 / 两性课堂 等成人分类）

## v1.6 更新
1. 删除成人/色情站源 11 个（老色逼 / 155 / 滴滴 / 废柴 / 成人09 / 成人15 / 玉兔 / JK / 奥斯卡 / 森林 / 越南）
2. 13 个保留的中文 CMS 站加 ext.filters 白名单（cateId），成人分类不再出现在分类栏
3. 站源排序改为中文优先，首页默认源改为「热播 • APP」（内容最全）
4. 站点由 84 降为 83（CK 站仅剩「教程」分类，已移除）

## 使用注意
- ghfast.top 按路径缓存：配置更新后必须换文件名（zhizi_core_v14.json）或换 tag，否则拿到旧内容
- jsDelivr 会拦截 .jar，spider.jar 仍走 ghfast
- 不要直连 raw.githubusercontent.com（超时），一律用 ghfast / jsDelivr
- IPTV 直播线路会随运营商调整失效，线路失效时在客户端换源/换线
