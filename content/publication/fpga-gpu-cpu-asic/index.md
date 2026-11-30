---
title: 'Evaluating Computing Platforms for Sustainability: A Comparative Analysis of FPGAs against ASICs, GPUs, and CPUs'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - admin
  - Aman Arora
  - Vidya A. Chhabria

date: '2026-04-01T00:00:00Z'
doi: ''

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['article'] #Arxiv

# Publication name and optional abbreviated publication name.
publication: In *arXiv preprint arXiv:2604.20638*
publication_short: In *arXiv*

abstract: "Climate change concerns emphasize the need for sustainable computing. Modeling the carbon footprint (CFP), including operational and embodied CFP from semiconductor use, manufacture and design, is essential. Field programmable gate arrays (FPGAs) stand out as promising platforms due to their reconfigurability across various applications, enabling the amortization of embodied CFP across multiple applications. This paper introduces GreenFPGA, a tool estimating the total CFP of FPGAs over their lifespan, considering uncertainties in CFP modeling. It accounts for CFP during design, manufacturing, reconfigurability (reuse), operation, disposal, testing, and recycling. GreenFPGA identifies deployment regimes in which FPGAs can be more sustainable than ASICs, GPUs, and CPUs under the modeled iso-performance assumptions. Experimental results highlight the importance of analyzing applications across different computing platforms to assess their CFP while varying parameters such as application type, lifetime, usage time, and volume impact their total CFP. Across the evaluated pairwise iso-performance case studies with ASICs, GPUs, and CPUs, FPGAs can be more sustainable under specific deployment regimes involving frequently changing, diverse workloads and low-volume applications."

# Summary. An optional shortened abstract.
summary: Extends GreenFPGA with uncertainty-aware lifecycle carbon modeling (design, manufacturing, reuse, operation, testing, disposal, and recycling) to compare FPGAs against ASICs, GPUs, and CPUs under iso-performance assumptions and identify deployment regimes where FPGAs achieve lower carbon footprint.

tags: []

# Display this page in the Featured widget?
featured: true

url_pdf: 'https://arxiv.org/pdf/2604.20638'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: 'Evaluating Computing Platforms for Sustainability'
  focal_point: ''
  preview_only: false
---
