# AI 跨模型代码与方案审查｜Multi-Model Code & Design Review

An agent skill for cross-provider review. Design and research run in parallel. A third reviewer suggests simplifications after reading both reports. The lead agent decides what to adopt.

方案已经能做，还有更好的办法吗？`cross-review` 让其他模型改进设计、查找真实案例，再审视原稿和新建议中哪些工作可以省掉。主 Agent 读完三份原文后统一裁决。

## 什么时候值得多看一眼

- **方案准备定稿**：“定稿前 cross-review 这个技术方案。”对照最初想解决的问题，看有没有漏掉关键场景，哪些选择会影响后面的实现。
- **重要修改已经完成**：“用全新子代理做一次实施后对账。”把原始需求、最终确认方案及后续改口、完整 diff、交付物和验证结果交出去，看哪些承诺没兑现、哪些声明没有证据。
- **越做越复杂**：“给我一个跨厂商第二意见，尤其看看有没有不必要的复杂度。”专门找重复规则、过度防御和后续要一直养着的东西，看看哪些可以删。
- **想确认有没有更成熟的办法**：“这个方案帮我做三路审查，留意别人已经怎么解决。”查同类问题的成熟设计，把会改变当前选择的参考带回来。

## 核心流程

```text
用户需求及改口、此前计划、方案全文、约束与验收标准
    ├─ ① 优化方案    改进设计，解决实施障碍
    └─ ② 前沿调研    联网核实外部事实，比较成熟做法和近期进展
                ↓ 共同材料 + ①②完整原文
       ③ 精简建议    哪些工作可以省，代价是什么
                ↓ 共同材料 + ①②③完整原文
       主 Agent 统一裁决 → 用户确认 → 实施 → 独立验收
```

①②并行，完成后工具自动把材料交给③。③只提建议，主 Agent 可以直接读取每一路的原始意见。三路都只读，按角色分别提问即可。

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

本仓提供会审协议。自动传递原文和联网调研需要所在平台提供相应工具，安装后在本机适配层配置调用入口。

## 真实案例：六轮审查改掉作者自己的两个错误结论

我们的委派治理方案从 v1 到 v6 被跨审改了五轮，另一家公司的模型抓出作者自己写进去的两个错误结论——「委派本身净省」和「公开仓为唯一源」，前者三路审查同时指出，后者差一步留下孤立 gitlink。[审查稿与最终规则](https://github.com/ruodou233/agent-orchestration/blob/main/research/2026-09-delegation-study.md)

## 反馈

发现问题或有改进方案，欢迎在本仓提交 issue 或 PR。
