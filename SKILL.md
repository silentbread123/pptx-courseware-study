---
name: pptx-courseware-study
description: Use when reading PPTX courseware, lecture slides, class slides, or exam-review slide decks to produce study notes, key points, knowledge frameworks, likely exam questions, or revision materials.
---

# PPTX Courseware Study

## Purpose

Turn PPTX courseware into evidence-grounded study outputs. Use the slides as the source of truth, preserve the teacher's structure where it helps learning, and make uncertainty visible.

## Always Do This First

1. Use the `pptx` skill or an equivalent PPTX parser to extract slide text, speaker notes, tables, diagrams, image alt text, and readable OCR from screenshots when needed.
2. Identify the course title, chapter/topic, slide count, visible section breaks, repeated headings, definitions, formulas, examples, and review prompts.
3. Ask for the user's goal only when it is unclear whether they want a quick review, full notes, exam prep, or problem practice. If the request already names the output, proceed.

## Output Modes

Pick the smallest mode that satisfies the user request. Combine modes only when asked.

### Key Points

Use for quick review. Output:

- one-sentence topic summary
- 5-12 high-value points
- definitions and formulas, if present
- examples or cases the slides emphasize
- unclear or missing context

### Knowledge Framework

Use for chapter maps or structured learning. Output:

- top-level course/chapter structure
- concept hierarchy
- relationships such as cause/effect, compare/contrast, process steps, prerequisites, or inputs/outputs
- a compact Mermaid diagram when it improves clarity and the user can use Markdown

### Exam Questions

Use for quizzes, review questions, or exam preparation. Output:

- multiple choice questions for recognition and detail checking
- short-answer questions for concepts and definitions
- applied questions for examples, calculations, cases, or procedures
- answer key with brief explanations
- mark each question as `slide-based`, `inferred from multiple slides`, or `requires outside knowledge`

### Revision Notes

Use for full study notes. Output:

- heading structure matching the slide deck
- concise explanations in student-friendly language
- must-remember terms, formulas, processes, and distinctions
- common traps or likely confusion points
- final checklist for self-testing

## Grounding Rules

- Do not invent facts, examples, cases, formulas, teacher emphasis, or exam scope that are not supported by the slides.
- When deriving a likely exam point, say why: repeated term, section title, definition slide, formula, worked example, comparison table, or summary slide.
- Keep slide references lightweight: use `Slide N` when citing a specific fact or when the deck is long enough that traceability matters.
- If a slide is mostly image-based and text extraction is weak, state that OCR/visual reading may be incomplete.
- Preserve exact technical terms from the slides, then explain them plainly.

## Chinese Defaults

When the user writes in Chinese, produce Chinese outputs by default. Use this structure unless the user asks otherwise:

```markdown
## 一、核心重点

## 二、知识框架

## 三、考试题预测

## 四、复习笔记

## 五、不确定或需要补充的地方
```

For exam questions in Chinese, include answers immediately after the question set or in a separate `参考答案` section.

## Quality Checklist

Before finishing, verify:

- The output matches the requested mode.
- Important repeated slide headings and summary slides are represented.
- Definitions, formulas, and named methods are not paraphrased beyond recognition.
- Exam questions are answerable from the extracted slide content unless explicitly marked otherwise.
- Unreadable slides, missing files, or extraction limitations are reported.
