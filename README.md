# 推推大作战

双人卡通相扑擂台对战。把对手撞下悬浮擂台，三局两胜！

## 玩法

- 圆滚滚的角色互相冲撞，冲刺(Dash)时推力更大
- 被撞出擂台边缘即输掉本回合
- 先赢 3 回合的一方获得整场胜利

## 本地运行

```bash
npm install
npm start
# 浏览器打开 http://localhost:3001
```

## 三种模式

- **本地双人**：同一台电脑，P1 用 `WASD` 移动 / `空格` 冲刺，P2 用方向键移动 / `Enter` 冲刺
- **人机练习**：单人对战简单 AI
- **联机对战**：发链接给朋友，两边打开同一个网址即可对战
  - 快速匹配：自动配对陌生对手
  - 创建房间 / 加入房间：用房间号约朋友私人对战

## 部署到 Render(免费)

1. 上传 `server.js`、`index.html`、`package.json` 到 GitHub 仓库(不要传 `node_modules`)
2. 登录 https://render.com → **New → Web Service** → 选择仓库
3. Build Command: `npm install`；Start Command: `npm start`
4. 部署完成后把生成的网址发给朋友即可开打

## 架构

- `server.js`：WebSocket 中继服务器，只负责房间匹配和消息转发
- `index.html`：游戏本体，单文件包含全部渲染、物理与联机客户端逻辑
- 联机采用房主(host)权威模拟 + 访客(guest)发送按键输入的模式，房主每秒广播约 30 次游戏状态快照
