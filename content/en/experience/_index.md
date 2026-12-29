---
title: 'Experience'
date: 2026-04-21
type: landing
design:
#
# Page sections
sections:
  - block: dev-hero
    content:
      username: me
      # name_prefix: Dr.
      # show_status: true #add emoji
      # typewriter: ## for the message under the name
      #   enable: true
      #   prefix: "I build"
      #   strings:
      #     - "full-stack web apps"
      #     - "scalable APIs"
      #     - "beautiful UIs"
      #     - "open source tools"
      #   type_speed: 70
      #   delete_speed: 40
      #   pause_time: 2500
      # greeting: "Hello, I'm"
      cta_buttons:
        - text: View Academic CV
          url: "https://leeannvidal.github.io/documents/CV_Resume/Vidal_Covas_CV.pdf"
        - text: View Résumé
          url: "https://leeannvidal.github.io/documents/CV_Resume/Vidal_Covas_Resume.pdf"
    design:
      style: split
      # animations: true
      avatar_shape: rounded
      spacing:
        padding: ["0", "0", "0", "0"]
      css_class: "no-hero-gap" # FIGURE THIS OUT NEXT
  # - block: markdown
  #   content:
  #     title: "Experience"
  #     text: | 
  #       Scroll through to view my experience or click on the buttons above for PDF versions of my CV and Resume.
  - block: resume-experience
    content:
      username: me
    design:
      spacing:
        padding: ["0", "0", "0", "0"]
      # Hugo date format
      date_format: 'January 20 06'
      # Education or Experience section first?
      is_education_first: yes
  - block: resume-skills
    content:
      title: Technical Toolkit
      username: me
    design:
      spacing:
        padding: ["3rem", "0", "0", "0"]
      columns: 3
  - block: resume-skills
    content:
      title: Research & Professional Skills
      username: me2
    design:
      spacing:
        padding: ["1rem", "0", "0", "0"]
      columns: 3
  - block: resume-languages
    content:
      title: Languages
      username: me
    design:
      spacing:
        padding: ["1rem", "0", "0", "0"]
  - block: resume-awards
    content:
      title: Awards
      username: me
    design:
      spacing:
        padding: ["3rem", "0", "0", "0"]
---
