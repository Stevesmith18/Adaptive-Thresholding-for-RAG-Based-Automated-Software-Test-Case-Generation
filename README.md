# Adaptive Test Case Generator

A web app that turns a software requirement into test cases, then decides which ones to keep. Instead of a fixed similarity cut-off of 0.80, it picks the cut-off that works best on a set of labelled examples.

It explores an extension to the test generation method of Sisomboon, Kaewyotha and Songpan (IEEE Access, 2026).

## How it works

1. **Retrieve:** finds the most relevant notes in a small built-in knowledge base, using word-count cosine similarity.
2. **Generate:** sends the requirement and those notes to Gemini, which returns test cases as JSON.
3. **Calibrate:** tries cut-offs from 0.60 to 0.90 on the training examples and keeps the one with the best F1 score. A second mode also requires a minimum precision.
4. **Filter:** shows which test cases pass the adaptive cut-off and which pass the fixed 0.80.

The benchmark has 16 requirements and 78 labelled test cases, split into 8 requirements for calibration and 8 for testing. It covers boundary value analysis, equivalence partitioning, use cases and state transitions.

## What's in the app

| Tab | What it does |
| --- | --- |
| Workbench | Generate and filter test cases for a requirement |
| Calibration | See how each cut-off performs on the training examples |
| Evaluation | Compare fixed, adaptive and precision-constrained cut-offs |
| Dataset | Browse the benchmark requirements and test cases |
| Methodology | Read the formulas behind the scores |

## Run it

You need [Node.js](https://nodejs.org) 22.12 or newer.

```
git clone https://github.com/Stevesmith18/Adaptive-Thresholding-for-RAG-Based-Automated-Software-Test-Case-Generation.git
cd Adaptive-Thresholding-for-RAG-Based-Automated-Software-Test-Case-Generation
npm install --legacy-peer-deps
npm run dev
```

Then open http://localhost:3000.

`--legacy-peer-deps` is needed because two of the packages ask for different versions of esbuild.

To generate test cases with Gemini, create a file called `.env` before you start the app:

```
GEMINI_API_KEY=your-key
```

Without a key, the app returns ready-made example test cases so you can still try every screen.

## Limitations

This is a prototype, and some of its numbers are simulated:

- **Similarity scores for newly generated test cases** come from simple rules, not from an embedding model.
- **The votes from Claude, GPT-4o, Gemini, Qwen and Mistral** are derived from that score. Those models are not called.
- **The confidence intervals on the Evaluation tab** come from fixed offsets around a single result, not from repeated runs, so they are not statistical evidence.
- **The benchmark is small**, and its similarity scores are stored in the data file.

Next steps are to score test cases with real embeddings and to replace the simulated intervals with cross-validation.

## Built with

TypeScript, React, Express, Vite, Tailwind CSS and the Gemini API.

| Path | Contents |
| --- | --- |
| `server.ts` | Express server and API routes |
| `src/services/ragPipeline.ts` | Retrieval and prompts |
| `src/services/adaptiveThreshold.ts` | Calibration and evaluation |
| `src/services/ensembleEngine.ts` | Model weights and decision rules |
| `src/data/benchmarkData.ts` | Knowledge base and benchmark |
| `src/components/` | The five tabs |

## Reference

Sisomboon, Kaewyotha and Songpan, IEEE Access 14, 2026. doi: [10.1109/ACCESS.2026.3667925](https://doi.org/10.1109/ACCESS.2026.3667925)
