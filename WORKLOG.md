# WORKLOG — wikrs

> **Append-only 操作流水账。** 每条 = 一次有意义的操作，**最新追加在文件底部**。
> 格式：`## [YYYY-MM-DD] 标题` → 做了什么 / 为什么 / 产出。
> 不在这里写设计（设计进 docs/DESIGN.md），这里只记"发生了什么"。

---

## [2026-06-23] 初始化 docs/ 与交接文档

- **做了什么**：创建 `docs/` 目录；把冷启动交接文档写入 `docs/PROJECT-HANDOFF.md`。
- **为什么**：换环境冷启动需要单一背景来源，保住决策链不丢。
- **产出**：`docs/PROJECT-HANDOFF.md`

---

## [2026-06-23] 写规划文档：design + 各 stage + testing

- **做了什么**：在写任何代码前，先把文档骨架搭好。
  - `docs/DESIGN.md` — 架构总览、4 条核心战略决策、模块/crate 结构、依赖选型、I/O 契约、错误诊断哲学、性能目标、非目标。
  - `docs/TESTING.md` — 四层测试体系（parserTests / 真实 dump 差分 / fuzzing / 快照）+ 基准 + CI + 命令速查。
  - `docs/stages/stage-1-extractor.md` — 保底档：checkpoint、WikiExtractor 行为对照表、Task 0–6、基准设计。
  - `docs/stages/stage-2-ast.md` — 进阶档：AST + 诊断报警，checkpoint + Task 1–7。
  - `docs/stages/stage-3-html.md` — 可选档：AST→HTML，触发条件 + checkpoint + tasks。
  - `docs/README.md` — 文档索引 + 维护约定。
  - `WORKLOG.md` — 本文件（append-only 操作流水账）。
- **为什么**：用户要求先把文档写好（design doc + 每个 stage 独立的 checkpoint/task + 如何测试），再动代码。
- **关键决策**：起步单 crate（不开 workspace）；命名 `wikrs` 未锁，列为 Stage 1 Task 0；stage 文档停在 roadmap 层，真正执行某 stage 时再用 writing-plans 生成 code-complete TDD 计划。
- **产出**：上述 7 个文件。
- **下一步**：等用户定方向——锁命名 / 起 Cargo 骨架进 Stage 1 / 调整文档。

---

## [2026-06-24] 写根 README + git init + 推送 GitHub（private）

- **做了什么**：
  - 写英文根 `README.md`（项目对外的脸）+ `.gitignore`（Rust/dump 数据/macOS）。
  - `git init -b main`，stage 指定文件（不是 `-A`），首个 commit（10 文件，带 Co-Authored-By）。
  - `gh repo create wikrs --private --push`，创建并推送。
- **为什么**：用户要求 init git + 推 GitHub，先 private，README 写好。
- **关键决策**：README 用**英文**（开源声誉项目，目标读者以英文为主），内部 docs/ 暂留中文；仓库名锁 **wikrs**；License 暂定 dual MIT/Apache-2.0（public 前再放 LICENSE 文件）。
- **产出**：私有仓库 https://github.com/SFARL/wikrs（账号 SFARL，默认分支 main）。
- **验证**：`gh repo view` 确认 visibility=PRIVATE；远端文件树 = 本地 10 文件，无 .DS_Store。
- **下一步**：等用户定方向——锁 crate 名占用核查 / 起 Cargo 骨架进 Stage 1。

---

## [2026-06-24] crate 名核查 + Stage 1 骨架/CI + License 调研 + Stage 1 TDD 计划

- **做了什么**：
  - **名占用核查**：crates.io `wikrs` 可用（HTTP 404，`mwx`/`mwparser`/`unwiki` 也都可用）。锁名 **wikrs**。回填 DESIGN §9。
  - **Cargo 骨架 + CI**：lib+bin（`Cargo.toml`、`src/lib.rs`、`src/main.rs`、`src/dump.rs`、`src/extract.rs` stub）+ `.github/workflows/ci.yml`（fmt+clippy`-D warnings`+test）。本地四件套全绿，`wikrs --help` 可用。
  - **License 调研**：MediaWiki 核心 = **GPL-2.0-or-later**；`parserTests.txt` 也是 GPL。→ 新增 DESIGN §11 + 改 TESTING 层1：wikrs 走 MIT/Apache，**绝不抄 MediaWiki 代码（clean-room）**，**parserTests 不入库、测试时下载**。
  - **Stage 1 TDD 计划**：`docs/superpowers/plans/2026-06-24-stage-1-extractor.md`，code-complete，Task 1–9（dump 流式读 → strip 各 pass → CLI/rayon → 基准 → fuzz）。Stage-1 doc Task 0 标记完成。
- **为什么**：用户要 (1) 做名核查 (2) 进 Stage 1 起骨架+CI 再生成 TDD 计划 (3) 问 MediaWiki license。
- **关键决策**：edition 2021；CLI 先整体 collect（大 dump 再换 bounded channel，已在计划注明）；License 文件先不放，等用户拍板。
- **产出**：commit `521f3a8`，已 push。骨架 4 件套绿。
- **下一步**：执行 Stage 1 计划（subagent-driven 或 inline）/ 放 LICENSE 文件 / 调计划。

---

## [2026-06-24] 搭好 test 框架 + 三个对比基线

- **做了什么**：在写 strip 逻辑前，先把测试/对比框架立起来。
  - **workspace + xtask**：`cargo xtask fetch-parser-tests`（拉 GPL parserTests.txt 到 gitignore 目录，528K/1077 例，不入库）；`bench-compare` 骨架（待 CLI）。
  - **parserTests 框架**：`tests/parser_tests.rs` 写了格式解析器（`!! test/wikitext/html[/php|/parsoid]/end`，忽略 `!! article`），inline 样例 + 真 fixture 加载都过；逐例一致性比对 `#[ignore]`（待 Stage 2 render::html）。CI 无 fixture 时优雅 skip。
  - **parse_wiki_text 对比**：dev-dependency + `benches/compare.rs`（criterion），样例 ~258 MiB/s 基线；wikrs strip 实现后加入同组。
  - **WikiExtractor 对比**：`tools/wikiextractor/`（uv venv，**pin Python 3.10**——3.11+ 因行内 `(?i)` 正则报错）+ setup.sh + README。
  - **样例 fixture**：`tests/fixtures/sample_article.wikitext`（自己写的，非 GPL）。
- **为什么**：用户要先搭 test 框架，并把 parserTests / parse_wiki_text / WikiExtractor 都接成对比。
- **关键决策**：三个对比都是 dev/外部，不进发布物、不沾 license；parse_wiki_text 用原版 0.1.5（编译 OK）；WikiExtractor 3.0.6 + Python 3.10。
- **验证**：fmt + clippy(`-D warnings`, all-targets, workspace) + test 全绿；GPL fixture 和 .venv 确认未入库；对比基准实测出数。
- **产出**：commit `3951c1a`，已 push。
- **下一步**：执行 Stage 1 计划实现 `extract::strip`（实现后对比基准/parserTests 才有 wikrs 这一侧的数）/ 放 LICENSE。

---

## [2026-06-24] bench 脚本 + wikrs-dev-workflow 项目 skill

> 本条用新 skill 定义的格式记录（Change / Tests / Benchmark / Regression），作为示范。

- **Change:** 新增 `scripts/bench.sh`（跑 `cargo bench --bench compare` + 抽 time/thrpt/change 摘要）；新增项目级 skill `.claude/skills/wikrs-dev-workflow/SKILL.md`，把"每改动 → 先写失败单测 → 跑 bench → tests 绿且 bench 无静默回退 → 记 WORKLOG + 刷 README"固化成流程；README 加 "Benchmarks & test status" 公开记分牌。
- **Tests:** 无 Rust 改动；`cargo test --all-features` 仍绿（沿用上次）。
- **Benchmark:** 无 perf 相关改动。基线现值 `parse_wiki_text` ~314 MiB/s（机器较空，相对上次 258 偏高，属噪声，非代码变化）。
- **Regression?** none。
- **关键决策:** bench gate 取"无_无法解释_的回退"而非"必须每次更快"——纠正/新增 case 允许带来**可记录的合理回退**，避免逼着造假或跳过难题；skill 放仓库内 `.claude/skills/`，随项目分发、团队共用。
- **产出:** commit（见下），已 push。
- **下一步:** 用这个 workflow 跑 Stage 1 第一个 Task（先写失败单测）。

---

## [2026-06-24] skill 补提交信息规则

- **Change:** `wikrs-dev-workflow` skill 加"git 提交信息"规则——subject ≤20 字符、且必带 benchmark 数值（新吞吐或 Δ）；详情 + `Co-Authored-By` 入 body。目的：`git log --oneline` 直接当性能历史看。
- **Tests:** 无 Rust 改动，不影响 CI。
- **Benchmark:** 无 perf 改动；最新基线 `parse_wiki_text` 258 MiB/s。
- **Regression?** none。
- **本条 commit 即首例**：subject 走新规则。

---

## [2026-06-24] Stage 1 Task 1：dump 流式读取

- **Change:** 实现 `dump::Page` + `dump::Pages`（quick-xml 0.40 流式迭代 `<page>`，跳 redirect、记 ns、解 XML 实体）；`Page::is_article()` = ns0 且非 redirect。TDD：先写失败单测 → 实现 → 绿。
- **Tests:** 新增 2 个单测（字段解析、ns/redirect 过滤）；`cargo test --all-features` 全绿；clippy `-D warnings` 干净。
- **Benchmark:** dump **不在 benched 路径**（`benches/compare.rs` 目前只测 parse_wiki_text，wikrs `strip` 未实现）。当前基线读数 ~304 MiB/s，相对上次 ±1.5% 属噪声。→ **wikrs 自己的吞吐数从 Task 6（strip 串通）才开始进 commit subject / README。**
- **Regression?** none。
- **备注:** quick-xml 0.40 去掉了 `BytesText::unescape()`，改用 `decode()` + `quick_xml::escape::unescape()`。
- **下一步:** Task 2（`dump::open` 支持 `.xml.bz2` multistream）。

---

## [2026-06-24] Stage 1 Task 2：dump::open（含 .xml.bz2）

- **Change:** `dump::open(path)` 按扩展名透明解压 multistream `.bz2`（bzip2 0.6 `MultiBzDecoder`），否则直读；返回 `Pages<Box<dyn BufRead>>`。
- **Tests:** 新增 `tests/dump_open.rs`（写 `.xml` 和 `.xml.bz2` 各跑一遍，断言解出同一页）；`cargo test --all-features` 全绿。
- **Benchmark:** 仍不在 benched 路径（dump 不进 bench）；沿用 ~304 MiB/s 基线读数，无变化。
- **Regression?** none。

---

## [2026-06-24] Stage 1 Task 3–6：extract::strip 管道串通 ⭐ 里程碑

- **Change:** 实现 `extract::strip` 四个 pass + 编排：
  - `comments`：去 `<!-- -->` / `<ref>…</ref>` / `<nowiki>`（大小写不敏感，leak-free）
  - `templates`：去 `{{…}}` / `{|…|}`（嵌套感知，UTF-8 安全）
  - `links`：`[[A|t]]`→t、`[[File:…]]`→空、`[url t]`→t、裸 url→空
  - `markup`：标题 / 列表符 / 粗斜体 / 残留标签
  - `strip()`：comments→templates→links→markup→collapse 空行
  并把 `wikrs::extract::strip` 接进 `benches/compare.rs`。
- **Tests:** 每个 pass 都有单测（comments×2、templates、links、markup）+ `strip()` 端到端单测 + `tests/strip_snapshots.rs`（insta，已人工核对输出正确）。`cargo test --all-features` 全绿，clippy `-D warnings` 干净。
- **Benchmark:** **首次有 wikrs 自己的数** → `wikrs_strip` ~118 MiB/s vs `parse_wiki_text` ~319 MiB/s。
- **Regression?** none（新代码，无既有基线可退）。**诚实标注：wikrs 当前比 parse_wiki_text 慢**——工作量不同（strip 产出完整 owned 文本、5 趟分配；parse_wiki_text 建借用 AST、不产文本）。**Stage 1 真正要赢的是 vs WikiExtractor（Python，Task 8）**，不是 parse_wiki_text。strip 是诚实未优化基线，单趟化是后续 perf 活，workflow 会跟踪。
- **里程碑:** wikrs 第一次能把 wikitext → 干净纯文本；README 记分牌从 pending 变真实数字。
- **下一步:** Task 7（CLI + rayon 端到端 text/jsonl）→ Task 8（vs WikiExtractor 基准，立"快一个量级"）。

---

## [2026-06-24] Stage 1 Task 7：CLI + 输出 + 转化率指标

- **Change:** `wikrs` CLI（clap）：`--input`、`--format text|jsonl`、`--stats`；`rayon` 并行 strip；`output::to_jsonl`。新增 `extract::looks_clean`（残留 `{{`/`[[`/`{|` 检测）作为"转化率"指标，`--stats` 打印 `pages / clean / %`。
- **Tests:** `output` 单测、`looks_clean` 单测、`tests/cli.rs`（text 输出 + 转化率统计，2 个集成测试）、`tests/parser_tests.rs::stage1_conversion_rate`（跑 1077 真实 case，floor>90%）。`cargo test --all-features` 全绿，clippy 干净。
- **转化率（新指标，回答"test 要不要含转化率"）:** parserTests 1077 例 → **98.1% 干净转化**（输出无残留括号标记）。**诚实标注**：这是"标记有没有漏出来"的宽松下限，**不是正确性**；真正确性比对在 Stage 2（vs Parsoid）。21 个漏标记 case = strip 边界，后续硬化。
- **Benchmark:** strip 未改，~118 MiB/s 不变（CLI/looks_clean 不在 benched 路径）。
- **Regression?** none。
- **下一步:** Task 8（vs WikiExtractor 端到端基准，立"快一个量级"）。

---

## [2026-06-24] Stage 1 Task 8：vs WikiExtractor 端到端基准 ⚡ 命门数字

- **Change:** xtask 加 `make-sample-dump`（从 `sample_article` 生成 N 页合成 dump，**逐标签换行**以喂 WikiExtractor 的行式解析器——单行格式会让它抽出 0 篇）+ 实现 `bench-compare`（构建 release → 分别计时 wikrs 与 WikiExtractor → 算吞吐 + speedup）。
- **Tests:** xtask 编译 + clippy `-D warnings` 干净；既有测试全绿不受影响。
- **Benchmark（命门）:** 8.3 MB 合成 dump（5000 篇）：**wikrs ~0.18 s / 47 MB/s vs WikiExtractor ~3.9 s / 2.1 MB/s → ~22× 更快**（连跑 3 次稳定 22.0–22.1×）。strip 微基准不变 ~118 MiB/s。
- **Regression?** none。
- **意义:** **保底档核心论点"又快一个量级"实测成立（实为 20×+）。** README 头条从"roughly an order of magnitude"改成实测 ~22×。
- **诚实标注:** 合成 dump = 同一篇文章重复，真实异构 dump 比例会变；WikiExtractor 的启动/模板预处理有固定开销，大 dump 上会摊薄——但量级成立。
- **下一步:** Task 9（fuzz + README usage + 首发 0.1.0）。Stage 1 接近收尾。

---

## [2026-06-24] Stage 1 Task 9：robustness/fuzz + README + 0.1.0 收尾

- **Change:**
  - `tests/robustness.rs`：11 种畸形输入不 panic + 2 MB 线性（~150 ms）。**CI 常跑，不需 nightly。**
  - cargo-fuzz 脚手架 `fuzz/`（独立 workspace + root `exclude=["fuzz"]`，不进 CI；`cargo +nightly fuzz run strip` 按需深 fuzz）。
  - README：Usage、Known differences vs WikiExtractor、Robustness、status 更新；新增 `CHANGELOG.md`（0.1.0）。
  - 版本 `0.0.0 → 0.1.0`（Stage 1 feature-complete）；`publish=false` **暂留**（发布是公开动作，待用户拍板）。
- **Tests:** robustness 2 个全绿；全量 19 测试通过，clippy `-D warnings` 干净；确认 fuzz 不进 root workspace（members = xtask, wikrs）。
- **Benchmark:** strip 不变 ~118 MiB/s；2 MB 畸形输入 ~150 ms（线性，非平方）。
- **Regression?** none。
- **⚠️ 待用户决定:** 发 `0.1.0` 到 crates.io 会让**源码公开**——与当前 **private** 仓库冲突。两条路：① 转 public 再发布；② 先留私有，晚点发。我不会擅自 publish。

---

## [2026-06-24] Stage 2 起步：AST + plain 渲染器（thin slice 地基）

- **决定:** **不转 public、不发布**——`PROJECT-HANDOFF.md` 是内部战略备忘，公开到"声誉"项目反而减分；仓库留 **private**，转头做 Stage 2（真正的声誉项目）。GitHub 可见性未改。
- **Change:** 新增 `src/ast.rs`（`Node<'a>` 枚举，`Cow<'a,str>` borrow-friendly：Text/Bold/Italic/Link/Heading/Paragraph + **`Unsupported` 占位**——范围外构造保留原文、配诊断，不假装）；`src/render.rs`（`render::plain(&[Node])`）。先把"AST → 文本"这端立起来，再用 tokenizer/parser 去填（thin vertical slice，避免一上来奔完整引擎淹死）。
- **Tests:** `render::renders_ast_to_plain_text`（手构 AST → 纯文本）。全量 **20 测试绿**，clippy `-D warnings` 干净。
- **Benchmark:** 不在 benched 路径（strip 仍 ~118 MiB/s）。Stage 2 串通后把 `render::plain` 接进 bench 与 strip 对比。
- **Regression?** none。
- **下一步:** tokenizer（wikitext → token 流，最坏复杂度线性）→ parser（token → AST，范围外发 `Unsupported` + Diagnostic）。先做一个最小诚实子集（段落/粗斜体/标题/链接）。

---

## [2026-06-24] Stage 2：tokenizer + 最小子集 parser + diagnostics ⭐

- **Change:**
  - `src/tokenizer.rs`：inline 分词器（Text/Bold/Italic/LinkOpen/LinkClose/Pipe），单趟线性，ASCII marker、UTF-8 安全。
  - `src/diag.rs`：`Diagnostic{severity,code,span,message}` + `Severity`（Error/Warning/Unsupported）——D2 诚实机制落地。
  - `src/parser.rs`：`parse(wikitext) -> Parsed{nodes, diagnostics}`。块级（空行分段 + 标题）+ inline 组装（粗斜体/链接配对，未闭合**降级为文本**不吞后文）。**最小诚实子集**：段落/标题/粗斜体/内链；其余（模板/表格/ref/列表/HTML/预格式）→ `Unsupported` + Diagnostic（保留原文 span，不硬解）。
- **Tests:** tokenizer ×1 + parser ×2（真 wikitext → AST → text 全对；unsupported 块出正确诊断码 `U-TEMPLATE`/`U-LIST`）。全量 **23 测试绿**，clippy `-D warnings` 干净。
- **Benchmark:** parser 暂不在 benched 路径（strip 仍 ~118 MiB/s）；接 `render::plain` 端到端后再进 bench 与 strip 对比。
- **Regression?** none。
- **里程碑:** AST 第一次能从真实 wikitext 长出来；诊断系统就位（范围外报警而非静默）。
- **下一步:** ① parser + `render::plain` 接进 CLI/bench 与 strip 对比；② 接 parserTests 的 `#[ignore]` conformance（让"X% 一致"出真实数）；③ 扩子集（列表/外链…），通过率随之爬。

---

## [2026-06-24] 加 Bliki 为第三对比基线 + DESIGN §12 前人分析

- **背景:** 用户问 wikrs vs "blick" → 实为 **Bliki 引擎**（`info.bliki.wiki`，XWiki MediaWiki Syntax 扩展的底层），mature 的 wikitext→HTML（含模板展开），上游已弃、只剩 XWiki fork。
- **Change:**
  - `docs/DESIGN.md` §12「前人与竞品」：WikiExtractor / parse_wiki_text / **Bliki** / wikitextparser / wikitextprocessor / Parsoid 对比表 + wikrs 三条差异化（Rust 速度 / 诚实诊断 / 新+活跃）。Bliki = "前人倒在活跃维护"的活样本。
  - `tools/bliki/`：`BlikiBench.java`（Bliki 渲染微基准）+ `setup.sh`（coursier 取 11 jar + javac）+ README；jar/编译产物 gitignore。
  - xtask `bench-bliki` 子命令；`docs/TESTING.md` Bliki 进对比基线表 + 命令（顺手刷新 parse_wiki_text/WikiExtractor 过期状态）。
- **Benchmark（新对比）:** 样例 article（wikitext→HTML）：**Bliki ~0.4 MB/s** vs wikrs strip ~118 MB/s → **约 300× 差距**。诚实标注：Bliki 做的多（全 HTML + 模板），非 apples-to-apples；但量级差距强力支撑速度论点。strip 本身不变 ~118 MiB/s。
- **Tests:** xtask clippy `-D warnings` 干净；`cargo xtask bench-bliki` 端到端跑通；wikrs 测试不受影响。
- **Regression?** none。
- **环境踩坑:** 有 JDK15、无 Maven/coursier；Bliki 模板路径缺类 → `TemplateParserError:NoClassDefFoundError`，用 coursier launcher 解全依赖（11 jar）后正常渲染（1476B→3722B HTML）。

---

## [2026-06-25] Stage 2 步骤 1：parserTests 真实覆盖率

- **Change:** `tests/parser_tests.rs::stage2_coverage_rate`——跑 1077 真实 case，报"**零诊断 = 完全支持**"百分比；floor>20% 防回退。README 记分牌加 Stage 2 coverage 行。
- **Coverage（新指标，比 Stage 1 那个 98% 宽松下限有意义得多）:** **24.8%（267/1077）** 在当前最小子集（段落/标题/粗斜体/内链）内零 `Unsupported`、完全支持。
- **Tests:** 新测试绿；`parser_tests` 4 passed + 1 ignored；clippy `-D warnings` 干净。
- **Benchmark:** 无 perf 改动；strip ~118 MiB/s 不变。
- **Regression?** none。
- **下一步（步骤 2）:** 扩子集（外链 / 列表 / `<ref>`…），看 24.8% 往上爬。

---

## [2026-06-25] Stage 2 步骤 2a：外链

- **Change:** tokenizer 加 `ExtOpen`/`ExtClose`（`[http://… …]`，scheme 检测）；parser `make_ext_link`（URL = 首个空格前，其余 = label；裸 url → 空 label，渲染为空，对齐 Stage 1）。复用 `Link` 节点。
- **Coverage:** **24.8%（267/1077）不变**——外链此前未被标 Unsupported（静默当文本漏过），所以这是**正确性 + 诚实性修复**（堵上"声称支持却 mangle"的洞），不是覆盖率增量。下一类（列表）才推高数字。
- **Tests:** tokenizer ext-link + parser `parses_external_links`；15 lib 测试绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **下一步:** 列表（`*`/`#`/`:`/`;`）——会把覆盖率推上去。

---

## [2026-06-25] Stage 2 步骤 2b：列表（flat `*`/`#`）

- **Change:** AST 加 `List{ordered, items}`；`render::plain` 渲染列表（逐项一行）；parser `parse_list`——块内每行单 `*`/`#` → List；嵌套（`**`）/混合/定义（`:`/`;`）仍 → Unsupported（U-LIST）。`flags_unsupported` 测试改用嵌套列表保持 U-LIST 断言。
- **Coverage:** **24.8% → 27.1%（267→292，+25 例）**。简单列表从 Unsupported 变完全支持。
- **Tests:** parser `parses_simple_lists`（含嵌套仍 Unsupported）；16 lib 测试绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **下一步:** `<ref>` / nowiki 等再扩；然后步骤 3（`render::plain` 接进 CLI/bench 与 strip 对比）。

---

## [2026-06-25] 同步 Stage 2 文档 + 测试

- **Change（文档）:**
  - `docs/stages/stage-2-ast.md` 重写：状态"未开工"→"进行中"，加「当前进度（实测）」（支持子集 / Unsupported 清单 / coverage 27.1% / 实际模块），checkpoint+task 标注 ✓/部分/未；记一条已知限制（紧贴正文无空行的标题暂识别不到）。
  - `docs/DESIGN.md` §5 模块树更新为实际布局（多数单文件 `.rs`，Stage 2 模块已建）。
  - `docs/TESTING.md` parserTests 行加「Stage 2 零诊断覆盖率 27.1%」。
- **Change（测试）:** 新增 `tests/parse_snapshots.rs`——Stage 2 AST 路线快照（`parse → render::plain` + 诊断码），干净演示支持构造渲染、范围外 → Unsupported 丢弃 + 诊断（U-TEMPLATE/U-TABLE）。
- **Tests:** 27 测试绿，clippy `-D warnings` 干净。
- **Benchmark:** 无 perf 改动；strip ~118 MiB/s 不变。
- **Regression?** none。
- **顺手发现:** 标题块切分依赖空行 → 紧贴正文的标题漏识别（已记进 stage 文档待修；也解释了真实文章 coverage 偏低）。

---

## [2026-06-25] Stage 2：修块切分（标题自成块）

- **Change:** `blocks()` 现在把 `== 标题 ==` 行也当块边界并自成一块（此前只按空行切，紧贴正文的标题漏识别）。抽出 `heading_parts` helper 共用。
- **Coverage:** **27.1% 不变**——这些 case 此前已零诊断（被当段落里的字面 `==` 文本，无诊断但语义错），所以是**正确性修复**（真实文章标题不再变字面文本），非覆盖率增量。再次印证 coverage ≠ 正确性。
- **Tests:** `isolates_headings_without_blank_lines`；17 lib 测试绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **下一步:** `<ref>` / nowiki / 注释（会真正推高真实内容 coverage——含 ref 的整块现在被整块判 Unsupported）。

---

## [2026-06-25] Stage 2：`<ref>` / nowiki / 注释（inline 跨度）

- **Change:** tokenizer 加 `<` 跨度处理（`tag_span`）：`<ref>…</ref>`/`<ref/>` 与 `<!--…-->` **丢弃**，`<nowiki>…</nowiki>` **留内文**（字面，不再当 markup 解析）——全 borrow-friendly（内文是输入切片，无额外分配）。parser `has_tag` 收窄：ref/nowiki/comment 不再判 U-HTML（交给 tokenizer），其余 HTML 标签（`<div>` 等）仍 U-HTML。
- **Coverage:** **27.1% → 30.4%（292→327，+35 例）**。含 ref/nowiki/注释的块从整块 Unsupported → 完全支持。
- **Tests:** tokenizer 3 例（ref/comment 丢、nowiki 留）+ parser `handles_refs_nowiki_comments`（含 `<div>` 仍 U-HTML）；18 lib 测试绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **下一步:** 步骤 3（`render::plain` 接进 CLI/bench 与 strip 对比）或表格。

---

## [2026-06-25] Stage 2 步骤 3：render::plain 接进 CLI + bench ⭐

- **Change:** CLI 加 `--engine strip|ast`（默认 strip）；`ast` 走 `parser::parse → render::plain`。bench 加 `wikrs_ast`（parse+render）。`tests/cli.rs::ast_engine_extracts_text`。
- **Benchmark（意外好结果）:** 样例上 **`wikrs_ast` ~276 MiB/s vs `wikrs_strip` ~118 MiB/s → AST 路线快 ~2.3×！** 原因：strip 是 5 趟分配；AST 路线 tokenizer/parser/render 借用友好（`Cow`），分配少。AST 还逼近 `parse_wiki_text`（~308），但**同时产出文本 + 诊断**（parse_wiki_text 只建借用 AST、不产文本）。
- **诚实标注:** strip 仍是 CLI 默认——AST 在模板重的真实块上还把整块判 Unsupported 丢掉（输出更稀），strip 把模板剥掉留周围散文。等 coverage 上去，AST 接管默认。
- **Tests:** cli ast 测试；全绿，clippy 干净。
- **Regression?** none。
- **里程碑:** Stage 2 AST 路线端到端在 CLI 跑通，且**比 strip 快**——borrow-friendly 设计兑现。
- **下一步:** 表格 / 更多子集；strip 优化已被 AST 超越（可考虑让 AST 早点接管默认）。

---

## [2026-06-25] Stage 2：HTML 标签分类（透明 / void / 结构）

- **数据驱动:** coverage 测试加诊断码直方图 → 拦路是 U-TEMPLATE(462) 和 U-HTML(334)。模板是 deferred 硬骨头；HTML 是可做的最高杠杆。
- **Change:** tokenizer 加 `tag_kind` 分类（Ref/Nowiki/Transparent/Void/Unsupported）。透明格式标签（`<b>`/`<i>`/`<span>`/`<code>`/`<sub>`… 约 30 种）**丢标签留内文**（内文继续 tokenize，markup 不丢）；void（`<br>`/`<hr>`）→ 空格；结构标签（`<div>`/`<table>`…）仍 U-HTML。parser `has_tag` 改用同一分类（保持一致）。
- **Coverage:** **30.4% → 36.0%（327→388，+61 例）**。U-HTML 334→248。
- **Tests:** tokenizer 3 例 + parser `keeps_inner_of_transparent_html_tags`；19 lib 测试绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变（AST 路线 ~276）。
- **Regression?** none。
- **现状:** 剩余拦路 **U-TEMPLATE(462) 一家独大**（deferred）；其余 U-HTML(248，多为结构标签)/U-TABLE(60)/U-LIST(47)/U-PRE(22)。
- **下一步:** 表格 / 嵌套·定义列表 / pre；模板是终极硬骨头。

---

## [2026-06-25] Stage 2：定义列表（`;` / `:`）

- **Change:** `parse_list` 扩到接受 `*`/`#`/`:`/`;` 任意单层标记（含混合，如 `;term` + `:desc`）；嵌套（多字符标记）仍 Unsupported。
- **Coverage:** **36.0% → 36.8%（388→396，+8）**。U-LIST 47→38。
- **Tests:** `parses_simple_lists` 加定义列表断言；19 lib 绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **下一步:** pre（22，易）/ 表格（60，复杂）。

---

## [2026-06-25] Stage 2：preformatted（前导空格块）

- **Change:** AST 加 `Preformatted(逐行 inline)`；render 逐行输出；parser `parse_pre`——全行前导空格 → 去一格缩进、逐行 inline-parse；含模板/表格/未支持标签的 pre 仍走诊断路径（保持诚实）。
- **Coverage:** **36.8% → 37.4%（396→403，+7）**。U-PRE 22→6（剩 6 个是含模板的 pre，正确仍 flagged）。
- **Tests:** `parses_preformatted_blocks`；20 lib 绿，clippy 干净。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **现状（直方图）:** **U-TEMPLATE(461) 一家独大**；其余 U-HTML(247，结构标签)/U-TABLE(58)/U-LIST(37，嵌套)/U-PRE(6)。简单杠杆基本榨干，剩下是模板（deferred 死结）和复杂的表格 / 嵌套列表。

---

## [2026-06-25] Stage 2：选项 A —— 内联模板"丢弃 + Warning"（不展开）⭐

- **战略前提（讨论后定）:** C（真展开）要重写 preprocessor + parser functions + Lua/Scribunto + 全套模板语料，且会把速度砸到 Bliki 那档（~0.4 MB/s，慢 2 个量级），正中交接文档警告的"淹死"陷阱。**选 A**：丢模板、留散文、发诚实 Warning。
- **Change:** tokenizer 加内联 `{{…}}` 丢弃（brace-match 嵌套）；diag 加 `Diagnostic::warning`（`Severity::Warning`）；parser：`{{` 不再判 Unsupported，非 Unsupported 块含 `{{` → 发 `W-TEMPLATE`；`strip_inline_templates` 让块分类不被模板内部的 `{|`/标签骗到（修 over-flag）。
- **输出（A 的核心价值）:** 含模板的真实块**现在提取出散文**而非整块丢。快照实证：`The planet {{convert}} has '''two''' moons.{{citation needed}}` → `The planet  has two moons.` + `W-TEMPLATE`。
- **Coverage:** 37.4% → **36.7%** —— 是**更诚实**：此前含模板的标题/列表块被当"零诊断完全支持"（却输出字面 `{{x}}`），现在诚实带 Warning → 不再虚高。
- **Benchmark:** `wikrs_ast` 276 → **180 MiB/s** —— 现在真在模板重的块上干活（提取散文）而非跳过；仍比 strip（119）快 ~1.5×，输出好得多。
- **Tests:** tokenizer 2 例 + `drops_inline_templates_with_warning` + 改 `flags_unsupported` + 更新快照；21 lib 绿，clippy 干净。
- **Regression?** none（行为有意改变，全测试覆盖）。
- **意义:** AST 引擎在真实文章上输出像样了，诊断模型多了 Warning 档（丢了什么一清二楚）；距"AST 接管 CLI 默认"更近。

---

## [2026-06-25] Stage 2：AST 接管 CLI 默认（strip 退居 `--engine strip`）⭐

- **Change:** `--engine` 默认 strip → **ast**。`render::plain` 的 `Unsupported` 块**回退到 strip**（best-effort 文本，散文不丢），诊断仍记录"没法结构化"。
- **意义:** **更好的引擎成了默认**——结构化能解的、strip 兜底没法解的、全程诚实诊断。AST 输出 ≥ strip 且更快。Stage 2 的 `render::plain` 正式开始取代 Stage 1 `strip`（交接文档的目标）。
- **Benchmark:** `wikrs_ast` ~174 MiB/s（含 Unsupported 块 strip 兜底的额外开销），仍比 strip（118）快 ~1.5×。
- **Tests:** `extracts_clean_text` 改测 `--engine strip`；cli + 全量绿，clippy 干净，快照不变（表格 strip → 空）。
- **Regression?** none（默认有意切换；strip 仍可 `--engine strip`）。
- **下一步:** 表格（把 cell 文本抠出来）/ 收口发布 / 嵌套列表。

---

## [2026-06-25] Stage 2：表格（简单表 → cell 文本）

- **Change:** AST 加 `Table{rows}`；render 逐行 cell（tab 分隔，行换行）；parser `parse_table`（`{|…|}` / `|-` 行 / `|`·`!` cell，`||`·`!!` 分隔）+ `cell_content`（按 MediaWiki 规则取"属性管道"——`[[`/`{{` 外第一个 `|`——后的内容）。**多行 cell / 非表格行 → None → Unsupported → strip 兜底**（不假装解析）。
- **Coverage:** **36.7% → 39.6%（395→427，+32）**。U-TABLE 100→54（简单表解了，复杂表仍诚实 Unsupported）。
- **输出:** 表格 cell 文本现在抠出来了（快照：表格 → `Property\tValue`，整篇文章只剩 `W-TEMPLATE` 一条诊断）。
- **Tests:** `parses_simple_tables`（属性丢弃、链接 pipe 不误判、多行 cell 仍 Unsupported）；22 lib 绿，clippy 干净，快照更新。
- **Benchmark:** strip ~118 MiB/s 不变。
- **Regression?** none。
- **现状（直方图）:** W-TEMPLATE(368，丢+警告) / U-HTML(301，结构标签) / U-TABLE(54，复杂表) / U-LIST(47，嵌套) / U-PRE(13)。

---

## [2026-06-26] backward-compat ratchet（覆盖率只能涨不能悄悄跌）

- **Change:** 加 backward-compatibility 棘轮。`tests/coverage_baseline.txt` 钉住当前 **427** 个"零诊断"干净通过的 case（**只存名字** —— 派生自 wikrs 的事实，非 GPL fixture 正文，可安全提交）。新增 `coverage_ratchet` 测试：旧 case 退化（曾干净、现在报诊断）→ **硬失败**并列出退化的 case 名；新 case 干净通过但未登记 → 失败并提示 bless。`BLESS_COVERAGE=1 cargo test --test parser_tests coverage_ratchet` 重新生成 baseline。
- **解决的问题:** 单一覆盖率百分比会**掩盖个案回退** —— 某次改动让 10 个新 case 过、同时弄坏 8 个旧 case，% 还在涨但已 break backward compatibility 且看不出来。棘轮把"过了哪些 test"变成 repo 里可审计的名单，每次变动都是一条经审阅的 baseline diff。
- **Tests:** TDD —— 先写纯逻辑单测 `ratchet_diff_reports_regressions_and_additions`（red：函数不存在 → green）；再接集成 `coverage_ratchet`。**planted-regression 实测**：往 baseline 塞一个假名字 → 测试如期 FAIL 并点名该 case → 再 bless 复原。全量绿（lib 22 + parser_tests 6/1 ignored + cli 3 + dump/snapshots/robustness），clippy `--all-targets` 干净。
- **Benchmark:** **仅测试代码改动，`src/` 引擎零改动 → 无性能影响。** 今日机器读数 ast 154–160 / strip 116 / parse_wiki_text 303–305 MiB/s，连跑两次全线同向 −2%/run（含我无法影响的外部 crate parse_wiki_text）→ 系机器负载噪声，非回退；引擎吞吐维持既有 **~174 MiB/s**。
- **Regression?** none（test-only；棘轮本身就是防回退的闸门）。
- **下一步:** 后续每次扩子集/改 parser，先 `coverage_ratchet` 把关，再 bless 把新通过的 case 登记进 baseline（连同 code 一起提交）。

---

## [2026-06-26] Stage 2：嵌套列表（U-LIST 直方图最大可治项之一）

- **Change:** `parse_list` 重写为深度感知的递归构建：每行的 leading marker run（`*#:;`）= 深度，更深的行嵌进上一条浅项。`build_list(lines, depth)` 递归；定义列表（`:`/`;`）仍折叠为无序（保文本，不拆 term/def）。**不规则嵌套**（块从中间深度起、或跳级）→ `None` → 保持 Unsupported，**不臆造缺失的父级**（D2）。render 加 `render_list_items`：嵌套子列表各占一行（`* a / ** b` → `a\nb`），不再把父项文本和子列表黏在一起。
- **Coverage:** **39.6% → 40.2%（427→433，+6 net）**；U-LIST **47→40**。ratchet 如期拦下并点名这 6 个新通过的 case（全是 `Nested lists *` 类，无误判），bless 登记进 baseline。
- **Tests:** TDD —— 先写 `parses_nested_lists`（well-formed 嵌套零诊断 + 结构 + render；混合 marker；不规则嵌套仍 U-LIST），red→green。改两处旧测试（`parses_simple_lists` 删掉"嵌套=Unsupported"旧断言；`flags_unsupported` 把样例块换成 `<div>`/U-HTML，因为嵌套列表已支持）。23 lib 绿、全量绿、clippy 干净、快照不变。
- **Benchmark（含一处诚实修正）:** 本次改动对 ast 路线 **持平**：`change:` −0.3% [−1.2%, +0.6%]，跨零 = 噪声内。但顺手发现 **README 的 ~174 MiB/s 是过期数**：本次 strip(~117)/parse_wiki_text(~305) 都在各自 idle 基线上（机器没负载），ast 实测稳定在 **~155 MiB/s**（连跑 4 次 153–160）。174 是 tables 提交之前的数——tables 把 `parse_table` 加进了 ast 路线却**只重测了 strip、没重测 ast**，于是我上一条 ratchet 还把 155 误判成"噪声"、继续carry 174。**已改正**：README ast 174→**155**、"~1.5× faster than strip"→"~1.3×"。
- **Regression?** 本次改动无回退（per-change 持平）。174→155 的差距**早于本次**、追溯到 tables 提交（ast 路线首次被诚实重测才暴露）——正是 skill 警告的"性能悄悄回退被过期数字掩盖"，现已纠正。
- **现状（直方图）:** W-TEMPLATE(369) / U-HTML(299) / U-TABLE(54) / U-LIST(40，仅剩不规则嵌套) / U-PRE(13)。下一个可治项：U-PRE(13) 或复杂表(54)。

---

## [2026-06-26] Stage 2：透明 HTML 容器标签（最大单次覆盖率跃升）⭐

- **先调查后动手:** dump 了 U-PRE/U-TABLE/U-HTML 三类。**U-PRE/U-TABLE 是死胡同**（误报噪声 + 模板 fostering 边角，0 净覆盖率，见 [[wikrs-upre-deadend]]）；**U-HTML 才是金矿**——247 例里 191 例是"纯 U-HTML、无模板"的干净候选，被 `<div>`(80)/`<center>`/`<blockquote>`/`<p>` 等卡住。
- **Change:** `tag_kind` 把表现型容器标签 `div`/`center`/`blockquote`/`p` 从 `Unsupported` 改判 `Transparent`（单一中枢——同时驱动 `has_tag` 的块级 U-HTML 标记和 tokenizer 的解包）。这些标签无文本语义，丢壳留文，跟 `<code>`/`<b>` 一个待遇。另把 transparent/void 的闭合 `>` 查找改为**引号感知**（`tag_close`）：属性值里的 `>`（如 `<div title="a>b">`）不再截断标签体。
- **Coverage:** **40.2% → 47.1%（433→507，+74）**，**单次最大跃升**。U-HTML 299→174。（U-LIST +7 / W-TEMPLATE +20：解包容器后，原本被 `<div>` 包住的列表/模板浮现出来 → 诚实，我们现在看得更深。）
- **诚实抽查（关键）:** 我把全部 74 个新通过 case 的 **输入→输出逐个看了**。~70 个干净抽文（`<div id=x>HTML rocks</div>`→`HTML rocks`、blockquote 段落、center 格式）。**~3 个是对抗性畸形 HTML**（T4304/T5244 属性安全、odd-caps nowiki）输出有点脏（漏属性尾巴），但**只是文本脏、没有伪造结构**——没越过 D2 红线（"绝不静默重塑成貌似对的结构"）。这是已知边界，记在此。
- **Tests:** TDD `keeps_inner_of_transparent_block_tags`（red→green）；改两个把 `<div>` 当"不支持样例"的旧测试 → 换 `<table>`（仍 Unsupported）。24 lib 绿、全量绿、clippy 干净、快照不变。
- **Benchmark:** ast **~159 MiB/s**（strip 119 / parse_wiki_text 310 都在 idle 基线），相对上次 ~155 **持平**（噪声内）。tokenizer 改动没拖慢——`<div>`/`<center>` 在样例文章里少见，`tag_close` 扫描 ≈ `find('>')` 成本。
- **Regression?** none。
- **现状（直方图）:** W-TEMPLATE(389) / U-HTML(174) / U-TABLE(54) / U-LIST(47) / U-PRE(14)。U-HTML 仍是第二大但已腰斩；剩下的多是 HTML 表格/列表/test 扩展标签 + 模板边角。

---

## [2026-06-26] Stage 2：转写控制标签 `<noinclude>`/`<onlyinclude>`（收尾 U-HTML 干净子集）

- **Change:** `tag_kind` 把 `noinclude`/`onlyinclude` 改判 `Transparent`——这俩的内容在**被渲染的页面本身**上是**显示**的（转写时才有别），所以丢壳留文是对的。**`includeonly` 故意留 Unsupported**：它要**隐藏**内容，而跨块的 includeonly（T8563"被 includeonly 抑制的小节"）在我们的逐块 tokenizer 下会**静默把本该隐藏的内容显示出来** = 违反 D2，所以诚实标记、不假装处理。
- **Coverage:** **47.1% → 47.8%（507→515，+8）**，全是 noinclude/onlyinclude 用例。
- **D2 by construction:** transparent 解包**不可能伪造结构**——它只丢标签、留文本，文本再走正常 parser；最坏是文本不完美（如 noinclude 块内的 `==x==` 被当字面文本而非标题渲染，1 例），但文本不丢、结构不假。所以这类改动天然安全。
- **Tests:** `keeps_inner_of_noinclude_onlyinclude`（red→green，并断言 includeonly 仍 U-HTML）。25 lib 绿、全量绿、clippy 干净。
- **Benchmark:** ast **~161 MiB/s**，`change:` −0.08%（跨零=噪声内）。加两个 match 分支零运行时成本，符合预期。
- **Regression?** none。
- **现状（直方图）:** W-TEMPLATE(391) / U-HTML(159) / U-TABLE(56) / U-LIST(49) / U-PRE(14)。**覆盖率 chipping 已近诚实天花板**：剩下 U-HTML 多是 HTML 表格/列表（黏连风险）/test 扩展标签 + includeonly + 模板边角；U-TABLE/U-LIST/U-PRE 基本是误报+模板 fostering。再往上要么改方向（差分"三个数字"），要么 block 分类器 span 感知。

---

## [2026-06-26] Stage 2：HTML 列表标签（收官 U-HTML 干净 chipping，破 49%）

- **Change:** `tag_kind` 把 `ul`/`ol`/`li`/`dl`/`dt`/`dd` 改判 `Transparent`。**靠源码里 item 之间本就有的换行**（语料里 HTML 列表都是 `</li>\n<li>`）分隔，不合成 bullet——跟 wiki 列表 plain 渲染一个路子（文本上行、无符号）。
- **Coverage:** **47.8% → 49.0%（515→528，+13）**。U-HTML 159→139。
- **诚实抽查（关键，怕黏连）:** 逐个看了全部 13 个新通过 case 的输入→输出。**全干净、零黏连**——每个 case 的 item 间都有源码换行 → "One\nTwo"；唯一的单行 case 只有一个 item（无从黏）。1 例（多重空行）只是间距脏，不是黏连/假结构。transparent 解包本就不会伪造结构（见上一条）。
- **Tests:** `keeps_inner_of_html_lists`（red→green）。26 lib 绿、全量绿、clippy 干净。
- **Benchmark:** ast **~159 MiB/s**，持平（又是纯 match 分支，零成本）。
- **Regression?** none。
- **本会话 U-HTML 战果:** 透明容器(div…) + 转写标签(noinclude…) + HTML 列表，U-HTML **299→139**，coverage **40.2%→49.0%**。**干净 chipping 到此为止**：剩下的 U-HTML(139) 是 HTML 表格/test 扩展标签/includeonly + 模板边角，U-TABLE/U-LIST/U-PRE 是误报+fostering——都不是干净可拿的。**~49% 是不展开模板前提下的诚实天花板。** 下一步应换方向：差分"三个数字"（声誉证据）或 block 分类器 span 感知。

---

## [2026-06-27] Stage 2：层 2 差分谐("三个数字")— wikrs 抽文 vs Parsoid，真实页面 ⭐

- **Change:** 新增 `wikrs::diff` 核心模块（零依赖：分词 shingle 归一化、`precision`/`coverage`、`classify`→三桶 `Faithful`/`Divergent`/`Reported`、`Report` 聚合）+ xtask 两命令：`diff-fetch`（curl 取 wikitext + Parsoid HTML，scraper 抽可见正文，缓存到 gitignore 的 `tests/diff/cache/`）、`diff-report`（离线，逐页 `parse`→`render::plain`→`classify`，出三个数字 + fidelity overlay）。标题列表 `tests/diff/titles.txt`（仅名字、可复现、入库；页面内容 CC-BY-SA 运行时拉取、不入库——同 parserTests 纪律）。
- **真实数据发现（关键）:** 18 篇 featured 文章上，**页级三桶坍缩成 0/0/100**——"Reported" 是页级的，任一越界构造（`{|` 表格 / `<math>` / gallery）就整页标记，而真实 featured 文章必含其一。页级桶**诚实但无信息量**。
- **真正的证据是 fidelity overlay（逐页、与桶无关）:** **mean precision 91.3% / coverage 48.7% / 13-of-18 faithful / 0 empty / 无 precision 离群**。precision 是**保守下限**——~9% 缺口是 `<math>`/实体/分词边界噪声，不是 wikrs garbling（聚类紧、零离群 = 没有静默重塑）。coverage ~49% = 模板展开内容**按设计丢弃**（D4 护城河可视化）。最低几页（Prime number 96 个 `<math>`、Euler 16 个）正是数学页，佐证缺口是归一化噪声而非错误。
- **决策（用户）:** README 头条用 **precision-led**（91/49/faithful/0-silent），页级 0/0/100 桶作为**透明度/诚实层**呈现（每页都标记越界构造 = 和 WikiExtractor 静默出错的对比点）。不改 `classify` 语义——`diff-report` 已同时打印两视图。
- **Tests:** TDD `wikrs::diff` 7 单测（red→green：三桶优先级、precision 子集/空=1.0、coverage 低不致 divergent、`Report` 百分比和=100）。离线集成 smoke `tests/diff_report.rs` 3 例（真 wikitext 走 parse→render→classify：clean prose=Faithful、HTML 表格=Reported、捏造句=Divergent），CI 无需网络。33 lib 绿、全量绿、clippy（`--workspace -D warnings`，含 xtask + scraper）干净、`coverage_ratchet` 不退。
- **Benchmark:** ast **~159 MiB/s**，持平（diff 模块不在 parse/strip 热路；本会话两次 bench 158.2 / 159.9 确认噪声内）。xtask 新增 `scraper` 仅 dev 依赖、不进发布物（`publish = false`）。
- **Regression?** none。
- **落点 & 复现:** `cargo xtask diff-fetch && cargo xtask diff-report`。样本小且 curated——**方法学证据，不是"N 万页"那一跑**。后续：扩样 + 更干净的 truth 归一化（剥 `<math>`/ref、解实体）能把 91% 这个保守数顶上去；block 分类器 span 感知可降页级 Reported 噪声。

---

## [2026-06-27] Stage 2：HTML 实体解码（差分挖出的抽取质量 bug）

- **差分驱动**：层 2 差分挖出 wikrs 把 markup 漏进纯文本输出——precision 缺口的大头是 `&nbsp;` **没解码**（`9.02&nbsp;AU` 输出成字面词 "nbsp"），外加 `<ref name=>` / `[[File:|thumb|alt=]]` / `<math>` 源码泄漏。本次先收最干净最普遍的一个：实体解码。（投机性的"改 truth 归一化"被证伪——剥 truth 只会**降** precision，真正的洞在 wikrs 输出侧。）
- **Change:** 新增 `src/entities.rs`（`decode`：命名实体 nbsp/amp/lt/eacute… + 数字 `&#NN;`/`&#xHH;`；未知/畸形留字面，`AT&T` 不动；`&nbsp;` 归一成普通空格）。接两处：`render::plain` 对最终输出**整体解码一次**；`extract::strip` = `decode(strip_raw)`。渲染器 Unsupported 回退改用不解码的 `strip_raw`，避免双重解码。
- **效果（差分，免重抓——只 wikrs 渲染变了）**：mean precision **91.3% → 91.9%**，faithful **13/18 → 16/18**（Saturn 89.5%→91.3% 等 3 页越过 90% 阈值——nbsp 是普遍因素）。剩余低分页（Prime number/Euler 数学、Mount Everest refs）是 `<math>`/`<ref>` 源码泄漏，列为后续。
- **Tests:** TDD `entities` 4 单测（命名/数字/未知畸形/无 `&` 借用快路）。37 lib 绿、全量绿、snapshot 不变（样例文章仅 1 个 `&nbsp;`，输出一致）、`coverage_ratchet` 不退（解码在渲染期，不动诊断）。
- **Benchmark:** ast **~152 MiB/s**。**justified regression −4~5%**（vs 本会话前 ~159）：实体解码对渲染输出多扫一遍。先前 per-Text-node 解码掉到 ~146（−9%），改成**末尾整体解码一次** + `strip_raw` 免双解码后回到 ~152。strip ~117 持平。
- **Regression?** justified：−4~5% 换正确的实体解码（+3 faithful 页、修掉普遍的 `&nbsp;` 泄漏），值。

---

## [2026-06-27] Stage 2：差分扩样 `diff-sample`（随机 ns0 → 更诚实的代表性数字）

- **Change:** 新增 `xtask diff-sample`（`list=random&rnnamespace=0&rnfilterredir=nonredirects` 抽 N 个随机 ns0 标题，去重、排序、写带 header 的 pin 文件；随机 API 无 seed → pin 结果保可复现）。xtask 加 `serde_json`（已在 workspace lock，无新传递依赖）。入库 `tests/diff/titles-random.txt`（25 篇随机，仅名字）。
- **关键发现（代表性 vs curated）:** 25 篇随机 ns0 vs 18 篇 featured：precision **82.2% vs 91.9%**、coverage **36.6% vs 48.9%**、faithful **8/25 vs 16/18**。更关键——**页级桶不再坍缩**：随机页 **40% 静默 structural-diff**（10 页，precision<90% 且**无诊断**）/ 52% reported / 8% faithful。featured 样本（必含越界构造 → 全 reported）**掩盖了静默发散**。根因：`[[File:|thumb|alt=]]` / `<ref>` / `<math>` markup 在简单页泄漏，但**不触发 Unsupported** → 落进 Y（静默）桶。这正是项目要清零的桶——差分再次证明价值。
- **Tests:** TDD `parse_random_titles` 2 单测（正常 / 坏结构报错）。`cargo test -p xtask` 绿、clippy（`--workspace -D warnings`）干净、全量绿。
- **Benchmark:** 无 perf 相关改动（纯 xtask），ast 持平 **~152 MiB/s**。
- **Regression?** none。
- **下一步（差分点名的真账）:** File/thumb/ref/math 源码泄漏是**静默 structural-diff** 的主因，且简单页无诊断——比覆盖率更该追的正确性工作。

---

## [2026-06-27] Stage 2：堵 File/Category 链接泄漏（静默 structural-diff 40%→4%）

- **差分点名 → 修**：随机样本 40% **静默** structural-diff（precision<90% 且无诊断）逼出真账。
- **先试 File（猜）**：`make_link` 把 `[[File:X|thumb|alt=Y]]` 的参数当 label 文本渲染（leak `thumbalt=Y`）。修：File:/Image: 整条丢弃（镜像 Stage-1 `internal_text`）。**但随机样本几乎没动**（82.2%→82.3%，silent 仍 40%）——别猜，要看 misses。
- **dissect 最低静默页（Lázaro Mazón Alonso 53.7% [D]）→ 真凶是 Category**：misses 几乎全是 `[[Category:…]]` 名字（"category living people"、"1959 births category"…）。wikrs 把 Category 当普通链接渲染出名字，但 Parsoid 放底部分类栏、不进正文 → 短 stub 上 Category 占输出一大半 → precision 崩；长 featured 页正文多、占比小，所以被掩盖。
- **Change:** `is_media_target`→`is_nonprose_target`，并入 `category`（File/Image/Category 都丢；`[[:Category:…]]` 前导冒号=空首段，自然保留为可见链接）。同步 Stage-1 `links.rs`。无分配版（`eq_ignore_ascii_case`，热路每链接一次）。新增 `diff-report` 桶标签（F/D/R）定位静默页。
- **效果:** 随机 25 页：precision **82.2%→92.3%**、**静默 structural-diff 40%→4%（10→1 页）**、faithful **8→20/25**。featured 18 页：precision **91.9%→93.2%**、faithful 16→17/18。
- **Tests:** `drops_nonprose_links`（File/Image/Category 丢、`[[:Category:]]` 留、普通链接留）+ Stage-1 category 断言。38 lib 绿、全量绿、clippy 干净、snapshot 不变、`coverage_ratchet` 不退（丢链接不改诊断）。
- **Benchmark:** ast **~159 MiB/s**，change **+3.6%**（vs 实体解码后的 ~152）——丢 File/Category 链接 = 下游更少文本要渲染，正好抵消实体解码的 −4%；本会话净持平 ~159。
- **Regression?** none（反而回 ~159）。
- **剩余:** `<math>` LaTeX / `<ref>` 源码泄漏（但触发 U-HTML → Reported，非静默）+ 表格 cell 顺序的 shingle 假差。

---

## [2026-06-27] Stage 2：差分扩样到 N=120（可信声誉证据）

- **Change:** `diff-sample --count 120` pin 120 个随机 ns0 标题（入库 `tests/diff/titles-random.txt`，替换原 25 页 demo），fetch 全部、report。25 页是方法学证明，120 页是证据。无代码改动。
- **N=120 诚实数字（比 25 页样本略低，符合预期——更大样本更代表）:** mean precision **88.6%**、coverage 32.2%、faithful **82/120（68%）**、empty 1。页级桶：faithful 43.3% / **静默 structural-diff 9.2%（11 页）** / reported 47.5%。
- **fixes 泛化得到验证:** entity/File/Category 修复通用——120 页上静默 structural-diff 仍只 9.2%（修前 25 页是 40%）。最低分页几乎全是 [R]（体育/统计表格页，cell 顺序 shingle 假差，但**诚实 flagged**），非静默。
- **dissect 最低静默页（List of ambassadors… 58.5% [D]）→ 残余静默主因是 `<ref>` 泄漏**：misses 满是 "ref name"/"ref ref"（大使列表每条目带 ref）。**纠正上一条 worklog 的假设**——`<ref>` 不止在 Reported 页泄漏；某些 list/table 页**不触发诊断却泄漏**（[D] 静默）。下一个 leak 目标（机制待查：跨 block 多行 ref / table-fallback）。
- **Benchmark:** 无 perf 相关改动，ast 持平 **~159 MiB/s**。
- **Regression?** none。
- **下一步:** `<ref>` 静默泄漏（同 Category 的 investigate→fix）；表格 cell 顺序是 metric 精化（非 wikrs bug）。

---

## [2026-06-27] Stage 2：表格多行 ref 防误解析 + 澄清"ref 泄漏"是测试脚手架假象

- **Change:** `parse_table` 遇到**跨行 `<ref>`**（内含多行 `{{cite}}`，其 `|` 续行会被误当表格 cell）就 bail（→ U-TABLE → strip 回退），诚实 flag 而非静默把 citation markup 当 cell 解析（D2）。`has_multiline_ref` 仅在 `{|` 块跑，热路无感。
- **关键澄清（纠错）:** 之前 dissect 出"残余静默 = `<ref>` 泄漏" **是测试脚手架假象**——我的 python misses 脚本把缓存 wikitext 包成 dump XML（转义 `&`/`<`/`>`），dump 往返腐蚀了 `<ref>`→`ref`、`&nbsp;`→`nbsp;`。直接 `parse()` 原始串（`cargo run --example`）输出 `Intro. End.` **干净无泄漏**；`diff-report` 也是直接 parse 原始 `.wikitext`，所以它的 9.2% 从来不是 ref 泄漏。Category/File 的发现仍真实（那些构造无 `<>&` 可腐蚀），唯独 ref 被脚手架骗了。
- **真实的 9.2% 静默 structural-diff:** 可靠 dissect（直接 parse + shingle）显示主因是**表格 cell 的 3-gram shingle 顺序假差**——相邻 cell（人名 + 下一 cell 的 `{{age in years}} years` 的 "years"）拼成跨 cell 3-gram，与 Parsoid 渲染顺序不符。同词不同邻接。**是 3-gram metric 在表格上的局限，不是 wikrs bug。**
- **Tests:** `table_with_multiline_ref_is_flagged_not_silently_mangled`（多行 cite ref → U-TABLE；lead prose 留、cite markup 不泄漏）。新增 1 测试，全量绿、clippy 干净、coverage 528 不变（fixture 无此 pattern）、ratchet 不退。
- **Benchmark:** ast **~158 MiB/s**，持平。
- **Regression?** none。
- **教训:** 别用 dump-包装脚手架测含 `<>&` 的构造——直接 parse 原始串。残余静默是 metric 假差（表格 cell 顺序），要真降它得精化 metric（按行词集 / 句级匹配 / 排除已 flag 的表格），是 diff harness 的事、非 wikrs。

---

## [2026-06-27] Stage 2：差分 metric order-robust 化（静默 structural-diff 9.2%→0%）⭐

- **承上:** 上一条查明残余 9.2% 静默是**表格 cell 的 3-gram shingle 顺序假差**（相邻 cell 拼成跨 cell 3-gram，与 Parsoid 网格顺序不符），非 wikrs bug。本次精化 metric 剥掉这层假差。
- **Change:** `wikrs::diff` 加 `word_precision`（order-independent：wikrs 输出的 **distinct 词**有多少在原文词集里）。`is_faithful` 改为 **shingle-precision ≥ 90% OR word-precision ≥ 97%**——短语匹配（严，抓捏造）或几乎全词命中（顺序无关，表格重排不算发散）。`diff-report` 加 word-precision 行。
- **效果（重测，免重抓——只 metric 变了）:** 随机 120 页 **静默 structural-diff 9.2%→0%（11→0 页）**、faithful **82→106/120（68%→88%）**、**word-precision 97.7%**（shingle 88.6%——差的 9pt 全是表格重排）。featured 18 页：word-precision **99.7%**、faithful **18/18**、0 静默。**0% 静默是头条**：120 真实随机页上 wikrs **从不静默输出原文没有的内容**，剩下都诚实 flag（Reported）。
- **诚实性（关键）:** word-precision OR 对**抽取器**安全——wikrs 不重排正文（按源序输出 text span），唯一重排是表格 cell 扁平化；prose 的捏造仍由 shingle-precision 抓。所以 0% 静默是真的，不是把 metric 放水。
- **Tests:** `word_precision_rescues_reordered_table_cells`（同词乱序→faithful）、`genuinely_different_words_stay_divergent`（异词→divergent）。9 diff 单测、全量绿、clippy 干净、smoke 不变。
- **Benchmark:** 无 perf 相关改动（diff metric 不在 parse/strip 热路），ast 持平 ~158 MiB/s。
- **Regression?** none。

---

## [2026-06-28] Stage 2：parser 健壮性——三个 O(n²) DoS 路径修复（默认引擎）

- **差分外的安全网（TESTING.md 层 3）:** `robustness.rs` 原来只测 `strip`（Stage 1）。给 AST `parse()`（CLI 默认引擎）补上：对抗输入不崩、深嵌套不爆栈、2MB 线性。
- **测试找出真 bug:** `parser_does_not_panic_on_adversarial_input` 跑了 **141 秒**——parser 在对抗输入上 O(n²)。逐 case 计时定位三处：
  1. **撇号 run**（`'`×N）：tokenizer 每位置重数整个 run → O(n²)。修：`.take(3)`（只需知道 ≥3/2/1）。
  2. **未闭合嵌套链接/强调**（`[[a|`×N）：`parse_inline` 每个未配对 opener 都重扫 closer → O(n²)。修：某 closer 变体一旦前方无 occurrence，后续同类 opener 直接 O(1) degrade。
  3. **未闭合模板**（`{{`×N）：tokenizer 每个 `{{` 都 `template_end` 重扫 → O(n²)。修：首个未闭合 `{{` 后置 `no_template`（放 `{{` 分支条件**末尾**，非热路每字符）。
- **效果:** robustness **141s → 0.30s**，三处全线性，加 `assert(<30s)` 防回归。
- **Tests:** `parser_does_not_panic_on_adversarial_input`（13 对抗 case + 30s 上限）、`parser_survives_deeply_nested_links`（5万深不爆栈）、`parser_stays_linear_on_2mb_input`。41 lib 绿、全量绿、clippy 干净、`coverage_ratchet` 不退（纯提速、输出不变）。
- **Benchmark（已确认 ~10%，冷机 A/B）:** 用**未改动的 `strip` 当热控**（af0c5f0 不碰 strip），同机三组配置看 strip-归一化 `ast÷strip`：HEAD~1（改前）=**1.272** → 只换 tokenizer=**1.169** → HEAD（全改）=**1.110**，严格单调。两次单变量切换都指向「新代码更慢」，幅度可叠加（tokenizer ~8% + parser ~5% ≈ **~10%，区间 8–13%**）。这种按「含多少新代码」单调排序不是噪声造得出的——代价真实。绝对值：ast **~135 MiB/s**（strip ~121 的健康态下）。
- **机理（非算法）:** 仍是线性，代价来自 **codegen/寄存器压力**——热路 `inline()` 里 loop-carried 的 `no_template`、`parse_inline` 的 4 个 closer flag，编译器要全程保活，即便本输入上它们从不触发。先前怀疑是噪声/单一文件，A/B 证伪：两文件都贡献。
- **决策（D4）:** **接受**。DoS 安全是正确性/安全属性（非 span-awareness 那种边际打磨），换默认引擎消除 3 个 O(n²) 值这 ~10%；用户拍板「接受代价直接 push」。可选后续（冷机上做）：把 loop-carried flag 改成**循环不变量预判**（如 `inline()` 用一次性 `has_close`）试图抢回，但本会话噪声机上测不准，未做。

---

## [2026-06-28] Stage 2：修多行模板碎裂泄漏（brace-aware 分块器）

- **问题（差分发现）:** 代表性随机样本（120 随机 ns0 页）上，**10/120 页把原始 `{{…}}` 模板标记漏进输出**（干净输出永不含 `{{`），把精度拖到最低 **6.4%**（`2010-11 Maltese…Knock-Out`）。而且**伪装成 U-TABLE**：25 个 U-TABLE 页里 8 个根本没有真 `{|`，差点把我们误导去建表格解析器——precision-led 测量（`examples/diag_tally.rs` + `show_page.rs`，直读 `parse()`）抓住真凶。
- **根因:** `blocks()` 按空行切块，**不认 `{{`**。含空行的多行模板（大 infobox、`{{#invoke:…}}`）被空行切碎：首碎片是未闭合 `{{`，后续碎片是 `|param=` 行。`strip_inline_templates`（分类用）和 `strip_raw`（render 对 `Node::Unsupported` 的回退）都能处理**整段**模板，但都剥不掉未闭合的 `{{` → 首碎片误判 U-TABLE → `Node::Unsupported` → render 漏出模板体。
- **修复:** `blocks()` 加 brace 深度（新 `update_brace_depth`，**按序**扫 `{{`/`}}`，与 `template_end` 同逻辑），空行/标题行只在深度 0 时断块 → 多行模板保持单块、被干净剥除。只动 `src/parser.rs` 一个函数，`render.rs` 不动，保留 borrow/span 模型、线性。spec/plan：`docs/superpowers/{specs,plans}/2026-06-28-template-fragmentation-leak*`。
- **Tests（TDD 先红后绿）:** `blocks_keeps_multiline_template_whole`、`blocks_still_splits_normal_paragraphs`、`multiline_template_is_dropped_not_leaked`；robustness 加 `{{\n\n`×50k 守 brace 路径（线性、0.33s）。44 lib 绿、全量 9 target 绿、clippy 干净。
- **差分验收（120 随机，修前→修后）:** 泄漏 **10/120 → 0/120**；精度 **88.5% → 91.0%**；word-precision **97.7% → 99.3%**；fully-faithful **106 → 115/120**；faithful 桶 52.5% → 57.5%；**0% silent 保持**；coverage 32.2%→32.0%（模板封顶不动，符合预期）。最低精度页 Maltese（6.4%）跌出榜尾，INS_Prachand 20%→44.4% 翻成 [F]。
- **Benchmark（D4 闸）:** `wikrs_ast` **134.01 MiB/s**（strip 热控 125.11，健康；criterion δ 跨零=无变化）。brace 计数是每行一次的廉价扫描，零回归。
- **顺带（README 纠偏）:** 吞吐表更新为 af0c5f0 后的真实值（ast ~152→~134、~1.3×→~1.1×；af0c5f0 的 ~10% 回归当时漏更新 README），随机差分数字更新到修后值。

---

## [2026-06-28] Stage 2：`{|` 表格抽取（精准子集 + grid-bail 保 0% silent）

- **目标:** 抽取能干净解析的 `{|` 表格、缩小 U-TABLE bail。spec/plan：`docs/superpowers/{specs,plans}/2026-06-28-table-extraction*`。
- **组件 1 — `blocks()` 解黏表格:** 新 `update_table_depth`；top-level `{|` 自成块、累积到配对 `|}`（含内部空行），把表格从前后 prose 解黏。`{|` 检测用首字节 guard（`{`/空格/tab）避开正常 prose 行的 `trim_start`。
- **组件 2 — `parse_table` 鲁棒化:** (a) `table_logical_lines`：换行在 `<ref>…</ref>` 内不断行 → 多行 cite 不再碎裂成假 cell，删 `has_multiline_ref` bail；(b) header 行 `!!` 和 `||` 都切（之前只切 `!!`，混用时尾部 `||` 漏成文本）；(c) 表内空行跳过（解黏后空行会进表块）。
- **差分抓 bug（precision-led 又赢一次）:** 首轮验收 diff 抓到 **1 个 silent 页 + 2 个 `||` 泄漏**。`||` 泄漏 = header 混用 `!!`/`||`（修 b）；silent = `Ryley_Music`，但 word-diff 证明它**已验证 faithful**（仅 4 个 token `LGY 21/26/28`，Parsoid 对该网格 cell 渲染不同）——是 dense-grid 的度量边界，不是 garbling。
- **决策（D2，用户拍板）:** 加 **colspan/rowspan grid-bail**——跨格网格无法忠实摊平成 rows×cells，诚实 bail（U-TABLE）而非输出貌似合理却静默偏离的表，保住「0% silent」招牌。代价：bail 偏钝（连带让 ~12 个本可抽的表也 bail）。
- **Tests（TDD）:** 6 个新/改表格+blocks 测试（解黏、内部空行、`!!`/`||` 不泄漏、grid-bail、多行 ref 解析、重写旧 flag 测试）；robustness 加 `{|\n| x\n`×50k（线性）。修了一个 ratchet 回归（T85627 缩进表内空行 → `parse_table` 跳过空行）；ratchet **+1**（`Indented block & table` 现在干净解析，已 bless）。49 lib 绿、全量 9 target 绿、clippy/fmt 干净。
- **差分验收（120 随机，本特性前→后）:** U-TABLE **25→18 页**；coverage 32.0%→31.8%（持平，grid-bail 抵消增益）；精度 91.0%→**91.3%**；word 99.3%、**0% silent 保持**、**0 表格标记泄漏**；fully-faithful 115/120。
- **Benchmark（D4）:** `wikrs_ast` **~129 MiB/s**（strip 热控 ~123，机器偏热；与 ~134 冷基线在噪声内——表格代码对非表格行近零成本，trim 优化未改变 strip-归一化比值，证实非 per-line trim 成本）。无确认回归。
- **诚实结论:** 净收益不大（~7 个非网格表 un-flag、coverage 持平），但 precision-led 流程拦住了 silent 回归、grid-bail 保住了招牌；表格抽取的有界性又一次被证实。简单表抽、网格表诚实 flag。

---

## [2026-06-30] Stage 2：真实 dump 端到端验证（simplewiki 281,799 页）⭐

- **为什么:** 抽取质量在 120 页 curated 样本上爬到头（0% silent / 99.3% word-precision），diff 井抽干。两个卖点里「快」的证据**全建立在合成 dump**（同一篇文章 ×5000）上——README 自己标注「real heterogeneous dumps will differ」。本次拉真实 simplewiki dump（2026-06 快照，349 MB bz2 → 1.67 GB / 1.59 GiB XML，281,799 篇 ns0 文章）端到端验证速度与转化率。**纯测量，无 src/xtask 代码改动**（复用现成 `--stats` / `bench-compare`）。
- **速度（验证且强化）:** 单核端到端 **~150 MiB/s**（144–158，真实异构 XML），10 核 **~380 MiB/s**（368–388）。vs WikiExtractor（全量、同 `bench-compare` harness、同 `-o -` 单流）：wikrs **322 MB/s** vs WikiExtractor **10.2 MB/s = 31.7×**——比合成 22× 还高。**合成 22× 是保守不是虚高**：小输入被 wikrs 进程启动开销主导（16 MB 切片只 5.2×、8 MB 合成 47 MB/s 同理），全量 amortize 后真吞吐才显出来。
- **转化率（真实 = 91.9%，新信号）:** `--stats` 全量 281,799 页 **91.9% clean**（输出零残留 `{{}}`/`[[]]`/`{||}`），vs 合成 parserTests 98.1%。真实文章更脏，~8% leak tail 是 120 页样本从没暴露的真账。
- **leak tail 已定性（下一步目标）:** 逐页 tally——**`]]` 6.7%（18,923 页，绝对主因）**、`|}` 1.3%、其余全 <0.3%。`[[`/`]]` 不对称（0.3% vs 6.7%）点名是**链接闭合 bug 而非泛解析失败**。例页（April / Art / Air / Alan Turing）全是 **File/图片 caption 尾巴带闭合 `]]` 泄漏**——疑似 `[[File:…|thumb|…[[嵌套 wikilink]]…]]`，drop 逻辑匹配到**内层** `]]`，把 caption 尾 + 外层 `]]` 漏出。真实数据上的 #1 正确性 bug，bounded 可修。
- **Tests:** 无（纯测量、零代码改动）；现有全量测试未触动仍绿。
- **Benchmark:** criterion 引擎微基准不变（~134 MiB/s，未改代码）；本条新增的是**真实 dump 端到端**数字（上面），与单文件微基准互补。
- **Regression?** none（无代码改动）。
- **落点 & 复现:** dump gitignored 于 `target/realdump/`；`cargo xtask bench-compare target/realdump/simplewiki-articles.xml`、`./target/release/wikrs --input … --stats`。README「Benchmarks & test status」吞吐/转化率段已更新为真实 dump 数字。
- **下一步（真账点名）:** 修 `]]` File-caption 嵌套泄漏（TDD：red = 嵌套 wikilink 的 File caption 漏 `]]`；green 后重跑 `--stats` 看 91.9% 往上跳）——真实数据挖出的、影响 6.7% 页的 #1 目标。可选：上 enwiki 切片做更硬头条；差分从 dump 自身抽样。

---

## [2026-06-30] Stage 2：修 `]]` File-caption 嵌套泄漏（真实转化率 91.9%→97.9%）⭐

- **承上（真实 dump 点名的 #1 bug）:** simplewiki 全量 `--stats` 挖出 ~8% 页泄漏残留标记，主因 `]]` 占 6.7%（18,923 页）。dissect（`examples/show_page`，直读 `parse`）定位真凶——File/图片 caption 内嵌 `[[wikilink]]`（如 Air 页 `[[File:Fan.jpg|thumb|A [[wikt:fan|fan]] moves air.]]`）。
- **根因（systematic-debugging 定位到码级）:** `parse_inline` 的 `[[` 用 `find` 扁平匹配**第一个** `]]`——对普通链接对，但 File caption 内嵌 `[[…]]` 时，外层 File 链接被内层 `]]` 提前闭合：target 仍是 File→drop，但 `i` 跳到内层 `]]` 之后，caption 尾（" moves air."）当正文输出、外层 `]]` 落入 stray-closer 分支→字面泄漏。**0 诊断 = 静默泄漏**。
- **修复（scoped，保线性）:** 只给**非正文** media/category 链接（File/Image/Category）做深度匹配闭合——`link_close_matches`（一次 O(n) 栈扫，给每个 `[[` 配深度匹配的 `]]`）+ `link_target_is_nonprose`（peek 首 token 的 ns）。命中则把闭合位延到深度匹配的外层 `]]`，交由 `make_link` 整条 drop。**普通链接仍走扁平首闭**（深层嵌套递归保持浅、线性——不动既有 `parser_survives_deeply_nested_links` 的 prose 深嵌套）。深度表**仅在块含 `[[` 时才建**，无链接散文零开销。
- **Tests（TDD 先红后绿）:** `drops_media_link_with_nested_caption_link`（嵌套 caption→空、Body 保留、两层嵌套、`]]` 不泄漏）。robustness 加两条对抗流（`[[File:a|[[x]]`×50k 不平衡 + `[[File:a|[[x]] cap]]`×50k 平衡）守深度表线性。50 lib 绿、全量 9 target 绿、robustness **5.07s**（<30s，线性无 O(n²)）、clippy/fmt 干净、`coverage_ratchet` 不退。
- **真实验收（simplewiki 全量 281,799 页，修前→修后）:** clean **91.9%→97.9%**（+6.0pt）；`]]` 泄漏 **6.7%→0.66%**（18,923→1,862 页，−90%）。残留 0.66% 是诚实底噪（畸形源等），非本 bug。`|}`（1.29%）现为最大残留（表格闭合，下一目标）。
- **Benchmark（D4 闸）:** `wikrs_ast` **无变化**（criterion vs `before` baseline：change p=0.15>0.05，带 −1.1%/+2.3%/+5.1% 噪声内；"No change in performance detected"）。深度表按块建 + 无链接块 gate 吸收成本。cold 基线 ~134 MiB/s 持平。
- **Regression?** none（perf 噪声内、DoS 线性守住、ratchet 不退）。
- **下一步:** `|}` 表格闭合泄漏（1.29%，现最大残留）；可选 enwiki 切片做更硬头条。

---

## [2026-06-30] Stage 2：表格深度计数 brace-aware（`{{…|}}` 不再碎裂表格）

- **承上（`|}` 残留 dissect）:** `]]` 修完后 `|}` 成最大残留（1.29%）。dissect 最低页 Inch：表格 cell 含 `{{frac|1|12|}}`，其 `|}}` 里的字节 `|}` 被 **brace-盲** 的 `update_table_depth` 当成表格闭合 → 表格行中碎裂、内容当正文泄漏、真 `|}` 落单泄漏（0 诊断=静默）。
- **根因:** `update_table_depth` 只数 `{|`/`|}` 字节对，不认 `{{…}}`——模板里的 `|}` 假闭合表格。是**模板碎裂**问题，非表格解析器缺陷（正合 [[wikrs-utable-is-mostly-template-leak]]）。
- **修复（合并单扫 + brace-aware）:** `update_table_depth` + `update_brace_depth` 两次扫描合并成一个 `update_table_brace`——单趟左→右，同跟 `{{`/`}}` 和 `{|`/`|}`，**表格标记只在 brace 深度 0 计**；模板里的 `|}`/`{|` 不再假开/闭表格。brace 状态跨行。删掉旧 `update_table_depth`（无用）。
- **Tests（TDD 先红后绿）:** `table_cell_template_with_pipe_brace_stays_one_table`（`{{frac|1|12|}}` cell 不碎表、不泄漏 `|}`/`{{`/`||`）。51 lib 绿、全量 9 target 绿、robustness 线性、clippy/fmt 干净、`coverage_ratchet` 不退。
- **真实验收（simplewiki 全量，修前→修后）:** clean **97.9%→98.0%**（+0.1pt）；`|}` **1.29%→1.18%**（~307 页）。**收益小且诚实**：`|}` 残留 89%（3338 中 2966 页）**同时泄漏 `||`** = 整张原始表泄漏，多是 colspan/rowspan **grid 表**（按 D2 grid-bail 有意 flag，非本 bug）。`{{…|}}` 只是一小类。
- **为何仍值得:** 修的是**正确的机制**（模板 brace-awareness），零回归、顺手把两次扫描合一（略快、码更简）；`{{frac}}`/`{{convert}}` 在 enwiki 表格里密得多，那边收益应更大。
- **Benchmark（D4 闸）:** `wikrs_ast` **无变化**（criterion vs `before`：change p=0.66>0.05，−0.77% 点估计噪声内）。~134 MiB/s 持平。
- **Regression?** none。
- **决策（停）:** `|}` 残留主体是 grid 表（有意 bail），**不追**——正合 [[wikrs-utable-is-mostly-template-leak]]「修模板消费，别建表格解析器」。extraction-quality 清晰收官：`]]`（+6pt）真赢、`{{…|}}`（+0.1pt）正确小补、grid 表是有意的诚实 flag。

---

## [2026-06-30] 发布前 review 回应：文档诚实化 + 包内容清理（无代码改动）

- **背景:** 用户跑了一轮发布前 audit（publish 闸、包内容、CLI 行为、bench 漂移、文档数字）。逐条对码验证后修正如下；两条 pushback 见后。
- **P0 包污染（修）:** `.agents/`（本会话 harness 生成的 skill 脚手架）出现在 `cargo package --list`。加入 `.gitignore`；验证包清单已干净。
- **P1 bench 漂移（文档修 + 归因纠正）:** README 表仍写 ast ~134 MiB/s 且"faster than strip"；冷复测 ast **~119** / strip **~122** / parse_wiki_text ~306（参照系稳定 → 非机器负载）。**归因：af0c5f0 记录过的 −10% 从未落到 README 表**（README 正文自己写了 −10% trade、表格却没改，自相矛盾）；`before` baseline 在最近两个 commit **之前**就是 ~119，两个 commit 各自 criterion "No change"——**非近期回归**。表改 ~119/~122/~306，措辞改"≈ strip throughput"。
- **P2 数字统一（修）:** ratchet 基线实际 **529** 例（533 行 − 4 注释），README 528→529、49.0%→49.1%；CHANGELOG ~40%→~49%、"1.5× faster than strip"→"≈ strip"；TESTING.md 陈旧的"~82%/40% silent 是下一目标"更新为已修后的 99.3%/0%；顺手修自己上一 commit 留下的 97.9/98.0 不一致。
- **Pushback（两条，已说明理由）:** (1) `publish = false` **保留**——Amazon IP 闸未清，这是防误发的正确保险，翻转是真发布时刻的最后一步；(2) bench 漂移非最近提交所致（证据同上）。
- **Tests:** 无代码改动；`cargo package --allow-dirty --list` 复核干净。
- **Benchmark:** ast ~119 MiB/s（本次冷复测，即 README 新值）。
- **Regression?** none（纯文档/打包卫生）。
- **遗留（已确认、转入后续 commit）:** CLI `filter_map(Result::ok)` 静默吞 dump 错误；CLI 全量 collect 非 constant-memory（实测 max RSS **1.93 GB** on 1.67 GB dump）。均已复现，按用户拍板走"真修"。

---

## [2026-06-30] 修 dump XML 实体静默丢失（quick-xml GeneralRef）⭐ P0

- **发现（review 探针的意外收获）:** 给"CLI 吞错"写复现时，`&bogus;` 没报错而是**整个消失**——顺藤摸出真账：**合法 XML 转义（`&amp;`/`&lt;`/`&gt;`/`&quot;`）全被静默吞**。探针：`A &amp; B` → `"A  B"`、`&lt;ref&gt;cite&lt;/ref&gt;` → `"refcite/ref"`（`<ref>` 还原不了 → **ref 剥除从未在 dump 路径生效**）、`1&amp;nbsp;km` → `"1nbsp;km"`。之前真实 dump 输出里的 `"1.609344nbsp;km"`、`"3br /7br /9"` 就是它的活证据——当时误读成页面内容。
- **为何两套指标全瞎:** `--stats` 只查括号残留（实体丢失不产生括号）；差分走 API raw wikitext、**不经 dump.rs**。真实 dump 的输出文本质量一直比报告的差，而没有任何指标能看见。
- **根因:** quick-xml 0.37+ 把实体引用作为**独立 `Event::GeneralRef` 事件**发出（不再包含在 Text 事件里），dump.rs 的 `_ => {}` 把它们全扔了；`Text` 分支里的 `unescape` 从来没见过实体。
- **修复:** 新增 `GeneralRef` 分支 + `resolve_entity`（五个 XML 预定义实体 + `#NN`/`#xHH` 数字引用，追加进当前 title/text 字段）；**未知实体 = ill-formed dump → `Err`**（不再静默丢字节；page 外的引用如 siteinfo 跳过不误伤）。
- **Tests（TDD 先红后绿）:** `resolves_xml_entities_in_title_and_text`（`AT&amp;T`→`AT&T`、`&lt;ref&gt;` 还原后被正确剥除、`&quot;`/数字引用）+ `unknown_entity_in_page_is_an_error_not_a_silent_drop`。53 lib 绿、全量绿、clippy/fmt 干净、ratchet 不退（parserTests 不经 dump 路径）。
- **真实验收（simplewiki 全量）:** `nbsp;` 伪迹 **→ 0 页**（修前普遍存在）；clean 276,183→**276,303**（+120，`<ref>` 还原后 ref 内 cite 模板被正确剥掉；比率仍 98.0%——本 bug 对括号指标近乎不可见，这正是它藏了这么久的原因）；残留 tally 持平（`{{` 0.06%→0.04%）。吞吐单核 ~145 / 多核 ~350-368 MiB/s，既往噪声带内。
- **Benchmark:** criterion 微基准不涉 dump 路径（无变化）；端到端见上。
- **Regression?** none。
- **教训:** 依赖升级会改事件模型（quick-xml 0.37 的 GeneralRef 拆分），`_ => {}` 兜底分支会把这类变化静默吃掉——dump 侧此前**没有一个带实体的测试**。现在有了。

---

## [2026-06-30] CLI 真 streaming + dump 错误硬失败（review 两项 P1，用户拍板"真修"）

- **问题（review 确认）:** (1) `filter_map(Result::ok)` 静默吞 dump 错误——实体修复后探针显示更糟：Err 后 iterator 状态错乱，**Beta 之后的 Gamma 也静默丢了**、仍 exit 0；(2) CLI 先 collect 全部 pages 再 collect 全部 rendered，**max RSS 1.93 GB**（1.67 GB dump）——库的 `dump` iterator 是 streaming，CLI 把它抵消了，enwiki ~20 GB 会 OOM。
- **修复（重写 `main.rs` 主循环）:** bounded streaming 管线——顺序读一批（`BATCH_PAGES`=4096 或 `BATCH_BYTES`=32 MiB 先到为准），`into_par_iter` 并行渲染，按 dump 序写出，循环。dump 读/decode 错误经 `with_context`（含文件名 + 已读页数）**硬失败**；`--stats` 改为流式累加，输出语义逐字节不变。
- **Tests（TDD）:** `corrupt_dump_is_a_hard_error_not_a_silent_skip`（`&bogus;` dump → exit≠0 + stderr 指明；旧码 exit 0 静默截断=红）+ `streams_articles_in_dump_order`（顺序/过滤/完整性守卫，重写前后都必须绿）。5 CLI 测试绿、全量 10 target 绿、clippy/fmt 干净、ratchet 不退。
- **真实验收（simplewiki 全量）:**
  - **Max RSS 1,932 MB → 96 MB（−95%，19×）**，真 constant-memory（O(batch)）；wall 还略快（5.43→4.71s，分配器压力小）。
  - corrupt dump：`Error: reading dump …(after 1 page(s)) / Caused by: unresolvable XML entity &bogus; in page "Beta"`，**exit 1**。
  - `--stats` 逐字节一致：pages=281799 clean=276303（98.0%）。
  - 吞吐：单核 **~150-152**、多核 **~376-387 MiB/s**——与改前噪声带重合，streaming 零代价。
- **Benchmark:** criterion 全部噪声内（ast ~119、strip ~120、参照 ~304）。
- **Regression?** none（内存大赢、吞吐持平、行为守卫绿）。
- **发布面意义:** review 的两个 P1 清零——"honest"叙事在 CLI 层不再有反例（错误必响、不静默截断），"handles Wikipedia dumps"在内存上名副其实（enwiki 全量现在可行）。CHANGELOG/README 已同步（constant-memory 表述现在是真的）。

---

## [2026-07-01] parse() fuzz target + 首小时抓到的 UTF-8 切片 panic ⭐

- **背景（最终 review 缺陷 #2）:** fuzz 只覆盖 strip，而 **parse 是 CLI 默认引擎**、还出过三个 O(n²)。手写对抗用例能抓的早抓完，coverage-guided 才能抓下一个。
- **Change (1) — 新 fuzz target:** `fuzz_targets/parse.rs` 覆盖默认引擎**全路径**（`parse` → `render::plain`，不只 parse）；seed corpus 4 个（样例文章 + 表格/嵌套 media/混合构造）。nightly + cargo-fuzz 0.13.2。
- **战果（冒烟 60 秒即中）:** `parser.rs:682` **UTF-8 字节切片 panic**——`strip_inline_templates` 消费**未闭合 `{{`** 时 +1 字节步进，在 `i+1≥len` 退出可停在**多字节字符中间**（fuzzer 变异样例文章的 `m/s²` 命中），`seg=i` 后 `&s[seg..]` 崩。最小复现 `parse("{{a²")`。**CLI 可达**：真实页面"未闭合模板 + 块尾多字节字符"即触发（simplewiki 28 万页侥幸没踩，enwiki 700 万页大概率有——幸好在 enwiki 全量跑之前修了）。
- **Change (2) — 修复:** 加 `closed` 标记：模板未闭合 → **吞到块尾**（`i = b.len()`，与 `blocks()`/tokenizer 语义一致——之前停在最后一字节本就是意外行为），`seg` 永在字符边界。
- **范围澄清:** render 路径上未闭合 `{{` 以字面文本泄漏 + W-TEMPLATE flag 是**预先存在**的 tokenizer degrade 行为（被标记、非静默、`--stats` 里 0.04% `{{` 残留即此类），另案不捆。
- **Tests（TDD 先红后绿）:** `unclosed_template_with_trailing_multibyte_does_not_panic`（最小 `{{a²` + Infobox 形 + 闭合模板对照 + e2e W-TEMPLATE 断言）。54 lib 绿、全量 10 target 绿、clippy/fmt 干净、ratchet 不退；原 crash 输入 fuzzer 重放通过；再挂 25 分钟 fuzz 续找下一个。
- **Benchmark:** ast **~121 MiB/s**（`closed` 一个 bool，噪声内零回归）。
- **Regression?** none。
- **教训:** 字节步进扫描 + `&s[i..]` 切片的组合必须证明 i 在字符边界——`update_*_depth` 系只数不切所以安全，`strip_inline_templates` 切了就中招。全库同类组合已过目仅此一处。
- **补记:** 修复后续跑 25 分钟 coverage-guided：**26,017,780 次执行零 crash**。

---

## [2026-07-01] 全量 enwiki 验证：7,189,653 页 / 98.0% clean / 210 MB RSS ⭐⭐

- **背景（最终 review 方向 #1）:** streaming CLI（96 MB RSS）让全量 enwiki 首次可行。下载 `enwiki-latest-pages-articles-multistream.xml.bz2`（2026-06-02 快照，**26,437,250,146 字节**校验一致），**不解压**、直接流式喂给 `--stats`，`/usr/bin/time -l` 同录内存。跑在 HEAD=1aaf011（含 fuzz 修复——700 万页里"未闭合模板+块尾多字节"几乎必然出现，晚修几小时这一跑就崩）。
- **结果（三断言全兑现）:**
  - **pages=7,189,653 clean=7,043,750 = 98.0%**——与 simplewiki 全量**完全一致**（98.0%）。抽取质量跨语料泛化，不是小 wiki 特调。
  - **Max RSS 210 MB**（220,348,416 字节）：输入 ×16（26.4 GB vs 1.67 GB 未压），内存仅 ×2.2（210 vs 96 MB）——O(batch) 不是 O(dump)，constant-memory 在真实规模成立。差额来自 32 MiB 字节帽下更大的批 + enwiki 单页更大。
  - **Wall 38.1 分钟**（2283.55s；user 2767.69s → 并行度仅 1.2）。**瓶颈 100% 是单线程 bz2 解压+XML**（一核全程钉死，渲染核吃不饱）——与预判一致。0 崩溃、0 错误、exit 0。
- **吞吐口径（诚实）:** 26.4 GB 压缩 ÷ 38.1 min ≈ **11.6 MB/s（压缩计）** ≈ 3,150 页/秒。与 WikiExtractor 的对比数字**仍以 simplewiki 全量为准**（32×，同 harness 实测）；enwiki 上没跑 WE（预计小时级），不发未实测的对比。
- **下一个速度台阶（已点名）:** multistream 格式本身就是几万个独立 bz2 流 + 索引，**并行解码**可把 38 分钟压到渲染瓶颈的 ~5-8 分钟。远期项。
- **Tests:** 无代码改动（纯测量）。
- **Benchmark:** criterion 不涉；端到端见上。
- **Regression?** none。
- **落点:** dump gitignored `target/realdump/enwiki-articles.xml.bz2`（26.4 GB，磁盘紧可删——`curl` 可复取）。README 已更新（状态行 + 转化率 + CLI 内存句）。

---

## [2026-07-01] 并行 multistream 解码：enwiki 38 min → 7.4 min（5.1×）⭐⭐

- **背景（review 远期项，enwiki 跑完点名的瓶颈）:** 38 分钟里 bz2 解压+XML 单线程钉死一核（user/real=1.2）。multistream 格式**本来就是**几万个独立 bz2 流（每 ~100 页一个）+ 官方索引（`offset:pageid:title`）——并行解码是它的设计用途。
- **Change:** `dump.rs` 新增 `open_multistream(dump, index)`：`multistream_ranges` 解析索引成流字节区间（含索引不列的头部流和尾流；去重、单调校验、越界即 bail"拿错索引"）；`ParallelBzReader: Read`——N 个 worker（`available_parallelism`−2，clamp [2,12]）各自 `File::open`+seek+`MultiBzDecoder` 解各自流区间，`sync_channel(2×threads)` 回传，读端按序重组（乱序暂存 map，容量被通道界住）。**纯 std**（thread + mpsc），零新依赖；`Pages` 迭代器完全不动——并行读出的字节流与顺序路径逐字节一致。worker 出错 → `io::Error` 上浮 → CLI 硬失败（不静默丢 100 页）；worker 早退 → recv Err → 显式报错不悬挂。CLI 加 `--index`（可选，给了就并行）。
- **Tests（TDD 先红后绿）:** `parallel_multistream_matches_sequential`（24 流×3 页、变长 body 逼真乱序，并行 vs 顺序逐页比对 title/text/ns + 实体过并行路径）+ `corrupt_multistream_chunk_is_an_error`（中段流损坏 → Err 非跳过）。fixture 用 `bzip2::write::BzEncoder` 现场造多流 dump + 带重复 offset/冒号 title 的索引。56 lib 绿、全量 10 target 绿、clippy/fmt 干净、ratchet 不退。
- **真实验收:**
  - **simplewiki-multistream（379 MB）:** 顺序 33.05s → 并行 **6.70s（4.9×）**，stats 行逐字一致，RSS 212 MB。
  - **enwiki 全量（26.4 GB，7,189,653 页）:** **2283.6s → 446.4s = 7.44 分钟（5.1×）**，`pages=7189653 clean=7043750 (98.0%)` 与顺序**完全一致**，0 崩溃。并行度 user/real **1.2 → 7.2**。
  - **内存（诚实）:** 并行峰值 **558 MB**（vs 顺序 210 MB）——2×threads 在途 chunk + 重组缓冲，仍是 **O(threads×chunk) 有界**、非 O(dump)；换 5.1× 值得，两个数字都进 README。
- **Benchmark:** criterion 不涉（解码路径不在微基准）；端到端见上。
- **Regression?** none（顺序路径原样保留为默认；`--index` 纯增量）。
- **下一瓶颈（如再追速度）:** 单线程 XML 解析线程成为新长杆（decode workers 会等它）——再往上要么并行 XML 分片，要么把 `Pages` 下推到 worker 内（每流独立 parse），后者改动大、收益 ~2×,先不动。

---

## [2026-07-01] 文档刷新 + 发布差距盘点（决策：速度线到此收官）

- **决策（用户拍板）:** **不追 per-stream XML 并行的下一个 ~2×**（7.4 → 估 3-4 分钟）——需要把 `Pages` 下推进 worker、错误语义重梳,架构手术级改动;7.4 分钟的头条已够硬,边际不值。速度线收官。
- **文档刷新（对齐现状）:** `stages/stage-1` 状态 未开工→✅ 完成（含完成快照）;`stages/stage-2` 加 2026-07-01 里程碑快照、528/49.0%→529/49.1%、直方图标注快照日期;`TESTING.md` 覆盖率 49.1%、WikiExtractor 行更新为全量 simplewiki 32×（注明合成 22× 的小输入偏差）、对比基线表**新增"真实 dump 全量验证"行**（enwiki 98.0%/7.4min 及其挖出的三个修复）;`DESIGN.md` 顶部加"现状快照"批注（正文保留作立项背景）+ 工作名标注 crates.io 可用。
- **crates.io:** `wikrs` 名称**确认未被占用**（API 查询 does not exist）。
- **Tests/Benchmark:** 纯文档,无代码改动;criterion 不涉。
- **Regression?** none。

---

## [2026-07-01] 发布预备：库 API 收窄 + rustdoc（发布清单最后一个代码活）

- **问题（最终 review 缺陷 #3）:** lib.rs 把全部 10 个模块 `pub` 出去——`diff`（差分 harness）、`output`（CLI 序列化）、`tokenizer`/`entities`（实现细节）全会冻进 0.1 的 semver 契约;全库零 doctest、无 missing_docs lint。
- **Change:**
  - **真收窄:** `tokenizer`/`entities` → `pub(crate)`（消费者仅 src 内部,grep 证实）——从公共 API 消失。
  - **标注内部件:** `diff`/`output` 保留 `pub`（xtask/集成测试/bin 在 crate 外消费）但 `#[doc(hidden)]` + "no semver promise" 注释。
  - **公共面定格 6 模块:** `ast`/`diag`/`dump`/`extract`/`parser`/`render`。
  - **文档:** crate 根新写 quick-start **doctest**（parse→plain + strip,真编译真跑）;开 `#![warn(missing_docs)]` 并清零 31 处缺口（AST 字段/变体、Diagnostic 字段、Page 字段、Parsed 字段等,tokenizer 内部化后自然消掉大半）。
- **决策依据:** 消费者地图先行——`grep` 全仓定位每个模块的 crate 外用户,有则 doc(hidden)、无则 pub(crate),不猜。
- **Tests:** doctest +1（crate 根示例）;`cargo check --all-targets` 全编译（xtask/bench/example/fuzz 无一破）;全量 10 target 绿、ratchet 不退、fmt/clippy 干净;`cargo doc --no-deps` **0 警告**。
- **Benchmark:** ast **~120 MiB/s**（纯可见性+文档改动,噪声内持平）。
- **Regression?** none。
- **发布清单状态:** 代码活清零。剩：英文化决策（TESTING/DESIGN 核心节）、WikiExtractor 公平性脚注核查、以及 Amazon 闸后的机械动作（push→CI→翻 publish→dry-run→tag→publish）。

---

## [2026-07-01] 发布前最后两个🟡：WikiExtractor 公平性核查 + 核心文档英文化

- **闸况（用户确认）:** Amazon IP 闸**已清**,全量发布授权。协议维持 MIT OR Apache-2.0（经"会不会亏"讨论确认:声誉项目,商用采用是赢不是亏;独立作者永远保留未来改道权）。
- **公平性核查（32× 可以公开喊）:** 读 WikiExtractor 源码 + 实测双确认——它默认 `cpu_count()−1` = 本机 9 个 worker 进程,且 map/reduce 架构在 `-o -`（stdout）下照样并行;切片实测 default 1.11s vs `--processes 1` 2.44s（2.2×）。**32× 是并行对并行**,非 wikrs-并行 vs WE-单核。README 增公平性脚注。
- **英文化（README 承诺兑现）:** `DESIGN.md`、`TESTING.md` **全文译英**（保留 §编号与 D1–D4 决策标签——代码注释/WORKLOG 均引用;顺手把 §12 的 ~22× 更新为实测 32×、§8 标注 7.4 分钟已达成、TESTING 基线表同步 enwiki 行）。`stages/`、`PROJECT-HANDOFF`、`WORKLOG` 定位为**内部开发史（中文）**,各加一行英文指路头注;README 文档表标注语言并删除"将翻译"承诺句,状态段改为"Issues and discussion welcome"。
- **Tests/Benchmark:** 纯文档;套件在 HEAD 绿。
- **Regression?** none。
- **下一步:** 发布机械动作——翻 `publish`、CHANGELOG 定日期、`cargo publish --dry-run`、tag v0.1.0、push、`cargo publish`、repo 转公开。

---

## [2026-07-02] v0.1.0 全线发布 + 发布后 review → v0.1.1 补丁

- **v0.1.0 上线（三线齐发）:** crates.io（用户 `cargo publish`,API 验证 live）、GitHub 公开 + Release tag、MediaWiki [Alternative parsers] 名录词条（按该表实际格式排版;"Complete implementation" 诚实填 `{{no}}`——完整度谦虚一格让其余数字更可信,拒绝了 almost 的提议）。r/rust 与 HN Show HN 的发帖稿已备好待用户择时发。
- **发布后 review（用户跑的第二轮 audit）→ 逐条验证后修:**
  - **P0 澄清（归因纠正）:** dry-run 的 `0.1.0 already exists` 警告**不是缺陷**——当前树与已发布版完全一致,警告是预期;但 P1/P2 修复构成新内容 → 按补丁版流程 bump **0.1.1**。
  - **P1（真,我漏的）:** README 状态行仍写 "Not yet on crates.io"、路线图仍写 "unreleased"——crate 已 live,已改为 crates.io 徽标句 + `cargo install wikrs`/`cargo add wikrs`,Usage 段补安装路径。
  - **P2a（真）:** README 引用被 `exclude` 的 `scripts/bench.sh` 和 `WORKLOG.md`——crates.io 包内断。bench 指引改 `cargo bench --bench compare` 为主,WORKLOG 链接改 GitHub 绝对地址并标注 repo-only。
  - **P2b（真,补覆盖）:** `--index` 只有 dump 层单测、无 CLI 端到端。新增 `index_flag_parallel_decode_matches_sequential`（tests/cli.rs 内自建 3 流 multistream fixture + 索引,过真实二进制跑两遍,断言 **stdout 逐字节一致** + 6 篇按序）。
- **Tests:** 6 CLI 测试绿、全量 10 target 绿、fmt/clippy 干净、ratchet 不退;`cargo publish --dry-run` @0.1.1 干净（54 文件 / 122.2 KiB）。
- **Benchmark:** 无代码改动;criterion 不涉。
- **Regression?** none。

---

## [2026-07-02] Stage 3 改向 + `--format sections` 落地（LLM 输出线第一步）⭐

- **方向重议（用户拍板,文档化于 stages/stage-3-llm-output.md）:** 场景明确为 **LLM 数据管线**（RAG 切块 + Markdown 语料）,HTML 无消费者 → **HTML 方案否决**（原实现留档 `feat/stage3-html`,stage-3-html.md 挂 superseded 头）。上午回滚的教训同时修正了论证:"HTML 是信息超集"对 wikrs AST 不成立（9 节点 GFM 全装得下）;"MD 没有 ground truth"不对——**往返差分**（render::markdown → pulldown-cmark 独立解析 → 比对源 AST）就是外部锚点,且可 fuzz。Markdown 排下一 session,**harness 先红后绿**。
- **Change:** `output::to_sections_jsonl` + CLI `--format sections`——每页一行 `{"title", "sections":[{level, heading, text}]}`,平铺切分（每个顶层 Heading 开新 section,层级由 level 携带）;导语 level 0/空 heading,页面以 heading 开头则不发空壳;连续 heading 保留空 text;空页 sections 为空数组。**零新渲染语义**:这是 AST 序列化不是翻译——text/heading 走已被差分锚定的 `render::plain`,level 是 parser 既有受测语义（`==`→2）,故自写单测即充分判据,与 ground-truth-first 不矛盾（论证进 stage 文档）。边界拒绝:`sections+strip`、`sections+stats` 显式 bail。
- **Tests（TDD 先红后绿）:** 5 个 output 单测（平铺+导语、无导语、连续空 section、heading 内联格式/实体过 plain、真 parser 集成断 level 0/2/3）+ 2 个 CLI e2e（逐行 serde_json 回解、字段断言;strip/stats 拒绝对）。**87 测试全绿**、fmt/clippy 干净、ratchet 不退（parser 未动）。
- **真实验收（S3）:** 全量 simplewiki 281,799 页 `--format sections`——**每行 JSON 合法、schema 全符、0 坏行**,平均 3.3 sections/页,端到端 **4.81s**（text 4.67s,成本 ~3%）。
- **Benchmark:** criterion 噪声内（ast ~123 MiB/s、参照 ~305）;sections 只在新格式分支,不碰既有热路径。
- **Regression?** none。
- **下一步（M1-M4）:** `render::markdown`——先建 pulldown-cmark 往返 harness（dev-dep）,对桩渲染器跑红,再写语义;fuzz 同一性质;`Unsupported` 用 fenced block 可见标记;CLI `--format markdown`。

---

## [2026-07-02] v0.2.0 发布（sections JSONL 上线）

- **发布内容:** `--format sections`（LLM/RAG 结构化输出）——0.1.1 → **0.2.0**（新功能,minor bump;xtask path-dep 同步）。
- **机械动作全绿:** 预检三件套（87 测试）→ bump 提交 → `cargo publish --dry-run` 干净 → push main（18fd5bf..f00eb34）→ tag `v0.2.0` → `cargo publish` **已上 crates.io**（API 验证 max_version=0.2.0）→ GitHub Release 建好（notes 含 schema 契约与全量验收数字）。
- **Tests/Benchmark:** 发布不涉代码;HEAD 即 39819bd 的验证状态（87 绿、ast ~123 MiB/s）。
- **Regression?** none。

---

## [2026-07-03] Stage 3 M1：markdown 往返 harness 落地（对桩渲染器，刻意全红）⭐

- **机制（计划 §0，回答"准确性怎么比"）:** 双侧映射进共享规范形 NF 再断言相等——wikrs 侧 `mdnorm::from_ast`（声明意图,人审契约表）,pulldown 侧 `我们的 markdown → pulldown-cmark 事件流 → NF`（独立 GFM 实现眼中的实际含义）。渲染器不能给自己打分;层级错、转义漏、结构走样全部由外人裁决。与渲染器只共享 md_href+实体解码（本身就是契约条目）,需要独立裁决的（转义/缩进/fence/层级算术）不共享。
- **Change:** `src/mdnorm.rs`（doc-hidden:NF 类型、from_ast、normalize_inlines——空白折叠+同格式合并+拍平 Bold/Italic 嵌套序、md_href）;`render::markdown` 桩（空串）;`tests/support/pulldown_nf.rs`（事件流→NF,`#[path]` 与将来 fuzz 共享;我们从不发的事件一律 panic 响）;`tests/markdown_roundtrip.rs`（手工 9 用例含转义炸弹 + 样例文章 + parserTests 全语料,软跳过策略同既有 harness）。pulldown-cmark 0.13.4 仅 dev-dep,不进发布依赖。
- **红的证据（M1 完成标志,量化）:** 手工 **9/9 FAIL**、样例文章 FAIL、parserTests **805/1071 FAIL**（266 平凡通过=空 AST）。mismatch 输出带三段（markdown/intent/actual）,M2 靠它逐个修。
- **Tests:** 61 lib 绿(mdnorm 编译入库);harness 三测刻意红,其余全绿;fmt/clippy 干净。
- **Benchmark:** 不涉（桩+测试设施,热路径未动）。
- **Regression?** none。

---

## [2026-07-03] Stage 3 M2：render::markdown 实装,往返 harness 全绿（1071/1071）⭐⭐

- **Change:** `src/render/markdown.rs` 实装——从 mdnorm 归一化 run 渲染（源头消灭 `***` 相邻歧义）、`*` 族 emphasis、紧列表、自适应 fence 长度、GFM 管道表格（row0 为表头）、`Unsupported` → ```` ```wikitext ```` fenced 块逐字保源。
- **红→绿修掉的 7 个真问题（每个都是 harness/独立裁判抓的,自写测试全会放过）:**
  1. **裁判侧**:紧列表项文本在嵌套块 Start 前未冲进所属 item,漏进子列表（pulldown_nf 状态机 flush）。
  2. **契约**:"空白不携带样式"——样式 run 首尾空格剥成普通 run（`* and *` 在 CommonMark 里永远解析不出斜体,这是 markdown 的表达边界,进契约表）。
  3. **契约**:merge 跨缝后二次 collapse（被丢弃 File 链接留下的双空格）。
  4. **md_href**:先实体解码（MediaWiki 标题语义,`[[WW&nbsp;II]]`→`WW_II`）+ `&`→%26（**真发现:markdown 目标里的 `&nbsp;` 会被任何 MD 消费者二次实体解码**——不修的话内链在下游全变形）。
  5. **渲染器**:`**x***, even*` 三连星构成单 delimiter run,整体侧翼判定使剩余星无法开斜体→字面泄漏;修:紧跟 `*` 且标点开头的斜体换 `_` 族（run 分离,各自判侧翼;带下一 run 前瞻,`_` 不能 intraword 闭合）。已知理论缺口:前`*`+标点开头+后接字母三重命中时保 `*`,fuzz 盯守。
  6. **渲染器**:同类型相邻列表隔单空行会被 CommonMark 合并成一个列表;修:交替 bullet（`-`/`*`、`1.`/`1)`）,换字符即开新列表（顶层与 item 内子列表序列同规则）。
  7. **契约**:GFM 表格强制矩形（表头定列数）——行按最大宽度补空 cell 比对（from_ast 与渲染器同步）。
- **Tests:** harness 三测全绿:手工 9/9、样例文章、**parserTests 1071/1071**;全量 90 测试绿、fmt/clippy 干净、ratchet 不退。
- **Benchmark:** 本轮机器噪声明显——**参照基线 parse_wiki_text 同步 -11%**（306→261,第三方 crate,不可能被本改动影响）,strip 同幅度;热路径 git diff 零改动（markdown/mdnorm 纯新增面）。判定:环境噪声非回归;M4 收尾时复测确认并以复测数为准。
- **Regression?** none（待复测背书）。

---

## [2026-07-03] Stage 3 M3：fuzz 往返性质——8 个真发现,15 分钟 214 万次执行零 crash ⭐⭐

- **Change:** `fuzz_targets/markdown_roundtrip.rs`——任意输入 `parse → render::markdown → pulldown-cmark → NF 比对源 AST`,断言相等（`#[path]` 复用 tests/support/pulldown_nf.rs;pulldown-cmark 进 fuzz workspace 依赖）。种子复用 parse 语料 24,218 个。
- **fuzz 驱动修掉的 8 类真问题**（每个都是 1071 条 parserTests 语料没覆盖到的,证明 fuzz 这一层不冗余）:
  1. `{|`+空行 → **零 cell 表格**渲染出垃圾 `|\n|`（契约:零列表格丢弃）。
  2. **NUL 字节**:CommonMark 输入归一化 U+0000→U+FFFD,intent 侧没做（契约:文本/code 同步 NUL 归一;外链 href 控制字节 %XX）。
  3. `''\x00''q` → **样式 run 标点/符号收边**在侧翼规则下无法闭合（`*hot!*x` 同类,真实 prose 可命中）——根治:「样式 run 边缘非字母数字字符不携带样式」进契约,剥后定界符边界恒有效,连带删掉 M2 的 `_`-回退机制（简化）;**顺序修正**:必须先 merge 再 peel（pulldown 在实体处拆 Text 事件,先 peel 会错剥属于样式短语的孤立标点——case #940 抓的）。
  4. **外链 URL mojibake**:md_href 外链分支按字节迭代 UTF-8,多字节字符碎成 Latin-1（`ǲ`→`Ç²`）——改 char 迭代。
  5. **嵌套链接**（内链 label 含外链,合法 wikitext）markdown 无法表达——契约:label 内链接拍平成文本;空 target `[[]]` 拍平。
  6. 文本尾 `!` + 链接 → **拼成图片语法** `![…](…)`——发射前回退转义 `\!`。
  7. item 文本 `|` + 子列表行 `- |` → **凭空拼出 GFM 表格**（`- ` 恰好是合法分隔行 cell）——`|` 全语境转义。
  8. **空项列表打断段落**被 CommonMark 禁止（父项文本+首子列表空项 → 并成续行）——先发空行结束段落（松紧列表已归一化);零内容零子列表的 item/列表整体丢弃进契约。
  另:外链 href 的 `\`（转义闭括号）、"形如实体"的 `&`（`&#9;` 会被 MD 消费者二次解码）→ %XX/%26,字符级变换全部收拢进 md_href 单点（渲染器 push_href 只做角括号包裹,职责越界即裁判抓）。
- **战果:** 修完后 **15 分钟 coverage-guided:2,139,005 次执行零 crash 零断言失败**;harness 全程保持 1071/1071 绿。契约表全部新条款回写计划文档 §0（人审锚点与实现同步）。
- **Tests:** 95 全绿、fmt/clippy 干净、ratchet 不退。
- **Benchmark（空闲机复测,兑现 M2 的待复测）:** 参照 ~300、strip ~117、**ast ~118 MiB/s**;ast/参照比值 0.393 vs 历史 0.392——一致,整体 ~2-5% 下移为机器热状态,判定无回归成立。
- **Regression?** none（比值背书）。

---

## [2026-07-03] Stage 3 M4：CLI `--format markdown` + 快照 + 全量验收（M 线收工,DoD 4/4）

- **Change:** `Format::Markdown` 第四个格式值——每页 `output::to_markdown`:转义 `# title` + 空行 + `render::markdown` 正文（标题转义**复用渲染器本身**——单 Text 节点过一遍 render::markdown,转义路径唯一,不另写第二份）。`ast_only` 边界拒绝合并 sections/markdown 两分支（strip 无 AST、stats 防歪曲,报错文案带修法）。
- **Tests（TDD 先红后绿）:** CLI e2e ×2（`# A\*B` 转义标题、`**Earth** is a [planet](./Planet).` 正文、`## History`;strip/stats 拒绝对）+ `output::to_markdown` 单测 + `tests/markdown_snapshots.rs` insta 快照（人眼层:harness 证明"意思对",快照证明"好读"）。**95 测试全绿**、fmt/clippy 干净、ratchet 不退。
- **真实验收:** 全量 simplewiki 281,799 页 `--format markdown` 端到端 **6.86s**（与 15 分钟 fuzz 并行抢核下测得,上界）,607 MB 输出;抽查 April/August:标题层级、内链 `./Page_title`、加粗、列表全部成形。
- **Benchmark:** criterion 见 M3 条（ast ~118,比值背书无回归);markdown 路径只在新格式分支。
- **Regression?** none。
- **M 线 DoD 4/4 全勾**（M1 先红后绿、M2 fuzz 零 crash、M3 可见标记、M4 快照+CLI）。**0.3.0 发布就绪**——待用户指令走 0.2.0 同款机械流程。

---

## [2026-07-03] v0.3.0 发布（round-trip-verified markdown 上线）

- **发布内容:** `--format markdown` + 往返 conformance harness——0.2.0 → **0.3.0**（新功能,minor;xtask path-dep 同步）。
- **首次按 docs/RELEASING.md 手册执行,全绿:** 预检五关（三件套 95 绿、基准比值背书、markdown_roundtrip fuzz 15min 214 万次零 crash、全量 simplewiki smoke——均为当日 M 线既有记录）→ 双文件 bump → CHANGELOG 定版 → `cargo publish --dry-run` 干净（64 文件/487.6 KiB）→ push → **CI 绿后**才 tag `v0.3.0` → `cargo publish` **已上 crates.io**（API 验证 max_version=0.3.0）→ GitHub Release 建好（notes 含 1071/1071 与 fuzz 数字）。
- **Tests/Benchmark:** 发布不涉代码;HEAD 即 M4 的验证状态（95 绿、ast ~118 MiB/s）。
- **Regression?** none。

---

## [2026-07-05] Honesty 修复 1/7:CLI diagnostics 契约——parser 知道的,用户必须看得到

- **Change:** CLI 内部改 `Rendered{title,text,diags}`——单次 parse,diagnostics 不再当场丢弃(strip 为 `None`,与 ast 的空数组语义区分:「不能诊断」≠「查过没问题」)。`--format jsonl`/`sections` 携带结构化 `diagnostics` 数组(code/severity/start/end/message,byte span;strip 引擎整个键缺席)。`--stats` 加第二行 `zero-diag= warned= unsupported=`(parser 知道的,与残留启发式并排)。text/markdown 的 stdout 保持纯正文,结尾 stderr 一行诊断摘要(干净 dump 不出声)。新 `--fail-on warning|unsupported` 分层退出门——布尔开关会因 W-TEMPLATE 页页命中而废,`unsupported` 才是有用的门;strip+`--fail-on` 启动即拒。
- **Tests:** 先红后绿 ×5(jsonl 结构化诊断、sections 诊断、stats 分层、text stderr 摘要、fail-on 分层门)+ strip 无键护栏 + output 单测 2 新;全量 103 绿(+1 ignored),fmt/clippy 干净。
- **Benchmark:** 不涉热路径(main.rs/output.rs 序列化面);本轮基线存档 `--save before`:ast ~120.9 / strip ~118.2 / 参照 parse_wiki_text ~252.9 MiB/s。
- **Regression?** none。

---

## [2026-07-06] Honesty 修复 2/7:quote-aware tag close 统一——`<ref name="a>b" />` 不再吞掉页面剩余内容

- **Change:** tokenizer 的 quote-aware 关闭扫描提为共享 helper `tag_open_end(rest, from) -> (past_gt, self_closing)`,**四个**此前各自裸 `find('>')` 的消费者全部收拢:`tokenizer::ref_end`、Stage 1 `comments::skip_ref`、`parser::ref_opens_body`、Stage 1 `markup::strip_tags`(review 只点了前三处,第四处是统一时扫出来的同族)。原 bug:`<ref name="a>b" />` 的引号内 `>` 被当 tag close → 判成 non-self-closing 开 ref → 吞到下一个 `</ref>` 或**页面末尾**,零诊断。helper 带 `=`-门:引号只在属性值位置(紧跟 `=`)开启,未引号值里的撇号(`name=O'Brien`)是数据,不会反向把整个 tag 判成未闭合。
- **Tests:** 先红后绿:comments/tokenizer 各 2 例吞尾 repro(self-closing + 带 body 两形态)、markup 属性尾漏(`b">` 泄漏)、helper 单测 5 例(quote 内 `>`、quoted `/` 非 self-close、未闭合引号、`=`-门)。全量 12 套件绿,ratchet 未动,fmt/clippy 干净。
- **Benchmark(vs `--save before` 基线):** strip 118.7 MiB/s(−0.2%,噪声);**ast 120.9 → 127.0 MiB/s(+5.1%,p=0.00)**,对参照比值 0.478→0.498 背书非机器状态。参照 parse_wiki_text +1.4% 噪声。
- **Regression?** none(反而提速)。

---

## [2026-07-06] Honesty 修复 3/7:cell_content 属性分割器——引号内 `]]`/`}}`/`|` 不再把属性垃圾漏进正文

- **Change:** `parser::cell_content` 重写:¹深度改 `u32` + `saturating_sub`——旧版 `i32` 可被杂散 `]]`/`}}` 推成负数,此后真正的属性分隔 `|` 永远等不到 `depth==0`,整段属性垃圾(`data-x="]]" |` 之类)以零诊断漏进 cell 正文;²引号感知——带 `=`-门(与 tag_open_end 同规则):引号只在属性值位置开启,值内的 `]]`/`}}`/`|` 全部跳过,而 prose 里的撇号/引号(`it's fine`、`He said "hi"`)不改变现有分割行为。
- **Tests:** 先红后绿:cell_content 单测 7 例(三个 review 指定 repro + 裸 `]]` 前缀 + 三个不变式护栏)+ 端到端 parse 表格泄漏 repro。全量绿(lib 70),ratchet 未动,fmt/clippy 干净。
- **Benchmark(vs before 基线):** ast +3.4%(124.4 MiB/s);strip −1.4%、参照 −4.0% 同步下漂 → 机器状态噪声。README 表保持上轮 ~127,最后一轮统一复测定版。
- **Regression?** none。

---

## [2026-07-06] Honesty 修复 4/7:dump reader 边界——ns 硬错、redirect 双形态、多 revision 拒收

- **Change:** ¹`<ns>` 缺失(pre-0.6 schema)或 parse 失败 → **hard error**,不再 `unwrap_or(0)` 把未知页伪造进 article 命名空间(ns 文本改为在 `</ns>` 时统一 parse,防 Text 事件拆分截断数字);²`<redirect>` 同时识别 `Event::Start`(成对形态)和 `Event::Empty`(自闭合),漏掉前者会把 redirect 存根当正文吐出;³第二个 `<text>` **元素** → hard error(pages-meta-history 拒收,不静默拼接 revision)——计数的是元素不是 Text 事件:一个元素的内容合法地拆成多个 Text/GeneralRef 事件(实体页),`<text/>` Empty 也算一个元素。文档:模块头 + `Page.namespace` + CLI `--input` help 都写明只支持单 revision pages-articles。
- **Tests:** 先红后绿 ×5(ns 不可解析、ns 缺失、成对 redirect、双 revision 拼接、空 `<text/>` 合法+双空元素仍报错)。全量 12 套件绿,fmt/clippy 干净。
- **Benchmark:** 不涉 criterion 采样路径(compare 测 wikitext 解析,不测 XML 读取);每页新增开销为一次小字符串累积,可忽略。最新数:ast 124.4 MiB/s。
- **Regression?** none。

---

## [2026-07-06] Honesty 修复 5/7:parser 三洞——colspan 大小写/attr 上下文、has_tag 复用 tokenizer span、unclosed `{{` drop 到块尾

- **Change:** ¹**colspan/rowspan**:整块裸 `contains`(大小写敏感)→ 逐 cell 属性段 `find_ci`。危险方向修复:`COLSPAN=2` 漏检会把跨行格静默压扁成错位行(silent-wrong);收益方向:正文提及 "colspan"(在内容管道之后)不再误 bail,可解析的表格不再被丢。`cell_split` 重构自 cell_content,返回 `(attrs, content)`。²**has_tag**:复用 `tokenizer::tag_span` 整段跳过 comment/ref/nowiki(旧版 `<!--` 只跳 4 字节、直接扫注释体内,`<!-- <table> -->` 误报 U-HTML 丢掉整块);真结构 tag 照旧报。³**tokenizer::inline 的 unclosed `{{`**:degrade-to-literal → drop 到输入末尾,与 blocks()/strip_inline_templates/Stage 1 四路对齐,AST 输出不再漏字面 `{{…`(W-TEMPLATE 保留;线性性由"第一个未闭合即终止扫描"结构性保证,删掉 no_template 旗)。
- **Coverage ratchet:** +4 用例翻零诊断(attr 值内 extension tag 族——has_tag 修复的直接收益),`BLESS_COVERAGE=1` 已随本提交入 baseline。
- **Tests:** 先红后绿:大写 COLSPAN bail、正文 colspan 不 bail、has_tag 三 span 免报+真 tag 仍报、unclosed 模板不漏字面(parser+tokenizer 两层);cell_split 断言升级为 (attrs, content) 元组。全量 12 套件绿,fmt/clippy 干净。
- **Benchmark(vs before 基线):** strip −0.5%(噪声);**ast 120.9 → 132.8 MiB/s(+10.2%)**——has_tag 不再逐字节扫已处理 span 内部、parse_table 免去两次全块 contains。
- **Regression?** none(累计 +10%)。

---

## [2026-07-06] Honesty 修复 6/7:differential word-fallback 加表格证据门

- **Change:** `diff::is_faithful`/`classify` 加 `table_evidence`/`has_table` 参数:word-precision fallback(≥97% 判 faithful)只对 parse 出过 `Node::Table` 的页面开放。旧版全局 OR 会把"同词乱序"的语义损坏(无表格可归因)也判成 faithful。调用方(xtask diff-report、tests/diff_report.rs)从 parse 结果推 has_table;报表措辞同步。
- **Tests:** 新契约测试 word_fallback_needs_table_evidence(无表格乱序 → Divergent;有表格 → Faithful);rescue 用例改为显式 `true` 门;different-words 用例升级为"即使有表格证据也不豁免"。全量 12 套件绿,fmt/clippy 干净。
- **真实页面验证(18 页缓存,stash 前后对照):** 收紧后指标零变化——buckets 0/0/100 不变、faithful prose 18/18 不变、mean precision 93.3% 不变。真实页面要么本来就过 shingle 线,要么确有表格;理论洞(全局乱序豁免)关闭,真实数字零成本。
- **Benchmark:** 不涉热路径(diff/xtask 面);最新数 ast 132.8 MiB/s。
- **Regression?** none。

---

## [2026-07-06] Honesty 修复 7/7:bench-compare 输出 peak RSS——README 内存数字可按文档复现

- **Change:** `xtask::time_cmd` 用 `/usr/bin/time` 包裹被测命令(macOS `-l` 报 bytes、GNU `-v` 报 kbytes,`parse_peak_rss` 统一成 bytes),报表加 `peak RSS xx.x MB` 列;wrapper 缺失或输出不可解析 → 省略该列,绝不编数。刻意不用 `getrusage(RUSAGE_CHILDREN)`——它取所有已回收子进程的 max,第二个被测进程会被第一个的峰值污染。README 的 Reproduce 说明同步:内存数字与速度数字出自同一条命令。
- **Tests:** parse_peak_rss 单测(macOS/Linux 两种格式 + 无匹配→None;注:xtask 不在 CI `cargo test` 默认成员内,本地 `-p xtask` 3 测绿)。端到端实测(8.3MB 合成 dump):wikrs 17.8 MB / WikiExtractor 21.0 MB peak RSS,两侧都打印。fmt/clippy(-p xtask)干净。
- **Benchmark:** 不涉 wikrs 热路径(纯 xtask 面);最新数 ast 132.8 MiB/s。
- **Regression?** none。

---

## [2026-07-06] v0.4.0 发布(honesty 系列上线:诊断随输出走 + 7 个静默损坏修复)

- **发布内容:** 七项 honesty 修复(commit `dbabb30..42980d8`)——0.3.0 → **0.4.0**。breaking(pre-1.0 minor):dump reader 对畸形输入改硬错、jsonl/sections 加 `diagnostics` 字段。CHANGELOG 分 Added(诊断契约 / `--stats` 分层 / `--fail-on` / bench RSS)、Changed(dump reader + schema,标 breaking)、Fixed(七洞)。
- **按 docs/RELEASING.md 机械执行,全绿:**
  - 预检:三件套绿(parserTests 已取,跑满 1071 conformance 非 soft-skip);bench vs series-start 基线 **ast +12.9%(135.75 MiB/s)** 无回归;**fuzz 三靶 15min 各零发现**(strip 14.5M / parse 10.4M / markdown_roundtrip 2.6M runs;markdown 目录里的 crash 工件经查为 3.4 天前 Stage 3 开发遗留,replay 当前二进制不复现,且 gitignored);新诊断输出合成 dump 端到端冒烟(`--stats` 打出 `warned=5000 unsupported=0`、jsonl 带 diagnostics、strip 无键、`--fail-on unsupported` 对 warning-only 页正确 exit 0)。
  - 切版:双 manifest bump + Cargo.lock 刷新 → CHANGELOG 定版 → commit `v0.4.0 136MB/s` → `cargo publish --dry-run` 干净(64 文件 / 525.2 KiB)→ push → **CI 绿(completed/success)后**才 tag `v0.4.0` + push tag → GitHub Release 建好(notes 含 CHANGELOG + 验证数字)。
- **交接:** `cargo publish` 按既定边界交用户执行(crates.io token 是账户所有者的)。发布后验证 `max_version==0.4.0`。
- **Tests/Benchmark:** 发布不涉代码;HEAD = bfd98bf 的验证状态(81 lib + 集成全绿、ast ~136 MiB/s)。
- **Regression?** none。

---

## [2026-08-02] Adoption readiness:一分钟试用、原生二进制发布、贡献入口

- **Change:** README 首屏改为可复制执行的 quickstart,新增已验证的 `examples/quickstart.xml`;tag release workflow 为 Linux x86_64、Intel Mac、Apple Silicon Mac 原生构建,逐个运行 `wikrs --version`,打包并生成统一 `SHA256SUMS`,也支持手动回填既有 tag。补齐 bug/feature issue forms、PR 模板、CONTRIBUTING 和发布手册;GitHub Discussions、docs.rs homepage 及 8 个领域 topics 已启用。另将 `parse_table` 的末分支等价改写为 `?`,兼容 Rust 1.97 新增的 Clippy lint;CI/release 的 checkout/upload/download actions 均升至 Node 24 主版本,消除 Node 20 弃用告警。
- **Tests:** CI 新增 README quickstart 精确输出门;本地 quickstart 输出与文档一致。`actionlint` 全绿;Rust 1.97 下 `cargo fmt --all -- --check`、`cargo clippy --all-targets --all-features -- -D warnings`、`cargo test --all-features` 全绿(81 lib + 16 CLI + 集成/doc tests;1 条既有 HTML conformance ignored)。parser/输出契约未变,已有 table/parser 测试覆盖等价改写,无需新增 parserTests 或改 coverage baseline。
- **Benchmark:** Rust 1.97 下当前本机 criterion 中位数:ast 132.7 MiB/s、strip 116.9 MiB/s、parse_wiki_text 300.6 MiB/s;README scoreboard 与日期同步。
- **Regression?** none;相对紧邻基线 ast +1.3%、strip +1.6%、参考项 +0.9%,均在噪声阈值内。

---

## [2026-08-02] v0.4 真实 dump 证据刷新 + Linux ARM64 发布面

- **Change:** 下载并校验 Wikimedia 2026-07 simplewiki `pages-articles-multistream`(381,224,225 bytes)+index(5,200,582 bytes),在 v0.4 release line 上重跑全量 `--stats --index`;README 首屏/scoreboard 与 TESTING 改用新鲜数字,旧 enwiki 证据明确标为 pre-v0.4 scale check。另用真实 pagwiki 2026-07 `pages-meta-history`(31,512,135 bytes,MD5 校验一致)验收错误边界;release matrix 新增原生 Linux aarch64,README 标明未签名 macOS 包优先以 `cargo install` 替代。
- **Tests:** simplewiki 全量 exit 0:`pages=282900 clean=277418 (98.1%)`;诊断分层 `zero-diag=3740 warned=277070 unsupported=73873`(warning/unsupported 可重叠)。pagwiki history exit 1,错误明确指出首篇多 `<text>`、不支持 `pages-meta-history`、应改用 `pages-articles`;无静默拼接。纯证据/发布配置改动,parser 行为与 coverage baseline 未变。
- **Benchmark:** full-dump wall 7.65 s,peak RSS 215,859,200 bytes(206 MiB);criterion 热路径未改,本轮 ast 130.8 / strip 114.8 / reference 298.5 MiB/s。
- **Regression?** none;criterion ast 相邻基线 -1.5%,在项目 3–5% 噪声带内且无热路径改动。当前 release-line clean 从旧 simplewiki 的 98.0% 升至 98.1%,真实 dump 边界按设计硬失败且文案可操作。
