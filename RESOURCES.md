# Testing an AI draft

Start with **Load example** and copy the AI prompt. Run it twice, changing one instruction at a time. Keep the same model and compare both drafts against these checks.

| Check | Pass condition |
| --- | --- |
| Timing | The post is due within seven days of the visit. The visit date stays open. |
| Fees | CNY 200–350 per person remains a range. |
| Rights | The draft asks about reuse rights and flags missing application details. |

## Open-source tools

- [Ollama](https://github.com/ollama/ollama) — run a local model and paste the sample prompt into its chat.
- [LLM](https://github.com/simonw/llm) — after configuring a model, run `llm < "AI prompt.txt"` with the English export.
- [Promptfoo](https://github.com/promptfoo/promptfoo) — compare prompt versions with the same three checks.

## 简体中文

点击「填入示例」，把 AI 指令交给同一模型，每次只修改一项要求。检查是否保留到店后七天内发布、每人 200 至 350 元的区间，以及是否询问素材授权和报名方式。到店日期应留待确认。

可用 Ollama 在本机试写、用 LLM 读取文本文件，或用 Promptfoo 比较两个版本。

## 日本語

「入力例」のプロンプトを同じモデルで試し、指示を一つずつ変えます。来店後7日以内の投稿、1人200〜350元という範囲、素材の利用許諾と応募方法の確認が含まれているかを調べます。来店日は未定です。

Ollama でローカルモデルを試し、LLM でテキストを読み込み、Promptfoo で指示の違いを比較できます。
