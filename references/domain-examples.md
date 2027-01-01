# Cross-Domain Meta-Knowledge Examples

> **Note**: These are **few-shot pattern demonstrations** showing *how* to translate plain-language pain points into high-density professional concepts ("keys"). They are **not** a closed list or domain limit—apply the exact same abstraction-and-mapping logic to **any** unfamiliar field (e.g., finance, law, supply chain, engineering, pedagogy, negotiation, or research).

| Plain-Language Pain Point | Target Domain | Professional Key(s) | Core Actionable Constraint & Boundary |
| :--- | :--- | :--- | :--- |
| "工作台功能全摆出来太复杂，新手能看懂但老手觉得烦" | 交互设计 (UX) | **渐进式披露 (Progressive Disclosure)** / **希克定律 (Hick's Law)** | 主界面仅保留高频核心操作，低频设置与高级选项折叠至二级菜单；**注意**：影响当前操作的实时报错（如格式不支持）应直接可见，不可隐藏。 |
| "收集了三四十条爆款规则写成提示词，但生成效果不稳定" | 实验设计 / 优化 | **消融实验 (Ablation Study)** | 每次仅剔除一条规则进行对照生成与真实数据验证，保留真正带来正向增益的精简规则集，而非盲目叠加规则。 |
| "有历史数据，想让 AI 预测比赛胜率或复杂不确定事件" | 概率统计 / 仿真 | **蒙特卡洛模拟 (Monte Carlo Simulation)** | 明确基础条件与随机变量假设，通过大规模重复模拟输出概率分布；**边界**：预测上限受限于模型假设、数据质量与历史回测校准，而非模拟次数本身。 |
| "AI 做的 PPT / 长文章看起来华丽，但逻辑散乱没重点" | 商业沟通 / 写作 | **金字塔原理 (Pyramid Principle)** / **SCQA 框架** | 结论先行、以上统下、归类分组、逻辑递进；每页/每段只服务一个核心论点。 |
| "网页/图文排版太碎，用户扫一眼抓不住核心信息" | 视觉设计 / 眼动 | **F型视觉浏览模型 (F-Pattern)** / **视觉层级 (Visual Hierarchy)** | 网页或长文阅读中将核心标题与关键信息放在最上方和最左侧；若是**视频分镜**，则改用**视觉锚点、三分法与动态视线引导**。 |
| "AI 连续生成多个角色时，长得和性格都高度趋同" | 动画 / 叙事设计 | **剪影原则 (Silhouette Principle)** + **角色动机与语言差异化** | 外观上拉开高矮胖瘦与轮廓剪影（涂黑仍可辨识）；性格与台词上区分核心动机、行为弧光与说话习惯，避免只改皮囊不改灵魂。 |
| "产品宣传片/动效看起来生硬、不够细腻耐看" | 动画设计 | **迪士尼动画12原则 (12 Principles of Animation)** | 引入挤压与拉伸、预备动作、缓入缓出（Ease In/Out）与跟随动作，打破线性生硬感。 |
| "想把游戏里的成就感用到学生持续学习上，但不想只是加积分" | 游戏化设计 × 教育心理学 | **自我决定理论 (Self-Determination Theory)** + **心流理论 (Flow)** | 避免单纯的外部积分/排行榜（易产生刷分倦怠），围绕**自主感、胜任感、归属感**设计阶梯式挑战与即时正向反馈，让难度与当前能力匹配。 |
