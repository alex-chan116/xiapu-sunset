# 霞浦晚霞雷达

一个小型网页应用，用于实时查看霞浦的日落时间、晚霞可观赏指数、最佳观赏窗口，以及未来 7 天晚霞展望。

## 文件说明

- `index.html`：单文件版本，包含全部样式和脚本，可直接打开，也可部署到 GitHub Pages 或 Netlify。
- 数据来源：Open-Meteo 天气接口，页面每 5 分钟自动刷新一次。
- 天气接口不可用时，页面会自动降级为天文时间估算，仍然显示日落时间。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（Public 公开仓库即可，例如 `xiapu-wanxia`）。
2. 把 `index.html` 和 `README.md` 上传到仓库根目录。
3. 打开仓库的 `Settings > Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择 `main` 分支，目录选 `/ (root)`，点击 `Save`。
6. 等 1-2 分钟后，访问 `https://你的用户名.github.io/仓库名/` 即可。

## 修改方法

直接编辑 `index.html` 即可：样式在 `<style>` 标签内，逻辑在 `<script>` 标签内。修改后重新上传到 GitHub，GitHub Pages 会自动更新。

## 观赏提示

- 最佳观赏时间：日落前 20 分钟到日落后 45 分钟。
- 最容易出晚霞的天气：西边地平线附近云量约 30%-70%、无雨、能见度好。
- 指数为经验估算，出发前请以现场天空为准。
