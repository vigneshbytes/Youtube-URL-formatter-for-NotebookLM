# NotebookLM YouTube URL Caption-Forcer

An ultra-fast, zero-dependency, privacy-first Single Page Application (SPA) designed to streamline bulk YouTube URL formatting for Google NotebookLM source ingestion.

Automatically appends English caption-forcing query parameters (`&hl=en&cc_lang_pref=en&cc_load_policy=1`) across multiple links while preserving original Markdown structures and video IDs.

---

## 📌 Executive Summary

When ingesting YouTube video sources into Google NotebookLM, the platform frequently fails to parse automatic captions or defaults to non-English transcripts. This tool acts as a zero-overhead data formatting utility. By enforcing closed captions directly at the URL query level, users guarantee reliable transcript parsing, maximize context extraction for LLM processing, and eliminate manual query string editing across large video collections.

---

## ⚡ Problem & Solution

* **The Problem:** NotebookLM requires YouTube videos to have accessible closed captions loaded by default. Manually appending parameter strings to bulk playlist exports or Markdown notes is tedious and prone to syntax errors.
* **The Solution:** A lightweight client-side utility that cleans, validates, and appends parameter overrides directly to YouTube links in milliseconds. Running 100% in the browser, your data never leaves your local device.

---

## ✨ Key Features

* **Zero External Dependencies:** Built with pure HTML5, vanilla CSS3 variables, and modern ES6+ JavaScript. No build step, node modules, or external CDNs required.
* **Intelligent Regex Parsing:** Accurately isolates YouTube URLs inside both plain text and Markdown link syntax (`[Title](URL)`), appending parameters directly to the target URL segment without breaking Markdown formatting.
* **Privacy-First Architecture:** Zero telemetry tracking, no external API calls, no analytics, and zero server logging.
* **Dark / Light Theme System:** Built-in theme switcher defaulting to dark mode, controlled using pure CSS custom properties.
* **One-Click Clipboard Sync:** Native browser Clipboard API integration with visual feedback confirmation states.
* **Responsive Layout:** Optimized with CSS Flexbox and Grid for seamless performance across desktop and mobile devices.

---

## ⚙️ URL Parameter Technical Reference

| Query Parameter | Technical Function | Operational Purpose |
| :--- | :--- | :--- |
| `hl=en` | Host Language Context | Sets the interface and scraping context language to English (`en`). |
| `cc_lang_pref=en` | Subtitle Preference | Instructs YouTube to prefer English closed-caption tracks. |
| `cc_load_policy=1` | Caption Load Override | Forces closed captions to turn on automatically upon page or scraper load. |

---

## 🚀 Quick Start & Usage

### 1. Web Version (GitHub Pages)
1. Open the live instance on your hosted **GitHub Pages** site.
2. Paste your raw YouTube URLs or Markdown-formatted link lists into the input text area.
3. Click **Format URLs**.
4. Click **Copy** to save the formatted list to your clipboard.
5. Paste directly into Google NotebookLM's **Add Source > YouTube URL** input dialog.

### 2. Local Execution
1. Clone or download this repository.
2. Double-click `index.html` to open it locally in any modern web browser.

### 3. Deploying to GitHub Pages (Free Hosting)
1. Push this repository containing `index.html` to GitHub.
2. Navigate to **Settings > Pages** within your repository.
3. Under **Build and deployment > Source**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Click **Save**. Your tool will be live globally in 1–2 minutes!

---

## 🏗️ Technical Architecture

This application follows a monolithic single-page architecture pattern:

* **Markup:** Semantic HTML5 (`<header>`, `<main>`, `<nav>`, `<section>`) ensuring accessibility and screen-reader compatibility.
* **Styling:** Dynamic CSS3 variables (`var(--bg-primary)`) for runtime design token updates and zero layout shifts.
* **Scripting:** Pure ES6+ JavaScript utilizing arrow functions, asynchronous Clipboard API (`navigator.clipboard`), and regular expression substitution (`String.prototype.replace`).

---

## 💡 What You Might Be Missing: Advanced AI Ingestion Directions

To maximize productivity across AI research and knowledge base management, consider these extended integration pathways:

1. **Userscript / Extension Automation:** Port the regex engine into a Tampermonkey userscript to automatically insert a "Copy with Forced Captions" button directly onto YouTube playlist pages.
2. **Multi-Language Targeting:** Expand the parameter generator to support dynamic language flags (e.g., `&hl=es&cc_lang_pref=es` or `&hl=de&cc_lang_pref=de`) for multi-lingual notebook curation.
3. **Automated CLI Pipeline:** Wrap the parsing logic into a lightweight Python or Node.js CLI tool to pipe YouTube links directly into local RAG pipelines or LLM ingestion frameworks.

---

## 📄 License

Distributed under the MIT License. Free for personal, educational, and commercial use.
