## 基本信息

agent-platform 是一个云上 agent 平台，提供了很多云上 agent 实现的抽象和基础功能。非常值得我们参考。

1. 仓库地址：git clone git@github.com:neutree-ai/agent-platform.git
2. 代码目录：/home/tao/code/github/agent-platform

基于 agent-platform 提供的平台能力和 sdk 我们可以快速实现一个 agent。[reviewdeck](/home/tao/code/github/reviewdeck) 就一个基于 agent-platform 实现的一个agent。

我自己开发的 [media_agent](/home/tao/code/github/media_agent) 就是参考的 agent-platform 实现的。当时还是 agent-plaform 老版本。还有没有提供如此标准话的抽象和 sdk。

我现在需要你结合 reviewdeck 的实现，分析 agent-platform 提供的能力。后续我需要在 media_agent 内同样实现。来简化我现在实现的 media_workflow 和 media_crawler。分析内容包括不限于：
1. 如何实现 mcp 网关
2. 如何集成 agent-platform 的认证和健全体系
3. 如何实现 agent 的认证和健全
4. server-sdk 和 ui-sdk 提供了那些抽象

你需要做的是先补充我上面遗漏的内容。生成一个拆解的 plan。并说明每个部分提供的抽象和能力。

然后生成两个目录：
1. 原理目录：然后针对每一个部分，生成一个 markdown 文件，结合时序图/示例，讲清楚实现原理。文件一 001_ 这样顺序标号的文件。
2. 实现目录：讲解如何在 media_agent 内实现类似的功能，文件原理目录内的文件一一对应。

