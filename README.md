# VibeTube — AI-Assisted YouTube Keyword & Content Research Tool

A Python desktop application (`PyQt6` + `Gemini API`) built for YouTube creators and content teams to research keywords, analyze competitor content structures, evaluate RPM/niche potential, and refine AI-assisted topic ideas.

## Key Capabilities

- **Keyword & Trend Research:** Structured keyword discovery and search-volume workflow for YouTube content planning.
- **AI Content Analysis (`Gemini API`):** Prompt-driven breakdown of competitor titles, hooks, and content angles.
- **Desktop Creator UI (`PyQt6`):** Dedicated local Windows desktop interface with multi-locale support (`locales/`) and customizable prompts.
- **RPM & Channel Utilities:** Supplementary tooling for niche evaluation and creator workflow analysis.

## Project Structure

```text
vibetube-youtube-research/
├── core/               # Core research, scraping, and Gemini API orchestration
├── ui/                 # PyQt6 desktop screens and widgets
├── utils/              # Formatting, caching, and helper utilities
├── locales/            # Multi-language UI strings
├── docs/               # Architecture and design documentation
├── main.py             # Application entry point
├── requirements.txt    # Python dependencies
└── .env.example        # Environment variable template
```

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env
# Add your Gemini / YouTube API keys in .env
python main.py
```
