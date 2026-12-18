---
title: "Mattis thor Straten"
description: "PhD Student in Computer Science at Kiel University"
layout: default
---

<style>
  .page-header {
    padding: 2.5rem 1rem;
  }
  .page-header .project-tagline {
    margin-bottom: 0;
    opacity: 1;
  }
  .profile-intro {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(8rem, 11rem);
    gap: 1.75rem;
    align-items: start;
  }

  .profile-intro img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0.5rem;
  }

  .profile-links,
  .section-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem 1rem;
  }

  .section-links {
    margin: 1.25rem 0 2rem;
    padding: 0.75rem 0;
    border-top: 1px solid #e0e6ea;
    border-bottom: 1px solid #e0e6ea;
  }

  @media (max-width: 42em) {
    .page-header {
      padding: 1.5rem 1rem;
    }

    .profile-intro {
      grid-template-columns: minmax(0, 1fr);
      gap: 1rem;
    }
    
    .profile-intro img {
      max-width: 8rem;
    }
  }
</style>

<div class="profile-intro">
  <div>
    <p>I develop scalable methods for analysing heterogeneous networks and knowledge graphs, with a particular focus on spatial data. My research spans similarity search that combines geographic proximity with semantic relationships, the use of knowledge graphs to bring additional context to predictive models, and efficient algorithms for counting typed subgraphs. I also integrate data from diverse sources to apply these methods to real-world problems.</p>
    <p>I am part of the <a href="https://www.ai.informatik.uni-kiel.de/">Archeoinformatics – Data Science</a> group at Kiel University. In Task Area 3 (Analytics and Experiments) of <a href="https://www.nfdi4objects.net/">NFDI4Objects</a>, I work on integrating and analysing archaeological and cultural heritage data.</p>
    <div class="profile-links">
      <a href="mailto:mts@cs.uni-kiel.de">Email</a> · 
      <a href="https://scholar.google.com/citations?user=8UY7TpkAAAAJ">Google Scholar</a> · 
      <a href="https://github.com/Mattists">GitHub</a> · 
      <a href="https://www.linkedin.com/in/mattis-thor-straten-517467211/">LinkedIn</a>
    </div>
  </div>
  <img src="{{ '/images/profil.jpg' | relative_url }}" alt="Mattis thor Straten">
</div>
<nav class="section-links" aria-label="Page sections"> Jump to: 
  <a href="#research">Research</a> · 
  <a href="#publications">Publications</a> · 
  <a href="#teaching">Teaching</a> · 
  <a href="#academic-service">Academic Service</a> · 
  <a href="#education">Education</a>
</nav>



## Selected Research
{: #research}

### Spatial Similarity Search

We extend PathSim to compare entities based on both geographic proximity and semantic relationships in heterogeneous networks.  
[Paper](https://doi.org/10.1145/3849732.3857327) · [Code](https://github.com/Mattists/Co-Location-Similarity-Search-with-Semantic-Constraints)

### CaTSCAN

We develop algorithms for exactly counting small, typed subgraphs in heterogeneous networks.  
[Paper](https://doi.org/10.1007/978-3-032-37657-2_31) · [Code](https://github.com/c-beth/CaTSCAN)

### General Semantic Knowledge Infusion for Spatio-Temporal Traffic Forecasting

We use Wikidata to capture context around traffic sensors, such as nearby points of interest, and incorporate it into graph neural networks for traffic forecasting.  
[Paper](https://doi.org/10.1109/MDM71479.2026.00016) · [arXiv Preprint](https://doi.org/10.48550/arXiv.2608.17440)  · [Code](https://github.com/cau-kiel-ai/Semantic-Knowledge-Infusion-ST-Prediction)

## Publications

[Google Scholar](https://scholar.google.com/citations?user=8UY7TpkAAAAJ) · [ORCID](https://orcid.org/0009-0005-1140-3352) · [DBLP](https://dblp.org/pid/442/6126)

- [Co-Location Similarity Search with Semantic Constraints](https://doi.org/10.1145/3849732.3857327) ([Code](https://github.com/Mattists/Co-Location-Similarity-Search-with-Semantic-Constraints))  
  **M. thor Straten**, C. Beth, Y. Woelker, M. Renz · *GeoSearch 2026*
- [CaTSCAN: Calculating Typed Subgraph Counts Analytically for Networks](https://doi.org/10.1007/978-3-032-37657-2_31) ([Code](https://github.com/c-beth/CaTSCAN))  
  C. Beth, **M. thor Straten**, F. Rodriguez Rasmussen, M. M. Najafi, R. Cheng, M. Renz · *ECML PKDD 2026*
- [General Semantic Knowledge Infusion for Spatio-Temporal Traffic Forecasting](https://doi.org/10.1109/MDM71479.2026.00016) ([arXiv Preprint](https://doi.org/10.48550/arXiv.2608.17440)) ([Code](https://github.com/cau-kiel-ai/Semantic-Knowledge-Infusion-ST-Prediction))  
  **M. thor Straten**, Y. Woelker, S. Strohm, P. Mithare, R. Krestel, M. Renz · *IEEE MDM 2026*
- From Relations to Graphs: (Geo-)Spatial data in the Cultural Heritage Domain  
  F. Thiery, <strong>M. thor Straten</strong>, S. Strohm, M. Renz · *deRSE 2026* (in press)
- [Bridging Interdisciplinary Research Data Management and Data Science through Modular Research Processes](https://doi.org/10.24072/pcjournal.755)  
  S. Strohm, **M. thor Straten**, A. Göhring, H. Buenning, P. Kröger, O. Nakoinz, M. Renz, C. Rinne · *Peer Community Journal*, 2026
- [A Network View on the Big Exchange Project: Integrating and Analysing Heterogeneous Datasets](https://doi.org/10.5334/jcaa.262) ([Code](https://github.com/Mattists/SpatialPathSim4BigExchange))  
  **M. thor Straten**, S. Strohm, J. Hilpert, B. Serbe, T. Kerig, M. Renz · *Journal of Computer Applications in Archaeology*, 2026
- [Data-Driven Community Standards for Interdisciplinary Heterogeneous Information Networks](https://doi.org/10.11588/heibooks.1652.c23914) ([Ontology](https://github.com/archaeonatural-cloud/archaeonatural-ontology/tree/main))  
  **M. thor Straten**, S. Strohm, F. Thiery, M. Renz · *E-Science-Tage 2025: Research Data Management: Challenges in a Changing World*
- Lifting Heritage Data Integration to the Next Level with Heterogeneous Information Networks  
  **M. thor Straten**, S. Strohm, M. Renz · *CHNT 2024* (in press)

## Teaching
{: #teaching}

### Courses

- **Winter 2026/27**
  - **Bachelor's Seminar** - Data Science
  - **Master's Seminar** - Data Science
- Summer 2026
  - **Bachelor's Seminar** - Data Science
  - **Master's Seminar** - Data Science
- Winter 2025/26
  - **Bachelor's Seminar** - Data Science
  - **Master's Seminar** - Data Science
- Summer 2025
  - **Bachelor's Seminar** - Data Science
  - **Master's Project** - Data Science and Data Mining: *A Live Foosball Commentary System Using Computer Vision, Markov Models, and Large Language Models*

### Thesis Co-Supervision

- **Master's thesis** · Winter 2026/27: *Analysis of Habitat Drivers for Macrophytes in the Osterseen Lake District based on Hypothesis Testing in Spatial Knowledge Graphs*
- **Bachelor's thesis** · Winter 2026/27: *Typed Graphlet Counting in the NFDI4Objects Knowledge Graph*
- **Master's thesis** · Summer 2026: *Efficient Graphlet Counting in Heterogeneous Information Networks*
- **Bachelor's thesis** · Summer 2026: *Network Motif Discovery in Heterogeneous Information Networks*
- **Bachelor's thesis** · Summer 2026: *Bridging RDF-Based Knowledge Graphs and Heterogeneous Information Networks*
- **Master's thesis** · Winter 2025/26: *Integrating Grid-Based Proximity and Indexing for Spatially-Aware PathSim Queries*

## Academic Service

### Session Chair

- **[CHNT 2025](https://chnt.at/chnt30_archive/)** · [Research Data Management in an Agile, Semantically Interlinked, Data-Driven and AI-Biased World of Knowledge Hubs — A Re-Return for FAIR Reuse of Archive Data?](https://chnt.at/wp-content/uploads/2025/03/13.pdf)
- **[Kiel Conference 2025](https://www.kielconference.uni-kiel.de/wp-content/uploads/KC-Programm-A5-2025-web.pdf)** · [AI in Archaeology](https://www.researchgate.net/publication/382742601_Kiel_Conference_2025_-_Call_for_Papers_-_Session_8_AI_in_Archaeology)
- **[CHNT 2024](https://chnt.at/chnt29-2024/)** · [Research Data Management in Cultural Heritage goes Digital – New Technologies Along the Object Biography](https://zenodo.org/records/10992402)

### Reviewing

I assisted with reviews for SIGMOD (2027), MDM (2026), and EDBT (2026) under the supervision of Prof. Dr. Matthias Renz.

I also reviewed submissions for CAA (2026, 2027), Kiel Conference (2025), deRSE (2025, 2026), CHNT (2024, 2025), and the Hyper Articles en Ligne repository.

## Education

- **PhD in Computer Science** · Kiel University · March 2024 – present
- **M.Sc. in Computer Science** · Kiel University · April 2021 – February 2024  
  Grade 1.0 · Best Degree Computer Science Degree Summer 2023 – Winter 2023/24
- **B.Sc. in Computer Science** · Kiel University · October 2017–March 2021  
  Grade 1.4
