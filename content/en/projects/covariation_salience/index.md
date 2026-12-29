---
title: "Covariation & Salience in Linguistic Contact"
show_date: false
reading_time: false

# Summary for listing cards
summary: "How the social noticeability of linguistic features shapes language use and adaptation in contact settings."

# Tags for filtering
tags:
  - Sociolinguistics
  - Language Contact
  - Covariation
  - Salience
  - Spanish
  - Morphosyntax
  - Phonetics

tech_stack:  # Or think of as: tools, methods, skills, materials
  - Praat
  - R
  - LaTeX
  - Python
  - Bash / Terminal
  - Git/GitHub


# Featured image
# image:
#   filename: featured.jpg
#   caption: ""
#   focal_point: Smart

# Links displayed as buttons
links:
  - name: "Dissertation (2025)"
    icon: 📘
    url: /publications/2025_vidal-covas_dissertation/
  # - name: "Paper — SHLL (2024)"
  - name: "SHLL (2024)"
    icon: 📄
    url: /publications/2024_erker_vidal-covas_journal_article/
  # - name: "Coding Manual (Liquids)"
  - name: "Coding Manual"
    icon: 🧾
    url: "https://leeannvidal.github.io/documents/Portfolio/Vidal_Covas_Liquids_Coding_Manual.pdf"
  - name: "Analysis Repo"
    # icon: 💾
    icon: brands/github
    url: https://github.com/leeannvidal/dissertation_data_analysis

# Pin to top of listings
featured: true

# Add status of project to top right of porfolio card
status: "Ongoing"

# Draft
draft: false

# Wording for the project card only (this page keeps its own title and text)
card:
  title: "Which accent features do people notice, and does that decide what changes?"
  summary: "I analyzed recorded conversations of Puerto Rican and Dominican Spanish speakers in Boston to see which pronunciation features they keep, which drift toward English, and which they use to signal identity. I wrote the labeling guidelines and quality checks, then built a reproducible analysis pipeline."
  applications:
    - "Speech recognition and voice assistants: which accent features a model must handle to work for bilingual users"
    - "Data quality: a tested annotation manual and QA process that others can follow"
    - "Localization: deciding which regional features matter to a local audience"
  skills:
    - "Annotation guidelines"
    - "Data QA"
    - "Statistical modeling"
    - "Reproducible pipelines"
---

I investigate how the *noticeability*—or **salience**—of different linguistic features shapes how people use and adapt language in contexts of contact with other dialects and languages. Instead of analyzing features one by one, I look at how **lower- and higher-salience features** pattern together to understand when speakers converge toward another language, maintain their own patterns, or repurpose features as identity markers. This approach bridges morphosyntax, phonetics, and discourse, integrating reproducible annotation and quantitative modeling across multiple feature types.

Future work expands this framework by adding **more higher-salience variables** (e.g., intervocalic /d/ lenition, vowel lowering, prosodic "cantadito") and by including **new communities beyond Boston as well as additional national identity groups**. By comparing both speech production and listener perception, I explore when bilingual speakers adapt for efficiency and when they preserve differences as a form of cultural expression.

## Dissertation Research

Conducted as part of the Spanish in Boston Project (NSF BCS-1423840), my dissertation examines how lower- and higher-salience features co-vary in the speech of Puerto Rican and Dominican Bostonians. Using mixed-methods analysis, I show that l**ower-salience features**—like *subject-pronoun expression*, *subject placement*, and *filled pauses*—tend to align with English-compatible patterns, while **higher-salience features**—such as *coda /s/* and *liquids* (*/r, ɾ, l/*)—remain socially meaningful resources. The results demonstrate that **salience—social as much as perceptual—explains which variables shift together and which persist as identity markers**.

**At a glance**

| | |
|---|---|:---|
| **Scope** | Covariation across **morphosyntax** (*pronouns*, *word order*), **discourse** (*filled pauses*), and **phonology** (*coda /s/*, *liquids*) |
| **Design** | Sociolinguistic interviews from the Spanish in Boston Corpus plus metalinguistic commentary |
| **Speakers** | Puerto Rican and Dominican speakers (N=22, ≈24,197 tokens) |
| **Methods** | Acoustic analysis in Praat <br> Mixed-effects modeling in R |{{< button url="#" size="sm"icon="custom/praatlogo" style="outline" >}}Praat{{< /button >}} {{< button url="#" size="sm" icon="devicon/rstudio" style="outline" >}}RStudio{{< /button >}}

**Key findings**
- **Lower-salience features** show modest, systematic convergence with English norms (bilingual optimization).
- **Higher-salience features** remain stable & socially indexed, marking national identity distinctions.
- **Salience is continuous and ideologically mediated**, structuring which variables shift together and which become identity markers.
