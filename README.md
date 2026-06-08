# 🎮 坦克大战 (Tank Battle)

经典坦克大战网页版，使用纯 HTML/CSS/JavaScript 实现。

## 🎯 游戏特性

- 🕹️ 经典俯视角坦克对战
- 🧱 可破坏砖墙 & 不可破坏钢墙
- 🤖 AI 敌人坦克，会追踪玩家并开火
- 🎁 道具系统：加速、速射、护盾、生命
- 💥 粒子爆炸效果
- 📱 支持触屏操作
- 🎵 简单音效
- 🏆 多关卡，难度递增
- 📊 得分和击杀统计

## 🎮 操作方式

| 按键 | 功能 |
|------|------|
| `↑↓←→` / `WASD` | 移动坦克 |
| `空格` / `J` | 开火 |
| `P` | 暂停/继续 |

### 移动端
- 触摸滑动控制移动方向
- 自动开火

## 🚀 快速开始

直接在浏览器中打开 `index.html` 即可开始游戏。

或者使用任意 HTTP 服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

然后访问 `http://localhost:8000`

## 📁 文件结构

```
tank-battle/
├── index.html    # 游戏主文件（包含HTML/CSS/JS）
└── README.md     # 说明文档
```

## 🎮 游戏截图

![游戏画面](screenshot.png)

## 🛠️ 技术栈

- HTML5 Canvas
- CSS3
- 原生 JavaScript (ES6+)
- Web Audio API

## 📝 许可

MIT License
