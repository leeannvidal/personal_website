---
title: "Word Order & Information Structure in Latin American Spanish"
reading_time: false
show_date: false
# Summary for listing cards
summary: "How verb type and pragmatic context shape subject-verb order acceptability across Latin American Spanish dialects."

# Tags for filtering
tags:
  - Sociolinguistics
  - Morphosyntax
  - Information Structure
  - Latin American Spanish
  - Spanish
  - Covariation

tech_stack:  # Or think of as: tools, methods, skills, materials
  - Prolific
  - Qualtrics
  - R

# Featured image
# image:
#   filename: featured.jpg
#   caption: "**Word Order Ratings for Verb Types by Pragmatic Conditions**. Figure shows an interesting asymmetry that appears in contexts in which there is no information being focused (*wide-focus*): SV is preferred with *unergatives*, and VS is preferred with *unaccusatives*. It should be emphasized that, when it comes to *unergative* verbs, the dispreference for VS is stronger when the subject is old info, amplifying the effect of people’s general dislike of VS order in sentences with *unergative* verbs."
#   focal_point: Smart

# Links displayed as buttons
links:
  - name: "Paper — PLSA (2023)"
    icon: 📄
    url: /publications/2023_vidal-covas_conference-paper/
  - name: "Replication Materials"
    icon: 📂
    url: "https://leeannvidal.github.io/documents/Portfolio/Vidal-Covas_Quantitative_Research_Spanish_Word_Order.pdf"

# Pin to top of listings
featured: true

# Add status of project to top right of porfolio card
status: "Published"

# Draft
draft: false

# Wording for the project card only (this page keeps its own title and text)
card:
  title: "Does word order sound right? An online experiment across Latin America"
  summary: "I designed and ran an online survey in which speakers from the Caribbean, Chile and Mexico rated sentences. Verb meaning and context together shaped which word order people preferred."
  applications:
    - "UX and product research: designing, recruiting for and analyzing an online preference study"
    - "Localization and content quality: testing whether what sounds natural differs by country"
    - "Model evaluation: human rating tasks like the ones used to judge AI output"
  skills:
    - "Experiment design"
    - "Participant recruitment"
    - "Survey analysis"
---

How do Spanish speakers judge **Subject-Verb (SV)** vs. **Verb-Subject (VS)** word orders—and how do **verb type** (*unergative* vs. *unaccusative*) and **pragmatic condition** (*wide focus*, *subject-narrow focus*, *subject-given*) shape those judgments? Using a controlled, online experiment, I test links between **argument structure** and **information structure** in four Latin American dialects.

**At a glance**

| | |
|---|---|---|
| **Design** | Online acceptability-judgment task (Likert 1–5), *2×3* (Verb Type × Pragmatic Condition) |
| **Survey Hosting Platform** | Qualtrics | {{< button url="#" size="sm" icon="custom/xm" style="outline" >}}Qualtrics{{< /button >}} |
| **Recruitment** | Prolific | {{< button url="#" size="sm" icon="custom/prolific" style="outline" >}}Prolific{{< /button >}} |
| **Participants** | N = 69 (Chile, Cuba, Mexico, Puerto Rico) → 1,656 ratings (SV/VS) |
| **Methods** | Mixed-effects modeling in R | {{< button url="#" size="sm" icon="devicon/rstudio" style="outline" >}}RStudio{{< /button >}} |


**Key findings**
- **SV** preferred overall; **VS** favored with unaccusatives.
- **Verb type** and **pragmatic condition** jointly predict acceptability.
- **Region** not predictive in these data.
- Supports a link between **argument structure** & **information structure** (Unaccusative Hypothesis).
