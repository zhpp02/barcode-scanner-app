# 条码扫描器（PWA）

- 手机摄像头实时扫描条码/二维码
- 显示识别内容，支持复制
- 本地扫描历史（最多保留 100 条）
- 可手动输入条码
- PWA 可添加到手机主屏幕

## 使用方式
摄像头权限通常要求 HTTPS（或 localhost）。把文件部署到 HTTPS 静态站点（例如 GitHub Pages），使用 iPhone Safari 打开后点“开始扫描”，允许摄像头访问。ZXing 0.21.3 识别库已随应用提供，不依赖外部 CDN；首次打开应用后 Service Worker 会缓存页面及识别库，之后可离线加载（摄像头扫描仍需设备权限）。ZXing 使用 Apache-2.0 许可证，见 `vendor/ZXING-LICENSE.txt`。

## iPhone 安装
Safari 打开部署地址 → 分享 → 添加到主屏幕。
