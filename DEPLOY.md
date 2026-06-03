# 🚀 云贵15日自驾H5页面 - 部署指南

## 当前状态

- ✅ H5 页面已完成，使用 **高德地图 JS API v2.0** 
- ✅ API Key `a3a8ea6641a672b12a8a47e0b1bd187e` 已开通 Web端(JS API) 服务
- ✅ 本地可访问: `http://localhost:8888/云贵15日自驾地图_H5.html`
- ✅ Git 仓库已初始化，代码已提交

## 公网部署方案

### 方案一：Gitee Pages（推荐，国内访问最快）

1. 在 [gitee.com](https://gitee.com) 创建账号并新建仓库（如 `yungui-15day-trip`）
2. 推送代码：
```bash
cd /Users/heweizhang/Documents/vibecoding
git remote add gitee https://gitee.com/你的用户名/yungui-15day-trip.git
git push gitee main
```
3. 在仓库 Settings → Gitee Pages 中开启服务
4. 部署目录选择默认分支，访问地址如 `https://你的用户名.gitee.io/yungui-15day-trip/`

### 方案二：GitHub Pages

```bash
git remote add origin https://github.com/你的用户名/yungui-15day-trip.git
git push origin main
```
然后在 Settings → Pages 中开启。

### 方案三：任意静态托管

`index.html` 文件已准备好（与 H5 文件内容一致），可直接上传到任何静态托管服务（Netlify/Vercel/OSS/COS 等）。

## 高德 App 专属地图

由于高德 MCP 个人地图 API 不可用，已通过以下方式实现：

1. **每日导航链接**：每张行程卡片都有「Amap 导航」按钮，点击直接跳转高德 App
2. **完整路线按钮**：底部悬浮按钮「在 Amap 中查看完整路线」，一键打开全路线
3. **独立地点导航**：点击地图上的标记点，弹窗中有「导航到此」链接
4. **在 Amap App 中**：打开任一导航链接后，可在高德 App 中「收藏路线」，形成专属地图

## 页面功能

- 🗺️ 高德地图 JS API v2.0（失败时自动降级到 Leaflet）
- 📍 17 个地标点（编号标记 + 弹窗详情）
- 🟠 去程路线（橙色）+ 🔵 返程路线（蓝色）
- 📋 15 天行程卡片（响应式网格布局）
- 🎯 点击卡片/日期快速定位到对应路线段
- 🧭 每段行程一键跳转高德 App 导航
- 📤 分享按钮（Web Share API / 复制链接）
