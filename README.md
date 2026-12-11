---
license: cc-by-4.0
language: [en, fr, pt, de, es]
task_categories: [text-classification, text-generation]
pretty_name: Sagius Philosopher Quotes
tags: [philosophy, quotes, multilingual, stoicism]
repository: https://github.com/gmalmeida/philosopher-quotes
---

# Sagius Philosopher Quotes

4731 English quotations from 160 public-domain
philosophers (author died in or before 1955, i.e. life+70 already
elapsed on Jan 1 of the current year), with machine translations into
French, Portuguese, German and Spanish. Row counts: en 4731, fr 4731, pt 4731, de 4731, es 4731.
Source catalog: [Sagius](https://sagius.app).

**Dataset page:** https://sagius.app/datasets/philosopher-quotes
**Public URL:** https://github.com/gmalmeida/philosopher-quotes

## What's inside

One JSONL file per language under `data/`. Each row:

```json
{"id": 115100, "lang": "en", "text": "...", "author": "Marcus Aurelius",
  "author_slug": "marcusaurelius", "school": "stoic", "category": "wisdom",
  "author_death_year": 180}
```

`id` is stable across languages — join on it for a parallel multilingual corpus.

## Load it

```python
from datasets import load_dataset
ds = load_dataset("json", data_files={
    "en": "https://raw.githubusercontent.com/gmalmeida/philosopher-quotes/main/data/quotes-en.jsonl",
    "fr": "https://raw.githubusercontent.com/gmalmeida/philosopher-quotes/main/data/quotes-fr.jsonl",
    "pt": "https://raw.githubusercontent.com/gmalmeida/philosopher-quotes/main/data/quotes-pt.jsonl",
    "de": "https://raw.githubusercontent.com/gmalmeida/philosopher-quotes/main/data/quotes-de.jsonl",
    "es": "https://raw.githubusercontent.com/gmalmeida/philosopher-quotes/main/data/quotes-es.jsonl",
})
```

Or clone: `git clone https://github.com/gmalmeida/philosopher-quotes.git`

## Licensing

- The original quote texts are in the **public domain** (every included author
  died 70+ years ago; authors not provably public-domain were excluded).
- The **curation, metadata and machine translations** are released under
  **CC-BY 4.0**. Attribution: "Sagius (https://sagius.app)".

## Provenance & honesty

Quotes come from the curated catalog that ships inside the Sagius app.
Attributions were reviewed against the catalog's philosopher registry
(238 thinkers with sourced lifespans and Wikipedia links).

The French, Portuguese, German and Spanish rows are **machine translations**:
they were produced with a language model (Mistral API, March 2026) and later
corrected in part (October 2026: rows realigned to their English ids and the
Portuguese rewritten in Brazilian Portuguese). They are not published human
translations; check a row before quoting it. No other generated text
(explanations, summaries) is included.

## Explore on the web (source-checked hubs)

- [Philosophers & curated quote pages](https://sagius.app/philosophers) — browse thinkers with source citations and translations.
- [Practical guide to Stoicism](https://sagius.app/schools/stoicism) ([Deutsch](https://sagius.app/de/schools/stoicism)) — core principles, texts, and exercises.
- [Quotes the Stoics never said](https://sagius.app/schools/stoicism/misattributed-quotes) ([Deutsch](https://sagius.app/de/schools/stoicism/misattributed-quotes)) — misattributed lines checked against public-domain translations.
- [Famous quotes philosophers never said](https://sagius.app/never-said) ([Français](https://sagius.app/fr/never-said) · [Español](https://sagius.app/es/never-said)) — retired entries with primary-source notes.
- [AI dialogue with Marcus Aurelius](https://sagius.app/talk/marcus-aurelius) — reflections clearly labeled as AI.
- [About Sagius](https://sagius.app/story) · [App Store](https://apps.apple.com/app/id6760261050) · [LinkedIn](https://www.linkedin.com/company/sagius-app)
