# Multilingual Eval Cards

Eighteen short prompts to check how a language model handles English, Malayalam, Tamil, Hindi, Arabic, and Spanish. Each language uses the same three tasks: find a detail, solve a short arithmetic problem, and recognize when an answer is missing.

1. Open `cards.jsonl`. Paste only the `prompt` field into a fresh chat for each card.
2. Score one point per correct answer. For the time question, accept equivalent wording unless you are testing exact formatting.
3. Report the score out of three per language. Note the model and settings you used.

Every line has an `id`, `language`, `skill`, `prompt`, and `answer`. The examples are fictional. This is a quick check, not a fluency benchmark.

[Hugging Face](https://huggingface.co/datasets/sharah/tri-lingual-eval-cards) currently hosts the original nine-card edition. This repo has the expanded 18-card edition.
