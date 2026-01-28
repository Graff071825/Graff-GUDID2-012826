Technical Specification: FDA 510(k) Review Studio (v2.0)
Document Version: 2.0
Target Platform: Hugging Face Spaces (Streamlit)
Primary Technologies: Python, Streamlit, Pandas, OpenAI API, Google Gemini API
Status: Design Phase
1. Executive Summary
The FDA 510(k) Review Studio is an agentic AI workspace designed to accelerate the regulatory review process for medical devices. By combining Large Language Models (LLMs) with structured regulatory datasets (510(k), Recalls, MAUDE/MDR, and GUDID), the system provides a "Human-in-the-Loop" workflow for analyzing submission documents.
The v2.0 overhaul introduces a "Regulatory Command Center" UI (The WOW Factor), integrated cross-database search, advanced PDF processing (trimming & OCR), and a fully customizable agent orchestration engine. The system transforms unstructured submission data into structured insights, highlighted in Coral (#FF7F50) for rapid reviewer attention.
2. System Architecture
2.1 High-Level Diagram
The application follows a modular architecture within a single-container Streamlit deployment.
code
Mermaid
graph TD
    User[User / Reviewer] --> UI[Streamlit Interface (WOW UI)]
    
    subgraph "Frontend Layer"
        UI --> PDF_Mod[PDF Viewer & Trimmer]
        UI --> Editor[Markdown Smart Editor]
        UI --> Dashboard[Data Visualization Dashboard]
    end
    
    subgraph "Logic Layer"
        PDF_Mod --> OCR_Eng[OCR Engine (PyTesseract / Vision LLM)]
        OCR_Eng --> Text_Proc[Text Pre-processor & Coral Highlighter]
        Text_Proc --> Agent_Orch[Agent Orchestrator]
        
        Dashboard --> Search_Eng[Cross-Dataset Search Engine]
        Agent_Orch --> Search_Eng
    end
    
    subgraph "Data Layer"
        Search_Eng --> JSON_Store[In-Memory Data Store]
        JSON_Store --> D_510k[510(k) Dataset]
        JSON_Store --> D_Recall[Recall Dataset]
        JSON_Store --> D_MDR[MDR/ADR Dataset]
        JSON_Store --> D_GUDID[GUDID Dataset]
    end
    
    subgraph "External Services"
        Agent_Orch --> API_OA[OpenAI API]
        Agent_Orch --> API_Gem[Google Gemini API]
    end
    
    subgraph "Configuration"
        Agent_Orch --> Config_Mgr[YAML/MD Config Manager]
        Config_Mgr --> Local_Files[agents.yaml / SKILL.md]
    end
2.2 Technology Stack
Frontend/App Framework: Streamlit (Python).
Data Processing: Pandas (for JSON dataset manipulation).
Document Processing: PyPDF2 (Trimming), pdf2image + pytesseract (Local OCR), Google Gemini 2.0 Flash (Vision OCR).
AI Orchestration: Custom Python classes wrapping openai and google.generativeai SDKs.
Validation: Pydantic (for validating and standardizing uploaded agents.yaml).
State Management: st.session_state for persistence across re-runs.
3. UI/UX Design Specification: "The Regulatory Canvas"
The new UI design moves away from standard vertical scrolling and adopts a Split-Pane Workspace with a "Glassmorphism" aesthetic.
3.1 Visual Theme: "Painter's Studio" (Enhanced)
Color Palette:
Background: Deep Obsidian (#0B1020) to reduce eye strain.
Cards: Translucent White (rgba(255, 255, 255, 0.05)) with blurred backdrops.
Accent: Coral (#FF7F50) is reserved strictly for Critical Regulatory Signals (Warnings, Predicates, Deficiencies).
Secondary Accents: Muted Gold (Warnings), Teal (Success).
Typography: Sans-serif for UI elements; Monospace for raw data; Serif for the final Review Report.
3.2 Layout Structure
Top Bar (Global Controls):
API Key Status Indicators (Lock icons).
Health/Mana Gamification Bar (Subtle).
Settings Gear (Theme, Language).
Left Sidebar (The Library):
Dataset Stats: Live counters for loaded 510(k)s, Recalls, etc.
Agent Configuration: Upload/Download/Edit agents.yaml.
Skill Configuration: Edit SKILL.md.
Main Workspace (Split View):
Pane A (Source Material): Tabs for PDF Viewer, OCR Editor, and Raw Text.
Pane B (Intelligence Deck): Tabs for Agent Outputs, Dataset Search Results, and Final Report.
Floating Action Button (FAB): A "Run Agent" button that is always visible.
4. Data Strategy & Integration
The system includes four default JSON datasets. Upon startup, these are loaded into Pandas DataFrames for rapid querying.
4.1 Default Datasets
510(k) Database: (K240123, K240305, etc.) - Contains clearance details and summaries.
MDR / ADR (Adverse Events): (MDR-2024-000001, etc.) - Contains injury reports and device problems.
GUDID (UDI): (00812345000012, etc.) - Contains device descriptions, MRI safety, sterility.
Recalls: (Z-0421-2024, etc.) - Contains recall reasons and root causes.
4.2 The "Context Engine" (Search Logic)
When a user selects text in the editor OR types a keyword in the Global Search bar, the Context Engine performs a multi-vector query:
Logic:
Normalize query (lowercase, strip).
Fuzzy Search: Match against device_name, applicant, brand_name, k_number, udi_di.
Linkage: If a k_number is found in the 510(k) dataset, automatically search that K-number in the Predicate fields of other devices.
Aggregation: Present a "360-degree Device View" card showing:
Clearance status (from 510k).
Known recalls (from Recall DB).
Safety profile (count of MDRs).
UDI attributes (from GUDID).
5. Functional Workflows
5.1 Workflow 1: Ingestion & Smart OCR
Objective: Convert raw PDF into analyzable, highlighted text.
Upload: User drags & drops a PDF.
Preview: PDF is rendered using an embedded iframe or canvas.
Trimming (Python):
UI: Range slider (e.g., "Pages 1-5" and "Page 10").
Action: System uses PyPDF2 to create a temporary sub-PDF in memory.
OCR Selection:
Option A: Standard (Python): Uses pytesseract. Fast, free.
Option B: Advanced (Vision LLM): Uses gemini-2.5-flash or gpt-4o. Slower, higher accuracy for tables/handwriting.
Post-Processing:
Text is cleaned.
Keyword Injection: System scans text against the "Regulatory Ontology" (words like Predicate, Warning, Contraindication, Sterile, Biocompatibility).
Coral Styling: Valid matches are wrapped in HTML spans: <span style="color:#FF7F50"><b>keyword</b></span>.
Result: Displayed in the "Smart Editor" (Markdown capable).
5.2 Workflow 2: Contextual Analysis (The "Search" Feature)
Objective: Validate claims in the document against historical data.
Trigger: User highlights "StapleWave" in the OCR text or types it in the search bar.
Search Execution: System queries the JSON DataFrames.
Visualization:
510(k) Card: Shows K240305, Decision: SESE.
Recall Alert: critical visual warning linking to Z-0421-2024 (Misfire issue).
MDR Summary: Shows linked adverse event MDR-2024-000001 (Patient injury due to misfire).
Benefit: Reviewer immediately sees that the device under review has a history of misfiring, prompting deeper investigation into risk mitigation.
5.3 Workflow 3: Agentic Execution & Configuration
Objective: Run specific AI tasks (e.g., "Check Biocompatibility") on the document.
Agent Selection: User picks an agent from the dropdown (populated by agents.yaml).
Prompt Customization:
The system displays the system_prompt and user_prompt in editable text areas.
User can tweak the instructions for this specific run without saving.
Model Selection: User selects the inference engine:
gemini-2.5-flash
gemini-3-flash-preview
gpt-4o-mini
Execution:
Input: SKILL.md (Context) + OCR Text + User Prompt.
Process: API call to provider.
Output: Streamed to the "Intelligence Deck".
5.4 Workflow 4: Configuration Management (Standardization)
Objective: Allow users to share and update agent definitions safely.
Editor: A dedicated tab for agents.yaml and SKILL.md.
Upload: User uploads a custom YAML file.
Standardization Logic (Pydantic):
The system parses the uploaded YAML.
Validation: Checks for required fields (id, name, model, provider, system_prompt).
Correction: If provider is missing, defaults to "openai". If model is missing, defaults to "gpt-4o-mini". If structure is flat list vs dictionary, it reshapes it.
Feedback: User is notified "File standardized and loaded successfully."
Download: User can download the currently modified configuration.
6. Detailed Data Specifications
6.1 JSON Dataset Schemas (Default)
A. 510(k) Dataset (510k.json)
Key fields for indexing: k_number, device_name, applicant, product_code, predicate_k_numbers (Array).
B. Recall Dataset (recall.json)
Key fields for indexing: recall_number, firm_name, product_code, root_cause_description.
UI Behavior: Highlighting a Product Code (e.g., "GAG") in the editor should trigger a "Recall Lookup" for that code.
C. MDR/ADR Dataset (adr.json)
Key fields for indexing: adverse_event_id, brand_name, patient_outcome, device_problem.
Analysis: Agents will use this to generate "Post-Market Surveillance Summaries."
D. GUDID Dataset (gudid.json)
Key fields: udi_di, mri_safety, sterile, company_contact_phone.
6.2 Agent Configuration Schema (agents.yaml)
The system enforces the following schema via Pydantic:
code
Yaml
version: "1.0"
agents:
  - id: "biocomp_reviewer"
    name: "Biocompatibility Expert"
    description: "Analyzes ISO 10993 compliance."
    provider: "openai"  # or "gemini"
    model: "gpt-4o-mini"
    temperature: 0.2
    max_tokens: 4000
    system_prompt: "You are an expert..."
7. Security & API Handling
Environment Variables:
System checks os.environ for OPENAI_API_KEY and GEMINI_API_KEY.
If found, the API Key input fields in the UI are hidden or disabled with a "Managed by System" badge.
User Input:
If env vars are missing, a Password Input field is displayed in the Sidebar.
Keys are stored in st.session_state only. They are never logged or saved to disk.
Data Privacy:
Uploaded PDFs are processed in memory (using BytesIO) or temporary directories that are wiped after the session.
No data is sent to external servers except for the necessary prompt text sent to OpenAI/Google APIs.
8. Implementation Roadmap (Technical Steps)
Phase 1: Foundation
Setup Streamlit: Initialize layout with st.set_page_config(layout="wide").
Data Loader: Write DataLoader class to read the 4 JSON strings into Pandas DataFrames.
PDF Engine: Implement PDFProcessor class with trim_pdf(pages) and extract_text_ocr() methods.
Phase 2: The Core Logic
Search Service: Implement RegulatorySearchEngine class.
Method: search_all(query: str) -> Dict[str, List[Result]].
Agent Engine: Implement AgentRunner class.
Handle API switching (OpenAI vs Gemini).
Handle error catching (try/except blocks for API limits).
Phase 3: UI & WOW Factor
Layout Implementation: Build the split-pane view using st.columns.
Theme Injection: Write Custom CSS for the "Obsidian/Coral" theme.
Style the st.dataframe to look like a futuristic grid.
Style the Markdown output to render the Coral spans correctly.
Phase 4: Configuration & Polish
Config Manager: Implement the YAML uploader and Pydantic validator.
Testing: Verify cross-referencing logic (e.g., searching "StapleWave" finds the Recall).
Deployment: Configure packages.txt (for tesseract-ocr, poppler-utils) and requirements.txt for Hugging Face.
9. Limitations & Future Work
Current Limitation: In-memory Pandas processing is fast for the provided sample datasets but may lag if datasets grow to millions of rows.
Current Limitation: OCR quality depends on the selected engine. Tesseract (local) is free but has lower accuracy than Vision APIs.
Future: Implement RAG (Retrieval-Augmented Generation) using a vector database (ChromaDB) to allow agents to "chat" with the entire history of 510(k) summaries, not just the currently uploaded document.
Future: Add "Redaction" mode to auto-remove PII before sending text to LLMs.
Appendix: Standardized File Formats
Standardized agents.yaml Format
(See Section 6.2)
Standardized SKILL.md
This file acts as a "System Prompt Extension". It contains global rules for all agents (e.g., "Always cite 21 CFR references"). The system appends the content of SKILL.md to every agent's system prompt at runtime.
Data Linking Logic
Primary Key: k_number (510k) <-> predicate_k_numbers (510k)
Secondary Key: product_code (510k) <-> product_code (Recall, MDR)
Tertiary Key: device_name (Fuzzy Match) <-> brand_name (MDR, GUDID)
