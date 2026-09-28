# Hey, I'm Parth 👋

**Full-stack AI builder · Backend, Voice AI & Software Engineering · DTU IT '27**

I’m an Information Technology undergraduate at Delhi Technological University. I recently worked as a Software Development Engineer at Tsubasa Technologies and previously as an AI Engineering Intern on the founding team at Triclops.

I like taking vague product ideas and making them concrete: defining the behavior, building the backend boundaries, testing where things break, and iterating until the system feels useful. I’m especially interested in backend engineering, Voice AI, and generative AI, but I’m always up for interesting problems that push me to learn something new.

## What I’m building and learning

- **BrainDump** → a voice-first personal inbox for turning scattered thoughts into tasks, reminders, notes, and ideas. The important part is the review step: AI can suggest structure, but the user stays in control before anything is saved.
- **Waypoint Voice Lab** → a real-time travel-support voice agent where I’m learning how live conversations, tool calls, failures, retries, and observability fit together.
- **Engineering fundamentals** → continuing to strengthen DSA, core CS, debugging, testing, and code review so I can build with better judgment as projects become more complex.

## Experience

### Software Development Engineer · Tsubasa Technologies Pty Ltd.
`Jun 2026 – Sept 2026`

At Tsubasa, I worked on SparkPTE, a PTE preparation product. The work went beyond building screens: it involved content systems, product infrastructure, scoring workflows, and the engineering decisions needed to make those pieces work together.

- Led end-to-end engineering for SparkPTE, building an Android-tested learning app across all 22 question types, Guided Practice, review workflows, and a 65-question Full Mock using shared renderer and scoring architectures.
- Re-engineered legacy WordPress/WP-Pro-Quiz data into an auditable content pipeline, recovering 1,927 questions and 1,485 media assets through typed schemas, provenance tracking, validation, immutable releases, and versioned runtime content packs.
- Built Firebase-backed infrastructure across Authentication, Firestore, Cloud Storage, and Cloud Functions, with verified-user access, owner-scoped data boundaries, server-side validation, and controlled content delivery and synchronization.
- Developed and evaluated asynchronous AI scoring workflows for subjective PTE tasks, benchmarking Gemini, Azure, and Speechace across latency, failure, cost, and scoring quality.

### AI Engineering Intern, Founding Team · SIHI BELLA LLC (TRICLOPS)
`Feb 2026 – Jun 2026`

At Triclops, I helped build an early version of a real-time restaurant-ordering voice agent. It was my first close look at how quickly a conversational system becomes complicated when calls, interruptions, partial orders, and real tool execution enter the picture.

- Built the initial functional version of a real-time restaurant-ordering voice agent in Python using LiveKit, streaming STT/TTS, LLM reasoning, and structured tool execution.
- Integrated Twilio for inbound calling and developed MongoDB-backed tools for menu search, modifier selection, cart updates, and structured order placement.
- Tested transcription, interruption, incomplete-order, and tool-execution failures; supported a senior engineer-led redesign through scenario testing, failure analysis, and product feedback.

## Selected work

### [BrainDump](https://github.com/Parth-Bisht-227/braindump)

A voice-first personal inbox for the moments when thoughts arrive faster than you can organize them. It turns unstructured speech into tasks, reminders, notes, and ideas, then stages them for review before persistence.

The backend separates AI-generated suggestions from actual database mutations, handling validation, authorization, relative-date normalization, and controlled writes.

`Python` · `FastAPI` · `Next.js` · `TypeScript` · `PostgreSQL` · `AssemblyAI`

### [Waypoint Voice Lab](https://github.com/Parth-Bisht-227/waypoint-voice-ai)

A multilingual real-time travel-support voice agent that can create and check applications, explain missing documents, and handle travel changes.

The project focuses on the engineering around the conversation: typed FastAPI and SQLite tools, confirmation-gated changes, transactional idempotency, provider fallback, and session-level observability. I validated it with 80 provider-free tests, 8 provider-backed evaluations, and live-call testing.

`Python` · `LiveKit` · `FastAPI` · `SQLite` · `Deepgram` · `Cartesia`

### SparkPTE

An Android-tested PTE preparation app spanning all 22 question types, Guided Practice, review workflows, and a 65-question Full Mock.

It also includes a versioned content pipeline that recovered 1,927 questions and 1,485 media assets from legacy data, Firebase-backed access and synchronization, and asynchronous AI scoring workflows for subjective tasks.

`React Native` · `TypeScript` · `Expo` · `Firebase` · `Cloud Functions`

### Other work

- [Manga-Splasher](https://github.com/Parth-Bisht-227/manga-splasher) · [Live Demo](https://manga-splasher.streamlit.app/) — a Pix2Pix manga colourisation system using a U-Net generator, PatchGAN discriminator, LAB-space preprocessing, and Streamlit.
- [Parth no Sekai](https://parth-no-sekai.vercel.app/) — a personal DSA revision workspace built to make practice outcomes, notes, and spaced review easier to maintain.

## How I use AI tools

I use tools such as **Codex** and **Claude Code** to move faster when I’m working in unfamiliar territory, reviewing implementation options, or handling repetitive work.

I still own the important parts: understanding the problem, deciding product behavior, setting architecture and data boundaries, validating the result, debugging failures, and deciding when something is ready to ship.

## Skills

- **Programming:** Python · Java · C++ · SQL
- **Backend & Databases:** FastAPI · Pydantic · PostgreSQL · MongoDB · SQLite · Streamlit
- **AI & Voice Systems:** Gemini API · LiveKit · AssemblyAI · Deepgram · Cartesia · Twilio / SIP · Streaming STT/TTS · Structured Tool Calling
- **Product & Cloud:** Next.js · React Native · TypeScript · Expo · Firebase Auth · Firestore · Cloud Storage · Cloud Functions · Cloud Tasks
- **Machine Learning & Tools:** PyTorch · TensorFlow/Keras · OpenCV · pytest · Firebase Emulator Suite · Git / GitHub
- **Fundamentals:** DSA · OOP · DBMS · Operating Systems · Computer Networks

## Highlights

- **7th Place** — NMG Labs Forge Sprint
- **Finalist** — HackWithIndia 2024, Top 40 among 3,000+ teams
- **Finalist** — ImaGenAI at IIT Delhi, Tryst '25

## Connect

[LinkedIn](https://www.linkedin.com/in/parth-bisht-088480282/) ·
[Portfolio](https://terminal-portfolio-three-weld.vercel.app/) ·
[Resume](https://drive.google.com/file/d/1d7Dwl_mDsNz7DcsERWlRiJym8ynxanB4/view?usp=sharing) ·
[X / Twitter](https://x.com/Parth_Bisht_227)
