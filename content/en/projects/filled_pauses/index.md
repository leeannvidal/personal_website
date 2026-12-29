---
title: "Filled Pauses & Language Contact in Boston Spanish"
reading_time: false
show_date: false
# subtitle: "How bilingual experience reshapes the smallest details of speech"

# Summary for listing cards
summary: "How bilingual experience reshapes the vowel quality of filled pauses (uh/ah vs. eh) in Boston Spanish speakers."

# Tags for filtering
tags:
  - Sociolinguistics
  - Phonetics
  - Language Contact
  - Spanish
  - Bilingualism
  - Covariation

tech_stack:  # Or think of as: tools, methods, skills, materials
  - Praat
  - R
# Featured image
# image:
#   filename: featured.jpg
#   caption: ""
#   focal_point: Smart

# Links displayed as buttons
links:
  - name: "Paper — English (2022)"
    icon: 📄
    url: /publications/2022_erker_vidal-covas_english/
  - name: "Artículo — Español (2022)"
    icon: 📄
    url: /publications/2022_erker_vidal-covas_spanish/

# Pin to top of listings
featured: true

# Add status of project to top right of porfolio card
status: "Published"
# Draft
draft: false

# Wording for the project card only (this page keeps its own title and text)
card:
  title: "What \"uh\" and \"um\" tell us about bilingual speakers"
  summary: "Even hesitation sounds shift with English experience: bilingual Spanish speakers in Boston gradually move their \"eh\" toward the English \"uh\". These small sounds also help speakers hold the floor and signal that more is coming."
  applications:
    - "Conversational AI: natural turn-taking and pauses in voice assistants and text-to-speech"
    - "Contact-center products: I used this research to show why coaching agents to stop saying \"um\" would hurt customer experience, and the feature was dropped"
    - "Speech recognition: handling hesitations in Spanish and bilingual speech"
  skills:
    - "Acoustic measurement"
    - "Speech data"
    - "Turning research into product decisions"
---

When people speak, they often pause with short sounds like *uh*, *ah*, or *eh* while planning what to say next. These **filled pauses** keep the conversational floor and help listeners follow along—yet they vary across languages. English speakers tend to say *uh/um*, while Spanish speakers more often use *eh/em*. This project investigates how bilingual Spanish speakers in Boston use these tiny hesitation sounds, revealing how everyday speech encodes patterns of **language contact and sound change**.

**At a glance**

| | |
|---|---|---|
| **Design** | Sociolinguistic interviews from the Spanish in Boston Corpus |
| **Speakers** | Spanish-speaking Bostonians (N=80, ≈6,364 tokens, 13 national origins) |
| **Methods** | Acoustic analysis in Praat <br> Mixed-effects modeling in R |{{< button url="#" size="sm"icon="custom/praatlogo" style="outline" >}}Praat{{< /button >}} {{< button url="#" size="sm" icon="devicon/rstudio" style="outline" >}}RStudio{{< /button >}}
| **Predictors** | Age of arrival, language use with interlocutors, and phonetic context |
| **Variable** | Vowel quality in filled pauses — fronted [e] (*eh*) vs. centralized [a]/[ə] (*ah*, *uh*) |

**Key findings**
- Speakers with **greater English exposure** (earlier arrival, more bilingual networks) favor **centralized pauses** (**[a]**, **[ə]**), while Spanish-dominant speakers prefer [e].
- Phonetic context plays little role — the pattern is **socially, not structurally, driven**.
- The shift is conservative: bilinguals **reorder** pause-filling norms rather than adopting English-like forms wholesale.
