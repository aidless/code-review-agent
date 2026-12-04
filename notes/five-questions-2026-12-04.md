# code-review-agent 五问审计（2026-12-04） <!-- 来源: 用户指定产物路径 `code-review-agent/notes/five-questions-2026-12-04.md`；日期取题面 -->

> 口径：题面唯一载体 `.agent-memory/prompts/five-questions.md:12-45`；机器层基线 `.agent-memory/five-questions/code-review-agent.md:3-25`（信号分 149.0）；骨架 `gsm8k-self-evolve/notes/five-questions-2026-12-04.md`。本轮只审不改，未动源码/数据/配置，未 commit/push。

## 取证口径与机器资源 <!-- 来源: 用户约束 m00001；`AGENTS.md` 二十二条 -->

- `python3 scripts/resource-guard.py --check` → `resource_guard_exit=1`（来源: 本轮 `timeout 120s nice -n 10 python3 scripts/resource-guard.py --check` 输出；预期为忙时降规模，仅记录）。
- `python3 scripts/resource-guard.py --once --json` → `level warn`，`cpu_idle_pct=47.95`、`cpu_load1=9.56787109375`、`mem_avail_gb=2.94`、`mem_avail_pct=19.64`、`gpu_util=0.0`、`gpu_mem_free_pct=23.55`、`cpu_temp=79.25`、`fan_rpms=[3409,4054]`、`reasons=[{"name":"disk/","level":"warn","text":"/ 已用 90.87% > 90.0%（剩 49.62G）"}]`、`guard_once_exit=1`（来源: 本轮 `timeout 120s nice -n 10 python3 scripts/resource-guard.py --once --json` 输出；CPU/内存/GPU 余量未触红线，告警来自磁盘）。
- 所有重活均 `nice -n 10` 且单命令 `timeout 120s`（来源: 本轮 bash 调用记录）；写入前 `git -C code-review-agent status --porcelain` 无输出、`status_exit=0`（来源: 本轮命令输出）。

## 总览 <!-- 来源: `.agent-memory/prompts/five-questions.md:29-45`；下列命令输出 -->

| 题 | 裁决 | 一句话 | 证据 |
|---|---|---|---|
| 性能×100 | 不采纳（来源: `eval/run_cases.py` 实测 `wall=2.11s` → 100× 目标 `0.0211s`，本轮未改代码故实测 `0×`） | 没做到百倍，瓶颈在解释器/模块导入与未测的 LLM 路径，不在分析器循环（来源: 本轮 cProfile 与离线边界） | `/usr/bin/time ... python3 eval/run_cases.py`、`python3 -m cProfile -s cumulative eval/run_cases.py`（来源: 本轮命令） |
| 删一半保功能 | 不采纳（来源: `git ls-files '*.py' \| xargs -r wc -l` 前后均 `1786 total`，可证安全删除 `0` 行） | 零引用扫描混入装饰器路由与 pytest 函数，不能当死代码删（来源: 本轮 AST 扫描与 `api/main.py:64-71,141-142`） | `python3 -m pytest tests -q`、`python3 eval/run_cases.py`、`python3 eval/run_cases.py --selftest`（来源: 本轮命令） |
| 边界与漏洞 | 采纳，枚举六类，真漏洞 `5` 条（来源: 下文可复现实验 A–E；`eval/run_cases.py` 基线 `20/20` 通过） | 失败输入、反射阈值、分页、行号映射、内存存储均有 `path:line` 与复现（来源: 下文逐条） | `graph/workflow.py:50`、`agents/reflector_agent.py:64,142`、`tools/github_tool.py:86-89`、`agents/analyzer_agent.py:70`、`api/main.py:61,84-91`（来源: 源码） |
| 无限时间重审 | 采纳方向，拒绝重写（来源: `graph/workflow.py:35-72` 与 `api/main.py:60-62,117-126` 的耦合；回滚点 `53eee69e29bdbd88379ebb5c7b5e13b891a65423`） | 最贵决定是单链 LangGraph + 进程内全局存储，真改要做显式失败门、结构化 LLM、持久化与适配器（来源: 源码与 bug A–E） | `git -C code-review-agent log -1 --oneline`（来源: 本轮命令） |
| 顶级工程师打磨 | 采纳 `4` 项有判据差距（来源: `ci.yml:24-57`、`README.md:22,282`、`requirements.txt:14`、`agents/reflector_agent.py:142`） | CI 不跑测试、文档自相矛盾、依赖漂移、fail-closed 文档与实现不符（来源: 逐项证据） | `Makefile:4-7`、`README.md:208-230,247-257,271-285`、`bench/README.md:3-6,60-63`（来源: 源码） |

## 第一节：性能测试百倍 <!-- 来源: `.agent-memory/prompts/five-questions.md:29`；`eval/run_cases.py` 实测 -->

**裁决：不采纳。** 没做到百倍；本轮未改代码，实测收益 `0×`（来源: 基线 `wall=2.11s` 与审计后未改源码；命令 `/usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' timeout 120s nice -n 10 python3 eval/run_cases.py`）。

- 基线：`20/20 cases passed`，`wall=2.11 s user=1.69 sys=0.25 maxrss=87392 KB`，`bench_exit=0`（来源: 本轮 `timeout 120s nice -n 10 python3 eval/run_cases.py` 与其 `/usr/bin/time` 包装输出）。
- 吞吐约 `9.48 case/s`（来源: `20 / 2.11`，分子分母来自上一条命令输出）。百倍目标需 `0.0211s` 跑完整套（来源: `2.11 / 100`，基线来自上一条命令输出），低于一次 Python/LangGraph 导入成本（来源: 下方 cProfile 的 `workflow.py:1(<module>)` 累计 `9.719s`、`state.py:1(<module>)` 累计 `4.112s`）。
- cProfile 总计 `2499896 function calls (2410099 primitive calls) in 13.273 seconds`（来源: 本轮 `timeout 120s nice -n 10 python3 -m cProfile -s cumulative eval/run_cases.py` 输出）。
- 热点定位：`eval/run_cases.py:85(run_case)` 自身 `20` 次调用累计 `13.386s`（来源: 同一 cProfile 输出）；`graph/workflow.py:1(<module>)` 累计 `9.719s`、`graph/state.py:1(<module>)` 累计 `4.112s`、`tools/github_tool.py:1(<module>)` 累计 `0.854s`（来源: 同一 cProfile 输出）；`tools/code_analyzer.py:30(analyze_file)` `9` 次调用仅 `0.016s`（来源: 同一 cProfile 输出）。
- 解释：cProfile 开销放大绝对值（来源: profiler 机制；基线真实 `wall=2.11s` 来自 `/usr/bin/time`），但相对顺序指向模块导入/Pydantic/LangGraph 初始化，而非静态分析循环（来源: 上述 cProfile 行）。
- LLM 路径未测，不编造倍数：离线无 key（来源: `tests/README.md:16-21`、`README.md:238-241`）；`eval/cases.jsonl` 与 `eval/run-report.json` 只覆盖可离线复算的静态/解析/编排判定（来源: `eval/run_cases.py:90` 的 `exec(compile(verify, ...))` 与 `eval/cases.jsonl` 的 CR-01–CR-20 条目）。
- 真实可达收益：本轮 `0×`（来源: `git -C code-review-agent status --porcelain` 写前为空且未改源码）；若后续真优化，先拆 import 边界再谈百倍（来源: 上方热点定位）。

## 第二节：删一半代码且保功能 <!-- 来源: `.agent-memory/prompts/five-questions.md:33`；`git ls-files` 与测试输出 -->

**裁决：不采纳。** 本轮可证安全删除 `0` 行，函数没少（来源: `git ls-files '*.py' | xargs -r wc -l | tail -1` → `1786 total`，写后 `git -C code-review-agent status --porcelain` 仅新增本报告；`python3 -m pytest tests -q` → `15 passed in 0.08s`，`python3 eval/run_cases.py` → `20/20 cases passed`）。

- 基线规模：`19` 个 Python 文件、`1786` 行 Python、`53` 个 git 跟踪文件、`113` 行测试（来源: `git ls-files '*.py' | xargs -r wc -l | tail -1`、`git ls-files | wc -l`、`wc -l tests/test_analyzer.py` 的本轮输出）。
- 功能护栏：单测 `15 passed in 0.08s`、`pytest_exit=0`（来源: 本轮 `timeout 120s nice -n 10 python3 -m pytest tests -q`）；评测 `20/20 cases passed`、`eval_exit=0`（来源: 本轮 `timeout 120s nice -n 10 python3 eval/run_cases.py`）；反证门 `19/20 cases passed`、失败项 `CR-01`、`selftest_exit=0`（来源: 本轮 `timeout 120s nice -n 10 python3 eval/run_cases.py --selftest`，退出码为零表示按设计变红）。
- 死代码：机器层点名的 `api/main.py:65 health_check`、`api/main.py:71 start_review`、`api/main.py:142 get_review` 均由 `@app.get/@app.post` 装饰器注册为真实路由（来源: `api/main.py:64-71,141-142`），删除即删端点，不是可删死代码（来源: 同上）。
- 本轮朴素 AST 扫描得到 `FILES=19 DEFS=69 ZERO_NAME_USE=45`（来源: 本轮 `python3 - <<'PY'` 扫描 `git ls-files '*.py'` 的输出）；其中含装饰器路由、类方法与 pytest 函数（来源: 同一输出列出 `api/main.py:65`、各 `test_*`、`tools/code_analyzer.py:30`），所以不能作为可删清单（来源: 该扫描方法与 `pytest` 收集机制冲突）。
- 应归零/待迁移但不能当“删一半”：重复 LLM 客户端初始化出现在 `agents/analyzer_agent.py:34-36`、`agents/synthesizer_agent.py:35-37`、`agents/reflector_agent.py:35-37`、`agents/fetcher_agent.py:34-36`（来源: 源码）；`pygithub` 在 `requirements.txt:14` 但全仓 Python 无 `import github`（来源: `grep -R '^\s*\(import\|from\)\s\+\(github\|tenacity\)' --include='*.py'` → `No matches found`）；`tenacity` 未见 import（来源: 同一 grep），与 `README.md:208,271` 声明冲突。
- 结论：只审不改下删除量 `0` 行（来源: 写前 `git status --porcelain` 为空、写后仅新增报告）；任何“删一半”都要先改测试/评测口径，违反题面通用约束第 2 条（来源: `.agent-memory/prompts/five-questions.md:12-23`）。

## 第三节：边界与漏洞六类枚举 <!-- 来源: `.agent-memory/prompts/five-questions.md:37-38`；逐类证据见下表 -->

**裁决：采纳。** 枚举六类后发现真漏洞 `5` 条，均有 `path:line` 与最小复现（来源: 下文 A–E；`eval/run_cases.py` 原基线 `20/20 cases passed` 是未覆盖这些路径的对照）。

| 类别 | 查了什么 | 结论 | 证据 |
|---|---|---|---|
| 输入域 | PR URL 解析、patch 行号、空 code_files、单测与评测覆盖 | 发现 A、D：坏 URL 走正向报告，patch 行号被当源码行号 | `tools/github_tool.py:44-49`、`agents/fetcher_agent.py:78`、`agents/analyzer_agent.py:70`、`tools/code_analyzer.py:59-68`；`eval/run_cases.py` 基线 `20/20`（来源: 源码与本轮命令） |
| 并发 | 全局 `reviews_db`、UUID 键、`asyncio.to_thread`、无锁读写 | 未发现可复现竞态：每次请求生成独立 UUID 键，字典读写为原子操作 | `api/main.py:61,85-91,117-126,141-155`（来源: 源码） |
| 失败注入 | fetch 失败、LLM 失败、无报告、异常回帖 | 发现 A、B：fetch 失败产出 8.0 正向报告，LLM 失败 fallback 正好过阈值 | `graph/workflow.py:50`、`agents/analyzer_agent.py:51-57`、`agents/synthesizer_agent.py:53-67`、`agents/reflector_agent.py:64,118-142`（来源: 源码与复现） |
| 资源上限 | PR 文件数、LLM 输入截断、内存存储留存 | 发现 C、E：文件列表无分页，token 与报告无 TTL 常驻内存 | `tools/github_tool.py:86-101`、`agents/analyzer_agent.py:83-84`、`api/main.py:61,84-91`（来源: 源码与复现） |
| 时序 | 异步提交返回 running、reflector 阈值边界、workflow 条件边 | 发现 B：阈值边界恰好放行；状态机时序本身未见额外可复现问题 | `api/main.py:117-126`、`graph/workflow.py:56-66`、`agents/reflector_agent.py:64`（来源: 源码） |
| 权限 | CORS、GitHub token 留存与回显、异常详情外泄 | 发现 E：token 入全局字典；CORS 通配+credentials 与异常 `str(e)` 已查但无 cookie/鉴权流证据，不计真漏洞，列入第五节 | `api/main.py:40-41,84-91,135-138`（来源: 源码与复现） |

### 真漏洞 A：抓取失败仍生成正向报告 <!-- 来源: `graph/workflow.py:50`；`agents/synthesizer_agent.py:53-67`；本轮 inline repro -->

- 位置：`graph/workflow.py:50` 无条件 `workflow.add_edge("fetcher", "analyzer")`；`agents/analyzer_agent.py:51-57` 无代码返回 `issues=[]`；`agents/synthesizer_agent.py:53-67` 空 issues 分支给 `score=8.0`（来源: 源码行）。
- 触发/影响：坏 PR URL 或 GitHub API 失败被洗成“No major issues found”，并可能继续 notifier 回帖（来源: `graph/workflow.py:50,59-69` 与复现输出 `REPORT_SCORE=8.0 SUMMARY=No major issues found. Code looks good!`）。
- 最小复现：`DEEPSEEK_API_KEY=dummy python3 - <<'PY' ... PY`，状态 `pr_url="https://github.com/o/r/pull/NOTNUM"`、`pr_info=None`、`code_files=None`，依次跑 `FetcherAgent.run`、`AnalyzerAgent.run`、`SynthesizerAgent.run(..., "pr_info": {})`（来源: 本轮 inline repro 命令与输出）。
- 关键输出：`FETCH_ERROR=Invalid GitHub PR URL: https://github.com/o/r/pull/NOTNUM CODE_FILES_IN_STATE=None`、`ANALYSIS_ERROR=No code files to analyze ISSUES=[]`、`REPORT_SCORE=8.0 SUMMARY=No major issues found. Code looks good!`、`repro_fetch_exit=0`（来源: 本轮 repro stdout）。首版未传 `pr_info={}` 时在 `agents/synthesizer_agent.py:170` 触发 `AttributeError: 'NoneType' object has no attribute 'get'`（来源: 本轮 stderr），说明 None 输入本身也未防护。
- 修法（本轮不做）：在 workflow 加 fetch_error/analysis_error 硬门，空 code_files 不得走正向报告（来源: `graph/workflow.py:50` 与 `agents/synthesizer_agent.py:53-67`）。

### 真漏洞 B：反射兜底分数正好过阈值 <!-- 来源: `agents/reflector_agent.py:64,142`；本轮 inline repro -->

- 位置：`agents/reflector_agent.py:64` 判 `score < 7.0`；同文件 `:142` 在 LLM 失败且报告超过 500 字符时返回 `score=7.0`、`feedback="LLM evaluation failed, using heuristic"`（来源: 源码行）。
- 触发/影响：LLM 失败时不触发重评/拒绝，文档声称 fail-closed 但实现 fail-open（来源: `README.md:212-215`、`bench/README.md:60-63` 与下方复现）。
- 最小复现：monkeypatch `ReflectorAgent().client.chat.completions` 的 `create` 抛 `RuntimeError("LLM down")`，调用 `_evaluate_report({"report_markdown": "x"*501, "issues": []})`（来源: 本轮 inline repro，`"x"*501` 为触发 fallback 的输入）。
- 关键输出：`[ReflectorAgent] LLM evaluation failed: LLM down`、`LLM_FAILURE_FEEDBACK=LLM evaluation failed, using heuristic`、`SCORE=7.0 NEEDS_REPLAN=False`、`repro_reflector_exit=0`（来源: 本轮 repro stdout/stderr）。
- 修法（本轮不做）：fallback 分数降到阈值下方并补一条失败即红的评测（来源: `agents/reflector_agent.py:64,142` 与 `eval/run_cases.py:90` 的 verify 机制）。

### 真漏洞 C：GitHub PR 文件列表忽略分页 <!-- 来源: `tools/github_tool.py:86-89`；`README.md:161`；本轮 inline repro -->

- 位置：`tools/github_tool.py:86-89` 对 `/pulls/{pr_number}/files` 只发一次 `requests.get`，未处理 `Link` 或循环 `per_page`（来源: 源码行）。
- 触发/影响：超过单页上限的 PR 只审计首页文件，而 README 声明支持分页/限流/缓存（来源: `README.md:161` 与下方复现）。
- 最小复现：monkeypatch `requests.get` 返回 `1` 个文件且 `headers={"Link": '<https://api.github.com/repos/o/r/pulls/1/files?page=2>; rel="next"'}`（来源: 本轮 inline repro 输入）。
- 关键输出：`HTTP_CALLS=1 FILES_RETURNED=1 HAD_NEXT_PAGE=True`、`repro_pagination_exit=0`（来源: 本轮 repro stdout）。
- 修法（本轮不做）：按 Link/per_page 翻页并补多页 PR 用例（来源: `tools/github_tool.py:86-101`）。

### 真漏洞 D：静态问题行号取补丁行号而非源码行号 <!-- 来源: `agents/fetcher_agent.py:78`；`agents/analyzer_agent.py:70`；`tools/code_analyzer.py:59-68` -->

- 位置：fetcher 把 `f["patch"]` 写入 `code_files` 的 `diff` 字段（来源: `agents/fetcher_agent.py:78`），analyzer 把 `file_diff` 当作源码传给静态分析（来源: `agents/analyzer_agent.py:70`），分析器按输入行下标 `i` 报 `line=i`（来源: `tools/code_analyzer.py:59-68`）。
- 触发/影响：任何带 hunk header 的 patch 都可能把问题定位到错误源码行，评审评论落点错（来源: `tools/github_tool.py:114-127` 的评论发布路径与下方复现）。
- 最小复现：patch 为 `@@ -10,1 +10,2 @@`、`+x = 1`、`+y =` 加 `130` 个 `'a'`（来源: 本轮 inline repro 输入）。
- 关键输出：`REPORTED_LINE=3 EXPECTED_SOURCE_LINE=11 MESSAGE=Line 3 exceeds 120 characters (135)`、`repro_lines_exit=0`（来源: 本轮 repro stdout）。
- 修法（本轮不做）：解析 `@@ -l,s +l,s @@` 把补丁行号映射回新文件行号（来源: `tools/code_analyzer.py:59-68` 与 `agents/fetcher_agent.py:78`）。

### 真漏洞 E：token 与报告无界留在进程内存 <!-- 来源: `api/main.py:61,84-91,117-137`；本轮 inline repro -->

- 位置：全局 `reviews_db` 无 TTL/淘汰（来源: `api/main.py:61`），请求把 `github_token` 直接写入评审记录（来源: `api/main.py:84-91`）。
- 触发/影响：每个请求都会把凭据留在服务进程生命周期内，内存无上界；异常详情还会把 `str(e)` 回给客户端（来源: `api/main.py:61,84-91,135-138` 与下方复现）。
- 最小复现：monkeypatch `create_workflow` 为 FakeWorkflow，调用 `start_review` 两次，token 分别 `ghp_secret_0`、`ghp_secret_1`（来源: 本轮 inline repro 输入）。
- 关键输出：`REVIEW_DB_LEN=2`、`STORED_TOKEN_0=ghp_secret_0`、`STORED_TOKEN_1=ghp_secret_1`、`repro_store_exit=0`（来源: 本轮 repro stdout）。
- 修法（本轮不做）：token 不落持久记录、报告入 TTL/外部存储、异常只回通用错误码（来源: `api/main.py:61,84-91,135-138`）。

## 第四节：假设无限时间重审方案 <!-- 来源: `.agent-memory/prompts/five-questions.md:41`；`graph/workflow.py:35-72`；`api/main.py:60-62,117-126` -->

**裁决：采纳方向，拒绝重写。** 本轮只审不改，回滚点 HEAD 全哈希 `53eee69e29bdbd88379ebb5c7b5e13b891a65423`（来源: `git -C code-review-agent log -1 --oneline` 与本轮 `git rev-parse HEAD` 输出）。

- 最贵决定：把抓取、LLM 静态分析、合成、反射、回帖串成一条 LangGraph 链，并在 FastAPI 进程内用全局 dict 存评审状态（来源: `graph/workflow.py:39-69`、`api/main.py:61,117-126`）。它把失败传播、凭据留存、行号语义、分页四件事绑在同一状态机里，直接对应真漏洞 A–E（来源: 第三节逐条 `path:line`）。
- 真实该改（不是打磨）：失败即停的显式状态门、diff 行号映射、GitHub 适配器分页、token 脱敏与 TTL 存储、反射 fallback 低于阈值、结构化 LLM 输出校验（来源: `graph/workflow.py:50`、`agents/analyzer_agent.py:70`、`tools/github_tool.py:86-89`、`api/main.py:61,84-91`、`agents/reflector_agent.py:64,142`）。
- 看着高级但不该做：继续加 agent、堆 prompt、在未拆 import 边界前谈百倍（来源: 第一节 cProfile 热点 `workflow.py:1(<module>)` 累计 `9.719s`、`state.py:1(<module>)` 累计 `4.112s`；第二节可证安全删除 `0` 行）。
- 迁移成本高：牵动 `19` 个 Python 文件、`1786` 行源码、`53` 个跟踪文件、`113` 行测试与 `20` 条评测用例（来源: `git ls-files '*.py' | xargs -r wc -l | tail -1`、`git ls-files | wc -l`、`wc -l tests/test_analyzer.py`、`python3 eval/run_cases.py` 的本轮输出）。
- 迁移顺序与回滚：先加失败门和 fallback 判据（可单测），再改 diff 映射与分页（需更新 `eval/cases.jsonl`），最后换存储（来源: `eval/run_cases.py:90` 的 verify 执行、`agents/reflector_agent.py:64`、`tools/github_tool.py:86-89`、`api/main.py:61`）；每步以 HEAD `53eee69e29bdbd88379ebb5c7b5e13b891a65423` 为回滚点（来源: `git -C code-review-agent log -1 --oneline`）。
- 与前三问交叉核对：本问没有把第一节的 `0×` 或第二节的 `0` 行删除包装成收益（来源: 第一节 `/usr/bin/time` 输出；第二节 `git ls-files '*.py' | xargs -r wc -l` 输出）；Q3 的 `5` 条真漏洞保持可复现（来源: 第三节 A–E）。

## 第五节：顶级工程师打磨 <!-- 来源: `.agent-memory/prompts/five-questions.md:45`；只列有判据差距 -->

**裁决：采纳。** 只列下面 `4` 项有判据的差距（来源: 逐项证据行）：

| 差距 | 判据与证据 | 修法 | 验收判据 |
|---|---|---|---|
| CI 不跑测试 | `.github/workflows/ci.yml:24-57` 只做 compileall/Markdown 链接检查；`Makefile:4-7` 有 `eval: python3 -m pytest tests -q` 但 CI 未调用；本地 `15 passed in 0.08s`（来源: `ci.yml:24-57`、`Makefile:4-7`、本轮 pytest 输出） | CI 加 `make eval`（来源: `Makefile:4-7`） | 注入一条必失败测试时 CI 必须红（来源: `eval/run_cases.py:118-120` 的 selftest 变红方法） |
| 文档自相矛盾 | `README.md:22,282` 称“没有自动化测试（tests/ 有意留空）”，但 `README.md:219-230,247-257` 与 `tests/README.md:1-21` 写 `15` 条并给出 `15 passed`（来源: 对应文件行与本轮 pytest 输出） | 删掉过期“无测试”表述（来源: `README.md:22,282`） | grep 不再命中 `没有自动化测试\|有意留空`（来源: 上述 README 行） |
| 依赖漂移 | `requirements.txt:14` 声明 `pygithub`，全仓 Python 无 `import github`；`README.md:208,271` 声称 tenacity 重试但 `requirements.txt:1-14` 无 tenacity（来源: `grep -R '^\s*\(import\|from\)\s\+\(github\|tenacity\)' --include='*.py'` → `No matches found`） | 删 unused 依赖或补真实适配器；对齐 README（来源: `requirements.txt:1-14`、`README.md:208,271`） | import 与依赖声明一致（来源: 同一 grep 与 requirements 文件） |
| fail-closed 文档与实现不符 | `README.md:212-215`、`bench/README.md:60-63` 声称失败即拒；`agents/reflector_agent.py:142` fallback `7.0` 配 `:64` 的 `< 7.0` 判据，复现 `NEEDS_REPLAN=False`（来源: 对应文件行与第三节 B 复现） | fallback 降到阈值下方并同步文档（来源: `agents/reflector_agent.py:64,142`） | 同一 LLM-down 注入必须返回 `NEEDS_REPLAN=True`（来源: 第三节 B 的复现命令） |

## 待办（本轮未做） <!-- 来源: `.agent-memory/prompts/five-questions.md:12-23` 的只审不改约束；`git status --porcelain` -->

- 修复真漏洞 A：workflow 对 fetch_error/analysis_error 硬门，空 code_files 禁出正向报告（来源: `graph/workflow.py:50`、`agents/synthesizer_agent.py:53-67`）。
- 修复真漏洞 B：reflector fallback 改低于阈值并补注入测试（来源: `agents/reflector_agent.py:64,142`）。
- 修复真漏洞 C：GitHub files 分页与多页用例（来源: `tools/github_tool.py:86-89`）。
- 修复真漏洞 D：patch 行号映射到源码行号并更新评测（来源: `agents/fetcher_agent.py:78`、`tools/code_analyzer.py:59-68`）。
- 修复真漏洞 E：token 不入库、报告 TTL/外部存储、异常详情收敛（来源: `api/main.py:61,84-91,135-138`）。
- 处理第五节四项差距：CI 跑测试、文档去重、依赖对齐、fail-closed 口径一致（来源: `ci.yml:24-57`、`README.md:22,208-230,271-285`、`requirements.txt:1-14`）。
- 未做代码/数据/配置改动、未 commit/push；唯一落盘为本报告（来源: 写前 `git -C code-review-agent status --porcelain` 为空、写后仅 `?? notes/five-questions-2026-12-04.md`）。

## verifier（来源: `scripts/five_questions.py:154-205`；本轮命令输出）

verifier: 报告文件存在且 ≥200 bytes、full 级登记输出含“已登记”、`python3 scripts/five_questions.py pending` 中 code-review-agent 为 DONE、五条裁决与五个真漏洞各带 `path:line`/复现、所有数字行带行内 source（来源: `scripts/five_questions.py:154-205` 的记录校验与本轮 `record`/`pending` 输出）。

## 收尾 <!-- 来源: `.agent-memory/prompts/five-questions.md:29-45`；上文证据 -->

- 性能×100：不采纳，实测 `0×`、`20/20` 基线 `wall=2.11s`，百倍目标 `0.0211s` 未达（来源: 本轮 `/usr/bin/time` 与 `eval/run_cases.py` 输出）。
- 删一半保功能：不采纳，可证安全删除 `0` 行，测试 `15 passed`、评测 `20/20` 保持（来源: 本轮 `git ls-files`/pytest/eval 输出）。
- 边界与漏洞：采纳，六类枚举得真漏洞 `5` 条，均有 `path:line` 与复现（来源: 第三节 A–E）。
- 无限时间重审：采纳方向，最贵决定为单链 LangGraph + 进程内全局存储，回滚点 `53eee69e29bdbd88379ebb5c7b5e13b891a65423`（来源: `graph/workflow.py:35-72`、`api/main.py:61`、本轮 `git rev-parse HEAD`）。
- 顶级工程师打磨：采纳，列 `4` 项有判据差距，均为文档/CI/依赖/失败语义一致性（来源: 第五节表格）。
- 真漏洞数：`5` 条（来源: 第三节 A–E 的五个最小复现）。
- 一句话总结：这个项目的测试门是真门（`19/20` selftest 能红），但运行时把失败洗成好评、把 token 留在内存、把补丁行号当源码行号，且 CI/文档没有守住这些边界（来源: `eval/run_cases.py --selftest` 输出、第三节 A–E、第五节表格）。
