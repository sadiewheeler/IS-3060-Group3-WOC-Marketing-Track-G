# Wasatch Outfitters Collective (WOC) — Integrated Marketing Information System

**Course:** IS 3060 — Information Systems (Fall 2026)  
**Consulting Team:** Group 3 — Sadie Gowans, Ashley Akenhead, Trinidad Allred  
**Project Track:** Track G — Marketing Information Systems (MkIS)

## Executive Overview & WOC Problem Statement

Wasatch Outfitters Collective (WOC) invests across four disconnected marketing channels—**Instagram Ads**, **Google Search**, **Local Radio**, and **Email Newsletters**—tracking approximately 800 campaign records without integration into customer, point-of-sale (POS), or equipment rental systems. Because each platform reports impressions and clicks in isolation, WOC staff must manually combine spreadsheets to calculate Customer Acquisition Cost (CAC) and marketing ROI. This manual process is slow, error-prone, unable to scale, and leaves leadership unable to see which campaigns actually drive retail purchases or gear rentals.

**Core Recommendation:** Replace WOC's disconnected channel spreadsheets with a **Modular Cloud Marketing Information System**—combining a unified cloud data layer, an executive Tableau analytics dashboard, a live Thunkable mobile manager app, iterative web-based workflow portals, and human-governed AI content and classification pipelines. This architecture delivers immediate budget optimization (shifting spend from high-CAC Search and Radio channels toward high-ROI Email and targeted Instagram campaigns), enforces role-based security and privacy governance, and scales across a three-phase 12-month implementation roadmap.

### Key Findings Supporting the Recommendation
- **Channel Performance (Lab 2 — Tableau):** Email Newsletters generated **over $4M in revenue at under $1K average CAC**, whereas Google Search (~$11K CAC) and Local Radio (~$12.5K CAC) produced minimal revenue and low conversion volume.
- **Process & Mobile Modernization (Labs 3 & 7):** Live mobile campaign drill-downs (Thunkable) and structured filtering/contextual notes (FloorTrack web prototype progression) eliminate manual spreadsheet triage.
- **Governed AI & Readiness Gate (Labs 8 & 10):** Bounded AI workflows with a mandatory human editorial gate scale social media output while preventing off-brand copy; an AI image classification proof of concept (~30% accuracy on similar footwear) establishes a **90% accuracy launch gate** and a **$13,500 hybrid outsourcing model** (ML Engineer + Data Annotator) under internal governance.

## Repository Structure & Artifact Guide

This repository organizes progressive semester milestones so a reviewer can trace the consulting recommendation from raw campaign data analysis through prototyping, AI governance, and final executive delivery.

| Folder | Milestone / Lab | Key Artifacts Included | Role in Consulting Recommendation |
| :--- | :--- | :--- | :--- |
| [`lab2-tableau/`](./lab2-tableau/) | **Lab 2 (Module 2)** — Tableau BI & Marketing Analytics | `Part2_WOC_Dashboard.twbx`, `Part1_Superstore_Dashboard_Screenshot.png`, `Part2_WOC_Dashboard_Screenshot.png`, `woc_track_g_marketing.csv`, `Part1_Reflection_and_Part2_Consulting_Memo.docx` | Quantifies campaign spend, conversions, revenue, and CAC across all four WOC channels to establish the business case for budget reallocation. |
| [`lab3-mobile-app/`](./lab3-mobile-app/) | **Lab 3 (Module 3)** — Thunkable Mobile App Prototype | `Thunkable_Link_WOC_App.md` (live WOC app link), `WOC_App_Screen1_Campaign_Performance.png`, `WOC_App_Screen2_Campaign_Details.png`, `Lab3_Mobile_App_Reflection_and_Memo.docx` | Demonstrates a live mobile decision-support prototype backed by Google Sheets so WOC managers can inspect Spend, Conversions, and CAC on demand. |
| [`lab7-web-app/`](./lab7-web-app/) | **Lab 7 (Module 9)** — Iterative Web App (FloorTrack) | `index_v1.html`, `index_v2.html`, `index_v3.html`, `Lab7_Process_improvement_evidence.pdf`, `FloorTrack_Draft1_Screenshot.png`–`Draft3`, `ChatGPT_Conversation_FloorTrack.pdf` | Documents three progressive AI-assisted coding iterations (as-is list → date/priority sorting → entity filtering & contextual notes) adapted to WOC's portal design and security controls. |
| [`lab8-ai-social-media-assistant/`](./lab8-ai-social-media-assistant/) | **Lab 8 (Module 10)** — AI Social Media Assistant | `Lab8_ai_Social_Media_assistant_Evidence.pdf`, `Alo_Project_Instructions.md`, `Alo_Organizational_Brief_and_Knowledge_Sources.md`, `Alo_Testing_Failure_and_Reflection.md`, `Alo_AI_Social_Media_Workflow_Diagram.png`, `Nike_Organizational_Brief_and_Report.md`, `screenshots/` (`Screenshot_01.png`–`Screenshot_36.png`) | Provides the bounded AI workflow blueprint, reusable project instructions, organizational briefs/knowledge sources, 4 platform test cases, and documented failure/revision evidence proving why human-in-the-loop governance is mandatory. |
| [`lab10-ai-outsourcing/`](./lab10-ai-outsourcing/) | **Lab 10 (Module 12)** — AI Strategy & Outsourcing | `ai_prototype_and_outsourcing_evidence.pdf`, `Teachable_Machine_Test_1.png`–`3.png`, `Outsourcing_Candidate_1_Nassim_H.png`, `Outsourcing_Candidate_2_Precious_E.png`, `AI_Recommendation_and_Outsourcing_Notes.md` | Evaluates AI image classification readiness (30% POC vs. 90% launch gate), defines internal vs. outsourced roles, and budgets targeted Upwork specialists ($13,500) with privacy and bias controls. |
| [`final presentation - group 3/`](./final%20presentation%20-%20group%203/) | **Part B** — Executive Consulting Presentation | `WOC_Executive_Consulting_Presentation.pptx` | Synthesizes all semester evidence into an 11-slide executive recommendation covering problem framing, data evidence, architecture, AI governance, prototypes, and a 12-month rollout plan. |

## How to Navigate This Repository
1. **Start with the Executive Deck:** Open [`final presentation - group 3/WOC_Executive_Consulting_Presentation.pptx`](./final%20presentation%20-%20group%203/WOC_Executive_Consulting_Presentation.pptx) for the end-to-end narrative and stakeholder roadmap.
2. **Inspect the Data Evidence:** Open [`lab2-tableau/Part2_WOC_Dashboard.twbx`](./lab2-tableau/Part2_WOC_Dashboard.twbx) in Tableau, or view [`lab2-tableau/Part2_WOC_Dashboard_Screenshot.png`](./lab2-tableau/Part2_WOC_Dashboard_Screenshot.png) and [`lab2-tableau/Part1_Superstore_Dashboard_Screenshot.png`](./lab2-tableau/Part1_Superstore_Dashboard_Screenshot.png) directly in GitHub.
3. **Test the Prototypes:**
   - Open the WOC Thunkable link in [`lab3-mobile-app/Thunkable_Link_WOC_App.md`](./lab3-mobile-app/Thunkable_Link_WOC_App.md) or review the screen captures in `lab3-mobile-app/`.
   - Open `index_v1.html`, `index_v2.html`, and `index_v3.html` inside [`lab7-web-app/`](./lab7-web-app/) in any browser alongside [`Lab7_Process_improvement_evidence.pdf`](./lab7-web-app/Lab7_Process_improvement_evidence.pdf).
4. **Review AI Governance & Sourcing:** Inspect [`lab8-ai-social-media-assistant/Lab8_ai_Social_Media_assistant_Evidence.pdf`](./lab8-ai-social-media-assistant/Lab8_ai_Social_Media_assistant_Evidence.pdf) and [`lab10-ai-outsourcing/ai_prototype_and_outsourcing_evidence.pdf`](./lab10-ai-outsourcing/ai_prototype_and_outsourcing_evidence.pdf).
