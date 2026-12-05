# Junhui915.github.io

个人静态小网站，已部署到 GitHub Pages：

- 线上地址：https://junhui915.github.io/
- 仓库地址：https://github.com/Junhui915/Junhui915.github.io

## 简介

本站由原生 HTML、CSS 和 JavaScript 编写，不依赖后端服务，也不需要构建工具。聊天配置、页面会话、待办和快捷链接等本地记录会保存在浏览器的 localStorage 中。

## 页面一览

| 文件 | 页面 | 说明 |
| --- | --- | --- |
| `index.html` | 主页 | 网站导航入口，集中链接各个功能页面。 |
| `space-defense.html` | 太空防御 | 太空飞船主题的防守小游戏。 |
| `chess.html` | 国际象棋 | 浏览器内运行的国际象棋页面。 |
| `plant-defense.html` | 植物防守 | 植物大战僵尸风格的防守小游戏。 |
| `ai-chat.html` | 聊天页面 | 聊天界面，保存聊天配置和历史会话。 |
| `start-page.html` | 起始页 | 搜索入口、快捷链接、待办和浏览历史等本地功能。 |
| `about.html` | 关于 | 站点版本、平台和基础说明信息。 |
| `404.html` | 错误页 | 访问不存在的页面时显示，提供返回主页入口。 |

## 本地查看

本站不需要安装依赖或打包。克隆仓库后，直接打开 `index.html` 即可浏览；如果页面需要本地静态服务器环境，可以在仓库目录运行：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 目录结构

```text
├── index.html              # 主页导航
├── space-defense.html       # 太空防御小游戏
├── chess.html              # 国际象棋
├── plant-defense.html       # 植物防守小游戏
├── ai-chat.html            # 聊天页面
├── start-page.html          # 搜索起始页
├── about.html               # 关于页面
├── 404.html                 # 页面不存在提示页
├── favicon.svg              # 站点图标
└── README.md               # 项目说明
```

## 本地数据说明

- localStorage 数据只保存在当前浏览器中，不会自动同步到其他设备。
- 清除浏览器站点数据后，本地保存的配置、会话、待办和快捷链接可能会丢失。
