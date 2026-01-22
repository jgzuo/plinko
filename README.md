# 🎰 Plinko Game - 幸运弹球

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas-000000?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**A classic Plinko game recreation with smooth physics and elegant design**

经典弹球游戏复刻，流畅物理引擎与精美设计

[在线体验](https://jgzuo.github.io/plinko/) · [关于](#关于) · [报告问题](../../issues)

</div>

---

## 语言 / Language

[🇨🇳 中文](#中文) | [🇬🇧 English](#english)

---

## 中文

### ✨ 特性

- **🎮 经典玩法**：完美复刻经典Plinko弹球游戏
- **⚡ 流畅物理**：真实的重力与碰撞效果
- **🎨 精美设计**：淡雅配色与优雅动画
- **🎵 完整音效**：碰撞、获胜、失败音效
- **🎯 三种难度**：8/12/16行钉子，风险可选
- **📊 完整统计**：余额、总投注、总赢得实时显示
- **🔄 自动模式**：支持自动连续投球
- **💾 历史记录**：显示最近20次游戏结果
- **📱 响应式**：支持桌面和移动设备

### 🎮 游戏操作

| 操作 | 说明 |
|------|------|
| 调整下注 | 输入框中输入下注金额 |
| 选择难度 | 下拉菜单选择8/12/16行 |
| 投球 | 点击"投球"按钮 |
| 自动模式 | 点击"自动"按钮开启/关闭 |

### 🎯 游戏机制

- **钉子板系统**：球从顶部落下，在钉子间随机弹跳
- **物理模拟**：真实重力和碰撞检测
- **倍数槽**：底部不同槽位有不同倍数（0.5x - 25x）
- **概率分布**：中心槽位倍数低，边缘槽位倍数高
- **风险等级**：
  - 低风险（8行）：更多确定性，倍数范围小
  - 中风险（12行）：平衡选择
  - 高风险（16行）：更大波动，倍数范围大

### 🚀 快速开始

#### 在线体验
访问 [GitHub Pages](https://jgzuo.github.io/plinko/) 即可立即游玩。

#### 本地运行
```bash
# 克隆仓库
git clone https://github.com/jgzuo/plinko.git

# 进入项目目录
cd plinko

# 用浏览器打开 index.html
```

### 🛠️ 技术栈

- **HTML5 Canvas** - 游戏渲染
- **Vanilla JavaScript** - 游戏逻辑
- **Web Audio API** - 音效系统
- **CSS3** - 界面样式和动画

### 🎨 技术亮点

#### 物理引擎
- 重力模拟：持续垂直加速度
- 碰撞检测：球与钉子的精确碰撞
- 弹性反射：真实弹跳效果
- 随机扰动：每层钉子随机左右偏转

#### 游戏机制
- 动态难度调整
- 实时余额管理
- 自动投注优化
- 历史记录追踪

### 📊 项目数据

| 项目 | 数值 |
|------|------|
| 代码行数 | 800+ |
| 文件数量 | 1个单文件 |
| 依赖项 | 0 |
| 游戏元素 | 钉子、球、倍数槽 |

### 📝 更新日志

- **v1.0.0** (2026-01-22)
  - 初始版本发布
  - 完整Plinko游戏实现
  - 物理引擎和音效系统
  - GitHub Pages部署

### 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

### 🙏 致谢

- 灵感来源于经典的Plinko游戏
- 使用纯Web技术实现，致敬经典

---

## English

### ✨ Features

- **🎮 Classic Gameplay**: Perfect recreation of the classic Plinko game
- **⚡ Smooth Physics**: Realistic gravity and collision effects
- **🎨 Elegant Design**: Pale colors and smooth animations
- **🎵 Complete Audio**: Bounce, win, and lose sound effects
- **🎯 Three Difficulty Levels**: 8/12/16 rows of pegs
- **📊 Complete Statistics**: Real-time balance, total bet, and total win
- **🔄 Auto-Play Mode**: Support for continuous ball dropping
- **💾 History Tracking**: Display last 20 game results
- **📱 Responsive Design**: Support for desktop and mobile devices

### 🎮 Controls

| Action | Description |
|--------|-------------|
| Adjust Bet | Enter bet amount in input box |
| Select Risk | Choose 8/12/16 rows from dropdown |
| Drop Ball | Click "Drop" button |
| Auto Mode | Click "Auto" button to toggle |

### 🎯 Game Mechanics

- **Peg Board System**: Ball drops from top, bounces randomly between pegs
- **Physics Simulation**: Real gravity and collision detection
- **Multiplier Slots**: Different slots at bottom have different multipliers (0.5x - 25x)
- **Probability Distribution**: Center slots have lower multipliers, edge slots have higher
- **Risk Levels**:
  - Low Risk (8 rows): More predictable, smaller multiplier range
  - Medium Risk (12 rows): Balanced choice
  - High Risk (16 rows): Higher volatility, larger multiplier range

### 🚀 Quick Start

#### Play Online
Visit [GitHub Pages](https://jgzuo.github.io/plinko/) to play instantly.

#### Run Locally
```bash
# Clone repository
git clone https://github.com/jgzuo/plinko.git

# Enter project directory
cd plinko

# Open index.html in browser
```

### 🛠️ Tech Stack

- **HTML5 Canvas** - Game rendering
- **Vanilla JavaScript** - Game logic
- **Web Audio API** - Sound effects
- **CSS3** - UI styling and animations

### 🎨 Technical Highlights

#### Physics Engine
- Gravity simulation: Continuous vertical acceleration
- Collision detection: Precise ball-peg collision
- Elastic bounce: Realistic bounce effect
- Random deflection: Random left-right deflection at each peg

#### Game Mechanics
- Dynamic difficulty adjustment
- Real-time balance management
- Auto-bet optimization
- History tracking

### 📊 Project Stats

| Item | Value |
|------|-------|
| Lines of Code | 800+ |
| Files | 1 single file |
| Dependencies | 0 |
| Game Elements | Pegs, balls, multiplier slots |

### 📝 Changelog

- **v1.0.0** (2026-01-22)
  - Initial release
  - Complete Plinko game implementation
  - Physics engine and audio system
  - GitHub Pages deployment

### 🤝 Contributing

Issues and Pull Requests are welcome!

### 📄 License

This project is licensed under the [MIT License](LICENSE).

### 🙏 Acknowledgments

- Inspired by the classic Plinko game
- Built with pure web technologies as a tribute to the classic

---

<div align="center">

**如果喜欢这个项目，请给一个 ⭐️ Star！**

**If you like this project, please give it a ⭐️ Star!**

Made with ❤️ by [jgzuo](https://github.com/jgzuo)

</div>
