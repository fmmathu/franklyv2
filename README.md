# FRANKLY — Thinking → Output Framework

A minimal, design-focused web application that transforms raw thoughts into polished, externally-usable content through a structured 6-step workflow.

## What is FRANKLY?

FRANKLY is a thinking framework disguised as a web app. It takes an unpolished observation, idea, or experience and processes it through:

1. **Input** — Your raw thought (unedited)
2. **Define** — Extract the core question
3. **Structure** — Break into Principle, Mechanism, Example, Misunderstanding
4. **Transform** — Choose output format (Framework, Post, Legal Breakdown, Identity Insight, Tool)
5. **Distill** — Compress into one powerful sentence
6. **Use** — Tag domains and generate final output

## Features

- **Step-by-step workflow** with progress tracking
- **Optional AI assistance** (Claude integration) for sharpening, structuring, and distilling
- **Multiple output formats** tailored to different contexts
- **Domain tagging** for applying ideas across different areas (Law, Networking, Identity, Communication, Strategy)
- **Copy-to-clipboard** for easy sharing
- **Responsive design** that works on desktop and mobile

## Getting Started

### Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/franklyv2.git
   cd franklyv2
   ```

2. Serve the application locally:
   ```bash
   npx http-server .
   ```

3. Open in your browser:
   ```
   http://localhost:8080
   ```

### Using AI Features

To enable AI-powered suggestions, you'll need an Anthropic API key:

1. Get your API key from [Anthropic](https://console.anthropic.com/)
2. The app will make authenticated requests to the Claude API for assistance

## File Structure

```
franklyv2/
├── index.html      # Main application (all-in-one HTML file)
├── README.md       # This file
└── .gitignore
```

## Output Formats

- **Framework** — Reusable, teachable structure with named components
- **Post** — Punchy social media format (hook, insight, takeaway)
- **Legal Breakdown** — IRAC-style (Issue, Rule, Application, Conclusion)
- **Identity Insight** — Who you are, what it means, what changes
- **Tool/Template** — Fill-in-the-blank template for others to use

## Design Philosophy

> **Output Rule:** If it is not usable externally, it is not finished.

FRANKLY operates on a simple principle: thinking is incomplete until it's been tested against the real world. This framework forces clarity through structure, then packages that clarity into a format others can actually use.

## Technologies

- Vanilla HTML, CSS, and JavaScript
- Google Fonts (DM Mono, Syne, Inter)
- Anthropic Claude API (optional, for AI features)

## License

MIT

---

Built to process thoughts. Designed to ship them.
