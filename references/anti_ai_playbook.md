# Word 段落修订与复测

## 选段与保留版本

Word 文件可先用 `inspect --docx paper.docx` 查看段落索引、引文、高亮与硬分页。`summary.body_para_indices` 是辅助定位，选段时对照实际文字和报告。PDF 的页码可能随着改写重新分页，因此比较两版时也要比对正文位置。范围由用户指定时，优先保留范围外的内容。用户给出目标值时按其口径记录。

建议将原稿保留，用 `apply --output-docx paper.revised.docx` 另存。多轮比较可以固定一份工作副本，用 `snapshot` 为它存原版和各轮候选；默认每个 Word 文件有独立的快照历史。得分未测时省略分数字段，复测后按所测版本记录。`rollback --list` 可查看历史。`--best` 只比较整体 Human 分数，同分优先较新的快照。若本轮事实有误、只改善了另一项分数或已知道要保留哪版，按 `--version` 恢复选定版本。

## 段落输入与高亮

```json
{
  "paragraphs": [
    {
      "para_index": 6,
      "text": "Use the text of the selected paragraph here.",
      "personal_terms": ["Term A", "Term B"]
    }
  ]
}
```

输入过长时按自然语义切分，改写后合并到原 Word 段号；多段纯文本或邮件可直接用 `--text-file draft.txt --split-paragraphs` 一次性批处理（自动跳过 `Subject:`、称呼与落款签名，保留列表前缀并输出拼回后的 `assembled_text`），切忌先单测 1–2 段再整篇重跑造成重复计费。`--input` JSON 支持每段独立传入 `"personal_terms"`（与全局 `--personal-terms` 合并去重），无需手写循环脚本。`humanize` 保存 API 返回的文本与质量提示。`--allow-first-person` 适合原本就使用第一人称的文章或邮件，`--allow-quality-warnings` 保留提示并让可人工复核的批次正常完成。质量检查默认只评估当次结果，`--max-retries N` 用于显式选择额外改写尝试。`--dual-stage` 会启用两阶段改写（`needPlagiarismReduction=True`，同等计费字符），当 GPTZero 判为 `Mixed — AI Polished` 时建议直接切换 `--dual-stage`（实战中建议将 `Mixed` 率视同 AI 风险一并压低，勿因 `AI 0%` 但 `Mixed` 偏高而误判过关）。

用 `apply --highlight-paras 6,7` 涂黄整段。要涂黄短语，在供 `apply` 读取的结果 JSON 里为相应段落加入 `"highlight_substrings": ["exact phrase"]`。仅在用户要求清理已有高亮时使用 `--clear-other-highlights`。常见样式和超链接可由脚本保留，改到包含链接、公式、复杂行内样式或引用的段落时，打开交付稿核对。

<a id="personal-terms"></a>

## 保留术语和关键短语

Agent 先读本轮要改的原文和已有报告，自己挑出必须原样保留的名称和术语，以及首轮可暂时保留、后续能放松的短语。重要数字、单位和限定条件可以记下来做语义核对。把会影响改写的建议集中说清楚，留给用户一次确认或调整的机会。例如：

> 我建议原样保留 `VALORANT` 和 `Riot Games`。首轮也可以保留 `twenty-four hours`，如果复测卡住，我会允许写成 `24 hours`，并核对「每 24 小时刷新」这条事实。这样可以吗？

用户已经给了明确的要求，或者让 Agent 自己定，就按授权继续。明确要求原样保留的词在后续轮次继续保留。其余措辞可以在已商定的范围内调整。

用 `--personal-terms` 将专名、实验术语或需要保留措辞的短语传给 BunnyScholar 的术语白名单。优先用原文中的写法。BunnyScholar 的接口说明将英文和降重步骤描述为尽量保留，中文拟人改写中的术语、数字和公式由模型处理。 [BunnyScholar API 说明](https://bunnyscholar.cn/skills/bunnyscholar-api.md)

```sh
python scripts/humanizer_loop.py humanize --text-file paragraph.txt --output result.json --personal-terms "VALORANT,Riot Games,twenty-four hours"
```

带逗号、引号或英文弯撇号 `’` 的术语（尤其在 Windows PowerShell 中）推荐改用 `--personal-terms-file terms.json`（UTF-8 JSON 数组或每行一条的纯文本，支持 `#` 注释），避免命令行引号转义报错。用 `--dry-run` 可先查看每段命中的 `matched_personal_terms`。改写结果用 `missing_personal_terms` 提示原文中出现、候选中未按相同措辞出现的术语，比较忽略大小写和空白差异。像 `twenty-four hours` 写成 `24 hours` 也会列出，方便结合语义核对。提示本身不会触发付费重试。

<a id="review-candidate"></a>

## 候选稿送检前怎么核对

`humanize` 在每段结果里附上 `fidelity_warnings`，除了数字、有单位的数值、否定词和限定词外，还会检查 `direct_quote_altered`（成对双引号引语被改字）、`contraction_added`（正式稿新增 `can't`/`don't` 等缩写）、`frequency_shift`（`daily` vs `weekly` 等无数字时间频率篡改）、`question_tone_shift`（礼貌问句降级为生硬祈使句）、`agency_action_shift`（过去动作变不定式教程）、`perspective_shift`（自我归因新增或第一/二人称漂移，含正式稿新增 `you/your`）与 `surface_typos`（重复词、标点缺空格、不成对括号/引号）、`citation_altered`（覆盖 IEEE `[1]`、APA/Harvard `(Smith, 2020)`、MLA `(Smith 45)` 及中文 `（张三，2023）` 多格式文内引文）。例如 `0.2 V` 变成 `0.2 °C`、`Could you clarify how ...?` 变成 `Please tell me how to ...`，或 `raised concerns` 变成 `makes me uneasy` 都会标出提示。常见等义写法如 `twenty-four hours` 和 `24 h` 按同一数值和单位比较。提示只用于复核，不会自动重试。

### 改完出现语病、拼写错或怪词偏离原意怎么办？（三级处置）

1. **第 1 级（机械拼写 / 重复词 / 标点错）**：如 `the the`、缺空格、多余缩写或标点粘连，直接做最小化修复，无需整段重跑。
2. **第 2 级（个别怪词 / 语法残句，但骨架能过检测）**：采用「**先原样过测 → 极小粒度外科学微修 → 终稿一次复测**」范式——只替换那 1–2 个别扭词或补全残句成分，**严禁把整句重写成华丽 AI 腔**（否则容易拉高 AI 率），随后随终稿一次性复测。
3. **第 3 级（整段原意严重跑偏 / 怪词过多）**：绝不凑合交付，直接回退原稿或上一版可用候选，把关键短语加入 `--personal-terms` 单独重跑该段，或改用平实人工写法后直接送检。

致教授申诉信、审稿回复等高敏沟通文本优先建议克制人工润色（打破连续 `I` 堆叠）；若走 API，发现主语翻转或语气失礼绝不盲目交付。手上已有候选时，把同一段原文和候选各存一份 UTF-8 文本，即可离线核对。

```sh
python scripts/humanizer_loop.py review-text --source original.txt --candidate candidate.txt --split-paragraphs
```

<a id="loosen-wording"></a>

## 后续轮次怎么放宽

如果同范围复测没有进展，或者候选因为固定措辞读起来生硬，可以下一轮先从白名单移出一两项允许调整的短语，再考虑放开句式或段内组织。每轮按实际问题决定改多少。比如移出 `twenty-four hours` 后，`24 hours` 可以接受；删掉刷新间隔或改成「几乎每天」会改变原来的信息。

另存候选，再对照原稿与上一版可用候选。核对数量、单位、时间间隔、引文，以及「看起来」「可能」等限定。`quality_passed` 只表示脚本的几项检查通过。候选丢了事实或改了用户要求原样保留的词，就保留上一版可用候选或原文。继续放宽会影响明确要求、超出授权范围或预算时，再和用户讨论。

多轮迭代建议采用「冻结已过关段落 + 局部纯文本试跑 + 终稿整篇 PDF 一次终验」策略：先冻结已达标的段落，仅粘贴待改段落做纯文本复测，确认过关后再导出整篇 PDF 做唯一一次终验，可大幅节省扫描额度。最终记录采用的版本、实测范围、结果和费用。

## 任务完成后的交付汇报（使用者视角）

最终汇报站在使用者角度用大白话写，不堆内部字段名，也不强迫用户记 CLI 命令：

- **轻量纯文本任务**：直接给出候选文本 + 1–2 句人话提醒需要用户抽查的意思/引语/语气变化 + BunnyScholar 实际花费。
- **完整 Word / 复测交付任务**（结论先行，直接回答用户最关心的 5 个问题）：
  1. **能不能交？**：先给过关结论与改前 → 改后分数（`Human / Mixed / AI` 占比、标黄句数、扫描范围与 `Basic`/`Advanced` 模式；若整篇 `Human 100%` 但含少量淡黄低置信句，主动解释它与深黄高 AI 句的区别；未新测则直说）。
  2. **交哪几个文件？**：列出最终提交用 Word / PDF 与 GPTZero 原生 PDF 报告的实际路径，并明确确认“原稿未被覆盖”。
  3. **改了哪儿、要自己看哪儿？**：简明列出改动段号与冻结未动段落、已顺手修好的引语/缩写/第二人称/事实微瑕，以及仍建议用户亲眼扫一眼的地方。
  4. **花了多少钱和额度？**：透明列出 BunnyScholar 实际扣费（元）与 GPTZero 消耗/剩余 credits（页面可见时）。
  5. **不满意能退回吗？**：说明已保留原稿或备份快照（如 `v1`），不满意直接说「恢复到上一版」即可。
