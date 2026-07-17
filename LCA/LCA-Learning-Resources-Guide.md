# Free Self-Study Resources for Life Cycle Assessment (LCA)

A structured, link-heavy map of the open-access LCA ecosystem — standards, textbooks, courses, software, databases, and tutorials — organized so you can start from first principles and work up to advanced, code-based modeling.

> 💡 **Big picture:** LCA used to be gated by expensive software and licensed databases. That barrier is basically gone. Between ISO-aligned handbooks, free textbooks, MOOCs, open-source tools (like Brightway and openLCA) and harmonized free databases (Idemat, BAFU, Agribalyse…), a self-learner can reach professional competency at zero cost.

## Table of Contents

1. [What Is LCA?](#1-what-is-lca-30-second-primer)
2. [Foundations: Standards & International Guidelines](#2-foundations-standards--international-guidelines)
3. [Textbooks & Methodological Foundations](#3-textbooks--methodological-foundations)
4. [MOOCs & Video Courses](#4-moocs--video-courses)
5. [Early-Stage Web Calculators & Screening Tools](#5-early-stage-web-calculators--screening-tools)
6. [Open-Source LCA Software (Focus on Brightway)](#6-open-source-lca-software-focus-on-brightway)
7. [Free Life Cycle Inventory (LCI) Databases](#7-free-life-cycle-inventory-lci-databases)
8. [Hands-On Tutorials & Notebooks](#8-hands-on-tutorials--notebooks)
9. [Suggested Learning Pathway](#9-suggested-learning-pathway)
10. [Example Studies & Real-World Applications](#10-example-studies--real-world-applications)
11. 🇪🇸 [Recursos de Autoestudio en Español](#11-recursos-de-autoestudio-en-español-spanish-resources)

---

## 1. What Is LCA?

Life Cycle Assessment quantifies the environmental impacts of a product, process, or service across its entire life — from raw-material extraction ("cradle") through manufacturing, distribution, use, and disposal ("grave"). A core goal is avoiding **"burden shifting"**: solving a problem at one life-cycle stage while creating a worse one elsewhere.

* [Sustainable innovations in enterprises: LCA — OpenLearn](https://www.open.edu/openlearn/money-business/sustainable-innovations-enterprises/content-section-3.2.1) — gentle, non-technical starting point.
* [How to Know If and When It's Time to Commission an LCA — ICCA](https://icca-chem.org/wp-content/uploads/2020/05/How-to-Know-If-and-When-Its-Time-to-Commission-a-Life-Cycle-Assessment.pdf) — practical framing of when LCA is the right tool.

---

## 2. Foundations: Standards & International Guidelines

### 2.1 ISO 14040 / 14044

The ISO 14000 family governs LCA methodology. The standards define **four mandatory, iterative phases**:

1. **Goal & Scope Definition** — functional unit, system boundaries, data granularity, assumptions.
2. **Life Cycle Inventory (LCI) Analysis** — quantifying inputs/outputs across the system boundary.
3. **Life Cycle Impact Assessment (LCIA)** — translating raw inventory data into impact categories via classification and characterization.
4. **Interpretation** — checking completeness, sensitivity, and consistency.

* [Free lecture notes explaining the ISO framework — Özgür Zeydan](https://ozgurzeydan.com.tr/env470/Life-Cycle-Assessment.pdf)
* [JRC Guide for Interpreting LCA Results](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC104415/lb-na-28266-en-n.pdf)

### 2.2 European Commission — ILCD Handbook

Published by the JRC's [European Platform on Life Cycle Assessment (EPLCA)](https://eplca.jrc.ec.europa.eu/), the ILCD Handbook is a detailed "cook-book" reference for intermediate/experienced practitioners.

| Document | Focus | Link |
| --- | --- | --- |
| General Guide for LCA | Provisions & action steps for ILCD-compliant studies | [PDF](https://eplca.jrc.ec.europa.eu/uploads/ILCD-Handbook-General-guide-for-LCA-PROVISIONS-12March2010-ISBN-a-clean-v1.0-EN.pdf) |
| Recommendations for LCIA | Models & characterization factors (climate change, ecotoxicity, land use, etc.) | [PDF](https://eplca.jrc.ec.europa.eu/uploads/ILCD-Handbook-Recommendations-for-Life-Cycle-Impact-Assessment-in-the-European-context.pdf) |

### 2.3 UNEP/SETAC Life Cycle Initiative Guidelines

Extends LCA beyond pure environmental metrics to include social/socio-economic impacts across stakeholder groups.

* [2020 Guidelines for Social Life Cycle Assessment (S-LCA)](https://www.lifecycleinitiative.org/wp-content/uploads/2021/01/Guidelines-for-Social-Life-Cycle-Assessment-of-Products-and-Organizations-2020-22.1.21sml.pdf)

---

## 3. Textbooks & Methodological Foundations

| Textbook | Authors | Core Focus | Link |
| --- | --- | --- | --- |
| *The Computational Structure of Life Cycle Assessment* | Reinout Heijungs and Sangwon Suh | The definitive guide to the matrix-based mathematics of LCA. This is the theoretical engine and foundational math that frameworks like Brightway are built upon. | [Link](https://link.springer.com/content/pdf/10.1007/978-94-015-9900-9.pdf) |
| *LCA: Quantitative Approaches for Decisions That Matter* | H.S. Matthews, C.T. Hendrickson, D.H. Matthews | Process-based LCA, Economic Input-Output LCA (EIO-LCA), hybrid methods. | [lcatextbook.com](https://lcatextbook.com/) |
| *Environmental Life Cycle Assessment* | Olivier Jolliet, Myriam Saadé-Sbeih, et al. | Goal/scope, LCIA, interpretation; case studies. | [Direct PDF (OAPEN)](https://library.oapen.org/bitstream/handle/20.500.12657/43927/1/external_content.pdf) |

---

## 4. MOOCs & Video Courses

| Course | Provider | Best For | Link |
| --- | --- | --- | --- |
| Life Cycle Assessment | Coursera / Univ. of Michigan | Intermediate practitioners; hands-on LCI/LCIA exercises. | [Coursera](https://www.coursera.org/learn/life-cycle-assessment) |
| Life Cycle Thinking | UNEP Life Cycle Initiative | Policymakers & business leaders; strategic application. | [E-learning modules](https://www.lifecycleinitiative.org/activities/e-learning-modules/) |

---

## 5. Early-Stage Web Calculators & Screening Tools

Lightweight tools for the **"ecodesign paradox"**: making decisions when you have the greatest opportunity for improvement but the least available data.

| Tool | Interface | Best For | Link |
| --- | --- | --- | --- |
| FOOTPRINTCALC | Excel | Fast hotspot analysis, Scope 3 carbon accounting. | [footprintcalc.org](https://footprintcalc.org/) |
| Idemat / Ecolizer | Web App / Excel | Material selection during fuzzy front-end design, single-score eco-indicators. | [idematapp.com](https://idematapp.com/) |
| EC3 | Web App / BIM | Comparing embodied carbon (A1–A3) of construction materials. | [buildingtransparency.org/tools/ec3](https://www.buildingtransparency.org/tools/ec3/) |
| EcoLogits | Web App / API | Estimating the footprint of generative-AI inference. | [ecologits.ai](http://ecologits.ai/) |

---

## 6. Open-Source LCA Software (Focus on Brightway)

### 6.1 Brightway — The Standard for Advanced LCA

[Brightway](https://brightway.dev/) (and its latest iteration, Brightway 2.5) is a powerful, open-source LCA framework written in Python. It is designed for practitioners, researchers, and data scientists who need to go beyond the limitations of traditional GUI tools.

Brightway operates directly on the matrix-based LCA formula formulated by Heijungs and Suh:

`h = C · B · A⁻¹ · f`

Because it leverages NumPy/SciPy for high-speed matrix operations, Brightway handles tasks that crash standard software: parameterized foregrounds, millions of Monte Carlo iterations, regionalized LCA, prospective scenario modeling, and integration with optimization solvers.

* **Start Here (Brightway 2.5 Intro):** [Introduction to BW25](https://learn.brightway.dev/en/latest/content/chapters/BW25/BW25_introduction.html)
* **Official Learning Hub:** [Brightway Materials & Auxiliaries](https://learn.brightway.dev/en/latest/content/auxiliary/materials.html)
* **GUI Alternative:** If you want the power of Brightway but still need a visual interface, use the [Activity Browser](https://github.com/LCA-ActivityBrowser/activity-browser).

### 6.2 The Advanced Brightway Ecosystem

The true power of Brightway is the ecosystem of cutting-edge Python packages built on top of it for specific advanced research tasks:

* **PULPO:** Optimization of parameterized LCA models and superstructures. [github.com/flechtenberg/pulpo](https://github.com/flechtenberg/pulpo)
* **Premise:** Systematic modification of background databases (like ecoinvent) to create prospective, future energy scenarios (e.g., SSP/IAM integration). [github.com/romainsacchi/premise](https://github.com/romainsacchi/premise)
* **lca-algebraic:** Fast, parameterized, symbolic LCA modeling inside Brightway, highly useful for complex energy/product systems. [github.com/oie-mines-paristech/lca_algebraic](https://github.com/oie-mines-paristech/lca_algebraic)
* **Regioinvent:** Tools for regionalized life cycle assessment and spatial LCA mapping. [github.com/CIRAIG/Regioinvent](https://github.com/CIRAIG/Regioinvent)
* **bw-timex:** Time-explicit life cycle assessment, tracking impacts over temporal distributions instead of static snapshots. [docs.brightway.dev/projects/bw-timex/en/latest/](https://docs.brightway.dev/projects/bw-timex/en/latest/)

### 6.3 openLCA (GUI alternative)

[openLCA.org](https://www.openlca.org/) is a widely used free, open-source desktop GUI software. It is a solid starting point for standard industry LCAs, basic EPD generation, and users who rely on visual drag-and-drop interfaces over code.

---

## 7. Free Life Cycle Inventory (LCI) Databases

### 7.1 openLCA Nexus — the harmonized hub

[nexus.openlca.org](https://nexus.openlca.org/about) mildly harmonizes disparate free datasets so you can mix them in standard models.

| Database | Coverage | Notes |
| --- | --- | --- |
| LCA Commons | US datasets (agriculture, energy) | Developed by USDA, NREL |
| Agribalyse 3.2 | French agricultural/food production | Free of proprietary dependencies |
| BAFU | Swiss LCI (construction, mobility) | Open Government Data |

### 7.2 Idemat Database

Curated by TU Delft for manufacturing/building industries, optimized for the Eco-costs single-indicator method.

* [idematapp.com](https://idematapp.com/)

### 7.3 Awesome-LCA — the master index

[github.com/alpby/awesome-lca](https://github.com/alpby/awesome-lca) is a continuously updated GitHub index of LCA data sources worldwide. **Bookmark this one first** — it's the fastest way to find a sector-specific free dataset.

---

## 8. Hands-On Tutorials & Notebooks

* [Paris Mines LCA School 2026 — Brightway Foundations (HIGHLY RECOMMENDED)](https://github.com/romainsacchi/paris-mines-lca-school-2026/tree/master/tutorials)
* **[Brightway Documentation Learning Materials](https://learn.brightway.dev/en/latest/content/auxiliary/materials.html)** — The best, most up-to-date starting point for learning Brightway interactively.
* **[From the Ground Up](https://github.com/brightway-lca/from-the-ground-up)** — Explains *why* Brightway works the way it does conceptually.
* [Brightway2_Intro / BW2_tutorial.ipynb](https://github.com/maximikos/Brightway2_Intro/blob/master/BW2_tutorial.ipynb) — Contrasts manual NumPy matrix calculations with Brightway's automated architecture.


---

## 9. Suggested Learning Pathway

1. **Theoretical foundation:** Read through the [CMU textbook](https://lcatextbook.com/) to grasp the basics, and study Heijungs & Suh (*The Computational Structure of Life Cycle Assessment*) to understand the matrix math.
2. **LCA (Python/Brightway track):** Install Python, read through the [Brightway 2.5 Introduction](https://learn.brightway.dev/en/latest/content/chapters/BW25/BW25_introduction.html), and work through the [interactive Jupyter notebooks](https://learn.brightway.dev/en/latest/content/auxiliary/materials.html).
3. **Cutting-Edge Research:** Once comfortable with Brightway, scale up your models using `PULPO` for optimization, `Premise` for prospective climate scenarios, or `bw-timex` for time-explicit dynamic modeling.

Here is a new section you can append to your markdown document (e.g., as **Section 10**). It integrates the industrial process example, the PhD thesis you provided, and three highly relevant, open-access case studies from *The International Journal of Life Cycle Assessment* (IJLCA).

---

## 10. Example Studies & Real-World Applications

When learning LCA, stepping away from the methodology handbooks and reading how it is applied to real-world problems is often the fastest way to understand it.

### Industrial & Chemical Processes

* **[Life cycle assessment of paper mill wastewater: a case study in Viet Nam (2022)](https://iwaponline.com/wst/article/85/5/1522/86899/Life-cycle-assessment-of-paper-mill-wastewater-a)**
* **What it is:** An evaluation of a wastewater treatment plant for a paper factory, quantifying the footprint of the electricity and chemicals required to clean the water.
* **Why read it:** It is a classic "hotspot analysis". It clearly shows how engineers use LCA to identify the most damaging parts of an industrial process so they know exactly what variables to optimize.


* **[Life Cycle Assessment as a Tool for Green Chemistry (Thesis, Ivan Muñoz Ortiz, 2006)](https://www.psa.es/es/unidades/tsa/docs/Tesis_Ivan_Munoz.pdf)**
* **What it is:** A foundational PhD thesis applying LCA to advanced, solar-driven oxidation processes (like heterogeneous photocatalysis and photo-Fenton) for wastewater treatment at the Plataforma Solar de Almería.
* **Why read it:** It perfectly bridges the gap between lab-scale "Green Chemistry" and full-scale environmental engineering, demonstrating how to measure the actual environmental "greenness" of novel chemical processes rather than just assuming they are eco-friendly.


---

## 11. 🇪🇸 Recursos de Autoestudio en Español (Spanish Resources)


> ⚠️ **Aviso importante:** la gran mayoría del material técnico avanzado de ACV —incluyendo las bases de datos de inventario (LCI) como ecoinvent, la documentación de software como Brightway, y la literatura científica— está únicamente en inglés. Para avanzar más allá de los fundamentos, tarde o temprano necesitarás manejarte en inglés. Consulta la [Sección 6 (Brightway)](#6-open-source-lca-software-focus-on-brightway) y la [Sección 8 (Tutoriales y Notebooks)](#8-hands-on-tutorials--notebooks) para los materiales de aprendizaje de Brightway, que son la referencia principal para quien quiera avanzar hacia el modelado de ACV basado en código.

### 11.1 Manuales y Guías Metodológicas (Handbooks & Guides)

| Documento | Enfoque | Enlace |
| --- | --- | --- |
| **Guías de Análisis de Ciclo de Vida (Ihobe)** | Publicadas por la agencia medioambiental del Gobierno Vasco, estas guías explican con claridad las 4 fases de la norma ISO y ofrecen metodologías prácticas para calcular huellas ambientales y realizar análisis de puntos críticos (hotspots). | [PDF (Ihobe)](https://www.ihobe.eus/sites/default/files/2025-04/03%20An%C3%A1lisis%20ciclo.pdf) |

