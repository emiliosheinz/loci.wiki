Below is a high-level view of how we envision Loci and what we hope it becomes in the long term. 

## Mission  
Enable people to **capture thoughts instantly** and **find meaningful connections effortlessly**, turning scattered information into a personal web of knowledge that can be easily retrieved later.

## Vision  
Loci is the go-to tool for people who think fast and live in an information-dense world. More than a note-taking app, it’s an **external brain**: capture freely, retrieve smartly, and connect naturally.  

What makes Loci stand out is not just its features but its **distinct personality** — a cool app that builds in unexpected ways (think [PostHog](https://posthog.com/)), experimenting with fresh interactions, delightful design, and seamless integrations that feel native to your digital environment.  

From day one, Loci will be **open source and built in public**, fostering trust and inviting collaboration from the community.  

## Why We’re Building It  

We’re building Loci not just because it’s useful, but because it feels like a **hard and exciting technical challenge**. It pushes us to explore complex problems in areas we are not familiar with — from instant cross-platform capture, to real-time sync, to automatic knowledge graphs — and solve them in elegant ways. The product should reflect this ambitious and experimental spirit.

## Problems We’re Solving  

1. **Friction in capture**: Existing tools ask “where does this go?” before you can even write. That costs ideas and time.  
2. **Lost knowledge**: Information gets buried in folders, notebooks, or endless scrolls.  
3. **Rigid organization**: People are forced to fit thoughts into structures (folders, tags, and pages) that don’t match their mental model.  
4. **Disconnected insights**: Notes stay siloed, so related ideas never surface together.  

## Core Features  

1. **Instant Capture**  
   - Capture from anywhere: global hotkey on desktop, quick share on mobile, and a browser extension for the web.  
   - Supports multiple formats: text, voice (auto-transcribed), images (with OCR), files, links, and more.  
   - Prioritizes speed over structure: no need to pick tags, folders, or notebooks at capture time.

2. **Universal Inbox**  
   - A frictionless stream where all captured items land in chronological order.  
   - No mental overhead: everything is safe here without needing to decide “where it goes.”  
   - Optional light triage later: quickly tag, link, or archive if desired.  

3. **Smart Retrieval**  
   - Fast full-text search across all notes and attachments.  
   - Media-aware search: OCR text from images, audio transcriptions, and file metadata.  
   - Contextual surfacing: related notes appear automatically during search or writing.  
   - Natural language queries: ask questions like “show me everything related to X” and get connected notes, not just keyword matches.  

4. **Automatic Connections**  
   - Notes are connected in a dynamic graph that updates as new items are added.  
   - Interactive graph view lets users explore clusters and relationships visually.  

5. **Lightweight Organization (Optional)**  
   - Tags and links can be added later, but are never required.  
   - Smart suggestions propose tags or categories based on content.  
   - Auto-clustering shows themes and groups of related notes.  

6. **Cross-Platform Sync**  
   - Near real-time sync across desktop, mobile, and web.  
   - Works offline: capture and search function locally and sync when back online.  
   - Consistent experience across platforms.  
   - Reliable conflict handling to ensure every capture is safe.  

7. **API-First Mindset**  
   - Every capability is also exposed through public APIs.  
   - Encourages a developer ecosystem for integrations, extensions, and third-party tools.  
   - Internal features use the same APIs available to the community.  

## Integrations & Ecosystem  

A core part of Loci’s value is **meeting users where they already are**. Instead of forcing new workflows, Loci should integrate seamlessly with tools people already use daily. Some examples are:  

- **Raycast**: instant capture and search from the command palette.  
- **MCP Server**: expose Loci’s notes and connections to LLMs, enabling AI assistants to pull context directly from the user’s external brain.  
- **Browser Extensions**: capture from any webpage with one click.  
- **Mobile Share Sheet**: add notes from any app.  

These integrations make Loci feel like an **extension of the OS and everyday tools**, not “yet another app to check.”  

## Market Context  

There’s a growing wave of tools aimed at helping people manage the flood of information and ideas:  

- **Notion, Evernote, Obsidian**: Powerful, full-featured tools. They tend to require user effort for structure (pages, databases, hierarchies), manual linking, configuration. Less about automatic capture and more about user-driven organization.

- **MyMind**: A “save anything” minimalist app; captures content (web pages, images, PDFs etc.) with minimal friction; auto-tags and categorizes via AI so you don’t have to see or manage much of the structure directly.

- **Fabric**: AI-first knowledge base; focuses on surfacing, summarizing, and searching your captured items; helps reduce manual linking by suggesting context and relevance.

- **Supernotes**: Uses **notecards** instead of long pages; emphasizes atomic ideas, rich media, tagging, nesting/folders, backlinks; strong for fast capture and modular recombination of thoughts.

**Where Loci fits:**  
- Like **MyMind**, effortless capture and minimal friction.  
- Like **Fabric**, leverages AI, but with a heavier emphasis on *automatic connections and integrations*.  
- Like **Supernotes**, capture is quick and granular, but Loci avoids the “card deck” mental model, favoring a universal inbox and smart retrieval.  
- Unlike **Notion, Evernote, Obsidian**, we’re not trying to be a structured workspace. We’re solving for *speed of capture* and *natural connections*.  
- **Unique twist:** Loci is **completely open source**, built transparently in public, and guided by an **API-first philosophy** so the community can extend it in unexpected ways.  

## Target Audience  
- **Students & researchers**: fast idea capture + knowledge graph for study.  
- **Professionals**: meeting notes, project snippets, articles saved in seconds.  
- **Creators**: gather sparks of ideas without breaking flow.  
- **Knowledge workers**: external brain for juggling projects.  

## Monetization Strategy  

1. **Freemium Model**  
   - Free tier: unlimited text notes, basic search, cross-platform sync, limited access to features in the paid tier. 
   - Paid tier: advanced search (OCR, audio transcription), smart connections, large file uploads, priority sync, custom AI-powered features.  

2. **Team/Pro Plans**  
   - Shared spaces for research groups or teams.  
   - Collaborative graph of knowledge with permissions.  
   - One single brain for the entire team or group.

3. **Paid Add-ons**  
   - Storage upgrades.  
   - AI writing assistant (summaries, idea expansion).  

## Why Now  
- People are drowning in content across platforms.  
- GenAI has made it feasible to connect and cluster ideas automatically.  
- Productivity fatigue with heavy tools demand for lightweight, capture-first alternatives.  
- Open-source momentum: more users and developers are drawn to products that are transparent, extensible, and community-driven.  
- API-first products are thriving: communities and integrations amplify growth beyond the core team’s efforts.  