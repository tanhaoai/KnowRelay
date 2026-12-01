# KnowRelay · 知与

**Turn scattered documents into knowledge you can read, ask about, and share.**

English | [简体中文](README.zh-CN.md)

> The codebase is being organized and will be uploaded soon.

KnowRelay is a personal and collaborative knowledge workspace. Keep your source documents, explore their contents, and ask questions with references you can follow back to the original material. Share useful knowledge while keeping each person's conversations private.

## Your knowledge, in one place

Organize documents into spaces, preview them alongside your library, and open a detailed view when you need a closer look. See which materials are ready, still processing, or need attention.

![KnowRelay home — document library and preview](docs/images/home-en.png)

## Read the source, understand the details

View the original document alongside extracted content. Navigate pages and blocks, inspect tables and images, and follow an answer's references back to the relevant source. Keep document versions available as your knowledge evolves.

![Document details — original material and extracted content](docs/images/document-detail-en.png)

## From a question to a visual answer

Ask about your data and inspect the evidence behind the response. Source references connect the answer to the original material, while interactive charts let you explore the cited values.

![Conversation with source references and an interactive chart](docs/images/conversation-en.png)

## What you can do

- **Bring your materials together.** Import PDFs, Word documents, spreadsheets, Markdown, text, HTML, CSV, and images. Create notes and tables directly in your workspace.
- **Ask questions with evidence.** Receive streaming answers with source references, inspect the supporting material, and continue the conversation. Relevant charts and forms can appear alongside the answer.
- **Follow processing progress.** See extraction and indexing status, inspect results, and retry failed work. Scanned-document recognition requires a configured vision model.
- **Collaborate with clear permissions.** Administrators create spaces and collaborator accounts, then grant no access, read-only, or read/write access. Materials are shared within authorized spaces; conversations stay private to each user.
- **Make it personal.** Use your own response preferences or inherit the administrator's defaults. Switch between light and dark themes and Chinese and English interfaces.
- **Collect and share.** Bring in external information through configured services, and share selected document versions with expiration, download controls, and revocation.
- **Evaluate memory and answers.** Run supported datasets, choose a sample size, and inspect overall metrics and individual answers. Evaluation materials are kept out of the regular knowledge-space list.

## A workspace for improving workflows

Developer mode adds **Memory Diagnostics** and **Workflow Validation** below personal preferences. Explore registered modules, inspect input and output structures, try temporary inputs, and observe actual results.

Manage test sets per module, import cases in bulk, compare run results, and refine prompts manually or with suggested improvements. Review changes before publishing updated system prompts. Modules without prompts can also be tested through their inputs and outputs.

![Workflow Validation — modules and input/output contracts](docs/images/workflow-validation-en.png)

Developer mode is a startup option, not a user account role. It adds tools for administrators; collaborators do not gain access to them.

*Screenshots show the actual English interface with demonstration content. They illustrate the product, not benchmark results.*
