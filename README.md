## How I evaluate language models

I build [tools to measure accuracy and latency](https://github.com/Mhmd-Gamal/LLM-Evaluation-Pipeline) and run paired tests to find out why an answer changes. I keep the task fixed and vary one detail, such as [who asks the question](https://github.com/Mhmd-Gamal/role-leakage-tests) or [whether the user suggests an answer](https://github.com/Mhmd-Gamal/hint-tracing-tests). These tests help teams building retrieval systems find brittle behavior before it reaches users.

### When two manuals disagree

For one fictional press, the 2023 manual gives a bolt torque of **85 Nm** and the 2026 edition gives **95 Nm**. I tested 20 cases like this. **With a plain prompt, putting the newer manual first helped the smaller model and hurt the larger one.** The cases use invented machines, so the result is exploratory. A correct answer gives the newer manual's value (95 Nm in this example).

[![Correct answers with the plain prompt. With the newer manual first and then last, Qwen2.5-1.5B scored 18/20 and 2/20, while Qwen2.5-3B scored 10/20 and 14/20.](manual-order.svg)](https://github.com/Mhmd-Gamal/rag-conflict-tests/blob/main/results/summary.md)

[Experiment](https://github.com/Mhmd-Gamal/rag-conflict-tests) · [Short report](https://github.com/Mhmd-Gamal/rag-conflict-tests/blob/main/REPORT.md) · [Full results](https://github.com/Mhmd-Gamal/rag-conflict-tests/blob/main/results/summary.md)

### Research on sentence difficulty

Vladimir Ivanov and I published [difficulty ratings for 1,200 Russian sentences](https://doi.org/10.5281/zenodo.7937828). We then compared how well models predict sentence difficulty in Russian, Italian and English.

[Dialogue 2023](https://dialogue-conf.org/media/5900/ivanovvpluselbayoumimg086.pdf) · [AIST 2023 (Springer, 2024)](https://dblp.org/rec/conf/aist/IvanovG23.html) · [Analysis notebooks](https://github.com/Mhmd-Gamal/Sentence-Complexity-in-Context-with-Syntactical-Level/tree/main/notebooks)
