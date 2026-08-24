# atm

一个最小可运行的 ATM 前端演示页面。

## 这是什么

`index.html` 是一个单文件、零依赖的静态页面，用原生 HTML/CSS/JavaScript 模拟 ATM 的基本交互：

- 展示当前余额（初始 ¥1000.00）
- 存款、取款，以及 ¥100 / ¥500 / ¥1000 快捷金额按钮
- 输入校验：金额必须大于 0；取款金额必须是 100 的整数倍；取款不得超过余额
- 交易记录列表，显示每笔交易的类型、时间和金额

所有数据只存在于当前页面的内存中，没有后端，刷新页面即重置。

## 如何运行

直接用浏览器打开即可：

```bash
open index.html        # macOS
xdg-open index.html    # Linux
```

或者启动一个静态服务器，然后访问 http://localhost:8000 ：

```bash
python3 -m http.server 8000
```

## 项目结构

```
.
├── index.html   # 演示页面（HTML + CSS + JS 全部内联）
└── README.md
```
