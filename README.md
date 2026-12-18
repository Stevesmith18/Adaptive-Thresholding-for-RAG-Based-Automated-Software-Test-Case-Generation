# Adaptive test case generator

Upload requirements (PDF, DOCX, PPTX, TXT, CSV). Open LLMs on your own computer write test cases. The app validates them with
thresholds fitted to your document, keeps the smallest reliable set, and compares the result with fixed thresholds.

## Set up once

1. Install Python 3.10 or newer from python.org. On Windows, tick "Add to PATH".
2. Install Ollama from https://ollama.com/download and open it.
3. Windows: double-click `setup.bat`. Mac or Linux: run `./setup.sh`. It downloads about 5.4 GB of models.

There is no API key, no account and no charge. The LLMs run on your computer.

**Already have `qwen2.5:7b` in Ollama?** Setup skips Gemma and the app uses Qwen to write the tests. It suits 16 GB of memory.

**Slow laptop or little memory?** Use the small models instead: `ollama pull gemma3:1b` and `ollama pull llama3.2:1b`.
Do not install the larger ones as well, because the app prefers them. Small models write weaker tests.

## Start

- Windows: double-click `run.bat`. Mac or Linux: `./run.sh`
- Open http://localhost:5000

Without Ollama the app uses simple offline templates. They let you try the screens. They are not LLM output.

## Put it online for free

With the website running, double-click `share.bat` (or run `./share.sh`). It prints a public address that ends in
trycloudflare.com. The link is free and needs no account. It works while your computer, `run.bat` and `share.bat` stay on,
and the address changes each time. Anyone with the link can use the site and open earlier runs.

## Check it

    python tests/test_app.py     # no LLM needed, replies are faked
    python evaluate.py           # repeats the adaptive and fixed comparison

## Files

| File | Job |
| --- | --- |
| `app.py` | Web server and API |
| `core/parser.py` | Reads files and finds requirements and reference test cases |
| `core/pipeline.py` | Requirement check, retrieval, prompts, test case checks, labels, final set |
| `core/llm.py` | Talks to the LLMs in Ollama on this computer |
| `core/thresholds.py` | Score distributions and adaptive thresholds |
| `core/bench.py` | Benchmark scores and the validation prior |
| `core/embedder.py` | all-MiniLM-L6-v2 embeddings on the CPU |
| `core/report.py` | PDF export |
| `evaluate.py` | Cross-validated comparison of five threshold methods, retrieval test, 95% intervals |
| `data/benchmark.json` | 48 requirements with test cases |

## Limits

- Old `.doc` and `.ppt` files must be saved as `.docx`, `.pptx` or PDF first. Scanned PDFs have no text to read.
- One run at a time. Speed depends on your processor.

## Credits

- Benchmark requirements come from https://github.com/wararatkku/rag-ensemble-acceptance-test-generation
  (Kaggle, ISTQB and project data), with label fixes in EP01 and EP04 and one duplicate ID renamed.
  It accompanies Sisomboon, Kaewyotha and Songpan, IEEE Access 14, 2026, doi 10.1109/ACCESS.2026.3667925.
  The fixed thresholds 0.50, 0.75 and 0.85 are from that paper.
- Embedding model: sentence-transformers/all-MiniLM-L6-v2, Apache 2.0, int8 ONNX build.
