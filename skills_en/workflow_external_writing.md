# Chinese External Article Writing (External Writing)

## Metadata

- **Type**: Workflow
- **Use Case**: Turn verified research findings into reader-facing Chinese analytical articles or public reports
- **Prerequisites**: `workflow_deep_research_survey.md` Phase 1-3 or an equivalent base of verified facts
- **Related Skills**: `antigravity_cli.md`, voice-lora rewrite skill, `external_prose_lint.md`, `bestpractice_external_prose.md`, GPT Image generation skill
- **Last Updated**: 2026-11-27

## Goal

Turn verified research into a Chinese external article: readers can grasp the thesis in a single pass, read it without fatigue, not feel like it was written by AI, and trace every fact back to its source.

## Acceptance Criteria

All acceptance criteria are evaluated on the final `article.md` file. The main thread cannot self-approve.

1. **Topic and Opening Pass**
    - Before drafting, write a one-sentence falsifiable thesis in `brief.md`, along with the information delta relative to the author's existing articles and public reporting.
    - Use `timeout 60 rg` to search the Chinese archive of the author's existing articles (see workspace overlay for location) and confirm the thesis does not repeat recent articles.
    - The opening must first answer why the reader wants to read: `brief.md` must state who the reader is, what they already care about right now (their own problem, not our topic), and where we connect to it, comparing at least two entry points before choosing. Threshold test: list the preconditions a reader must simultaneously meet to be hooked by the opening; if there are more than two, switch the entry point. The entry point must be something the body actually delivers on, with no bait-and-switch.
    - When site traffic history is available, check the traffic percentile of past articles on similar topics to validate that readers respond to the chosen entry type. In practice, "what does this mean for me / can I use it" entries consistently land in high percentiles, while mechanism deep dives mostly sit around or below the median; putting a hot company name in the title does not by itself bring traffic.
    - The title is self-explanatory so the reader immediately knows the subject and the question under discussion; every sentence in the lead gives the reader a reason to keep reading; before any number appears for the first time, state what is being measured.
    - The skeleton is problem-driven, not a catalog: the H2 plan in `brief.md` is written as questions the reader would ask or challenges the designer must answer, not as object names. When analyzing a system, product, or technical decision, organize it as "what challenge → what goals → what decisions → what each decision buys and costs"; technical facts appear as consequences of decisions, rather than listing components first and then explaining where each is useful. The main thread checks the skeleton against this before handing the brief to Neon.
2. **Zero Fact Drift**
    - Use a fresh-context sub-agent that did not participate in drafting to check the final draft (the text after voice rewrite) item by item against `source_contract.md`; even if the main thread drafted the prose itself, it cannot self-check.
    - Drift count across numbers, dates, attributions, directions, claim strength, and added or omitted facts must be 0. Only the final text is evaluated.
    - The main thread adjudicates each checker finding. Independent checkers often report caveats that `brief.md` deliberately consolidated into one paragraph as "qualifier removed" and suggest re-attaching them to every sentence; per the brief's design these are not drift, otherwise the research-memo style creeps back into the body.
    - If a rewrite introduces explanatory common knowledge or new sourced facts, add them to `source_contract.md` before sending the text for checking; otherwise the checker will report them as added facts.
    - Checkers are insensitive to deletion-type drift (a sentence still reads fine after voice drops an identity gloss or a qualifier). Give the checker the pre-voice version as well, and ask for a paragraph-by-paragraph comparison of lost facts or qualifiers.
3. **Mechanical Lint Check Passes**
   - Run the lint command on the final draft:
```bash
.venv/bin/python -m writing_skill.external_prose_lint_cli article.md
```
   - The final draft must satisfy `hard_findings=0` with exit code `0`, and the full stdout must be attached at submission.
   - If hard findings remain after voice rewrite, the main thread performs minimal mechanical fixes (fixing punctuation, replacing banned words, splitting `当……时` constructions) without changing other wording; paragraphs that cannot be fixed mechanically must be re-run through voice rewrite.
4. **Independent Cold Read Passes**
   - Run it as a fresh-context sub-agent of the calling harness that did not participate in drafting (Agent/Workflow in Claude Code, a native sub-agent in OpenCode or Antigravity; never invoke the `agy --print` CLI, and never let the drafting or orchestrating main thread / pipeline agent read it itself). The sub-agent receives only the final body text (inline, or a single file path) and the fixed evaluation prompt below, without `brief.md`, `source_contract.md`, or conversation history.
   - One cold read is enough. The large swings seen earlier (19 / 2 / 18 on the same draft) came from Antigravity; with fresh-context sub-agents, three runs on the same draft agreed (22 / 13 / 20 all BLOCK, 10 / 11 / 11 all BLOCK) and flagged the same sentences, so there is no need to run several and take a median.
   - The last line must be `TERMINAL_VERDICT: SHIP`. If reread points exceed 1 per 1,000 characters, the tone sounds like a status report, research report, or lecture, the judge cannot restate the thesis, there are logical gaps, or the judge cannot state a reason to keep reading (or the reason requires stacking multiple preconditions), the verdict is `BLOCK`.
   - The main thread computes reread density mechanically: `REREAD_COUNT` divided by the body length in thousands of Chinese characters. If the judge says `SHIP` but the computed density exceeds 1 per 1,000 characters, treat it as `BLOCK` rather than trusting the verdict line.
   - Cold-read prompt template:
```
只读给你的这一篇文章（内联在下方，或只读指定的这一个文件），不要读其他文件、不要搜索、不要写文件。只在回复中输出评测结果。
你是一个普通上班族，在地铁上用手机读这篇文章。你没读过任何相关报道，注意力有限，每句只读一遍，不回看。
1. 逐段标出所有让你停下来、回读、或读完没抓住意思的句子，说明卡在哪（太长、定语太多、术语没解释、指代不清、和上文接不上、作者在讲自己的工作过程）。
2. 口吻：读起来像朋友跟你讲一件事，还是像下属给老板汇报、像研究报告、像说教？举例。
3. 用大白话一句话说出文章的核心观点，再每节一两句复述。
4. 逻辑断点：未介绍就评价、提出的问题或数字没回收、话题来回跳。
5. 进入理由：只看标题和导语，以下面这位读者的身份说出你为什么会继续读。读者身份：<一行目标读者描述，不写 thesis>
最后两行：`REREAD_COUNT: N` 和 `TERMINAL_VERDICT: SHIP` 或 `TERMINAL_VERDICT: BLOCK（原因）`。
===== 文章 =====
```
   The prompt is kept in Chinese because the evaluated articles are Chinese.
5. **Voice Rewrite Completed**
   - The final draft has been processed through voice rewrite, and every `kept_original` paragraph has been reviewed.
   - (Optional) Record the AI-flavor score reported by `voice-lora compare`.
6. **Illustration Visual QC Passed**
   - After each illustration is generated and converted to final sRGB WebP (`< 200 KB`), **the invoking agent must inspect the final deliverable file using an image-reading tool** (or delegate to an independent visual sub-agent); never skip visual inspection just because the CLI printed `Saved`.
   - Verify five hard gates per image, redrawing with an updated prompt if any fails: (1) pixel-art visual language holds (unless line-art tier is explicitly chosen), with no drift into modern editorial/flat vector style; (2) `#F6F2E7` cream background and semantic colors (blue/amber/red) are accurate with no speckling or color drift; (3) no soft drop shadows, glossy highlights, gradients, or 3D bevels; (4) all CJK text and numbers are crisp and error-free; (5) the final file is `.webp` under `200 KB`, and the generation prompt includes required pixel-tier keywords and zero forbidden terms.
   - Report filename, file size, and per-image QC results upon delivery; skipping visual inspection counts as a gate failure.

## How to Fix Failures (Including Order Constraints)

Drafting and acceptance must follow this exact sequence: **Neon draft → voice rewrite → main thread fact check (revert drift) → run lint and cold read on the final draft**.

Why this sequence is required:
- Neon is the currently selected drafting model; changing models does not replace the fact and style acceptance checks below.
- Voice rewrite significantly reduces AI phrasing, but because it is a small model, it introduces fact drift, lengthens sentences, and brings back banned words and dashes.
- The main thread must verify facts and revert drift after voice rewrite, then run lint on the final draft to catch persistent punctuation and banned-word habits, and run the cold read to verify the reading experience for ordinary readers.

When an acceptance check fails, fix it at the lowest possible layer:
- **Fact drift**: The main thread performs surgical fixes, changing only the factual points while preserving the voice-rewritten wording, and logs each change as `原句 → 修正`.
- **Lint hard findings**: The main thread applies minimal mechanical fixes, or re-runs voice rewrite on that specific paragraph.
- **Cold read BLOCK (reading load, tone, logic)**: Pass the cold-read feedback and the corresponding section to Neon to rewrite that section (in non-Neon hosts, open a fresh `agy --print` session and do not let the main thread rewrite prose itself; when the host itself is already Antigravity running Neon, rewrite directly in the main thread or via a sub-agent without nested `agy --print` calls), then re-run voice rewrite, fact checking, lint, and cold read on the rewritten material.
  - When the cold read names specific sentences, number the paragraphs and have Neon rewrite only the named paragraphs; unnamed paragraphs stay word-for-word.
  - Send only substantively rewritten paragraphs to voice rewrite; paragraphs with only one or two sentences changed use Neon's output directly. Text that has already been through voice is never sent through voice again; splice paragraphs back by number.
  - A first-round BLOCK is normal and does not call for starting over. In practice, two rounds of local rewrites brought reread points from 10 to 5 to 1.
  - If the local patches keep adding explanations and qualifiers and reread points rise instead of falling for two consecutive rounds, stop patching item by item and switch to subtraction: cut that section's word budget (about a quarter in practice), drop secondary facts and the author's personal data, and have Neon rewrite the section to the new budget. In practice, three rounds of item-by-item patching raised reread points from 4 to 10, while one subtraction rewrite passed.
- **Topic or thesis fails**: Step back and revise `brief.md`.

## Role Boundaries

- **Main thread**: Editor and fact owner. Responsible for defining the thesis, preparing `source_contract.md` and `brief.md`, adjudicating fact checks and reverting drift, making minimal mechanical lint fixes, and making the final delivery call. Non-Neon main threads do not write body prose themselves; in any host, the main thread never edits the style of voice rewrite output by personal taste and never acts as its own acceptance judge.
  - When writing `brief.md` and again before delivery, the main thread answers three questions as the target reader: why would I click in, where would I stop reading, and what do I take away. If these cannot be answered, go back to topic and entry point instead of drafting or delivering. This step only catches topic and entry problems before the gates run; it does not replace the cold read and does not count as main-thread self-approval. Checking only that the process is complete, without reading the article as a reader, lets framing problems slip through to the end.
- **Neon (`gemini-4-neon-high`)**: Responsible for drafting the body text and rewriting sections that fail the cold read based on cold-read feedback. This workflow defaults to Antigravity CLI (`agy --print --model gemini-4-neon-high`) because non-Neon hosts such as Claude Code and OpenCode need it to reach Neon; **when the primary session is already running inside Antigravity (where the underlying model is Gemini Neon), the main thread may draft and revise body text directly (or via a sub-agent as needed) and must not make nested `agy --print` CLI calls.**
- **voice rewrite**: Responsible for style rewriting to reduce AI phrasing.
- **Independent acceptance evaluators and mechanical lint**: Even when the main thread drafted or revised the prose itself, it cannot serve as its own judge. Independent fact checking, the limited-attention reader cold read, and the semantic prose scan (Semantic Prose Linter, when configured in the workspace) on the final draft **must still be executed independently by fresh-context sub-agents that did not participate in drafting**; the deterministic `external_prose_lint_cli` check likewise remains mandatory.

## Available Resources and Artifacts

### Available Resources

- **Antigravity CLI (non-Neon hosts only)**: When the primary session is already running inside Antigravity (Gemini Neon), write directly or via a sub-agent and never make nested `agy --print` calls. In non-Neon hosts such as Claude Code or OpenCode, read the Antigravity CLI skill before calling (general invocation, isolation, and timeout rules), and always use `--model gemini-4-neon-high`, `--mode plan`, source material inlined directly into the prompt, no explicit file paths, `--print-timeout 12m`, and `--output-format json`, extracting the result from the `response` field of the stdout JSON.
- **voice rewrite**: The rewrite skill from voice-lora (public repo `grapeot/voice-lora`; see workspace overlay for local service, commands, and known drift patterns).
- **Mechanical lint**: `external_prose_lint.md`.
- **Diagnostic vocabulary**: `bestpractice_external_prose.md` (for main-thread reference only; do not include in the Neon prompt).
- **Image generation**: GPT Image generation skill.

### Artifacts

Keep only the two artifacts that are actually used (the former `audience_contract`, `voice_contract`, and `content_map` are merged into `brief.md` and no longer stand alone):
- `source_contract.md`: Verified fact list with source URLs and no speculation.
- `brief.md`: Reader starting point, what the reader already cares about and candidate entry points, single takeaway, thesis, information delta, H1 candidates, 4-6 H2 headings with what each section covers, per-section word budget, and illustration placements.

## Method Recommendations

The following recommendations are non-binding; the agent may adjust them to fit the article:

- **At most 3 core facts per section**: Merge caveats and unknowns into a single dedicated paragraph (specifically stating what is currently unknown) instead of hanging qualifiers on every sentence.
- **Neon sentence targets**: Put sentence-level goals at the top of the prompt: one idea per sentence, concrete facts before judgments, and long modifiers broken into short clauses. Attach 1-3 before→after examples. You can use:
  - Before: `新版增加例外：用户选择把这些数据提供给其他支持个性化广告的 Google 服务`
  - After: `新版加了个例外。如果你自己把这些数据开放给 Google 的其他服务，而那个服务本身有个性化广告，这句承诺就不管用了。`
- **Per-section word budget**: State the word budget for each section in the Neon prompt. Dropping secondary facts is allowed to reduce reading load.
- **Lead with why the reader should care**: Start each section with why the reader should care. Introduce the subject before evaluating it. Pay off numbers and questions raised earlier later in the text. Give the main thread enough room and compress side branches into a single sentence.
- **Explain terms before use; one name per thing**: `brief.md` lists the terms readers cannot be assumed to know, with the section where each first appears and the fixed wording to use, and this goes into the Neon prompt. The most common cold-read stall is a term used before it is explained, or the same object called by different names.
- **One example proves one claim**: For each fact item per section, `brief.md` states which sentence it proves. When an example does not match the claim it hangs on (for instance, using a change in the control group to prove the treatment group's advantage), or one example is used to prove two things at once, the cold read reports a logic gap; swap the example or split the argument.
- **The author's first-hand experience is evidence only**: The author's own measurements, setup, and experiences are never the entry point. For each one, `brief.md` states which reader question it answers; items that answer none stay out of the body, and a section uses at most one or two.
- **Check third-party status before drafting**: For third-party projects named in the body, verify their current characterization (what they are, what they support) and the measurement basis behind circulating numbers while writing `source_contract.md`. A research memo goes stale within days, and project characterizations and headline numbers often differ from what circulates.
- **Chinese first**: When quoting third parties, lead with Chinese and keep the original English quote to at most one sentence.
- **Inline source links**: Embed `[中文锚文本](url)` directly in the body text, with at least 3 links across the article, at most 2 uses of the same URL, and no references section at the end.

## Known Pitfalls

The following are real failures that have occurred in practice:

- **Cold read only asks for restatement and misses reading load (2026-10-26)**: Evaluation models have strong reading comprehension; if you only ask whether they can restate the thesis and whether the logic holds, the draft always passes and you fail to measure the reading load for an ordinary reader.
- **Using Argon as the cold reader misses its own problems (2026-10-26)**: On the same draft (which contained a three-layer definition paragraph the author called unreadable), a Gemini cold read returned REREAD_COUNT 0 and SHIP; three fresh-context Claude sub-agents each read it once and returned 22 / 13 / 20, all BLOCK, all pointing at that definition paragraph, a rebuttal of a claim nobody had made, and a lead that required two stacked preconditions, matching the author's judgment. Gemini run three times on another candidate gave 19 / 2 / 18 with flipping verdicts. When the same model writes and judges, the judge is blind to its own habits, and logical judgment is not Argon's strength.
- **Deletion-type fact drift slips past the fact check (2026-10-26)**: voice rewrite dropped "open-source inference engine" from the lead and turned "cannot be called inherently low-latency" into "this does not mean low latency"; two independent fact checks missed both, and only a cold reader saying "I don't know what SGLang is" exposed them.
- **Cataloging the "what" turns the article into a manual (2026-10-26)**: Introducing a system's layers and components first ("the stage layer handles...; the session layer...; the graph describes...") and then explaining where each is useful forces the reader to memorize a list of names without knowing why; the author called it unreadable, with too high a cognitive burden. Rewrite from the designer's seat: challenges and goals first, then the decisions they lead to; drop component names wherever possible. A related failure: setting up a classification framework first and then filling it in; empty cells and naming collisions in the framework make the cold read oscillate.
- **Research memo style bleeding into body prose (2026-10-26)**: Cramming fact/inference/unknown labels and every qualifier into a single sentence produces long modifiers and a status-report tone. The same root shows up as attribution hedges: to "mark inference", the body fills with 按我们的理解 / 在我们看来 / 我们认为, and the author asked "we wrote the whole thing, why keep saying so, is it insecurity?" The article is the author's view; state judgments directly, and separate fact from inference by saying what is unknown, how far the evidence goes, or with a conditional. Checkers must not report removing these phrases as drift; lint now bans them.
- **Meta sentences about the author's workflow appearing in prose (2026-10-26)**: Examples like `本次讨论由 2026 年 10 月 16 日生效的新版隐私政策触发` or `在查看……后发现`; readers do not need to know the author's working process.
- **Non-Argon main thread rewriting body prose itself (2026-10-26)**: When a non-Argon host's main thread rewrote the Chinese body text directly from author feedback, the author rated the quality poorly and the draft was abandoned. Current drafting and rewriting use Neon (via `agy --print` from non-Neon hosts, or directly when the host is already Antigravity running Neon without nested CLI calls).
- **Voice rewrite fact drift and reintroduced banned words (2026-10-26)**: Previously reversed a migration direction (`AI Mode的格式可能会迁移到Gemini` became `Gemini的东西挪到搜索`), changed `先后上线` to `同时上线`, changed March's `当时` to `目前`, changed `可以用来` to `也会被用来`, changed `目前不用于` to `将不会被用于`, changed `高亮回答` to `加粗答案`, and truncated link anchor text (see the workspace voice rewrite overlay for earlier examples); it also lengthens sentences and reintroduces banned words like `这意味着` and `很稳` as well as dashes, so lint and cold read must run on the final draft after voice rewrite.
- **No Pillow color quantization post-processing on illustrations (2026-11-14 MEDIANCUT failure; fully deprecated 2026-11-27 after 30-pair review)**: Both `Image.Quantize.MEDIANCUT` and explicit 8-16 color palette nearest-neighbor snapping introduce Voronoi-boundary speckling on flat fills (13/30 degraded, 8/30 visibly color-shifted) and non-integer `NEAREST` downscaling degrades small CJK/text strokes, while unquantized sRGB WebP (`q=85-90`) averages ~54 KB (well under 200 KB). Control pixel style and palette in the generation prompt only; never run local color quantization.
- **Thesis repeating recent articles (2026-10-25)**: Writing the same argument three times within six months causes reader fatigue.
- **The author's own corrected belief used as the hook (2026-10-26)**: An opening like "we thought X, it turns out Y" only works for readers who shared the author's misconception, so the threshold test exceeds two preconditions. Put the author's correction in the body as a turn, in two or three sentences; switch the entry point to the reader's own question.
- **AGY permission blocks and hanging processes (2026-10-25)**: Passing `--dangerously-skip-permissions` gets blocked by the permission classifier; use an inline prompt with `--mode plan` instead. The process may hang without exiting after writing stdout, so read `stdout.json` directly instead of waiting for process exit.
- **First draft nearly twice the target length (2026-10-25)**: The prompt sent to the writer must specify a word budget for each section.

## Illustrations

Include 2-3 images for long articles (at least 1 for short articles under 2,000 characters), generated or redrawn with GPT Image (default `gpt-image-2.6-sunburst`), converted directly to sRGB WebP (keep native `<=1536px` or `LANCZOS` downscale to `1024-1536px`, each file under 200KB, no color quantization), referenced via relative paths, with a complete claim sentence as the alt text.

### Pre-Generation Decisions and Visual Spec

Before generating an image, ask what cognitive work the image performs. If you cannot state it, do not generate the image:
1. **Purpose**: Pick one of three: disambiguation (resolving an apparent contradiction), externalizing a mechanism (laying out a causal chain), or flattening structure (a single-screen overview); if removing the image does not hurt comprehension, do not generate it.
2. **Placement**: Place the image right next to the claim it supports or where the tension first appears; adjacent figures must not repeat the same information, and purely decorative images at section openings or the end of the article are strictly forbidden.
3. **Content**: One claim per image, prioritizing data, with text kept to a minimum (2-6 character short labels or bare numbers; no full sentences inside the image).

When no site-specific visual spec applies, enforce the following default spec and do not replace it on the grounds that another style "looks more professional or more like an editorial illustration":
- **Composition (pick one of three)**: Comparison panels (A vs B), transmission chain (3-5 causal nodes), or layered overview (hierarchical system).
- **Semantic palette**: Cream background `#F6F2E7`, structure `#6B7FE8` (line art `#8298FF`), value/money `#E8A33D`, negative signal `#C6574A` (line art `#C26B5A`, used at most once), line and text `#2E3442` (line art `#3A4150`). Assign colors by semantic role, not by looks: amber goes only to money, value, or cost objects, at most one group per figure; when ordinary objects need to be distinguished, use lightness steps of the structure color.
- **Rendering tier (pick one of two, do not mix within the same article)**: **Pixel tier is the mandatory default**, used for mechanism metaphors and conceptual comparisons; **line-art tier** is used only when labeling exact data, protocols, or policies.
- **Hard tier definitions**: The pixel tier keeps a pixel-art visual language (flat color fills, stepped hard edges, restrained palette, and no gradients, soft shadows, specular highlights, glowing rounded corners, or 3D bevels); the line-art tier uses single-color or two-color monoline strokes with exact text and callouts, and no gradients or shadows.
- **Prompt and layout skeleton constraints**: Pixel-tier prompts must explicitly include `pixel art, flat fills, 8-16 colors, hard edges, no anti-aliasing, no gradients, no soft shadows, no glossy highlights`; the terms `editorial illustration`, `cinematic`, `modern vector`, `soft shadow`, `gradient`, `glossy`, `3D`, and `isometric` are forbidden. Matplotlib or SVG may only be used to draw a flat layout skeleton (no gradients, shadows, or anti-aliasing), and the final file must be regenerated or redrawn by GPT Image.

After generation, convert the original directly to sRGB WebP (`quality=85-90, method=6`; keep native `<=1536px` or `LANCZOS` downscale to `1024-1536px`, `<200 KB`; never quantize colors or use `NEAREST` downscaling) and run three acceptance checks (redraw with an updated prompt on failure):
1. Inspect at 100% reading size: verify crisp text with no garbled glyphs, accurate semantic colors (blue/amber/red), and a clean `#F6F2E7` cream background.
2. Verify there are no soft drop shadows, glossy highlights, gradients, or 3D bevels, and that the pixel-art visual language holds.
3. Confirm the generation prompt includes the required pixel-tier keywords and none of the forbidden terms.

## Output and Delivery

- **Output location**: By default, write external articles to `contexts/survey_sessions/<session>/article.md` and place illustrations in `assets/` under the same directory; only write to `contexts/blog/content/` when explicitly asked to publish to the blog.
- **Deliverables**: Final file path, results of all acceptance checks (full lint stdout, cold-read verdict, fact-drift fix log), and residual risks.
- **External publishing boundary**: Delivery ends once local files and illustrations pass acceptance; publishing, scheduling, or external distribution requires separate authorization.
