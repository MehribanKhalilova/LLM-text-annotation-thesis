# Prompt 2 – Few-shot

The zero-shot prompt is extended with known (X, y) pairs from
`data/ag_news_examples.csv` (Lab 1.2), so the agent sees the expected pattern
before classifying the same new observation X.

## System message

Same as in `prompt1_zero_shot.md`.

## User message

```
Here are labeled examples:

Example 1
Article: "Microsoft announced a new artificial intelligence model for developers."
Label: Sci/Tech

Example 2
Article: "The national football team won the championship final."
Label: Sports

Example 3
Article: "European leaders met to discuss a new security agreement."
Label: World

Example 4
Article: "Company shares increased after strong quarterly earnings."
Label: Business

Example 5
Article: "Researchers introduced a new processor for machine learning workloads."
Label: Sci/Tech

Example 6
Article: "A major tennis tournament concluded with an unexpected victory."
Label: Sports

Now classify the following news article, following the four stages.

Article: "A chip maker unveiled a new processor designed to run AI models faster on laptops."
```

- **X** = "A chip maker unveiled a new processor designed to run AI models faster on laptops."
- **Expected y** = Sci/Tech

## Model output

**Model:** Claude Opus 5.5 (`claude-opus-5-5`) — 2026-12-08

```json
{"understanding": "A chip maker announced a new laptop processor optimised for AI workloads.", "candidates": ["Sci/Tech", "Business"], "reasoning": "This matches the pattern of Examples 1 and 5 (new AI / processor products → Sci/Tech) rather than Example 4 (share price → Business); the focus is the technology itself.", "label": "Sci/Tech"}
```

Predicted y = **Sci/Tech** (matches expected y)
