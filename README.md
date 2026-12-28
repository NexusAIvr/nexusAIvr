# NexusAI VR

**AI Nexus: A Unified Artificial Intelligence and Virtual Reality Intelligence System**

NexusAI VR is a web-based Final Year Project (FYP) that integrates multi-model AI response comparison, pre-transmission privacy protection, and prompt-based 3D/VR model generation into a single workspace.

## Key Features
- **Multi-AI Comparison:** Submit a single prompt to multiple external LLM APIs and inspect side-by-side responses with isolated per-provider error handling and retry.
- **Privacy & OCR Screening:** Detect and mask sensitive information (PII) in prompts and supported attachments using OCR before sending data to external AI APIs, without storing raw unmasked text or original attachments.
- **Text-to-3D Generation:** Submit screened text descriptions to external text-to-3D APIs with asynchronous job tracking (`Queued` → `Processing` → `Complete` / `Failed`).
- **3D & WebXR Viewing:** Inspect generated 3D assets directly in the browser with Three.js (rotate, zoom, reset view) and optionally enter immersive VR via WebXR on compatible devices and browsers.
- **Saved History:** Save and reopen past screened comparisons and model metadata from MongoDB without issuing new external AI calls.

## Tech Stack
- **Frontend:** Next.js, React.js, JavaScript
- **Backend:** FastAPI (Python)
- **3D & VR:** Three.js, WebXR
- **Database:** MongoDB
- **Privacy & Documents:** OCR & sensitive-data detection/masking
- **Design & Version Control:** Figma, GitHub

## Team
- Abdul Hadi Nadeem
- Isha Kainat
- Praina
- Anas Raza

**Supervisor:** Mr. Ejaz Ahmed  
**Co-Supervisor:** Mr. Ahsan Naeem  
**Coordinator:** Saira Khurram
```[cite: 1]

*(If you also want **GitHub Topics/Tags** to add when creating the repo, good ones are: `nextjs`, `react`, `fastapi`, `python`, `threejs`, `webxr`, `mongodb`, `ocr`, `llm`, `text-to-3d`.)*
