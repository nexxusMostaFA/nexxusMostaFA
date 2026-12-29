<p><img src="hero.svg" width="100%" alt="Mostafa Fakhry, AI engineer and full-stack developer in Cairo. Six projects stand as a skyline over the Nile: BKOTT, Bayan AI, StarRoute, Taweel AI, RAG Engine and Bykii AI Factory."></p>

<p>
<a href="mailto:mostafatahafakhry01@gmail.com"><img src="btn-email.svg" height="42" alt="Email me"></a>
<a href="https://wa.me/201019185390"><img src="btn-whatsapp.svg" height="42" alt="WhatsApp"></a>
<a href="https://www.linkedin.com/in/mostafa-t-fakhry-51b1a1261"><img src="btn-linkedin.svg" height="42" alt="LinkedIn"></a>
<a href="https://www.kaggle.com/mostafataha2127095"><img src="btn-kaggle.svg" height="42" alt="Kaggle"></a>
<a href="https://x.com/NexxusMostafa"><img src="btn-x.svg" height="42" alt="X"></a>
</p>

I take AI products from idea to production: model services, RAG pipelines, fine-tuning and agents, plus the backend, frontend and servers around them. The first four products below are live today.

I freelance on Khamsat and Mostaql, and I'm open to **freelance projects, AI/ML internships and research collaborations**.

## The skyline, one building at a time

<a id="bkott" href="https://bkott.com"><img src="bkott.svg" width="100%" alt="1. BKOTT: the AI behind a live Arabic and English marketplace"></a>

I designed, built and deployed the whole AI layer of this marketplace and hiring platform: 11 AI modules served by 4 FastAPI services. Search in English and it finds the Arabic listing. **[bkott.com](https://bkott.com)**

<details>
<summary><b>How BKOTT works</b></summary>

- **Search:** OpenAI embeddings in pgvector, blended with Arabic-aware keyword search through Reciprocal Rank Fusion. The same vectors match jobs to CVs.
- **Writing help:** product photo to full listing draft, profile copy streamed over SSE, CV generation, and ATS scoring with OCR for scanned CVs.
- **Trust and safety:** a review agent approves clean content and escalates the rest to admins. It fails closed, so an outage can never approve anything.
- **Store import:** a Playwright scraper turns a store URL into translated, categorised, de-duplicated listings.
- **Chatbot:** streamed answers that cite real products, re-indexed on every catalogue change.
- **Built with:** FastAPI, GPT-4o-mini, Mistral Pixtral, pgvector, NestJS, React, Docker, Nginx, Cloudflare

</details>

<br>

<a id="bayan-ai" href="https://bayanai.com"><img src="bayan.svg" width="100%" alt="2. Bayan AI: an Islamic study assistant that shows its sources"></a>

A bilingual assistant for the Qur'an, tafsir, hadith and fiqh, on web, Android and iOS. It answers from more than 100 classical books and cites the book, author, volume and page. **[bayanai.com](https://bayanai.com)**

<details>
<summary><b>How Bayan AI works</b></summary>

- **Answers:** a FastAPI RAG service streams over SSE, with the first words in about 2 seconds and a cache for repeated questions.
- **Payments:** subscriptions by card, Google Play Billing and Apple In-App Purchases, all verified on the server.
- **Developer API:** paid, OpenAI-style keys billed on real token use, with atomic credit holds.
- **Operations:** Docker Compose behind Nginx TLS, with GitHub Actions running tests, building images and deploying.
- **Built with:** React, TypeScript, Express, PostgreSQL, Drizzle ORM, pgvector, Capacitor, FastAPI

</details>

<br>

<a id="starroute" href="https://starroutemath.com"><img src="starroute.svg" width="100%" alt="3. StarRoute: a live math school whose video adapts to weak internet"></a>

A bilingual learning platform for high-school math that I built and run, with real students in it. It handles live classes, recordings, exams, attendance and messages to parents. **[starroutemath.com](https://starroutemath.com)**

<details>
<summary><b>How StarRoute works</b></summary>

- **Video:** Zoom recordings arrive by webhook, get transcoded into 720p, 480p and 360p HLS, and play only for enrolled students through a signed-cookie Cloudflare Worker.
- **Live classes:** a unique Zoom join link per student, with attendance computed from an idempotent event ledger.
- **Access:** JWT refresh tokens, 5 roles and a 2-device limit per student.
- **Operations:** 3 API replicas behind Nginx, rolling deploys with health checks, staging, k6 load tests, Sentry and off-site backups.
- **Built with:** Express 5, TypeScript, React 19, MongoDB, Redis, BullMQ, ffmpeg, Cloudflare R2, Docker

</details>

<br>

<a id="taweel-ai" href="https://taweelai.com"><img src="taweel.svg" width="100%" alt="4. Taweel AI: Islamic dream interpretation, backed by semantic search"></a>

A full product built from scratch: RAG backend, frontend, accounts, subscription payments and deployment. FastAPI, PostgreSQL and pgvector. **[taweelai.com](https://taweelai.com)**

<br>

<p><img id="rag-engine" src="rag-engine.svg" width="100%" alt="5. RAG Engine: cited answers over any document collection"></p>

The reusable service behind Bayan AI, running over 100k+ chunks. Swap the LLM, embeddings or vector store (pgvector, Qdrant, Pinecone) per project. A benchmark harness picks the best setup for each dataset, and a red-team suite checks its prompt-injection defences.

<br>

<p><img id="bykii" src="bykii.svg" width="100%" alt="6. Bykii AI Factory: agents that turn a client brief into a deployed app"></p>

Claude Code agents write the PRD, architecture and sprint plan, then build, push and deploy the app. A sprint ships only if the build, the tests and a live smoke test all pass. Anything blocked is never merged.

## How the products are wired

Each line is a product. Each stop is something it runs on.

<p><img src="stack-map.svg" width="100%" alt="Metro map of the stack. BKOTT: React, NestJS, FastAPI, OpenAI, pgvector, Docker. Bayan AI: React, Express, FastAPI, OpenAI, pgvector, Docker. StarRoute: React, Express, MongoDB, Docker. RAG Engine: FastAPI, OpenAI, pgvector, Docker. Taweel AI: FastAPI, pgvector, Hostinger. Bykii: FastAPI, Claude Code, systemd."></p>

<details>
<summary><b>My full toolbox, and where I used each part</b></summary>

<br>

| Area | Tools | Used in |
|:--|:--|:--|
| **LLMs and agents** | OpenAI, Gemini, Mistral, Groq, Claude Code, LangChain | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#bayan-ai"><img src="cite-2.svg" width="24" alt="2"></a> <a href="#rag-engine"><img src="cite-5.svg" width="24" alt="5"></a> <a href="#bykii"><img src="cite-6.svg" width="24" alt="6"></a> |
| **Retrieval** | pgvector, Qdrant, Pinecone, BM25, rank fusion, reranking | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#bayan-ai"><img src="cite-2.svg" width="24" alt="2"></a> <a href="#taweel-ai"><img src="cite-4.svg" width="24" alt="4"></a> <a href="#rag-engine"><img src="cite-5.svg" width="24" alt="5"></a> |
| **Backend** | FastAPI, NestJS, Express, Flask, Drizzle | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#bayan-ai"><img src="cite-2.svg" width="24" alt="2"></a> <a href="#starroute"><img src="cite-3.svg" width="24" alt="3"></a> <a href="#taweel-ai"><img src="cite-4.svg" width="24" alt="4"></a> <a href="#rag-engine"><img src="cite-5.svg" width="24" alt="5"></a> <a href="#bykii"><img src="cite-6.svg" width="24" alt="6"></a> |
| **Web and mobile** | React, TypeScript, Vite, Redux Toolkit, Capacitor | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#bayan-ai"><img src="cite-2.svg" width="24" alt="2"></a> <a href="#starroute"><img src="cite-3.svg" width="24" alt="3"></a> |
| **Data** | PostgreSQL, MongoDB, Redis, Supabase, Oracle SQL | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#bayan-ai"><img src="cite-2.svg" width="24" alt="2"></a> <a href="#starroute"><img src="cite-3.svg" width="24" alt="3"></a> <a href="#taweel-ai"><img src="cite-4.svg" width="24" alt="4"></a> |
| **Operations** | Docker, Nginx, Linux, Cloudflare, GitHub Actions, k6, Sentry | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#bayan-ai"><img src="cite-2.svg" width="24" alt="2"></a> <a href="#starroute"><img src="cite-3.svg" width="24" alt="3"></a> <a href="#bykii"><img src="cite-6.svg" width="24" alt="6"></a> |
| **Vision and ML** | PyTorch, TensorFlow, Keras, YOLOv8, OpenCV, scikit-learn | [Repositories below](#more-work) |
| **Fine-tuning** | LoRA, Qwen2.5, LLaMA-Factory, Transformers, W&B | [Arabic news model](#more-work) |
| **Automation** | n8n, WhatsApp API, Telegram API, Zoom API, Playwright | <a href="#bkott"><img src="cite-1.svg" width="24" alt="1"></a> <a href="#starroute"><img src="cite-3.svg" width="24" alt="3"></a> [and more](#more-work) |

</details>

## More work

<p>
<a href="https://github.com/nexxusMostaFA/Football-analysis-YOLO-tracker"><img src="card-football.svg" width="49%" alt="Football analysis"></a>
<a href="https://github.com/nexxusMostaFA/N8N"><img src="card-whatsapp.svg" width="49%" alt="WhatsApp assistant"></a>
<a href="https://github.com/nexxusMostaFA/FACE-RECOGNATION"><img src="card-face.svg" width="49%" alt="Face recognition API"></a>
<img src="card-finetune.svg" width="49%" alt="Arabic news to JSON">
</p>

- **[Football analysis](https://github.com/nexxusMostaFA/Football-analysis-YOLO-tracker)** tracks players, referees and the ball with YOLOv8 and ByteTrack, then works out teams, speed and distance while correcting for camera movement.
- **[WhatsApp RAG assistant](https://github.com/nexxusMostaFA/N8N)** answers text, voice, image and video messages from a company's Google Drive, built in n8n with Gemini and pgvector.
- **[Face recognition API](https://github.com/nexxusMostaFA/FACE-RECOGNATION)** registers and verifies faces, with image-quality checks and mask detection. InsightFace, Flask and MongoDB.
- **Arabic news to JSON** is Qwen2.5-1.5B fine-tuned with LoRA on 2,700 examples to extract the title, entities, category and summary.
- **Egyptian ID verification** separates real cards from fakes with a custom CNN, OCR and a 3-stage pipeline.
- **Earlier notebooks:** [CNNs and transfer learning](https://github.com/nexxusMostaFA/CNN-PROJECTS), [classical ML](https://github.com/nexxusMostaFA/ML-PROJECTS), [data analysis](https://github.com/nexxusMostaFA/DATA-ANALYSIS-PROJECTS)

## Background

Computer Science at Cairo University, a diploma in AI and Data Science from Instant (2024), and Coursera's Machine Learning and Deep Learning specializations, in progress. I competed in the CPC programming contests in 2022 and 2023. I speak Arabic natively and work in English.

<p><a href="mailto:mostafatahafakhry01@gmail.com"><img src="footer.svg" width="100%" alt="Have something to build? Email me at mostafatahafakhry01@gmail.com"></a></p>
