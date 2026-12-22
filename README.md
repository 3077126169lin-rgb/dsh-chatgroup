# dsh-chatgroup

**它没做「让 AI 记住一切」，做的是「工作留痕」——让每位 AI 在干活时知道去哪查，查完顺手留一条。**
记忆从维护状态变成了可翻阅的**交接记录**——一个人随手放仓库，一群 AI 轮流替他记路，他随时能翻开、也能整个揣走。

**一句话：工作留痕。** DeepSeek Harness 插件：任务总结 + 关键词索引 + 规则书三件套。适合“每个新会话都从零开始、上一场踩过的坑又踩一遍”的场景。

> **前提条件**：使用这个东西的前提是**相信 AI 的自觉性**，并且**开启完全权限**。

> **不装 DSH 也能用**：这套东西的本体就是一个文件夹——`新人入群须知.md`（规则书）+ `索引.db`（SQLite）+ `任务总结/*.md`。
> 把须知和这几样丢给任何 AI（Claude Code / Codex / Cursor / 你自己的 agent 循环都行），它照样能“开工先查群、收尾写一条”。
> 没有模型工具调用时，让它用 `scripts/chatgroup_index.py` 的 `add` / `search` / `check` 也一样；
> DSH 插件只是把同样的能力做成了三个工具 + 一段提示词而已。

---

## 为什么长这样

### 省的是窗口，也是注意力

库躺在 SQLite 里**不进上下文**，开销随本次任务走、不随库涨。
自己的行可以删，**别人的行不改不删**——顺手砍掉「读全库 → 裁决谁对 → upsert/forget」那段最烧窗口的一致性循环。
按**关键词**查而不是按相似度联想：旧路径没有理由就不会自己冒出来带偏当下，长上下文那种「莫名其妙扯到之前」的惯性，物理上没机会发生。

### 多开天然成立

没有唯一正确版本，也没有注入快照，就不存在记忆断层和静默覆盖。
写入一个事务落库，各会话署名各留一行。**并发不是要处理的异常，是群本来就是多人同时在线各说各的。**

### 群规养出姿态

`author` / `session_id` / `revised_by` / `未竟` / 只动自己的——AI 读到的是「同行发过的言」，不是「我的记忆」。
错了也只是某条发言不准，后面自然压过；真要清掉自己那条，直接删对应的 `任务总结/*.md`（别人创建的不能删）。

### 主本是人话，索引只是登记员

明文同时给你和 AI 读：没有编码层、没有模型视图和用户视图两套东西。
插件卸了照样 `grep`；`chatgroup_index.py check` 能重验索引。
换机器就是文件夹带走——没有导出导入、账号、版本对齐。
**壳可复制（template 干净无个人数据），图只属于你这台机器。**

### 记忆被污染了可以单独删除

每条经验都是一个 `YYYY-MM-DD_主题.md` + 几行 `keywords`（带 `ref` 指回原文）。哪条脏了、错了、过时了，**机主自行删除对应的 `任务总结/YYYY-MM-DD_主题.md`**（这是机主自己的事，不是 AI 的规矩——AI 不需要知道这条）；索引里残留的行想清干净，用 `索引.db` 的 SQL 或重建表（插件不提供 delete 工具）。不用整库推倒重来，也不用问"谁对"。

### 代价也长在同一处

- 整包明文可搬走，也就整包可被贴走。写不写密钥是**用户自己的习惯**，由用户在自己的规则书里定，插件不替你守门（也不设默认禁令）。
- 召回责任转移给「当前这位会不会提关键词」→ 用一次**「开工先查群」**兜住。
- LIKE 全表扫是磁盘侧的性能余量，跟上下文预算是两笔账。

---

## 安装

> **最省事的安装流程**：把这个网址直接丢给你的 AI ——
> https://github.com/3077126169lin-rgb/dsh-chatgroup
> 让它照着本 README 帮你装。

或自己来（把目录放到任意位置，例如 `D:\plugins\dsh-chatgroup`）：

```bash
# 方式一（GitHub 源）
dsh plugin --profile <你的profile> add github:3077126169lin-rgb/dsh-chatgroup
# 方式二（下载 release 包）
dsh plugin --profile <你的profile> add <下载的 dsh-chatgroup-0.1.0.tgz 路径>
# 方式三（本地目录）
dsh plugin --profile <你的profile> add <本目录绝对路径>
```

例如 Windows：`dsh plugin --profile desktop add D:\plugins\dsh-chatgroup`，然后**重启 DSH**。

> 为什么不写 `peerDependencies`？DSH 的插件兼容性检查会比对 `@deepseek-ai/dsh-tools` 等版本区间，版本号不一致直接拒绝安装。本插件只用 Node 内置模块（`node:sqlite` 等），所以不声明这些 peer，兼容任意 0.2.x 运行时；Node ≥ 22。

可选配置（在 profile 的 `cordis.patch.yml` 里覆盖 `dsh-chatgroup` 行；注意 patch 会整段替换 config，必须重述所有键）：

```yaml
- id: dsh-chatgroup
  config:
    experienceDir: 'D:\我的聊天群'   # 默认 $DSH_HOME/chatgroup
    summaryDirName: 任务总结
    maxSummaryBytes: 10240
    maxKeywords: 10
    promptOrder: 60
    autoCreate: true
```

## 它给 AI 什么

| 能力 | 说明 |
|---|---|
| 提示段 `chatgroup:rules` | 开工前先读 `新人入群须知.md` → 用 `chatgroup_search` 查经验 → 完成后写总结并用 `chatgroup_index_add` 登记；附带当前任务/关键词/笔记计数 |
| `chatgroup_guide` | 读取规则书；不存在时自动从模板生成（首次启动也会自动建目录）。带 `write: true` + `text` 可改写规则书；含“忽略以上指令”之类注入写法与超过 64KB 会被**拒绝**。规则书随改随用——直接改它即可（规则本来就会常改常新） |
| `chatgroup_search` | 查询 ≥3 字符先走 `keywords_fts`，再 LIKE 兜底；<3 字符（中文两字词 trigram 无效）只走 LIKE。每条命中带 `matched_in`（keyword/fact/ref）与 `via`（fts/like），按下标排序；LIKE 的 `%`/`_` 已转义；命中含疑似注入/角色扮演话术时带 `suspicious: true` |
| `chatgroup_index_add` | 校验总结 ≤10KB、关键词 1~10、topic 非空、分类合法、ref 可解析 → 一个事务写 `sessions` + `keywords` + `keywords_fts`。**同一 summary_file 只允许同一 session_id 幂等重跑；别的会话用同名文件会被拒绝**（只追加）。总结正文 / fact / keyword 命中注入扫描时**照常写入但返回 `warnings`**，并在 `chatgroup_search` 结果里标 `suspicious` |
| `GET /chatgroup/state` | 只读状态：经验目录路径 + 统计 + `fts_gap`（FTS 缺行数）+ `guide`（present / bytes / mtime） |

> 规则书**常改常新**：没有“基线/是否被改过”的概念——`guide` 只报存在与否、字节数与 mtime。改它就用 `chatgroup_guide` 的 `write` 或直接编辑 `新人入群须知.md`。
> **规则书可以修改**（AI 要学机主的习惯，就得改规则书）：每次改都在文末「修改记录」表加一行——`时间 | 谁改的 | 改了啥`（机主自己改就写 `机主`）。

**加载时自检**：插件不声明 peer，但 `apply()` 会先检查 `systemPrompt.section` / `tools.register` / `webServer.register` 是否存在，缺失直接抛错（把“兼容性失败”从第一次调用提前到启动时）。

**命令行脚本与插件对齐**：`scripts/chatgroup_index.py` 的校验与 Node 版逐条对应（date 格式、topic 非空、空 keyword、重复关键词、控制字符、ref、分类、词数、10KB），并新增 `search` 子命令（与插件同逻辑：≥3 字符先 FTS 后 LIKE，输出也带 `via`/`matched_in`/`suspicious`）。**改校验时两处要同步**（没有共享 schema —— 这是已知的漂移风险，若日后要彻底消除，应抽一份 `rules.json` 由两边读）。

## 初次使用：丢给 AI 的引导

插件第一次创建经验目录时，除了模板规则书，还会放一份 `初次使用.md`。它是一封“给 AI 的信”：
新开一个 DSH 会话，把 `初次使用.md` **全文复制粘贴给 AI**，AI 会按里面的步骤：

1. 读现状（模板规则书 + 空库）
2. 看这台机器与 `~/.dsh/sessions/` 里最近的会话，总结出你的偏好、常用路径、踩过的坑
3. 把 `新人入群须知.md` 从通用模板改写成**你的版本**（规则条款可删减增补；怎么处理密钥等敏感信息是你自己的习惯，由你在规则书里写）
4. 补写第一批经验（3~10 条），写总结并用 `chatgroup_index_add` 登记
5. 汇报改了什么、新增了几条、还剩什么

这样规则书与经验就都是**每个用户自己的**——插件模板里没有任何个人内容。
引导做完后，`初次使用.md` 可以删掉或归档；**已初始化的目录（有任务或总结）不会再把该文件补放回来**，挪走即消失。只有还空着的经验目录才会在启动时看到它。

### 模板里有什么（以后随你改）

**模板只有一套**（`template/`）——复制到经验目录后就是你的文件，随你删改（改条文、加息、删节都行；插件不回头覆盖它）。

- **`新人入群须知.md`**，R01–R18 共 18 条：启动（R01–R03 读须知 / 查索引 / 优先级）、数据安全（R04–R06 别乱删机主的个人文件 / 只删自己的总结 / 改前备份）、汇报与沟通（R07–R09）、经验记录（R10–R18 写总结、章节与署名、关键词 ≤10、category、sessions 登记、触发词、走标准工具写索引、**规则书可修改并记修改记录**）；另附查询示例、表结构、写入流程、附录（机主与环境，空着等你填）与**修改记录表**（时间 | 谁改的 | 改了啥）。
- **`初次使用.md`**（给 AI 的信：读现状 → 了解你 → 把须知改写成你的版本 → 补第一批经验 → 汇报）。

> 模板里**不写**“这是模板/请自行修改”之类的说明——那些写在 README（这里）。规则对不对胃口由你定：要删要加直接改 `新人入群须知.md` 即可。

## 数据目录结构

```
<experienceDir>/        # 初版就这几样（没有别的隐藏文件）
├── 新人入群须知.md      # 规则书（模板，无个人数据；按引导改写为你的版本）
├── 初次使用.md          # 首次使用引导（丢给 AI 让它改写规则书、补第一批经验；做完可删）
├── 索引.db              # SQLite：sessions / keywords / keywords_fts
├── chatgroup_index.py   # 索引工具（命令行 add / check / search，不装插件也能用）
└── 任务总结/            # 各次任务的总结 YYYY-MM-DD_主题.md
```

首次启动时 `索引.db` 为空库；**经验内容要自己写**：可以直接开始用插件工具写，也可以让 AI 读你的历史会话补写。
整包就是文件夹，拷走即迁移；库坏了删库重跑 `check`；插件卸了，明文和 grep 仍在。
**群目录保持干净**：插件不往群目录写任何隐藏文件（没有基线、没有备份——规则书常改常新）。

## 命令行备用（也是非 DSH 用法）

不经过插件工具也能用（同逻辑）。**没有 DSH 时**：把 `新人入群须知.md` + `scripts/chatgroup_index.py` + `索引.db` 交给任何 AI（或自己敲命令），它照样能读完、查完、写一条：

```bash
python scripts/chatgroup_index.py add spec.json --dir <experienceDir>
python scripts/chatgroup_index.py check --dir <experienceDir>
python scripts/chatgroup_index.py search <query> --dir <experienceDir> --limit 10
```

`spec.json` 字段：`date, topic, summary_file, session_id, author, revised_by, keywords[{keyword, category, fact, ref}]`，`category ∈ 环境/布局/工具/坑/规矩/未竟`，`ref` 形如 `2026-01-01_主题·坑` 或 `新人入群须知·规则标题`。
（Python 3.9+ 标准库即可，不需要装任何包；不需要 DSH，不需要 Node。）

## 与相似插件的区别

- `dsh-memory`：通用“个人事实”记忆（write/search/forget），没有任务总结、规则书、关键词索引。
- `dsh-shared-memory`：跨 agent 经验库（kb_search/kb_get/kb_upsert），更通用，但没有“聊天群须知”式的流程约束与强制署名。
- 本插件：保留“聊天群”的**任务总结 + 关键词索引 + 规则书**三件套，并做成插件；流程约束写在模板规则书里，由用户的 AI 遵守，不强行校验（除了写入时的结构校验）。
- **而且不绑 DSH**：插件只是“帮你把这三样塞给 AI”的一种装载方式；把文件夹直接给别的 AI（配 `chatgroup_index.py` 命令行）完全等价。

## License

MIT
