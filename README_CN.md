# 元知识翻译器 (`meta-knowledge-translator`)

[English](./README.md) | [中文文档](./README_CN.md)

**不懂专业术语，也能让 AI 用专业方法解决问题。**

`meta-knowledge-translator` 是一个通用的 Agent Skill。在执行复杂或跨领域任务前，它会自动充当你的“隐形领域专家”：**先将你的大白话痛点抽象并映射成 1–2 个高信息密度的专业概念（元知识密钥）**，再以该专业框架为硬约束，**默认在同一轮内**直接交付专业级成果。

---

## 为什么要做这个 Skill？

用好 AI 的最大障碍往往不是模型不够聪明，而是**“自然表达”的信息密度太低**。知道一个专业名词，相当于瞬间解锁 AI 脑子里一整套成熟的行业方法论：

| 你的大白话需求 | 没有 Skill 时（通用均值输出） | 启用 `meta-knowledge-translator` 后（唤醒专业密钥） |
| :--- | :--- | :--- |
| *“帮我用 AI 做一套 PPT，总是看着花哨但没重点”* | 堆砌一堆模板和散乱的文字，逻辑东一榔头西一棒槌。 | 自动调用 **金字塔原理 (Pyramid Principle)**：先给核心结论，再按逻辑层级分组递进，每页只讲清一个核心论点。 |
| *“我有历史球队数据，想预测这次世界杯谁能赢”* | 要么直接拒绝预测，要么凭感觉拍脑袋给个大概胜率。 | 自动调用 **蒙特卡洛模拟 (Monte Carlo Simulation)**：设定球队实力与随机变量，模拟上万次比赛跑出客观的概率分布。 |
| *“用 AI 生成产品宣传片，动作看着总是很生硬不耐看”* | 画面按部就班切换，缺乏节奏感和细腻的动态细节。 | 自动调用 **迪士尼动画 12 原则 (12 Principles of Animation)**：引入预备动作、缓入缓出、挤压拉伸等法则，质感瞬间提升。 |
| *“用 AI 写个 HTML 网页或产品 Demo，功能全堆在界面上太复杂了”* | 把所有按钮、设置和新手提示一股脑平铺出来，老手嫌烦、新手也懵。 | 自动调用 **渐进式披露 (Progressive Disclosure)**：首屏只留高频核心操作，低频与高级选项折叠进二级菜单按需唤起，让界面干净专注。 |
| *“让 AI 一次生成 4 个以上的 IP 人物，结果长得全一样”* | 换了衣服颜色但脸型、站姿和气质高度趋同。 | 自动调用 **迪士尼角色剪影原则 (Silhouette Principle)**：强制拉开高矮胖瘦、轮廓特征与标志性符号，涂黑成剪影也能一眼认出谁是谁。 |

> **完全不限领域**：这些案例只是推理示范。无论是交互设计、财务投资、概率预测、商业谈判、供应链排产还是科研实验，只要该领域有成熟方法论，它都能奏效。

---

## 真实效果对比（Before vs. After）

**测试提问：** *“我想做一个团队内部工具，但新手老是不会用，老手又嫌界面太啰嗦，怎么设计？”*

- **没有 Skill 时**：*“你可以加一个侧边栏导航、写一份新手帮助文档、在每个按钮旁边加 Tooltip 提示、再做一个常见问题页面……”*（泛泛而谈，越改越臃肿）。
- **启用 Skill 后**：
  > 本次采用交互设计中的 **渐进式披露（Progressive Disclosure）** 与 **希克定律（Hick's Law）** 来重构：
  > 1. **主画布零干扰**：首屏仅保留 3 个最高频动作，其余高级参数折叠进二级面板；
  > 2. **错误即时外显**：格式校验等阻断性提示不在平时铺满屏幕，仅在触发瞬间内联弹出……

---

## 核心特性

1. **默认同轮直接交付**：拒绝“先讲一堂 10 分钟理论课”。内部快速完成诊断与筛选，只精简点出最关键的 1–2 个专业概念并直接产出方案（仅在缺失关键信息会实质性改变方案时才简短追问）。
2. **智能防误触**：闲聊、常规翻译、简单改写润色，以及你明确说*“随便弄个草稿 / 简单写一下”*时**不会触发**，不打扰日常轻量对话。
3. **降低返工成本**：未触发时仅加载简短元数据，几乎无额外开销；触发后靠第一轮精准定调，有效减少反复返工拉扯。
4. **严禁生搬硬套**：找不到真正匹配的理论时不硬凑热词，并明确区分成熟理论、经验法则与待验证假设。

---

## 1 分钟安装使用

兼容所有支持 `SKILL.md` 规范的 AI Agent（**Antigravity**、**Claude Code**、**Codex**、**Cursor** 等）：

```bash
git clone https://github.com/yuanxin060716-bit/meta-knowledge-translator.git
```

### Antigravity
```powershell
# Windows PowerShell（全局生效）
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse .\meta-knowledge-translator "$env:USERPROFILE\.gemini\config\skills\"
```
```bash
# macOS / Linux（全局生效）
mkdir -p ~/.gemini/config/skills && cp -r meta-knowledge-translator ~/.gemini/config/skills/
```

### Claude Code
```bash
mkdir -p ~/.claude/skills && cp -r meta-knowledge-translator ~/.claude/skills/
```

### Codex
```bash
mkdir -p ~/.agents/skills && cp -r meta-knowledge-translator ~/.agents/skills/
```

### 安装后立即测试
安装完成后，你可以直接发一句大白话测试效果：
> *“对方在商业谈判里把价格咬得很死，我怎么才能既不谈崩又争取到更好的条件？”*

---

## 仓库结构

```text
meta-knowledge-translator/
├── SKILL.md                        # 核心指令与触发边界
├── references/
│   └── domain-examples.md          # 跨领域映射推理示范（Few-Shot）
├── README.md                       # 英文文档
├── README_CN.md                    # 中文文档
└── LICENSE                         # MIT 开源协议
```

---

## 如果这个 Skill 对你有帮助

欢迎点一个 **Star ⭐** 支持一下，也欢迎通过 Issue 或 PR 分享你在不同领域解锁出的惊艳“专业密钥”！

## 灵感来源与致谢

本项目的核心理念（用高密度的“元知识关键词”解锁 AI 专业能力）灵感源自小红书博主 **@大师的AI小灶** 的分享，在此基础上进一步抽象并工程化为通用的跨领域 Agent Skill。

## License

[MIT](./LICENSE)
