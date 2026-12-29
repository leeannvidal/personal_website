---
title: "Word Order & Information Structure in Latin American Spanish"
reading_time: false
show_date: false

summary: "Cómo el tipo de verbo y el contexto pragmático condicionan la aceptabilidad del orden sujeto-verbo en diferentes dialectos del español latinoamericano."

tags:
  - Sociolinguistics
  - Morphosyntax
  - Information Structure
  - Latin American Spanish
  - Spanish
  - Covariation

tech_stack:
  - Prolific
  - Qualtrics
  - R

links:
  - name: "Artículo — PLSA (2023)"
    icon: 📄
    url: /es/publications/2023_vidal-covas_conference-paper/
  - name: "Materiales para replicación"
    icon: 📂
    url: "https://leeannvidal.github.io/documents/Portfolio/Vidal-Covas_Quantitative_Research_Spanish_Word_Order.pdf"

featured: true
status: "Publicado"
draft: false

# Wording for the project card only (this page keeps its own title and text)
card:
  title: "¿Suena bien este orden de palabras? Un experimento en línea en América Latina"
  summary: "Diseñé y llevé a cabo una encuesta en línea en la que hablantes del Caribe, Chile y México valoraron oraciones. El significado del verbo y el contexto determinaron en conjunto qué orden de palabras preferían."
  applications:
    - "Investigación de UX y de producto: diseñar un estudio de preferencias en línea, reclutar participantes y analizar los resultados"
    - "Localización y calidad de contenido: comprobar si lo que suena natural varía según el país"
    - "Evaluación de modelos: tareas de valoración humana como las que se usan para juzgar resultados de IA"
  skills:
    - "Diseño experimental"
    - "Reclutamiento de participantes"
    - "Análisis de encuestas"
---

¿Cómo juzgan los hablantes de español los órdenes **Sujeto-Verbo (SV)** frente a **Verbo-Sujeto (VS)**, y cómo el **tipo de verbo** (*inergativo* vs. *inacusativo*) y la **condición pragmática** (*foco amplio*, *foco estrecho sobre el sujeto*, *sujeto dado*) moldean esos juicios? A través de un experimento controlado en línea, pongo a prueba los vínculos entre la **estructura argumental** y la **estructura informativa** en cuatro dialectos latinoamericanos.

**En resumen**

| | |
|---|---|---|
| **Diseño** | Tarea de juicios de aceptabilidad en línea (Likert 1–5), diseño *2×3* (Tipo de Verbo × Condición Pragmática) |
| **Plataforma** | Qualtrics | {{< button url="#" size="sm" icon="custom/xm" style="outline" >}}Qualtrics{{< /button >}} |
| **Reclutamiento** | Prolific | {{< button url="#" size="sm" icon="custom/prolific" style="outline" >}}Prolific{{< /button >}} |
| **Participantes** | N = 69 (Chile, Cuba, México, Puerto Rico) → 1,656 valoraciones (SV/VS) |
| **Métodos** | Modelos de efectos mixtos en R | {{< button url="#" size="sm" icon="devicon/rstudio" style="outline" >}}RStudio{{< /button >}} |

**Hallazgos clave**
- **SV** preferido en general; **VS** favorecido con verbos inacusativos.
- El **tipo de verbo** y la **condición pragmática** predicen conjuntamente la aceptabilidad.
- La **región** no es predictiva en estos datos.
- Apoya un vínculo entre la **estructura argumental** y la **estructura informativa** (Hipótesis Inacusativa).
