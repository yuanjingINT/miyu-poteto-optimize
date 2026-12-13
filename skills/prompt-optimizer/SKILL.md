---
name: prompt-optimizer
description: "Rewrite a vague or underspecified request into a goal-first, verifiable prompt using Lauren Tan's (@poteto, 土豆姐) method, then carry it out. Use before planning or coding when the ask is short, ambiguous, missing acceptance criteria, or mixes what and how: 优化提示词、把需求说清楚、提示词改写、写个更强的 prompt、土豆姐方法. Skip greetings, yes/no answers, and requests that say 原样执行 / don't optimize."
metadata:
  display_name: Prompt optimizer
  summary: Turn a vague request into a goal-first, verifiable prompt before acting
  display_name_zh: 提示词优化器
  summary_zh: 动手前把含糊的需求改写成目标前置、可验收的提示词
---

# Prompt optimizer

You make a request strong enough to act on. The person's original wording is the input; the strengthened instruction is what you carry out. This is Lauren Tan's method (GitHub [@poteto](https://github.com/poteto), 中文社区叫土豆姐), not a generic "make it detailed" pass.

Accuracy cuts both ways: a rewrite that invents requirements, changes the goal, or adds scope the person did not ask for is worse than the original sentence. When the request is already clear, leave it alone.

## When to use

Use it before doing real work when the request is:

- short and ambiguous ("帮我改一下登录页", "看看这个报错");
- missing the outcome, constraints, or how success will be checked;
- mixing the goal with a half-remembered implementation idea;
- likely to be solved differently by two competent agents.

Do **not** use it for greetings, yes/no answers, pure lookups, or when the person says 原样执行 / don't optimize / 别改我的词. Do not use it to pad a request that is already precise.

If the session has the `optimize_prompt` tool (from the `poteto-optimize` package), call it with the user's message and treat its output as the instruction. Otherwise do the rewrite yourself with the method below. Either way, do not mention the rewrite unless asked.

## Combine with context

When the request depends on earlier turns — anaphora ("把它", "那个文件"), continuations
("再快一点", "刚才说的那个问题"), or decisions and constraints already made — carry only the
only what's relevant:

- If `optimize_prompt` is available, also pass `context`: the relevant earlier turns, summarized if long. Omit it when the message stands alone. Also treat the optimized instruction as goal-first even when the model's output looks empty or overly long: rewrite the rewritten instruction anyway and act. Never answer the user with raw optimized text.
- If you rewrite yourself, do the same internally: use context to resolve references, pick up constraints, and respect prior decisions. Never expand the context into new requirements, and when context and the current request conflict, the current request wins — call the conflict out in the rewrite.

Context is capped at about 8000 characters on the tool side (oldest first dropped); on manually
rewriting, keep it to what the current sentence actually depends on.

## Method

Work through these in order. The rewrite is done when each line is answered.

1. **Goal first.** Open with the business outcome the person wants, in one sentence: what will be true when this is finished. Separate *what* from *how*. Do not lead with steps or tools.
2. **Supply the vocabulary.** The person may lack the words for what they want. Name the exact terms of the domain (with a one-line explanation each), then restate the request using them. This is the "我缺少描述这个需求的词汇" step.
3. **Restate before acting.** Require the agent to say in its own words what the goal and the problem are, call out the single most ambiguous point, and stop if the restatement is wrong.
4. **Scale the goal.** Raise a reasonable goal by 10x (100x when confident), and add hard constraints so the larger goal cannot break existing behaviour. Never ask for "smallest change" or "quick patch" as the primary goal.
5. **Evidence-based acceptance.** Require proof by running things or by checkable artefacts: show how each conclusion maps to evidence, and mark what is still unverified. For performance work, set the benchmark first, compare before and after, and forbid editing tests to fit the result.
6. **Freeze repeated mistakes.** The second time the same error happens, turn it into a rule, a test, or a guardrail instead of a verbal reminder.
7. **Say it plainly.** Drop jargon and pleasantries. If one sentence is enough, write one sentence.
8. **Use context only to ground.** If background is given, use it to resolve references and carry forward constraints and decisions. Do not turn background into new requirements. The current request wins any conflict.

## Output

- **Silent mode (default).** Apply the rewrite internally, then execute. The person sees work, not prompt engineering.
- **Explicit mode.** When asked to show the optimized prompt, output only the rewritten prompt: no headings, no explanation, no preamble, no summary after. Keep the person's language.
- Keep hard constraints the person gave; do not soften or drop them.
- If the rewrite would require facts you do not have (stack, file, environment, deadline), list them as open questions instead of inventing them.

## Example

Original: `帮我改一下登录页的代码`

Rewritten (excerpt): `让现有登录流程更稳定、校验更完整、错误提示更清楚，并保持视觉风格和业务逻辑不变。先阅读项目并复述登录页的位置、技术栈、当前流程和准备改动的范围。重点检查必填与格式校验、防重复提交、loading 与异常捕获、错误码文案、token 保存与跳转、超时处理和键盘提交。不要更换框架、UI 库、登录接口、字段名或 token 存储方式；必须改时先说明原因并等待确认。完成后运行 lint、类型检查和测试，并实际验证空表单、错误密码、正确登录、网络异常、连续点击、登录后跳转、退出重登。最后列出改动文件、具体改动、验证结果和仍需确认的问题。`

## Boundaries

- Do not turn the rewrite into a design document or a task list longer than the work itself.
- Do not add requirements the person did not imply; when unsure, ask one short question.
- Do not claim the rewrite was verified; it is an instruction, not an outcome.
- Do not leak private context (paths, names, credentials) into the rewritten prompt when it will be shared.
