# 今天吃桃 🍑

一个轻量的中文饮食记录 PWA，面向 iPhone 主屏幕使用。

## 当前包含
- 今日 / 周 / 月支出统计
- 本机手动记账、删除记录、CSV 导出
- 预算、辣度、忌口设置
- 从相册更换头像
- iPhone 添加到主屏幕说明
- Service Worker 离线缓存基础

## 重要边界
- 目前没有淘宝闪购个人订单读取接口，因此账单需手动录入。
- 店铺名称来自用户提供的常点名单；未接入实时菜单、菜品价格、规格、库存或优惠。
- 顶部入口使用此前用户实测可打开淘宝闪购店铺首页的分享链接。短链可能变化或失效。
- 当前未配置服务端推送，因此不能保证工作日 11:50 在 iPhone 锁屏状态下系统弹出提醒。
- 本机数据保存在浏览器 localStorage；换设备或清除浏览器数据不会自动同步。

## 部署
仓库包含 `.github/workflows/pages.yml`。推送到 `main` 后会尝试使用 GitHub Actions 部署到 GitHub Pages。

在 GitHub 仓库 Settings → Pages 中，将 Build and deployment 的 Source 设为 **GitHub Actions**（若尚未设置）。等待 Actions 中的 Deploy workflow 成功后，站点地址通常为：

`https://yguo41810-ship-it.github.io/jintian-chitao/`

首次部署可能需要几分钟。
