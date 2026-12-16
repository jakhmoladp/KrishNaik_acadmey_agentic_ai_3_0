# 🛠️ Cross-Exam (FDE Project): Building Steps 1 to 3B, From One Agent to Reading Cheaply and Splitting Bundles
### 📋 Agentic AI 3.0 Specialization | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~4 hours | **📅 Session:** Sunday, 15 November 2026 (the day after the problem-definition class)
**🧩 Project:** Cross-Exam, an FDE-style supplier-paperwork reconciliation system (LangChain, Pydantic, Gemini, Docker)

---
## Reference Material
- Project Content slides: https://crossexam-course.netlify.app/
- Project Github Repo: https://github.com/mayank953/crossexam-project/tree/build/step-0-start
- Versal App for project details: https://crossexam-course.vercel.app/part-3-cloud-deploy#1
---

## 📌 Session Summary

Topics covered today:

- Recap of the FDE framing, the Kaveri Distributors client, and the Step 0 to Step 8 plan
- How to follow along: slides, the GitHub repo, one branch per step, and `main` as the finished system
- Step 1: the problem ("every invoice I type by hand") and what the FDE asks first
- What an LLM agent is, and why the output is a Pydantic object
- Step 1 build: the `Invoice` model, `create_agent`, text-or-picture file reading, and a live run on nine files
- What Step 1 got wrong, and the "why not a database or queue yet" doubts
- Step 2: three fixes (kind of paper, fingerprint, saved result)
- SHA-256 fingerprints explained (hashing, hash maps, bytes versus names)
- Step 2 live runs: first run, second run skipped, and the fingerprint demo
- Step 2 doubts: why retrying does not fix a model, file name versus content, JSONL versus a database
- New personas and new problems: the head of finance and the approver who signs only when she can see why
- Step 3 overview: 3A read cheaply, 3B split a bundle, 3C fill and check, 3D group, 3E match exactly
- Step 3A: detecting the format, the 40-character rule, and the saving from plain readers
- Step 3B: transcribing scans with a vision model and splitting bundles by title
- Live Q&A (Git and Windows setup, Docker, local models, OCR versus vision, Telugu newspapers, where agents fit)

---

## 📰 Quick Updates

- **Slides are live.** Mayank shared the full presentation for this project on a new site (the "Powered by Netlify" badge is gone), plus a link to the course repository. A "craft link" page for all resources will be updated with links by date.
- **Zoom outage.** The class started with fewer people because of a Zoom link problem at the meeting provider. The link was pasted again mid-session.
- **Repo reminder.** The code has been available for about two weeks. Students must run `git pull` (not a fresh clone) to see new branches such as the Step 1, Step 2 and Step 3 build branches.
- **Docker is required.** Docker Desktop (or the CLI) must be installed and running. "Docker compatible from the start" is deliberate, so the app runs the same everywhere.
- **Gemini quota.** A student hit the per-minute quota on the free tier; adding a short sleep between calls may be needed.
- **Recordings planned.** A local-model course/recording is planned, and Mayank is considering putting this project on YouTube.
- **Effort ask.** Mayank repeated that the project is advanced, that real FDE work is not spoon-fed, and that students should open the code and paste errors into an AI assistant before asking.

---

## 🧭 Recap: The FDE Frame and the Plan

Mayank opened with a revision of the last class. A Forward Deployed Engineer talks to the client's people, learns the domain, and lets the problem decide the code. The fictional client is **Kaveri Distributors**, and the domain (purchase orders, invoices, e-way bills, lorry receipts, certificates of analysis) was kept deliberately unusual so it cannot be found in a tutorial. Step 0 (clone the repo, load the demo data, check Docker) was already done.

The build is split into nine steps, each on its own git branch:

| Steps | What changes |
|---|---|
| 0 | Get the code, data and Docker working |
| 1 and 2 | One agent that reads a paper, then three small fixes |
| 3 | Plain code decides: read cheaply, split, check, group, match exactly |
| 4 and 5 | A database and a screen anyone can reach, then a queue |
| 6 and 7 | Human approvals, then metrics and monitoring |
| 8 | The cloud |

**How to follow along.** The `main` branch holds the complete, advanced code (many Pydantic schemas, one per document type, in `app/schemas`). The step branches hold a simplified, single-purpose version of the same ideas so each can be understood and run on its own. Mayank's advice: understand `main` in depth, use the step branches to see how each part is born, and deploy from a single branch. The step branches have a `run.sh`; `main` does not, and is started with `make setup` and `make up`.

> 💡 This step-by-step structure was created the same week as the class. Mayank had originally planned to teach straight from `main`, then decided students would follow better if the code appeared one problem at a time, as it would in a real build.

---

## 1️⃣ Step 1: One Agent, One Form

### The client's problem

Step 1 starts the way an FDE engagement does: with a person and a pain. **Thomas** (the invoice clerk) says, in effect, "every invoice I type in by hand. Can the computer just read it for me?" Before writing any code, the FDE asks: *which papers do you actually get, in which format, and can I have twenty real ones?* The nine papers from shipments 002 and 0010 are the sample Thomas hands over. The agent must fill four fields: supplier name, invoice number, PO number and total.

Mayank pointed out how different this is from an AI-engineer project, where a requirement arrives from a product team: here the engineer asks the questions and the answers shape the build. He also asked students to predict what the agent will return for a specific invoice and for the e-way bill (which is not an invoice) before running it, so the expected result is known first.

### What an agent is, and why Pydantic

An agent here is a **model wrapped in a small loop** that can call tools and retry. LangChain's `create_agent` handles the call and the retry. Step 1 has no tools yet, and it is deliberately **one call, not a conversation**: hand it a file, get a form back, and nothing is remembered between files.

The form is a **Pydantic** class, not free text. A Pydantic model turns a plain Python class into a typed, checked shape, so `Invoice.total` is a float and not a string that might say "INR", and a wrong shape fails loudly. The agent is given the class through the `response_format` option (LangChain's tool-calling structured-output strategy), so the model's raw answer is converted into a typed `Invoice` object that later code can trust.

### How a file becomes model input

The step's `read_file` function turns any file into something the model can read:

```mermaid
flowchart LR
    F["File"] --> J{"JSON?"}
    J -->|"yes"| T1["Send as text"]
    J -->|"no"| I{"Image?"}
    I -->|"yes"| P1["Base64-encode as image URL"]
    I -->|"no"| D{"PDF has real text?"}
    D -->|"yes"| T2["Join extracted page text"]
    D -->|"no, a scan"| P2["Render each page as a picture"]
    T1 --> AG["Agent returns Invoice object"]
    T2 --> AG
    P1 --> AG
    P2 --> AG
```

The rule is **text when there is text, a picture when there is not**. A scan has no text layer, so every page is rendered to an image and sent to the vision-capable Gemini model. A 40-character threshold decides whether a PDF page "has text" (Step 3 will refine this). The model is a **Gemini Flash-Lite** model, read from an environment variable and defaulting to Flash-Lite if unset (spoken as "3.5 Flash Lite"). Mayank asked students why a light model: **to reduce cost**, not token usage, because testing with a cheap model is fine.

### The live run

Mayank ran the step with `run.sh` pointed at the Step 1 agent file and the demo data. Docker Desktop was not running on the first attempt ("failed to connect to the Docker API"), then the key was invalid until he updated `.env`. On the third run, nine files were processed in about **9 seconds** by a script of roughly **65 lines**. The bundle scan returned the supplier name, invoice number, PO number and total, and the invoice total came back as an exact float.

He also ran one file (`COA1`) while showing Docker Desktop: the image is built, a container starts, runs the file inside it, prints the result and exits, which is why the container disappears afterwards. All of this is in `run.sh` (a Docker build, then a Docker run of the chosen Python file inside the image), so any OS can reproduce it.

### What went wrong in Step 1

The result looked good for invoices and bad for everything else, which is the point. Thomas immediately came back with the next question: "I deal with other types of papers too." The run showed three weaknesses:

1. **Every paper is forced into the invoice form.** The e-way bill's tax ID landed in the supplier-name field; certificates and lorry receipts came back empty or wrong.
2. **A second run repeats all the work**, and charges again.
3. **A stop loses everything read so far**, because answers were only printed.

### Doubts answered on the Step 1 slide

| Doubt | Answer |
|---|---|
| Why no database, queue and screen yet? | Nothing has asked for them. The first version works, so any new part has to earn its place |
| Why an agent for something this simple? | A single model call would do today, but the agent is the same building block the full system uses, and tools will be added later |
| Is the model right? | On the three invoices, yes. On other kinds of paper, no, which Step 2 fixes |

---

## 2️⃣ Step 2: Three Small Fixes

Step 2 changes only what the run exposed, and Mayank stressed why: each step fixes one visible problem, is run and checked, and if something breaks you know which change did it. That is how production work is done. Nothing is added for a database, a queue or a screen.

The FDE question for this step: *how often does the same attachment arrive twice, from two people?* An engineer would never ask this, but a duplicate upload is exactly the cost the client cares about.

### The three fixes

1. **A kind of paper.** The model is first asked "what kind of paper is this?" (a literal of invoice, shipping, certificate or other), looking at the whole file. A certificate is not an invoice, and the computer should know.
2. **A form per kind.** Once the kind is known, the model fills the form for that kind (a shipping paper has different fields from a certificate).
3. **A fingerprint, and each result saved as it arrives.** The file's bytes are hashed with SHA-256; if that fingerprint was seen, the saved answer is returned and **no model is called**.

```mermaid
flowchart TD
    A["Upload a file"] --> B["Read the bytes<br/>SHA-256 hexdigest"]
    B --> C{"Fingerprint already saved?"}
    C -->|"yes"| D["Return saved answer<br/>skipped = true, no model call"]
    C -->|"no"| E["Model decides the kind of paper"]
    E --> F["Model fills the form for that kind"]
    F --> G["Append answer and fingerprint<br/>to the results file (JSONL)"]
    G --> H["Return the form"]
```

### Live runs

On the first run the kind was decided for each file (invoice, certificate, certificate, and so on) and the right fields appeared. On the second run every line said **skipped**, and it finished almost instantly, because the fingerprints were in the results file. The saved file, a JSONL (one JSON object per line), holds the fingerprint, the kind and the extracted form. Mayank also showed the planned upload behaviour from the slides: uploading the bundle scan stores it raw and queues it for reading; uploading it again is skipped; uploading a copy with **one extra byte** is treated as a different file.

What Step 2 did **not** fix is on the slide: a bundle that holds three papers still gets one kind, one lorry number can be spelled two ways, the e-way bill and invoice are not compared, and the price is not checked against the purchase order.

### 🔐 Fingerprints and hashing, explained

Many students asked what a fingerprint is, so Mayank spent time on it:

- **SHA-256** (Secure Hash Algorithm, 256-bit) is a one-way hash function. Give it the same bytes and you always get the same key; change a single byte and the key changes completely.
- It works like a **hash map** (a Python dictionary): the fingerprint is the key, the saved result is the value. If the key is present, you return the value instead of recomputing it.
- It is cheap: no model, no money. In code it is Python's `hashlib`, taking `sha256(data).hexdigest()`.
- It hashes **bytes, not the file name**. Renaming a file does not change the fingerprint, which matters because suppliers name files inconsistently ("invoice (1)", "invoice (2)"). It works for scanned PDFs and images too, because to the hash everything is just zeros and ones.
- A file's identity is its bytes, so the same invoice uploaded as a PDF, an image and a JSON will have three different fingerprints. Matching those is a separate problem for later.

> 💡 **Precision notes.** Mayank mentioned Base64 as an alternative; Base64 is an *encoding* (reversible, and as long as the input), not a fingerprint, so a hash such as SHA-256 is the right tool. And when a student asked about the same document in two languages (English and Spanish), the answer was to bring them to one language first and then hash. That produces a fingerprint of the *text*, which is a different, content-level fingerprint from the byte-level one used here.

### Doubts answered on the Step 2 slide

| Doubt | Answer |
|---|---|
| Why not retry until the bundle comes back as an invoice? | A retry that works this time proves nothing next time: the same file came back as "other" in one run and "invoice" in another, and retries cost money. Fix the cause, then save the answer |
| Is the fingerprint the same as the file name? | No. A file name can change; the bytes decide. Mayank's analogy: call it a burger or a sandwich, the content is the same |
| Is the JSONL results file a database? | No, and it is enough for one person on one laptop, which is exactly the limit. A real database arrives in Steps 3 and 4 when the need appears |

---

## 3️⃣ New People, New Problems: Why Step 3 Exists

Thomas is happy, but two new people appear (fictional personas Mayank wrote to stand in for what real client calls would reveal):

- **Mehra, head of finance:** "I still do not know if the supplier asked for the right amount." She does not care whether Thomas or an AI types the invoice; her problem is whether the **papers of a purchase order agree with each other**.
- **Lena, the approver:** "I only sign a payment when I can see why. Show me which check failed."

This is a key FDE lesson: solving one person's problem exposes the next person's, and each person's problem needs different development. One agent reading one paper cannot split a bundle, compare an e-way bill to an invoice, notice a lorry number spelled two ways, or check an invoice price against the PO. Mayank noted that "technology always comes last; first is the requirement," and that in earlier AI-engineer projects this client discussion never happened.

### The Step 3 plan

Step 3 is "plain code around the model": a model still reads, but **code decides**. It was split into five parts so each can be run on its own:

```mermaid
flowchart LR
    A["3A<br/>Read cheaply<br/>cheapest reader per format"] --> B["3B<br/>Split a bundle<br/>by page title"]
    B --> C["3C<br/>Fill and check<br/>one form per paper,<br/>checked by code"]
    C --> D["3D<br/>Group a shipment<br/>by shared key"]
    D --> E["3E<br/>Match exactly<br/>invoice vs order vs receipt"]
```

Mayank's reasoning for putting more into code: AI can make mistakes, and with 10,000 shipments an AI-only approach would be both risky and costly, while code is logical, repeatable and inspectable. The FDE question for the whole step: *what does Lena need to see before she signs, and which tolerances does the client own?* The class reached **3B** and previewed 3C; 3C to 3E come next class.

---

## 🔎 Step 3A: Read Cheaply

Thomas's team has noticed that every call costs money and asks: if a PDF already has text, why send it to AI? The step answers with an **ingestion** module of plain rules, with no AI:

1. **Detect the format** from the file extension (JSON, spreadsheet, image, PDF).
2. **JSON and spreadsheets** are already structured, so they are read directly as text. Mayank's point: a government JSON is already a form, so there is no reason to ask a model to read it.
3. **PDFs:** try to extract the text. If a page has real text, use it.
4. If the PDF text is empty, or a page has **fewer than 40 characters**, treat it as a **picture** and send it to the vision model.

```mermaid
flowchart TD
    A["Paper arrives"] --> B{"Format by extension"}
    B -->|"JSON or spreadsheet"| C["Read as text<br/>no model"]
    B -->|"image"| V["Vision model"]
    B -->|"PDF"| D["Split into pages<br/>extract text per page"]
    D --> E{"Page has 40 or more characters?"}
    E -->|"yes"| F["Use the text, no model"]
    E -->|"no"| V
```

The 40-character rule exists because many PDFs are mixed: one part may be copyable and another an image, and a page that yields only a few characters is almost certainly a picture. The threshold is a tunable client-specific number (Mayank noted it could be 200 or 400 depending on the papers).

**What the run showed.** `run.sh` ran 3A for shipments 002 and 0010 and also summarised all 51 demo papers. For the two demo shipments only **4 pages** needed the vision model. Across all 51 papers, **11 papers (15 pages)** need vision. Two PDFs with the same extension behave differently: the bundle scan is about **237 KB** because it holds pictures, while the real-text `COA1` PDF is about **2 KB**. File size can even be a hint, and such details are what a good engineer notices.

The FDE follow-up question: *which of your papers come from a system and which from a scanner?* If the client says bundles are always scans, or that scans have a known naming style, the logic can use it.

**Why still a vision model, not OCR?** In this project, scans go to the Gemini vision model rather than a local OCR library. Reasons given: a model is more accurate on messy pages and can reason over context (pages that continue across sheets, handwriting), and cost is low with a Flash-Lite model and a cache. OCR is a valid first step or fallback, and a **local OCR or local model** is the answer when documents are confidential.

---

## ✂️ Step 3B: Split a Bundle, Piece by Piece

The scan for P4002 holds three papers in one file (an invoice, a packing list and a lorry receipt). Thomas's scanner puts them in one file, and he used to split them by hand. The step does it with code, with the model doing only one narrow job:

```mermaid
flowchart TD
    A["Bundle scan PDF"] --> B["Render each page as a picture"]
    B --> C["Vision model transcribes the page<br/>copy the text, do not interpret"]
    C --> D["Cache the transcription<br/>so it is never re-read"]
    D --> E{"Page text has a paper title?<br/>Tax Invoice, Packing List,<br/>Lorry Receipt, E-way Bill,<br/>Certificate of Analysis"}
    E -->|"yes"| F["Start a new paper of that type"]
    E -->|"no"| G["Continue the previous paper"]
    F --> H["List of separate papers"]
    G --> H
```

Key ideas:

- **The model's whole job is to copy.** The vision model turns one page picture into text ("copy, do not interpret"), effectively using it as an OCR. The answer is saved, so rerunning is free and identical.
- **The title decides the type, not the model.** Mayank noted that invoice software almost always prints "Tax Invoice" at the top, and the same goes for packing lists, lorry receipts and e-way bills. A page whose text begins with a known title starts a new paper; a page without a title continues the one before. If a supplier ever sent an e-way bill titled "invoice", the right move is to talk to the supplier.
- **Multi-page papers work** because a page without a title is attached to the previous paper. A one-page paper and a two-page paper in the same bundle are fine.
- **He demonstrated the idea with a local OCR on his own laptop:** paste text from an image, look for "tax invoice" in the result, and if it is there, call the page an invoice; otherwise re-read it. The principle is a cheap, checkable code rule after a simple read.

**Live run.** The bundle scan was read by the vision model across 3 pages and split into the invoice (page 1), packing list (page 2) and lorry receipt (page 3). Each transcription was cached under a data cache folder for vision results, so the same file will not be paid for again, and the saved transcription can be fed to Pydantic later or mocked in tests. A supplier name (Deccan Hygiene Industries), GST number, invoice date, PO and taxable value were visible in the result.

Mayank's message: this is where you guide AI, not the other way round. "Don't just give everything to your AI and assume Claude Code will do the job; then what is stopping Thomas from doing it?" The reason each piece of code exists is what you must be able to explain to an interviewer.

---

## 🧱 Where the Agents Come In

Shriram asked where the agentic workflow fits, given that the same problem could have been solved by traditional software before agents. Mayank's answer is the heart of the project design: in real projects, agents are **a part**, not the whole. The architecture comes first, and agents are added where a human currently has to judge. The agents planned in `main` are a **classifier** (with tools such as page text, page image and a document-type catalog), **extractors** for each document type, and a **supervisor** that coordinates the consigner, the page overview and the match engine. Everything that is plain logic stays in code. This matches the rule from the previous class: AI reads, code decides.

---

## 💬 Live Q&A Highlights

| Question | Answer |
|---|---|
| Why build Docker first, and is Docker needed at all? | The app is kept Docker-compatible from the start so it runs anywhere; Docker Desktop or the CLI must be installed and running |
| Should the container stay running as we move forward? | No. Each step runs in its own container that exits when the script finishes |
| Are we pulling the PO and warehouse data from a database? | No. Files come directly from users; the demo data and master data stand in for what the client would provide |
| Is everything grouped by order ID and PO? | Normally by purchase order and invoice number |
| Is sending scans to a vision model a PII risk? (chat) | Yes, it can be. Discuss it with the client and, if needed, run a model locally |
| Will handwritten scans be considered? | A handwritten page is an image, so it goes to the AI, which reads what is there |
| What is the ROI and the core problem? (Anil) | One person typing invoices manages maybe 30 to 40 a day, and another must cross-check all the papers of every order (for example an e-way bill total differing from the invoice total). An automated system can handle thousands and shows a reviewer exactly what does not match |
| What are Steps 1 to 3 doing, and why so many branches? (Rahul Chouhan, Saranya Thangaraj) | Step 1 reads the invoice but fills the wrong fields for other papers; Step 2 adds kinds, fingerprints and saved results but still struggles with bundles; Step 3 splits and checks with code. The branches mimic how the system is built from scratch so each architectural decision (hashing, schemas, per-type forms) can be explained |
| Why is `class Invoice` not in `main`? (Saranya Thangaraj) | `main` has richer schemas per document type (invoice, packing and so on); the Step 1 class is a simplified version for learning |
| What does the agent actually do in Step 1, and why does the container disappear? (Vasudev N) | The agent makes the model call and returns the structured form; reading the file is separate code. The container is removed because the script ends |
| How do I run `run.sh` on Windows? (Rahul Chouhan, Asutosh, Sekhar) | Use **Git Bash**. PowerShell will not run it, and Git Bash converts Linux-style paths to Windows ones, which fixed the "path is invalid" error. Docker Desktop must be running, and the Google key must be in `.env` |
| Why do I not see `run.sh`, or why does Git give a permission-denied error? (Asutosh, Basavanna Olekar) | `run.sh` exists only on step branches, not on `main`, so switch to the step branch first. A permission-denied or public-key error means Git is not configured (SSH keys); either fix it or clone over HTTPS. A downloaded ZIP has no other branches. Mayank also asked students to paste errors into ChatGPT first |
| Why is my second run not skipped? (Sathish Rangabashyam) | He was running the Step 1 command; the Step 2 command must be copied exactly from the slide |
| Why run inside Docker instead of VS Code? (Sathish Rangabashyam) | So nobody hits "I do not have this pandas or LangChain version"; the Dockerfile installs requirements so it works on any OS. Whether production uses Docker is a separate choice |
| Where does the agentic workflow fit if this could be solved with traditional code? (Shriram Tindivanam Sridharan) | Agents are one part of a larger architecture, added where a human currently judges (classifier, extractors, supervisor); plain logic stays in code. See "Where the Agents Come In" |
| Is a UI planned? (Kartik) | Yes, but it comes when the client asks for it (Lena cannot see a terminal on your laptop), with Postgres and FastAPI after Step 3 |
| LangChain or LangGraph? Which branch should I follow? (Debajyoti Mukhopadhyay) | LangGraph only when you have a reason; here AI is a part of a bigger project, so LangChain is fine, and multiple agents come later. Study `main` first, then use the step branches; deploy from one branch |
| How does SHA work on a scanned PDF, and on mixed languages? (Ajoy Saha) | SHA-256 hashes bytes, not meaning, so scans work; for the same content in two languages you normalise to one language first and hash that |
| Are the tools that read PDF, image and Word charged? (Basavanna Olekar) | Model calls (Gemini here) are charged, though a Flash-Lite model is cheap; library-based readers are free |
| Which course covers modifying or running a local LLM? What costs does the academy face? (Basavanna Olekar) | Run local models through Ollama or LM Studio (data stays on the machine); modifying a model is fine-tuning, which is advanced and rarely needed. The API cost comes from Mayank's own agency's testing, and they plan to move to local models |
| How do I handle a PDF that mixes digital and scanned pages? (Nitin Jat, Shubhansh Kesharwani) | The document is split into pages first; each page goes through the 40-character rule, so mixed PDFs work |
| Cost of sending many digital pages to AI, and financial data security? (Nitin Jat) | Add a local OCR step to cut cost; for sensitive financial data, move to a local model. No one project handles every case, so steps are added as needs arise |
| Telugu newspaper PDF: how to answer questions with 80% accuracy? (Hari Veera Mani Kumar Vallu) | Break it into steps: OCR (or a good local model) to get the text, optionally translate to English, then it becomes a **RAG** problem needing chunking and an embedding model that handles Telugu. Accuracy is a RAG question, not an OCR one. Candidate models mentioned: Telugu Llama, Indic-tuned Gemma and Google's MuRIL (an encoder suited to Indian-language tasks), which must be checked |
| What does `data/cache/vision` hold, and how does the title check work? (Hardik Vora) | It holds the cached transcriptions from Step 3B (it appears only after you run that step); the title check looks for text such as "Tax Invoice" at the start of a page |
| I get a pypdf "object stream / startxref" error. (Harshit Goyal) | It is a library or PDF issue, not the project code. Rebuild the Docker image and clear the cache, reinstall the library, or repair the PDF with qpdf |
| Is a local model used in industry? What does it cost? | Yes, but it needs good infrastructure (his 16 GB laptop is limited; 64 GB or a GPU is better). In the cloud you pay per compute hour; on your own hardware, electricity |
| What if bundles are 3 papers or 11, a paper spans pages, or a PO has several invoices? | Splitting is by title so any count works, a title-less page continues the previous paper, and multiple invoices on one PO are summed and settled together |
| Is OCR cheaper than a model? Why not an open-source OCR site? | OCR can be a fallback or first step, but a model reasons across pages and context, and sending company data to a free website is a confidentiality risk |

---

## 🗺️ What's Next

- **Remaining Step 3 parts:** 3C (fill one form per paper and check it with code), 3D (group papers of a shipment by a shared key) and 3E (match the invoice, order and receipt exactly, with client-owned tolerances).
- Then the database and screen, the queue (to handle thousands of files with Redis and Celery), human approvals, observability and the cloud.
- Mayank said the project will be **completed next weekend**, and asked everyone to revise before then. He also promised to help the Windows and Git issues at the end of future classes.

---

## 🔑 Key Pointers to Remember

- **Start with the person and the problem.** Each step answers one named person's complaint, then reveals the next.
- **Step 1 is deliberately naive** (one agent, one form) so its failures teach the next step.
- **A Pydantic object makes model output typed and checkable**, which is what lets code trust it.
- **Text when there is text, a picture when there is not**, and let a 40-character rule decide at page level.
- **Fingerprint the bytes, not the name.** SHA-256 is a cheap hash-map key that avoids paying for the same file twice.
- **Never "retry until it works."** Non-determinism makes retries prove nothing; save good answers instead.
- **Use plain code wherever logic suffices**, and let the model do narrow jobs such as copying a page to text.
- **The title decides the paper type**, so a bundle can be split by code, with a title-less page continuing the previous paper.
- **Add a part only when a problem asks for it**: no database, queue or screen until a person needs it.
- **Agents are a part of the system, not the system.** Architecture first, then agents where a human currently has to judge.
- **Git, Docker and Windows setup are the learner's job:** use Git Bash, run Docker Desktop, pull branches, and paste errors into an AI assistant first.

---

## ✅ Action Items After Class

- [ ] Run `git pull`, then switch to the Step 1, Step 2 and Step 3 branches and run each with `run.sh` (Git Bash on Windows)
- [ ] Put your Gemini key in `.env` and confirm Docker Desktop is running
- [ ] Run Step 2 twice and confirm the second run is skipped; try changing one byte of a file
- [ ] Open the saved results JSONL and the `data/cache/vision` folder to see what was stored
- [ ] Read the `main` branch schemas (`app/schemas`) and compare them with the simplified Step 1 `Invoice` class
- [ ] Run Step 3A and 3B and note the 11-of-51 papers that need vision
- [ ] Revise the Step 0 and problem-definition slides before the next class
- [ ] Revisit the Meridian AI Docker class if containers are new

---

*📝 Notes compiled from the full Cross-Exam (FDE) class transcript of 15 November 2026, "Building Steps 1 to 3B," Agentic AI 3.0 Specialization, Krish Naik Academy. The repository itself could not be opened while writing, so file and function names are taken from what was shown and said in class (several spoken names were garbled in the recording), and no code has been reconstructed.*
