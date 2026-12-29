---
title: 'Investigación'
date: 
type: landing

sections:
  - block: page-header
    content:
      title: Investigación
      subtitle: 
    design:
      background:
        color: '#677E76'
        text_color: '#F2F2F2'
      spacing:
        padding: ["1rem", "0", "1rem", "0"]
  - block: page-intro
    id: intro
    content:
      text: |-
        Estudio cómo habla la gente en realidad: cómo las personas bilingües mezclan y adaptan sus lenguas, qué rasgos del acento notan quienes escuchan y por qué importan en la conversación sonidos tan pequeños como «eh». A lo largo de estos proyectos he creado conjuntos de datos, redactado pautas de etiquetado y realizado el análisis. Este trabajo es útil para equipos que desarrollan IA de voz y habla, productos multilingües e investigación de usuarios.
      links_label: Secciones
      links: # target = the id of a section below
        - name: Proyectos
          target: portfolio
        - name: Publicaciones Destacadas
          target: papers
        - name: Publicaciones Recientes
          target: recent-publications
        - name: Presentaciones
          target: presentations
        - name: Laboratorios
          target: labs
    design:
      spacing:
        padding: ["2rem", "0", "0", "0"]
  - block: portfolio
    id: portfolio
    content:
      title: "Proyectos"
      count: 4
      filters:
        folders:
          - projects
      buttons:
        - name: Todos
          tag: '*'
        - name: Covariación
          tag: Covariation
        - name: Morfosintaxis
          tag: Morphosyntax
        - name: Fonética
          tag: Phonetics
      default_button_index: 0
    design:
      columns: 2
      fallback_icon: code-bracket
      spacing:
        padding: ["0", "0", "0", "0"]
  - block: collection
    id: papers
    content:
      title: Publicaciones Destacadas
      filters:
        folders:
          - publications
        featured_only: true
    design:
      spacing:
        padding: ["0", "0", "0", "0"]
      view: article-grid
      columns: 2
      show_read_time: false
  - block: collection
    id: recent-publications
    content:
      title: Publicaciones Recientes
      archive:
        text: "Ver Todas las Publicaciones"
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
      css_class: "tight-publications-section"
      spacing:
        padding: ["1rem", "0", "0", "0"]
  - block: collection
    id: presentations
    content:
      title: Presentaciones Seleccionadas
      archive:
        text: "Ver Todas las Presentaciones"
      text: ''
      filters:
        folders:
          - presentations
        exclude_featured: false
      count: 4
    design:
      view: citation
      css_class: "tight-publications-section"
      spacing:
        padding: ["1rem", "0", "0", "0"]
  - block: collection
    id: labs
    content:
      title: Laboratorios
      text:
      filters:
        folders:
          - labs
    design:
      spacing:
        padding: ["1rem", "0", "0", "0"]
      view: article-grid
      columns: 2
      show_date: false
      show_read_time: false
      show_read_more: false
---
