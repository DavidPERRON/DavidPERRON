# David Perron

I advise companies on AI strategy, governance and implementation.

I also create AI products, and it rarely goes as planned. An idea arrives and looks simple. I try it, and most of the time it fails. That irritates me, so I close the computer, take a sheet of paper and think it through, the way we all did before AI.

Then I come back with more structure and a clearer mind, knowing the result will still not be final. I will rework a product ten times if I have to, a hundred if necessary.

That sheet of paper is the part no AI can do for me: deciding what the product should be. Everything after that, AI can generate.

*Humans create. AI generates.*

**Writing:** [Why my machine has a constitution](writing/constitution.md) · [en français](writing/constitution.fr.md)

**Accepted by Cerebral Valley for two global AI hackathons:**

- [Build the Future with the Gemini API](https://cerebralvalley.ai/e/gemini-new-year-hackathon), with Google DeepMind (December 2026 to January 2027)
- [GoodWork Hackathon](https://cerebralvalley.ai/e/goodwork-hackathon), with ClickHouse, AWS and Langfuse (January to February 2027)

## Products online

| Product | What it does | Keywords |
|---|---|---|
| **[Clear AI-Act](https://clearai-act.eu)** | Audit trail for the EU AI Act: each finding tied to its evidence, version and human decision | `EU AI Act` `audit trail` `Flutter` `Rust` |
| **[Assay Nexus](https://assay.nexus)** | Explainable candidate matching for executive search. Access by invitation, pilots on fictitious data | `explainable AI` `research agents` `pseudonymisation` |
| **[AI Leaders in Banking](https://ai-leaders.net)** | Private network for the people who lead AI in banks, with public bank profiles | `banking AI` `Cloudflare Workers` `TypeScript` |
| **[AI, Banking & Finance](https://podcast.aequitas-consultus.com)** | Podcast and AI Press Review, produced by an automated pipeline under editorial control | `LLM pipeline` `source verification` `text to speech` |
| **[ScreenScroller](https://screenscroller.com)** | Teleprompter that follows the speaker's voice | `speech tracking` `live text alignment` `iOS` `Android` |
| **[Lucide · Tyramine](https://apps.apple.com/fr/app/lucide-tyramine/id6767176900)** | Meal diary estimating dietary tyramine from a reference base of more than 700 foods | `mobile app` `data curation` `on-device data` |
| **[Go Bac Pro](https://gobacpro.fr)** | Guidance towards vocational and technological studies in France, with voice and dyslexia-friendly design | `voice interface` `accessibility` `open data` |
| **[Médecine 2038](https://medecine2038.org)** | Admission chances for French medical studies, faculty by faculty | `admissions model` `open data` |
| **[Ta Doublette](https://tadoublette.com)** | Compares more than 3,000 French bachelor's programmes: access, success, jobs, rent and city life | `open data` `decision support` |

## Selected work

Six problems, how each one is handled, and where to check. I set the requirements, the architecture and the acceptance tests. AI coding agents write the code under my direction and review.

### 1. Keeping a teleprompter in step with a live voice

**Problem.** A fixed scrolling speed forces the speaker to follow the machine. Real speakers pause, repeat themselves and skip words, and speech recognition mishears some of them.

**Approach.** ScreenScroller aligns the words it has just heard with the nearby part of the script, using weighted sequence alignment. Long words count more than short ones, and a distant jump needs stronger evidence. Scrolling follows the reader's measured pace and stops on silence. The tracker works on recognised words and never receives the audio. Its tests cover languages written without spaces, such as Mandarin.

**Check it.** [Product site](https://screenscroller.com) and [free demo of the reading screen](https://screenscroller.com/demo). Voice tracking comes with the licence.

### 2. Making an AI Act review traceable

**Problem.** The conclusion of an AI review is only useful if someone else can see which document, which version and whose decision it rests on.

**Approach.** Clear AI-Act fingerprints and versions every document, and ties each citation to an exact passage. Contradictions stay open until a person settles them with a written reason. When a document changes, the approvals that depend on it return to review. Passages marked confidential are blocked from leaving the file. AI models can only make proposals.

**Check it.** [Online demo](https://www.clearai-act.eu/demo/): an example service company with two departments and two AI systems, from scoping to handover.

### 3. Turning admissions data into an honest estimate

**Problem.** Students applying to French medical studies face hundreds of programmes, with the evidence spread across national data and faculty documents.

**Approach.** Médecine 2038 compares 800 programmes. For 743 of them it calculates an estimate from the student's profile and the 2024 and 2025 national admissions data. For the others it explains in words what is known and why there is no figure. The documentary base includes 544 selection documents, or 15,573 pages.

**Check it.** [Médecine 2038](https://medecine2038.org) states its coverage, its data years and what it does not promise.

### 4. Documenting how banks really use AI

**Problem.** In public statements, an announcement, a pilot and a system in production often sound the same.

**Approach.** I bring the banking knowledge, and the research tools collect published sources, keep their dates and separate a bank from its group. AI Leaders in Banking turns this into public profiles with key figures, a timeline and source links. The directory lists 115 European banks in 19 countries, and their profiles are being published progressively.

**Check it.** [AI Leaders in Banking](https://ai-leaders.net).

### 5. Producing AI news that can be checked

**Problem.** The same announcement is republished many times, often without its date, its source or its limits.

**Approach.** AI Press Review searches widely, including in Mandarin, then keeps a short selection. Primary sources come first, copies of the same story are grouped, figures are attributed, and event dates are kept apart from republication dates. A person reviews each edition before it is published.

**Check it.** [Published method](https://podcast.aequitas-consultus.com/how-it-works) and [episodes with references](https://podcast.aequitas-consultus.com).

### 6. Choosing a language model without overpaying or losing quality

**Problem.** Teams often send every task to the most expensive model, or cut costs and discover the quality loss later.

**Approach.** Polaris treats quality as a constraint. It sets a quality floor for the task, removes every model below it, then lets the remaining ones compete on cost. Each decision comes with its reason, refusals included. Project estimates are given as a range with a confidence level.

**Check it.** [Open code, MIT licence](https://github.com/DavidPERRON/polaris-model-router), 30 offline tests. This runs without an API key, on a bundled catalogue of fictional models:

```text
$ python -m polaris --sample route --profile code --level high
acme/large
  why       cheapest model above the floor
  floor     60 (high, code)
  score     62
  cost      $0.02700 per call
  eligible  2 models
```

### What these products share

- **Uncertainty is shown.** A range, a reason or an open question is more useful than a confident wrong answer.
- **AI proposes, a person decides.** Sensitive steps wait for a human decision.
- **Rules come before models.** Dates, permissions, budgets and quotations are checked by ordinary code wherever possible.

## Products offline

Private, in testing or in development. Most of my repositories are private too.

| Product | What it does | Stage | Keywords |
|---|---|---|---|
| **Maïeutica** | Voice assistant that knows whether it is answering, asking, proposing or unable to answer | In private daily use | `voice assistant` `RAG` `agent permissions` |
| **L'Oreille** | Shared speech component that does not silently rewrite unusual speech | Version 2.2.1, used inside other products | `ASR` `phonetics` `uncertainty` |
| **Cairn Nexus** | Bank profiles on AI adoption, strategy and transaction banking, built from published sources | Private console and research | `financial NLP` `entity resolution` `OCR` |
| **Cairn banking model** | Language model of about 6 billion parameters that reads signals of AI adoption in banks | Research, second version in development | `model training` `GPU` `PyTorch` |
| **Sillage** | Dated, verified view of appointments and departures in banking | Detection engine, integration in progress | `information extraction` `multilingual search` |
| **Studio Nexus** | From recorded material to an edited video, guided by dialogue | Private console | `FFmpeg` `GPU workers` `vector search` |
| **Remote podcast studio** | Waiting room, call and recording for remote guests | In testing | `WebRTC` `video calls` |
| **Calame** | iPhone dictation to editable documents, with masking of sensitive terms | Signed builds, App Store in progress | `Swift` `SwiftUI` `data masking` |
| **Casier** | Turns invoices, contracts, CVs and statements into spreadsheets, CSV or JSON | Prototype | `document AI` `OCR` `structured output` |
| **Recherche documentaire** | Collects and reads sources while keeping their identity and date | Version 1.1.0 | `web research` `provenance` `Python` |
| **Le Classifier** | Merges and cleans contact files inside the browser | Product with user guide | `data cleaning` `deduplication` |
| **Anonymiseur** | Replaces identifying terms locally before a document is shared | Local tool | `pseudonymisation` `GDPR` |
| **Clear Origin** | Looks for provenance signals in images, with uncertainty kept visible | Research | `AI-generated content` `detection` |
| **Hands, face and speech** | Reads hand and face movements, and works with atypical speech | Research | `computer vision` `MediaPipe` `sign language` |

## Keywords

**AI engineering:** `LLM` `multi-model routing` `AI agents` `RAG` `vector search` `prompt engineering` `structured output` `LLM evaluation` `cost optimisation` `human in the loop`

**Models and training:** `PyTorch` `Transformers` `LoRA` `ONNX Runtime` `MLX` `GPU training` `RunPod` `OpenRouter`

**Voice, image and video:** `speech recognition` `Whisper` `phonetics` `atypical speech` `text to speech` `computer vision` `MediaPipe` `sign language` `FFmpeg` `WebRTC`

**Documents and data:** `OCR` `PDF extraction` `information extraction` `entity resolution` `deduplication` `open data` `web research`

**Governance:** `EU AI Act` `Article 50` `AI governance` `audit trail` `provenance` `pseudonymisation` `GDPR` `explainable AI`

**Banking:** `corporate banking` `transaction banking` `trade finance` `working capital` `AI adoption in banks`

**Code and platforms:** `Python` `TypeScript` `JavaScript` `React` `Swift` `SwiftUI` `Flutter` `Rust` `SQLite` `Cloudflare Workers` `D1` `Durable Objects` `Vectorize` `Stripe` `Playwright`

## How I work

I conceive and direct every product myself: business requirements, use cases, architecture, choice of data and models, priorities, testing, governance and commercial design. AI coding agents write the code under my direction and review.

I run agents from Anthropic and OpenAI side by side, under working rules I wrote:

- **I decide.** My requests and decisions are recorded in my own words, in one register shared by all agents. It holds more than 1,000 entries.
- **Proof before "done".** Work counts as finished only with evidence: a file, a recorded version or a live page.
- **Real use first.** A trial on made-up data is called a trial, never a delivery.
- **The reference version is protected.** Agents work on a separate copy. I promote it only after it has been used and audited.

## Background

- More than twenty years in international finance, including roles at JPMorgan, Barclays and HSBC in trade finance, working capital and transaction services
- Signatory to the EU AI Pact pledges
- Registered expert with the European Commission
- Deeptech adviser for Bpifrance
- LinkedIn Learning author: banking, AI and technology
- Executive Master in AI, Institut Mines-Télécom Business School

Contact: [Aequitas Consultus](https://aequitas-consultus.com/en) · [LinkedIn](https://www.linkedin.com/in/davidperron)
