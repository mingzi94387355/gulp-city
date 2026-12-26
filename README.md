# 咕噜吞吞吞 · GULP CITY

一款原创 Three.js 增量吞噬小游戏：带着小蛋怪在糖果城里吃掉比自己小的甜点、车辆、蛋糕和房子，经历 6 次进化，最后一口吞掉终点的城堡蛋糕。

**在线试玩（GitHub Pages）**：https://mingzi94387355.github.io/gulp-city/  
**自动演示**：https://mingzi94387355.github.io/gulp-city/?demo=1

## 怎么玩

- 按住拖动、点按地面，或用 `WASD` / 方向键带路；松开后目标仍会保留。
- 碰到比自己小的道具会自动张嘴吞掉；比自己大的道具会挡住去路。
- 每吃一口都会积累进化值，共 7 个形态：小不点 → 贪吃鬼 → 大胃王 → 街头霸王 → 吞吞怪兽 → 城市噩梦 → 完全体。
- 吃满 245 进化值成为「完全体」后，终点的城堡蛋糕就可以吃；吞掉它触发通关结算，可立即重开。
- 连吞 2.2 秒内继续吃可以累积连击；自动演示点击画面即可接管。

## 角色形象

本次更新把粉色小蛋怪换成了更圆润的蛋形身体、带双高光的大眼睛、短手短脚和醒目的桃色腮红；吞吞嘴收小并改成更圆润的开心嘴形，吃甜点或进化时仍会张大嘴、眨眼和弹跳。角色是原创程序化 Three.js 模型，没有使用官方素材或商标。

## 仓库内容

- `gh-pages` 分支：GitHub Pages 实际发布的分支，根目录就是 `index.html` 与 `assets/`，不需要 Jekyll 构建。
- `main` 分支的 `site/`：同一份静态站点的查阅副本，全部游戏逻辑、Three.js、样式与字体都在这里，不需要服务器或数据库。
- `site/licenses/SmileySans-OFL.txt`：界面字体（得意黑 Smiley Sans）的 SIL OFL 许可证。

> 部署方式：推送到 `gh-pages` 分支后，GitHub Pages 会自动发布根目录内容。更新游戏时替换 `gh-pages` 根目录的静态文件并推送；如果 Pages 未自动发布，可在 **Settings → Pages → Build and deployment → Source** 选择 **Deploy from a branch → gh-pages → /(root) → Save**。

## 本地预览

在仓库根目录运行任意静态文件服务器，例如：

```bash
cd site
python -m http.server 8080
# 打开 http://localhost:8080/
```

参数：`?demo=1` 自动演示；`?capture=1` 隐藏顶部品牌条 / 提示条，便于录屏；`?debug=1` 供自动测试使用。

## 说明

角色、场景、音效、文案均为原创程序化内容，没有使用官方美术素材或商标标识，也不是官方产品。页面没有后端、账号或统计埋点。
