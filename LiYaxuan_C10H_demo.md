# C10H Hermes Agent —— demo 证据

- 提交人：李亚轩（2025105150164）
- 挑战：C10H 安装并驾驭 Hermes Agent（ch-20260717031609-rnur5a）

本文件汇总 Hermes Agent 在本机真实跑起来后的两段运行证据。全部来自本机实际运行产生的日志与截图，未做任何加工或美化。

## 证据一：首次对话（证明 Hermes 已在本机启动）

| 项 | 内容 |
|---|---|
| 截图 | `LiYaxuan_C10H_首次对话证据.png`（58,721 B） |
| 原始日志 | `证据日志/hermes_first_chat_intro.log`（228 字符，1 行） |

日志原文（逐字引用）：

> Hello! I'm Hermes Agent, an assistant built by Nous Research — I can run tools, browse the web, write and run code, and help with a wide range of tasks. I'm currently running on the model deepseek-flash, provided by deepseek.

这说明两件事：Hermes 已成功启动并可正常对话；它实际挂载的模型是 `deepseek-flash`（由 deepseek 提供），与 `LiYaxuan_C10H_配置说明.md` 里的配置一致——配置不是抄的，是真的生效了。

## 证据二：自定义技能 `calligraphy-feedback` 被真实调用

| 项 | 内容 |
|---|---|
| 原始日志 | `证据日志/hermes_calligraphy_skill.log`（829 字符，20 行） |
| 技能定义 | `自定义技能/calligraphy-feedback/SKILL.md`（2,862 B） |

这一轮里，Hermes 在我没有在线说明练字情况时，先把三条假设标出来（"如果答错了，你说一声，改法完全不一样"），再按【笔法】【结构】【章法】三段给出点评，最后收敛为"今天最该改的一件事"和"下次练习建议"。逐字引用两处：

> 【今天最该改的一件事】
> 起笔顿一下。你的横画斜，根子不在横，在起点——起点没落稳，手腕一送就飘。

> 明天把你的永字拍给我看改进版，我盯你的起笔方头。

这证明：

1. 自定义技能 `calligraphy-feedback` **真的被加载并生效**，输出结构符合 `SKILL.md` 定义的四段式；
2. 输出是可直接执行的动作（"切入—停—按—送"四步、田字格对中线），不是通用套话；
3. 它还会主动标注自己的假设，不假装知道我写的字长什么样。

## 证据可信性声明

- 截图与两段日志均为本机真实运行产物，路径与字节数如上，可直接打开比对。
- 安装过程中的**失败尝试也完整保留**在 `证据日志/` 目录：`hermes_native_try.log`（5,436 B，Windows 原生安装尝试）、`run_attempt.log`（1,541 B）、`wsl_check.log`（1,274 B）、`pip_install.log`（1,386 B）、`install_log.txt`（129 B）。没有删除、没有美化，完整复盘见 `LiYaxuan_C10H_安装记录.md`（10,497 B）。
- 工具调用明细见 `LiYaxuan_C10H_工具探索报告.md`（5,980 B）与 `证据日志/hermes_tools.log`（6,299 B）。
