<p align="right"><strong>中文</strong> · <a href="https://github.com/LucasGuoo/LucasGuoo/blob/main/README.en.md">English</a></p>

## 你好，我是 Lucas

我做**业务系统和自动化工具**。工作中，我主导过 CRM 和项目交付系统的设计与上线，把客户跟进、合同和项目交接串起来。也用 Python 采集和同步政策数据，在 Linux 上部署、维护服务。

我喜欢跟着使用者走一遍流程。比如，同一份信息为什么要填两次？弄清楚原因，才知道哪一步可以省掉。

## 自己想用，于是动手做了

[**Clawer 2.0**](https://github.com/LucasGuoo/LucasGuoo/blob/main/projects/clawer.md) · 个人资讯追踪系统 · [三个离线实验](https://github.com/LucasGuoo/clawer-evidence-lab)

几个月前，有位博主实测一款工具，踩了几个坑。现在新版本出来了，那些问题解决了吗？想回去对照，有时我连视频标题都想不起来。我做了一个后台服务，持续收集自己关注的文章和视频，让 AI 助手能查回原文和转写。下一步想把同一件事的后续进展串起来。

[**Ops Console**](https://github.com/LucasGuoo/LucasGuoo/blob/main/projects/ops-console.md) · 运维自动化 · [重放一次故障](https://github.com/LucasGuoo/ops-console-lab)

有一次，系统显示“已恢复”，业务检查却还在报错。原来半小时没收到新告警，故障就自动关闭了。可上报程序停了，也会这么安静。我把重复消息、同一次故障和真正的恢复分开处理，用 SQLite 留下每次判断的依据。

[**极简记账**](https://github.com/LucasGuoo/LucasGuoo/blob/main/projects/jizhang.md) · 本地个人账本 · [看回滚实验](https://github.com/LucasGuoo/LucasGuoo/blob/main/projects/jizhang.md#我怎样确认回滚真的有效)

假设聚餐买菜花了 60 元。这笔钱得算进当月支出，可聚餐有自己的预算，平时的餐费就不该再扣一次。我用 React Native 和 SQLite 把购物清单和账本连起来，只记一次实付金额，月底也能看懂每个数字的来历。

## 技术思考

- [引文一字不差，末班车却可能等不到](https://github.com/LucasGuoo/LucasGuoo/blob/main/writing/README.md#引文一字不差末班车却可能等不到)
- [两条日志，一次执行](https://github.com/LucasGuoo/LucasGuoo/blob/main/writing/README.md#两条日志一次执行)
- [一笔没记成的账，要去哪里查？](https://github.com/LucasGuoo/LucasGuoo/blob/main/writing/README.md#一笔没记成的账要去哪里查)

## 平时用的工具

- 新项目用 [Spec-Driven 项目模板](https://github.com/LucasGuoo/spec-driven-project-template) 记录需求、设计和验收。已有项目想让 AI 助手按步骤参与开发，可以装 [Agent Scaffold](https://github.com/LucasGuoo/agent-scaffold)。
- [Lucas Skills](https://github.com/LucasGuoo/skills) 收录了可以单独用的工具，比如把问卷整理成表格字段、审查一次代码改动、给下一位接手的人写交接说明。
- [Server Ops Framework](https://github.com/LucasGuoo/server-ops-framework) 帮我记住一台服务器上跑了什么、上次什么时候核对过、出问题怎么恢复。

---

AI 写代码越来越快，我反而更在意两个问题。**这件事值得做吗？半年后，我还能讲清楚这个系统是怎么运转的吗？**

我想练好从底层原理思考的本事，做个后 AI 时代的长期主义者。工作之外，学点商业和投资，好好健身，好好睡觉。

[在 GitHub 上聊聊这些项目](https://github.com/LucasGuoo/LucasGuoo/issues/new) · 公开留言
