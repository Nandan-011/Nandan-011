<img src="./banner.svg" alt="Nandan Konkeni. I build AI tools that work in Japanese and English, and then I measure them." width="100%">

I'm a final-year CS (AI/ML) student at SRM University AP, on the Destination Japan placement track. Lately I've been building small, complete AI projects around problems that come up in Japanese products: searching text that has no spaces between words, a support bot that has to check who owns an order before it answers, and receipts with 令和 dates and two tax rates.

[Portfolio](https://parvathi-portfolio-five.vercel.app) · [日本語版](https://parvathi-portfolio-five.vercel.app/?lang=ja) · [LinkedIn](https://www.linkedin.com/in/parvathi-nandan-konkeni/) · [Email](mailto:nandankonkeni97304@gmail.com)

### What I'm working on

<table>
<tr>
<td width="44%"><a href="https://github.com/Nandan-011/bilingual-support-rag"><img src="https://raw.githubusercontent.com/Nandan-011/bilingual-support-rag/main/docs/screenshot-en.png" alt="Bilingual Support RAG screenshot"></a></td>
<td valign="top">
<b><a href="https://github.com/Nandan-011/bilingual-support-rag">bilingual-support-rag</a></b><br><br>
A help-centre assistant that answers in Japanese or English, in whichever language you asked, with numbered citations. Character-bigram BM25 and multilingual embeddings, merged with Reciprocal Rank Fusion. Offline, it ranks the right article first for 22 of 24 eval questions.<br><br>
<code>Python</code> <code>FastAPI</code> <code>Claude API</code>
</td>
</tr>
<tr>
<td width="44%"><a href="https://github.com/Nandan-011/mochi-support-bot"><img src="https://raw.githubusercontent.com/Nandan-011/mochi-support-bot/main/docs/screenshot.png" alt="Mochi Market Support Bot screenshot"></a></td>
<td valign="top">
<b><a href="https://github.com/Nandan-011/mochi-support-bot">mochi-support-bot</a></b><br><br>
A support agent for a made-up Japanese marketplace. It looks up orders, tracks parcels and opens returns by calling backend tools, and hands over to a human after three failed calls. I wrote the tool-use loop by hand, and the same tools also run as an MCP server.<br><br>
<code>Python</code> <code>Tool use</code> <code>MCP</code> <code>SQLite</code>
</td>
</tr>
<tr>
<td width="44%"><a href="https://github.com/Nandan-011/japan-receipt-extractor"><img src="https://raw.githubusercontent.com/Nandan-011/japan-receipt-extractor/main/docs/report.png" alt="Receipt extraction eval report"></a></td>
<td valign="top">
<b><a href="https://github.com/Nandan-011/japan-receipt-extractor">japan-receipt-extractor</a></b><br><br>
Turns OCR text from Japanese receipts into validated JSON and scores every field on 160 labelled receipts. My rule-based version is perfect on the layouts I wrote it for and gets 0% on 40 it has never seen. That gap is the whole point of the project.<br><br>
<code>Python</code> <code>Pydantic</code> <code>Evals</code> <code>CI</code>
</td>
</tr>
</table>

### Before that

- **[ResumeAI](https://github.com/Nandan-011/Resume-Matching-System-with-TF-and-IDF)**: a resume screener that runs entirely in the browser. TF-IDF and cosine similarity written from scratch in JavaScript.
- **[Interview Preparation Platform](https://github.com/Nandan-011/Interview_Preparation_Platform)**: React, Node, Express and MongoDB. Submitted code runs in a sandbox built on Node's `vm` module.
- **PSF-Aware U-Net**: team research on removing cosmic-ray hits from Hubble images, 99.14% F1 on 330 frames. Written up, not yet submitted.
- **Plant disease classifier**: MobileNetV2 fine-tuned on 54,000 leaf images across 38 classes.

### A few facts

- Oracle Certified Professional, Java SE 17 · Oracle Agentic AI Foundations Associate · MongoDB Associate Developer
- 8-week virtual Salesforce developer internship (2025), Apex Specialist superbadge
- Japanese: NAT-TEST 5Q (N5 level). Sitting N4 in January 2027.
- Most used: Python, FastAPI, Pydantic, React, Node, MongoDB, Java

If you're hiring for AI or software roles in Japan or India, email is the quickest way to reach me.
