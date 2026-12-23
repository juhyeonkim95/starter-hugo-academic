---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

gallery_item:
  - album: render
    image: Island.png
    caption: 'Island: undergraduate game development club project.'
  - album: render
    image: 2022fall_rendering_competition.png
    caption: 'Rendering course competition entry, Fall 2022.'

sections:
  - block: about.avatar
    id: about
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      # Override your bio text from `authors/admin/_index.md`?
      text:
    design:
      columns: '2'
  - block: markdown
    id: news
    content:
      title: News
      subtitle: ''
      text: |-
        * 2026.11. I released [FalcorComp](https://falcorcomp.readthedocs.io/en/latest/), a real-time path tracer for cameras used in computational imaging!
        * 2026.08. Two papers were accepted to SIGGRAPH Asia ([1](/publication/2026antithetic/), [2](/publication/2026sdrtof/))!
        * 2026.06. Two papers were accepted to EGSR ([1](/publication/2026eventsvgf/), [2](/publication/2026lcs/))!
        * 2026.05. I will join Aurora Innovation for a summer internship in Mountain View, CA!
        * 2026.05. One [paper](/publication/2026tofrestir/) was accepted to SIGGRAPH!
        * 2025.06. I received [Neukom Research Prize](https://neukom.dartmouth.edu/research/neukom-research-prizes/2025-research-prize-winners) (2nd prize)
        * 2025.06. Our [paper](/publication/2025ohd/) received [SIGGRAPH 🏆Honorable mention](https://blog.siggraph.org/2025/06/siggraph-2025-technical-papers-awards-best-papers-honorable-mentions-and-test-of-time.html/)!
        * 2025.05. One EGSR [paper](/publication/2025wave/) accepted!
        * 2025.05. One SIGGRAPH [paper](/publication/2025ohd/) accepted!
        * 2024.06. I will be working at Intel for summer internship!
        * 2024.05. One ICCP [paper](/publication/2024tas/) accepted!
        * 2023.11. One SIGGRAPH Asia [paper](/publication/) accepted!
        * 2023.05. One SIGGRAPH paper accepted!
    design:
      columns: '2'
      scroll_height: 'min(12rem, 36vh)'
  - block: collection
    id: featured
    content:
      title: Featured Publications
      count: 0 # Show all featured papers; use a positive number to limit the list.
      sort_by: Date
      sort_ascending: false
      filters:
        folders:
          - publication
        featured_only: true
    design:
      columns: '2'
      view: cardgif
  - block: collection
    content:
      title: Publications
      filters:
        folders:
          - publication
        exclude_featured: true
    design:
      columns: '2'
      view: cardgif
  - block: markdown
    id: software
    content:
      title: Software
      subtitle: ''
      logo: falcorcomp-logo.png
      logo_alt: FalcorComp logo
      logo_url: https://falcorcomp.readthedocs.io/en/latest/
      text: |-
        ### FalcorComp

        A real-time path tracer for cameras used in computational imaging, built on NVIDIA Falcor. It supports time-of-flight, structured-light, Doppler, and event camera simulation.

        [Documentation](https://falcorcomp.readthedocs.io/en/latest/) · [GitHub](https://github.com/juhyeonkim95/FalcorComp)
    design:
      columns: '2'
  - block: markdown
    id: talks
    content:
      title: Invited Talks
      subtitle: ''
      text: |-
        * **Monte Carlo Rendering Algorithms for Simulating Computational Cameras** — December 18, 2026. Juhyeon Kim — POSTECH — Pohang, South Korea.
        * **SIGGRAPH Asia Invited Session** — December 8, 2026. Juhyeon Kim — [CAD/Graphics 2026](https://www.asiagraphics.org/CADGraphics2026) — Seoul, South Korea.
        * **Monte Carlo Rendering Algorithms for Simulating Computational Cameras** — November 19, 2026. Juhyeon Kim — [Carnegie Mellon Graphics Seminar](https://graphics.cs.cmu.edu/seminar/) — Pittsburgh, PA.
    design:
      columns: '2'
  - block: markdown
    id: service
    content:
      title: Professional Service
      subtitle: Reviewer
      text: |-
        Conferences
        : **SIGGRAPH** (2025, 2026) · **SIGGRAPH Asia** (2026)

        Journals
        : **TVCG** · **TOG** · **TCI**
    design:
      columns: '2'
      spacing:
        padding: ['64px', '0', '64px', '0']
  - block: experience
    content:
      title: Education
      # Date format for experience
      #   Refer to https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: PhD in Computer Science
          company: Dartmouth College
          company_url: ''
          company_logo: dart
          location: Hanover, New Hampshire
          date_start: '2022-09-01'
          date_end: ''
          # description: Major in Electrical and Computer Engineering
        - title: MSc in Electrical and Computer Engineering
          company: Seoul National University
          company_url: ''
          company_logo: snu
          location: Seoul
          date_start: '2019-09-01'
          date_end: '2022-02-28'
          description: |2-
              * Thesis: Fast and Lightweight Path Guiding Algorithm on GPU
        - title: BSc in College of Liberal Arts
          company: Seoul National University
          company_url: ''
          company_logo: snu
          location: Seoul
          date_start: '2014-03-01'
          date_end: '2019-08-31'
          description: |2-
            * Major: Electrical and Computer Engineering
            * Thesis: Efficient Taxi Dispatch Strategy Using Deep Reinforcement Learning
    design:
      columns: '2'
  - block: experience
    content:
      title: Experience
      # Date format for experience
      #   Refer to https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Summer Intern
          company: Aurora Innovation
          company_url: ''
          company_logo: aurora
          location: Mountain View, California
          date_start: '2026-06-22'
          date_end: '2026-09-11'
          description: Conducted research and development on lidar volume scattering.
        - title: Summer Intern
          company: Intel
          company_url: ''
          company_logo: intel
          location: Bellevue, Washington
          date_start: '2024-06-10'
          date_end: '2024-09-10'
          description: Worked on low-count adaptive sampling.
        - title: Summer Intern
          company: Pearl Abyss
          company_url: ''
          company_logo: pearlabyss
          location: Gwacheon, South Korea
          date_start: '2022-06-01'
          date_end: '2022-08-01'
          description: Worked on building a [real-time path tracer](https://github.com/juhyeonkim95/DXRPathTracer).
        - title: Undergraduate Intern
          company: Kakao Mobility
          company_url: ''
          company_logo: kakaomobility
          location: Pangyo, South Korea
          date_start: '2018-12-01'
          date_end: '2019-03-01'
          description: Worked on a [taxi dispatch strategy using reinforcement learning](/publication/2021taxi/).
    design:
      columns: '2'
  - block: markdown
    content:
      title: Gallery
      subtitle: ''
      text: |-
        {{< gallery album="render" show_captions="true" >}}
    design:
      columns: '1'
  - block: markdown
    id: contact
    content:
      title: Contact
      text: |-
        Feel free to get in touch about research, collaborations, or opportunities in rendering.

        **Email:** [juhyeon.kim.gr@dartmouth.edu](mailto:juhyeon.kim.gr@dartmouth.edu)
    design:
      columns: '2'

---
