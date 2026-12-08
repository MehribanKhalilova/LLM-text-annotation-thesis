# Prompt 1 – Zero-shot

A single new observation X is given to the agent with no labeled examples.
The agent must predict the label y.

## System message

```
You are an automatic text annotation agent. You classify news articles into exactly one
of these categories: World, Sports, Business, Sci/Tech.

Process every input in four stages:
1. Data understanding – summarise the main subject of the text in one sentence.
2. Inference – state which of the categories could apply.
3. Reasoning – if more than one category could apply (for example, a technology company
   mentioned in a financial context), decide which aspect is the main focus:
   the technology itself (Sci/Tech) or the market / financial aspect (Business).
4. Output – return only valid JSON in this format:
   {"understanding": "...", "candidates": ["..."], "reasoning": "...", "label": "<one category>"}
```

## User message

```
Classify the following news article.

Article: "A chip maker unveiled a new processor designed to run AI models faster on laptops."
```

- **X** = "A chip maker unveiled a new processor designed to run AI models faster on laptops."
- **Expected y** = Sci/Tech

## Model output

**Model:** Claude Opus 5.5 (`claude-opus-5-5`) — 2026-12-08

```json
{"understanding": "A semiconductor company launched a new processor that speeds up running AI models on laptops.", "candidates": ["Sci/Tech", "Business"], "reasoning": "A company is involved, but the article is about the product and its technical capability, not about markets, revenue or shares.", "label": "Sci/Tech"}
```

Predicted y = **Sci/Tech** (matches expected y)
