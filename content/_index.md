---
title: ''
summary: ''
date: 2026-12-17
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      # CV PDF를 static/uploads/cv.pdf 로 넣은 뒤 아래 주석을 해제하세요.
      # button:
      #   text: Download CV
      #   url: uploads/cv.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: false
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: markdown
    id: research
    content:
      title: 'Research'
      subtitle: ''
      text: |-
        **Gauge-invariant spin–orbit coupling under electromagnetic fields.**
        In real-time simulations driven by a vector potential, the spin–orbit interaction must be
        written in a form that remains consistent under gauge transformations. I study how the
        gauge-field contribution to SOC breaks symmetries of the driven system and how it controls
        the resulting spin dynamics.

        **Orbital and spin responses in altermagnets.**
        Using model Hamiltonians and real-time propagation, I investigate the light-induced
        inverse Faraday and Edelstein responses of *d*-wave altermagnets, with emphasis on the
        orbital channel and on symmetry-imposed selection rules.

        **Methods.** Plane-wave real-time TDDFT built on Quantum ESPRESSO; a real-time one-body
        reduced-density-matrix solver with Lindblad dissipation; and real-time time-dependent
        tight-binding — all parallelized with MPI/OpenMP for HPC clusters.
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: Publications
      text: ''
      filters:
        folders:
          - publications
    design:
      view: citation

# 아래 Talks / Journal Club 블록은 글이 생기면 주석을 해제하세요.
#   - block: collection
#     id: talks
#     content:
#       title: Talks
#       filters:
#         folders:
#           - events
#     design:
#       view: card

  - block: collection
    id: journal-club
    content:
      title: Journal Club
      subtitle: 'Paper recommendations and reading notes'
      count: 5
      filters:
        folders:
          - journal-club
        kinds:
          - section
        tag: roundup
      order: desc
    design:
      view: date-title-summary
---
