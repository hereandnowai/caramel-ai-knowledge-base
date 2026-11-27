<div align="center">
  <img src="https://raw.githubusercontent.com/hereandnowai/images/refs/heads/main/logos/logo-of-here-and-now-ai.png" alt="HERE AND NOW AI Logo" width="400"/>

  <h1>Caramel AI Knowledge Base: Shared Data for Building a RAG Chatbot</h1>

  <p><em>"AI is Good"</em></p>

  <p>
    <img src="https://img.shields.io/badge/Format-Markdown-004040?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown"/>
    <img src="https://img.shields.io/badge/Use-RAG_practice-FFDF00?style=for-the-badge&logoColor=004040" alt="RAG practice"/>
    <img src="https://img.shields.io/badge/Data-Synthetic-004040?style=for-the-badge" alt="Synthetic data"/>
  </p>
</div>

---

## What this is

One long Markdown document of product documentation for **Caramel AI**, a **fictional** LLM inference platform, plus a matching set of evaluation questions. Every student uses the same files, so everyone's chunking, embeddings, retrieval and answers can be compared fairly.

The data is synthetic. Caramel AI, its prices, limits and URLs are invented for training, and all domains use the reserved `.example` suffix.

| File | What it contains |
|---|---|
| [`caramel-ai-knowledge-base.md`](caramel-ai-knowledge-base.md) | Front matter, then 43 numbered `##` sections: getting started, API keys, regions, models, chat completions, streaming, reasoning, structured outputs, tools, embeddings, batch, caching, SDKs, Spring AI, safety, rate limits, 429 handling, errors, timeouts, latency, SLA, billing, pricing, usage, privacy, support, a troubleshooting FAQ, a glossary and a changelog |
| [`caramel-ai-golden-questions.jsonl`](caramel-ai-golden-questions.jsonl) | 40 questions: 35 answerable, each naming the section(s) that should be retrieved and facts the answer must contain; 5 deliberately **not** answerable from the docs (to test that the bot does not invent prices or account data). 5 are follow-ups with a `history` field |
| [`FACTS.md`](FACTS.md) | The fact sheet the document was written from. Every number in the knowledge base matches it |

## Download

```bash
# the whole repository
git clone https://github.com/hereandnowai/caramel-ai-knowledge-base.git

# or just the two data files, into your project's knowledge-base/ folder
mkdir -p knowledge-base
curl -fsSL -o knowledge-base/caramel-ai-knowledge-base.md \
  https://raw.githubusercontent.com/hereandnowai/caramel-ai-knowledge-base/main/caramel-ai-knowledge-base.md
curl -fsSL -o knowledge-base/caramel-ai-golden-questions.jsonl \
  https://raw.githubusercontent.com/hereandnowai/caramel-ai-knowledge-base/main/caramel-ai-golden-questions.jsonl
```

## How the document is shaped for RAG

- **Split on `## ` headings.** Each of the 43 sections is self-contained: its first sentence names the topic and the product, and key facts are repeated instead of referring to "the section above". One section is therefore a good first-level chunk.
- **Long sections** have `###` subsections. Split them further with a token splitter (about 400-600 tokens per chunk works well) and keep the section heading in each chunk's metadata.
- **Metadata to keep** per chunk: `source` (the file name), `section` (the full heading, for example `36. Pricing`), and `url` from the front matter. The golden questions use the section heading as the expected answer location.
- **Deliberate gaps.** Only three models have prices in the document. Questions about the other models' prices, a customer's own balance, discounts or fine-tuning must be answered with "not in the documentation" plus a pointer to the pricing page or support.

## Using the golden questions

Each line is one JSON object:

```json
{"id":"q21","question":"What are the rate limits on the Developer tier?","history":[],"answerable":true,"expected_sections":["29. Rate limits and usage tiers"],"must_include":["500"]}
```

- **Retrieval hit-rate@5:** the share of answerable questions where at least one of the top 5 retrieved chunks comes from an `expected_sections` entry.
- **MRR:** the average of 1/rank of the first correct chunk.
- **Answer checks:** every `must_include` string appears in the answer, and for unanswerable questions no invented number appears.

Targets used in the HERE AND NOW AI course: hit-rate@5 ≥ 0.85 and MRR ≥ 0.60.

## Built with this data

- Prompt pack and builds: [Haiku 5.5](https://github.com/hereandnowai/spring-ai-chatbot-caramel-ai-haiku-5-5), [Sonnet 5.5](https://github.com/hereandnowai/spring-ai-chatbot-caramel-ai-sonnet-5-5), [Opus 5.5](https://github.com/hereandnowai/spring-ai-chatbot-caramel-ai-opus-5-5)
- Agent skills for Spring AI and RAG: [hereandnowai/agent-skills](https://github.com/hereandnowai/agent-skills)

## License

[MIT](LICENSE)

## Connect with Us

<div align="center">

Built by **[HERE AND NOW AI](https://hereandnowai.com)**

| Channel | Link |
|---|---|
| Website | [hereandnowai.com](https://hereandnowai.com) |
| LinkedIn | [linkedin.com/company/hereandnowai](https://www.linkedin.com/company/hereandnowai/) |
| X | [@hereandnow_ai](https://x.com/hereandnow_ai) |
| Instagram | [@hereandnow_ai](https://instagram.com/hereandnow_ai) |
| YouTube | [@hereandnow_ai](https://youtube.com/@hereandnow_ai) |
| GitHub | [github.com/hereandnowai](https://github.com/hereandnowai) |
| Email | [info@hereandnowai.com](mailto:info@hereandnowai.com) |
| Phone | +91 996 296 1000 |

*"AI is Good"*

</div>
