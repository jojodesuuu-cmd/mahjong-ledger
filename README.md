# 麻将账本

记录每场麻将输赢的小应用：每天记一笔，自动汇总每月、每年和累计收入。

![icon](icons/icon-192.png)

## 功能

- 记录日期、时间、赢/输、金额和备注
- 顶部大数字显示当月净赢/净输，可切换任意月份
- 显示本年合计和累计合计
- 12 个月总览，点击月份直接跳转
- 单条删除
- 数据保存在浏览器本地（localStorage）
- 支持导出 / 导入 JSON 备份
- PWA：可安装到主屏幕，离线可用

## 本地使用

直接双击 `index.html` 即可。

## 部署到 GitHub Pages（推荐，可装到 iPhone 主屏）

1. 在 GitHub 新建一个空仓库（不要勾选 README）。
2. 在本目录执行：

   ```bash
   git remote add origin https://github.com/<用户名>/<仓库名>.git
   git push -u origin main
   ```

3. 打开仓库的 **Settings → Pages**，Source 选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存。
4. 等一两分钟后访问 `https://<用户名>.github.io/<仓库名>/`。
5. iPhone / iPad 用 Safari 打开该地址 → 分享 → **添加到主屏幕**。

## 技术栈

纯 HTML / CSS / JavaScript，单文件应用，无任何依赖和构建步骤。
