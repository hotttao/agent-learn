## 基本信息

agent-platform 是一个云上 agent 平台，提供了很多云上 agent 实现的抽象和基础功能。非常值得我们参考。

1. 仓库地址：git clone git@github.com:neutree-ai/agent-platform.git
2. 代码目录：/home/tao/code/github/agent-platform

基于 agent-platform 提供的平台能力和 sdk 我们可以快速实现一个 agent。[reviewdeck](/home/tao/code/github/reviewdeck) 就一个基于 agent-platform 实现的一个agent。

我自己开发的 [media_agent](/home/tao/code/github/media_agent) 就是参考的 agent-platform 实现的。当时还是 agent-plaform 老版本。还有没有提供如此标准话的抽象和 sdk。

## 目标
我的目标是在深入理解 agent-platform 基础上，完成 media-agent 的设计与实现。我会让你整理一些关于 agent-platform 实现的 wiki，帮助我理解它的实现。

## wiki 如何整理
你需要按照如下的思路去整理 wiki：
1. 先梳理核心抽象
2. 在核心抽象的基础上，梳理数据模型，展示核心抽象对应的表结构，表之间的链接关系（外键）以及每个字段的含义
3. 梳理类似 domain-modeling 里描述的 workflow 流程，描述核心实现流程
4. 以示例结合 workflow 讲解具体实现
5. 对于有持久化存储参与的流程，需要描述清楚，持久化存储对应的目录结构。

agent-platform 实现比较复杂，所以使用 html 作为 wiki 的表达形式。

### 数据模型如何展示

数据模型的展示应该是交互式的，先有一个类似画布里的流程图，能清晰的看出，表以及表之间的通过什么主键关联。点击具体的表右侧在展示每个表具体的字段。

[media_agent/exaplain](/Users/apple/Code/github/media_agent/explain 这个是我之前整理的) 是我很早之前整理的关于 agent-platform 的实现。但是当时对应的代码是很老的，但是里面里面关于数据库表的展示形式是符合我的要求的。但是我不需要这种独立的，我需要的是结合每一章节领域相关的表即可。