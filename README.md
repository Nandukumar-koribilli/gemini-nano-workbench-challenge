# The Gemini Nano Workbench: Chrome Built-in AI Challenge 2025

![Preview](https://via.placeholder.com/800x400?text=Gemini+Nano+Workbench+Demo)  
*Unified on-device testing ground for Chrome Built-in AI APIs (Rewriter, Proofreader, Summarizer, Translator, Writer, Prompt)*

## Live Demo
[Open Workbench](https://your-demo-url-here.com) *(Replace with actual hosted URL)*

## Overview
A sleek, responsive web app showcasing **all six Chrome Built-in AI APIs** powered by **Gemini Nano** — fully **on-device**, **private**, and **instant**.

- **No server calls**  
- **Real-time mock simulation** (replace `mockAi` with real `window.ai` in Chrome Canary)  
- **Tailwind CSS + modern UI**  
- **Dynamic controls per API**  
- **Copy output with one click**

---

## Supported APIs

| API | Function | Parameters |
|-----|----------|------------|
| 🖊️ **Rewriter** | Tone & length shift | `tone`, `length` |
| 🔤 **Proofreader** | Grammar & style fix | — |
| 📄 **Summarizer** | Condense text | `type`: `key-points` or `tldr` |
| 🌐 **Translator** | Multilingual | `targetLanguage` |
| ✏️ **Writer** | Generate new content | `style` |
| 💭 **Prompt API** | General instruction | — |

---

## How to Use

1. Paste or type input text/prompt  
2. Select AI mode  
3. Adjust dynamic options (tone, length, language, etc.)  
4. Click **Execute**  
5. View & **Copy** AI output instantly

> All processing is **mocked on-device** for demo. In real Chrome, replace `const ai = mockAi;` with `const ai = window.ai;`

---

## Tech Stack

- **HTML5 + Tailwind CSS**
- **Vanilla JavaScript**
- **Gemini Nano via Chrome Built-in AI** (`window.ai`)
- **Responsive grid layout**
- **Custom animations & loading states**

---

## Code Highlights

```js
// Mock AI object (replace with real window.ai in production)
const mockAi = {
  rewriter: { create: async () => ({ rewrite: async (text, opts) => { ... } }) },
  proofreader: { create: async () => ({ proofread: async (text) => { ... } }) },
  // ... all 6 APIs
};
const ai = mockAi; // → window.ai in real Chrome
