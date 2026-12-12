# AI 跨模型代码与方案审查｜Multi-Model Code & Design Review

An agent skill for independent code and design reviews across AI providers, checking correctness, complexity, and better approaches.

AI 的活总差一点，总要你擦屁股，总打丑补丁？这个 skill 让另一家 AI 在方案定稿前挑刺、干完后再查一遍，找遗漏、删不必要的复杂度、看看有没有更好的做法，让 AI 自己把活干完整，不用你一直兜底。

## 什么时候值得多看一眼

- **方案准备定稿**：“定稿前 cross-review 这个技术方案。”对照最初想解决的问题，看有没有漏掉关键场景，哪些选择会影响后面的实现。
- **重要修改已经完成**：“用全新子代理做一次实施后对账。”把最终改动和验证结果交出去，看哪些承诺没兑现、哪些声明没有证据。
- **越做越复杂**：“给我一个跨厂商第二意见，尤其看看有没有不必要的复杂度。”专门找重复规则、过度防御和后续要一直养着的东西，看看哪些可以删。
- **想确认有没有更成熟的办法**：“这个方案帮我做三路审查，留意别人已经怎么解决。”查同类问题的成熟设计，把会改变当前选择的参考带回来。

## 核心流程

```text
原始需求 + 待审原文
        │
        ├─ 可行性（Issues）：卡点、不划算的成本、事实不符、偏离原始目标
        ├─ Simplification：过度设计、过度防御、多余的状态
        └─ 更好做法（Research）：同类问题的成熟设计、更合适的架构
        │
        └─ 主 Agent 逐条裁决 → 实施 → 全新子代理对账 → 最终交付
```

三路共享同一份原始材料，但角色合同不同，不要求每一路重复回答同一组通用问题。审查方只读，不修改工作区，也不替主 Agent 决策。

完整、可移植的运行合同见 [`SKILL.md`](SKILL.md)。公开仓是该合同的唯一维护源；具体机器上的 CLI 路径、权限和调用包装应放在本地适配层，不复制或改写核心协议。

## 安装

Claude Code：

```bash
git clone https://github.com/ruodou233/cross-review.git ~/.claude/skills/cross-review
```

Codex：

```bash
git clone https://github.com/ruodou233/cross-review.git ~/.agents/skills/cross-review
```

其他支持 `SKILL.md` 的平台：把本仓放入对应的 skills 目录。

首次使用与写入权限规则见 [`SKILL.md`](SKILL.md)。

## 真实案例：六轮审查改掉作者自己的两个错误结论

我们的委派治理方案从 v1 到 v6 被跨审改了五轮，另一家公司的模型抓出作者自己写进去的两个错误结论——「委派本身净省」和「公开仓为唯一源」，前者三路审查同时指出，后者差一步留下孤立 gitlink。[审查稿与最终规则](https://github.com/ruodou233/agent-orchestration/blob/main/research/2026-09-delegation-study.md)

## 反馈

发现问题或有改进方案，欢迎在本仓提交 issue 或 PR。
