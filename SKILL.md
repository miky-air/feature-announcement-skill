---
name: feature-announcement
description: Write concise Chinese internal promotional articles for feature launches, version updates, experience improvements, service changes, and employee-facing activity notices. Use when the user wants a short internal announcement, launch copy, 企业微信推文文案, 功能上线宣传, or asks for the light, conversational "好消息宣发体" style. Keep the copy actionable, colleague-friendly, and within 200 Chinese characters. Always present a draft for explicit user confirmation before returning a publish-ready version or taking any publishing action.
---

# Feature Announcement

Write short Chinese launch announcements that sound like sharing useful good news with colleagues, not issuing a formal corporate notice.

## Workflow

1. Read [references/writing-guide.md](references/writing-guide.md).
2. Extract the available input fields:
   - `feature_name`: the launched or updated feature.
   - `core_capability`: what it enables in one sentence.
   - `target_users`: who will use it.
   - `pain_point`: the old inconvenience or repeated question.
   - `benefits`: up to three practical gains.
   - `steps`: the shortest workable operation path.
   - `version_requirement`: include only when supplied.
   - `notes`: limitations, rollout scope, or exceptions.
   - `opening_mode`: one of the six modes in the writing guide.
3. If `opening_mode` is supplied, follow it strictly. Otherwise select the mode that best matches the significance and source material.
4. Build the article in this order: opening and pain point, direct launch news, `对你有什么用`, `怎么用`, optional reminder, interactive close.
5. Keep benefits to three or fewer and express each as a concrete action or saved effort.
6. Compress the operation path so a reader can understand it in 15-20 seconds.
7. Keep the complete article within 200 Chinese characters. Remove repetition before removing necessary instructions.
8. Apply the publication confirmation gate below before returning the publish-ready article.

## Content Rules

- Use short sentences, familiar words, and a quick conversational rhythm.
- Write to colleagues as `你` or `大家`; avoid distant institutional phrasing.
- Use a few purposeful emoji markers such as `📢`, `✅`, `🚀`, `⚠️`, and `💬`; do not decorate every sentence.
- Prefer specific outcomes such as `不用再截图指导客户` over generic claims such as `大幅提升效率`.
- Preserve all product names, menu paths, version numbers, eligibility conditions, and rollout facts exactly.
- Do not invent data, version requirements, availability, compliance claims, or customer promises.
- Do not use the stock phrase `千呼万唤始出来` unless the user explicitly requests it.
- Omit the reminder section when no real reminder exists.
- End with one natural question or invitation for feedback when appropriate.

## Missing Information

Proceed with reasonable copy when the core capability and steps are clear. Ask one concise question only when a missing fact would make the announcement inaccurate or unusable, such as an unknown operation path, rollout scope, or mandatory version requirement.

## Publication Confirmation Gate

1. First output the complete article under the label `待确认稿`.
2. End with `请回复“确认发布”，或直接指出需要修改的内容。`
3. Stop and wait. Do not label the copy as final, publish-ready, approved, or published while confirmation is pending.
4. If the user requests changes, revise the draft and ask for confirmation again.
5. Continue only after explicit approval such as `确认发布`, `确认`, `可以发布`, or an equivalent statement.
6. After approval, return the unchanged approved text under the label `正式发布版`.
7. Never send or publish to an external platform unless the user separately and explicitly requests that external action.

## Output Shape

Use this compact article structure, adapting headings when the source is extremely short:

```text
[emoji] [opening, pain point, and launch news]

✅ 对你有什么用：
- [benefit]
- [benefit]

🚀 怎么用：
[short operation path]

⚠️ [real reminder, only if applicable]

💬 [interactive close]
```
