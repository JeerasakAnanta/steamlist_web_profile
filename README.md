# steamlist_web_profile

A personal profile web page built with [Streamlit](https://streamlit.io/) (the repository name is spelled "steamlist"). The single script `webprofile.py` renders an introduction page for the author.

## Features

The page is made of these sections:

- Whoami introduction (studies and experience)
- Current activities
- Tech stack and skills, grouped into collapsible sections (languages, frontend, backend, AI/ML, dev tools) using badge images
- Future plans
- Links to professional profiles
- GitHub stats card

Badge and stats images are loaded from external services (shields.io, skillicons.dev, github-readme-stats), so internet access is needed to see them.

## Tech stack

Python, Streamlit

## Project structure

```
.
├── webprofile.py    # the Streamlit page
└── README.md
```

## Installation

```bash
git clone https://github.com/JeerasakAnanta/steamlist_web_profile.git
cd steamlist_web_profile
pip install streamlit
```

## Usage

```bash
streamlit run webprofile.py
```

Streamlit prints a local URL (by default http://localhost:8501) to open in the browser.
