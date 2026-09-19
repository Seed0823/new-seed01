# frontend-lab · 前端练习作品集

两个**从零手写**的前端小项目，用来练原生 HTML / CSS / JavaScript 的基本功。
没有框架、没有构建步骤、没有第三方库——每个页面都是单个 HTML 文件，双击就能跑。

**在线访问：<https://seed0823.github.io/frontend-lab/>**

---

## 作品

| 作品 | 在线体验 | 源码 | 做了什么 |
|------|----------|------|----------|
| 贪吃蛇 | [打开](https://seed0823.github.io/frontend-lab/snake-game.html) | [`snake-game.html`](snake-game.html) | Canvas 逐帧渲染、键盘 + 触摸滑动双端操控、吃食物加速、最高分本地保存 |
| 大学英语四级练习 | [打开](https://seed0823.github.io/frontend-lab/cet4-practice.html) | [`cet4-practice.html`](cet4-practice.html) | 36 道题按「练习组 × 题型」筛选、即时判题与中文解析、作答进度统计 |

入口页：[`index.html`](index.html)

---

## 目录结构

```
frontend-lab/
├── index.html              作品导航首页
├── snake-game.html         贪吃蛇（Canvas）
├── cet4-practice.html      英语四级练习（原生 DOM）
├── README.md
└── .nojekyll               跳过 Jekyll 处理
```

---

## 值得一提的实现细节

### 贪吃蛇

- **方向输入用队列，而不是直接覆盖**。键盘按得快时（例如「上 → 左」），如果只保存一个待转向方向，
  第二次按键会把第一次覆盖掉；改用长度上限 2 的队列后，连续两次转向都能按顺序生效，
  同时仍拦住掉头（与已排队方向相反时丢弃）。
- **两端操作统一到一个入口**。键盘、屏幕方向键、棋盘滑动都调用同一个 `pushDirection(x, y)`，
  转向合法性只在一个地方判断，不会出现「键盘能拦住掉头、触摸拦不住」这类不一致。
- **滑动手势用起止点位移判定**。`touchstart` 记起点、`touchend` 算位移，取横纵位移较大的一轴作为方向；
  位移小于 18px 视为误触。棋盘上 `touch-action: none` + 非 passive 的 `touchmove` 阻止页面跟着滑动。
- **切到后台自动暂停**。监听 `visibilitychange`，页面隐藏时暂停计时器——否则后台标签页的定时器被浏览器降频，
  回来时蛇已经撞墙了。
- Canvas 用 `max-width: 100%; height: auto` 缩放，内部坐标仍是固定的 400×400 网格，
  所以小屏手机上棋盘能完整显示，而逻辑代码一行都不用改。

### 英语四级练习

- **数据与渲染分离**。题目是一个 `questions` 数组，渲染逻辑只认字段，加题只需往数组里追加对象。
- **两级筛选**：练习组（A/B/C）× 题型（听力 / 阅读 / 词汇语法 / 写作翻译），两个条件都在 `filterQuestions()` 里做。
- **进度按实际作答数统计**。用 `Set` 记录已作答的题目 id，切换筛选后回来进度仍然正确，
  而不是简单地按「当前第几题」估算。
- 未选答案时在页面内提示，不用 `alert()` 打断操作。

---

## 本地运行

不需要任何环境：

```bash
git clone https://github.com/Seed0823/frontend-lab.git
cd frontend-lab
# 直接双击 index.html，或起个静态服务器
python -m http.server 8000
```

---

## 说明

- 两个页面均为**个人练习作品**，用于熟悉原生 DOM 操作、Canvas 绘图与响应式布局。
- **英语练习页的 36 道题目全部是自编的示例题，不是官方真题**，也不属于任何地区卷，请勿据此备考。
- 页面无任何外部请求（不加载 CDN、字体或统计脚本），断网也能完整使用。
