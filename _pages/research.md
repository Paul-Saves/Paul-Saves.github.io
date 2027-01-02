---
permalink: /research/
layout: page
title: Research
description: "Research agenda, projects (British Council, FRINDO-CLIMAI, ANR MIMICO, COLOSSUS, AGILE 4.0), awards, grants, outreach & media, and service of Dr. Paul Saves."
---


<div class="row fade-in">
  <div class="col-12">
    <section id="abstract" class="mb-5">
      <p class="text-justify lead">
        My research aims at developing a unified framework for the analysis and decision-oriented exploration of complex simulation models using <strong>Frugal and Explainable AI</strong>. I combine surrogate modeling, active learning, and interpretable machine learning to transform computationally expensive models into transparent tools for decision-making under environmental and climate uncertainty.
      </p>
      <p class="text-justify small text-secondary">
        Through an iterative <strong>co-design</strong> paradigm with domain experts, this framework provides actionable insights for two main classes of complex systems: sustainable transport design and agent-based simulations for socio-environmental risk assessment.
      </p>
    </section>

    <!-- Research Workflow (central figure) -->
    <section id="workflow" class="mb-5">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase border-bottom pb-2"><i class="fas fa-sitemap mr-2"></i> Research Workflow</h2>
      <figure class="mb-0 text-center">
        <a href="{{ '/assets/img/xai-surrogate-workflow.webp' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Open the workflow figure in full size">
          <img src="{{ '/assets/img/xai-surrogate-workflow.webp' | relative_url }}" width="1600" height="726" class="img-fluid rounded border bg-white p-2" style="height: auto;" alt="Cyclic workflow: a physical or scientific phenomenon is modeled, explored through a design of experiments and simulations, approximated by a surrogate model, and analyzed with explainability methods, yielding insights for physical understanding, decision making, trustworthiness, and design optimization.">
        </a>
        <figcaption class="small text-secondary mt-2">Workflow for interpretable surrogate modeling in complex system exploration. Figure from P. Saves et al., <a href="https://arxiv.org/abs/2510.16742" target="_blank" rel="noopener noreferrer" class="text-primary"><em>arXiv:2510.16742</em></a>.</figcaption>
      </figure>
    </section>

    <!-- Research Directions -->
    <section id="directions" class="mb-5">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase border-bottom pb-2"><i class="fas fa-compass mr-2"></i> Research Directions</h2>
      
      <div class="row mt-4">
        <div class="col-md-6 mb-4">
          <h3 class="h6 font-weight-bold text-dark"><i class="fas fa-microchip text-muted mr-2"></i> Frugal AI for Expensive Simulations</h3>
          <p class="small text-secondary text-justify">Designing scalable, data-efficient surrogate models (Gaussian processes, sparse approximations) to emulate computationally prohibitive simulations, reducing computational costs and potentially the environmental footprint of simulation-based research, while enabling faster analysis.</p>
        </div>
        <div class="col-md-6 mb-4">
          <h3 class="h6 font-weight-bold text-dark"><i class="fas fa-search text-muted mr-2"></i> Explainable Surrogate Modeling</h3>
          <p class="small text-secondary text-justify">Extracting transparent knowledge from black-box emulators. Applying sensitivity analysis and functional ANOVA to improve the interpretability of AI-based recommendations for human decision-makers.</p>
        </div>
        <div class="col-md-6 mb-4">
          <h3 class="h6 font-weight-bold text-dark"><i class="fas fa-globe-africa text-muted mr-2"></i> AI for Socio-Environmental Systems</h3>
          <p class="small text-secondary text-justify">Bridging machine learning and agent-based modeling (ABM) to simulate and analyze dense crowd dynamics, urban mobility, and climate resilience policies, particularly in the Global South.</p>
        </div>
        <div class="col-md-6 mb-4">
          <h3 class="h6 font-weight-bold text-dark"><i class="fas fa-project-diagram text-muted mr-2"></i> Decision-Making under Uncertainty</h3>
          <p class="small text-secondary text-justify">Developing active learning and Bayesian optimization techniques to explore large design spaces efficiently, optimizing complex eco-designs while accounting for environmental uncertainties.</p>
        </div>
      </div>
    </section>

    <hr class="my-5">

    <!-- Strategic Projects -->
    <section id="projects" class="mb-5">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase"><i class="fas fa-project-diagram mr-2"></i> Selected Research Projects</h2>
      
      <div class="card border-primary bg-light shadow-sm mb-4" style="border-left: 5px solid;">
        <div class="card-body">
          <div class="d-flex justify-content-between align-items-center mb-2">
            <h3 class="h6 font-weight-bold mb-0 text-primary">British Council - Springboard Grant (Springboard2025-2175) — SubstiMobili</h3>
            <span class="badge badge-primary">Principal Investigator</span>
          </div>
          <p class="small text-dark font-weight-bold mb-1">University of Exeter (UK) &amp; Université Toulouse Capitole (France) · Funded by FCDO</p>
          <p class="small text-muted mb-2 text-justify"><strong>SubstiMobili</strong>: <em>Multi-Scale Agent-Based Simulations and Machine Learning for Smart, Sustainable Urban Mobility through Explainable Digital Twins</em>. This collaborative initiative develops frugal statistical emulators and explainable digital twins for sustainable urban mobility and climate risk quantification.</p>
          <a href="https://www.britishcouncil.fr/education/enseignement-superieur/collaborations/programme-tremplin/laureats-springboard" target="_blank" rel="noopener noreferrer" class="small text-primary">Laureates Page (British Council) <i class="fas fa-external-link-alt ml-1"></i></a>
        </div>
      </div>

<div class="card border-primary bg-light shadow-sm mb-4" style="border-left: 5px solid;">
        <div class="card-body">
          <div class="d-flex justify-content-between align-items-center mb-2">
            <h3 class="h6 font-weight-bold mb-0 text-primary">French Embassy - Science & Impact Grant 2026 (FRINDO-CLIMAI)</h3>
            <span class="badge badge-primary">Principal Investigator</span>
          </div>
          <p class="small text-dark font-weight-bold mb-1">Franco-Indonesian Cooperation with Institut Teknologi Bandung (ITB), Indonesia</p>
          <p class="small text-muted mb-2 text-justify">A research mobility project addressing <strong>Uncertainty-Aware AI for Climate Resilience</strong> in the Global South. This grant supports a joint framework using active learning and Bayesian calibration to improve regional climate projections between IRD (France) and ITB (Indonesia).</p>
          <a href="https://www.ut-capitole.fr/home/research/outreach/major-projects/european-and-international-projects/frindo-climai" target="_blank" class="small text-primary">Project Page (UT Capitole) <i class="fas fa-external-link-alt ml-1"></i></a>
        </div>
      </div>

      <div class="card border-0 bg-light shadow-sm mb-4">
        <div class="card-body">
          <div class="d-flex justify-content-between align-items-start mb-1">
            <h3 class="h6 font-weight-bold mb-0 mr-2">ANR MIMICO (2025 - 2026). Grant Number ANR-24-CE23-0380</h3>
            <span class="badge badge-secondary">Contributor</span>
          </div>
          <p class="small text-muted mb-2"><strong>Hybrid Modeling for Agent-Based Systems</strong>. Combining ABM with simplified surrogate representations to evaluate urban mobility policies and dense crowd dynamics. These works were recognized by the IDA Frontier Prize and the JFSMA Best Paper Award for contributions to XAI and Surrogate Modeling.</p>
          <a href="https://anr.fr/Projet-ANR-24-CE23-0380" target="_blank" rel="noopener noreferrer" class="small text-primary">Project Page (ANR) <i class="fas fa-external-link-alt ml-1"></i></a>
        </div>
      </div>

      <div class="card border-0 bg-light shadow-sm mb-4">
        <div class="card-body">
          <div class="d-flex justify-content-between align-items-start mb-1">
            <h3 class="h6 font-weight-bold mb-0 mr-2">Sustainable Mobility Optimization. EU Commission, Horizon Europe COLOSSUS (ID 101097120) and Horizon 2020 AGILE 4.0 (ID 815122) projects.</h3>
            <span class="badge badge-secondary">Contributor</span>
          </div>
          <p class="small text-muted mb-2">Applying Bayesian optimization to the eco-design of complex transport systems. These works were recognized by two AIAA Best Paper Awards for methodological contributions to green aviation.</p>
          <div class="d-flex flex-wrap small">
            <a href="https://cordis.europa.eu/project/id/101097120" target="_blank" rel="noopener noreferrer" class="text-primary mr-3">COLOSSUS (CORDIS) <i class="fas fa-external-link-alt ml-1"></i></a>
            <a href="https://cordis.europa.eu/project/id/815122" target="_blank" rel="noopener noreferrer" class="text-primary">AGILE 4.0 (CORDIS) <i class="fas fa-external-link-alt ml-1"></i></a>
          </div>
        </div>
      </div>
    </section>

    <!-- Awards & Distinctions -->
    <section id="awards" class="mb-4">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase"><i class="fas fa-trophy mr-2"></i> Awards & Distinctions</h2>
      
      <div class="row">
        <div class="col-md-6 mb-4">
          <div class="card h-100 border-0 shadow-sm bg-light" style="border-left: 3px solid var(--ieee-blue) !important;">
            <div class="card-body">
              <h3 class="h6 font-weight-bold mb-3 text-dark text-uppercase"><i class="fas fa-medal text-primary mr-2"></i> Scientific Career Awards</h3>
              <ul class="list-unstyled small text-secondary">
                <li class="mb-2"><i class="fas fa-award text-primary mr-2"></i> <strong>2026:</strong> Grand Prix de Science « Pierre de Fermat » (Académie du Languedoc) — <a href="https://academiedulanguedoc.fr/26-11-23-prix-fermat-2026/" target="_blank" class="text-primary">Éloge <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-award text-primary mr-2"></i> <strong>2026:</strong> Sustainable Mobility Award (2nd Place, Abertis Chair / École des Ponts) — <a href="https://ecoledesponts.fr/actualites-evenements/jonas-aparicio-recoit-le-1er-prix-abertis-de-la-recherche-pour-la-mobilite-durable" target="_blank" class="text-primary">École des Ponts <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-award text-primary mr-2"></i> <strong>2026:</strong> Francophone Artificial Intelligence Award (AUF / RéFIA) — <a href="https://refia.net/prix-de-these-en-intelligence-artificielle-2025/" target="_blank" class="text-primary">RéFIA <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-award text-primary mr-2"></i> <strong>2025:</strong> National Open Science Award (French Ministry of Research) — <a href="https://www.ouvrirlascience.fr/remise-de-prix-science-ouverte-de-la-these-edition-2025/" target="_blank" class="text-primary">MESR <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-award text-primary mr-2"></i> <strong>2024:</strong> Best PhD Thesis Award (Fondation ISAE-SUPAERO) — <a href="https://fondation-isae-supaero.org/docteur-raconte-moi-ta-these-en-3-minutes/" target="_blank" class="text-primary">Fondation <i class="fas fa-external-link-alt ml-1"></i></a></li>
              </ul>
            </div>
          </div>
        </div>

        <div class="col-md-6 mb-4">
          <div class="card h-100 border-0 shadow-sm bg-light" style="border-left: 3px solid var(--ieee-blue) !important;">
            <div class="card-body">
              <h3 class="h6 font-weight-bold mb-3 text-dark text-uppercase"><i class="fas fa-scroll text-primary mr-2"></i> Best Papers & Research Prizes</h3>
              <ul class="list-unstyled small text-secondary">
                <li class="mb-2"><i class="fas fa-star text-primary mr-2"></i> <strong>2026:</strong> IDA Frontier Prize (Springer) — <a href="https://www.ut-capitole.fr/accueil/recherche/prix-et-distinctions/distinctions-academiques/une-ia-plus-performante-pour-detecter-les-anomalies-recompensee-a-linternational" target="_blank" class="text-primary">UT Capitole <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-star text-primary mr-2"></i> <strong>2026:</strong> Best Paper Award (JFSMA / AFIA) — <a href="https://www.ut-capitole.fr/home/research/outreach/prizes-and-distinctions/institutional-recognition/the-best-ai-paper-award-presented-to-researchers-from-irit-ut-capitole-at-jfsma-2026" target="_blank" class="text-primary">UT Capitole <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-star text-primary mr-2"></i> <strong>2024:</strong> AIAA Best Student Paper Award (MDO TC) — <a href="https://aerospaceamerica.aiaa.org/bulletin/november-2024-aiaa-bulletin/" target="_blank" class="text-primary">Aerospace America <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-star text-primary mr-2"></i> <strong>2022:</strong> AIAA MDO Best Paper of the Year (all AIAA journals and conferences) — <a href="https://aerospaceamerica.aiaa.org/bulletin/november-2023-aiaa-bulletin/" target="_blank" class="text-primary">Aerospace America <i class="fas fa-external-link-alt ml-1"></i></a></li>
                <li class="mb-2"><i class="fas fa-star text-primary mr-2"></i> <strong>2020:</strong> Airbus &amp; INSA Toulouse National AI Contest (Finalist, 6th / 89 teams) — <a href="https://defi-ia.insa-toulouse.fr/" target="_blank" rel="noopener noreferrer" class="text-primary">Défi IA <i class="fas fa-external-link-alt ml-1"></i></a></li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Grants & Funding -->
    <section id="funding" class="mb-5">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase"><i class="fas fa-hand-holding-usd mr-2"></i> Grants &amp; Funding</h2>
      
      <div class="row small">
        <div class="col-md-6 mb-3 mb-md-0">
          <h3 class="h6 font-weight-bold mb-3 text-uppercase text-muted">PI &amp; Mobility Grants</h3>
          <ul class="list-unstyled text-secondary mb-0">
            <li class="mb-2"><i class="fas fa-user-tie text-primary mr-2"></i> <strong>DYN-UQ 2027 Workshop Grant (Co-PI, 2026–2027)</strong> — Funded by Institut DataIA (Univ. Paris-Saclay / Inria) &amp; ONERA (RT-UQ CNRS, Sorbonne Université &amp; SCAI).</li>
            <li class="mb-2"><i class="fas fa-user-tie text-primary mr-2"></i> <strong>British Council Springboard (PI, 2026)</strong> — with H. Mohammadi, Univ. of Exeter.</li>
            <li class="mb-2"><i class="fas fa-user-tie text-primary mr-2"></i> <strong>French Embassy Science &amp; Impact (PI, 2026)</strong> — 1-month mobility at ITB Bandung, Indonesia.</li>
            <li class="mb-2"><i class="fas fa-globe text-primary mr-2"></i> <strong>LabEx CIMI &amp; BQR Mobility (PI, 2026)</strong> — 1-month mobility at GERAD / Univ. of Montréal.</li>
            <li class="mb-0"><i class="fas fa-globe text-muted mr-2"></i> <strong>ISAE-SUPAERO &amp; ONERA Mobility (2022)</strong> — 4-month secondment at GERAD / Polytechnique Montréal.</li>
          </ul>
        </div>
        <div class="col-md-6">
          <h3 class="h6 font-weight-bold mb-3 text-uppercase text-muted">Team Funding Secured</h3>
          <ul class="list-unstyled text-secondary mb-0">
            <li class="mb-2"><i class="fas fa-user-plus text-primary mr-2"></i> <strong>Ph.D. Grant</strong> — Frugal AI for HPC climate impact (ENAC/ISAE/ONERA &amp; ONERA).</li>
            <li class="mb-2"><i class="fas fa-user-plus text-primary mr-2"></i> <strong>Ph.D. Grant</strong> — Spatio-temporal agent-based surrogates for urban resilience in Indonesia (LPDP).</li>
            <li class="mb-2"><i class="fas fa-user-plus text-primary mr-2"></i> <strong>Internship Grant</strong> — Eco-material discovery for batteries (PEPR DIADEM, France 2030).</li>
            <li class="mb-2"><i class="fas fa-user-plus text-primary mr-2"></i> <strong>Internship Grant</strong> — Multi-objective Bayesian optimization (ISAE-SUPAERO).</li>
            <li class="mb-0"><i class="fas fa-user-plus text-primary mr-2"></i> <strong>Internship Grant</strong> — Time-frequency kernel engineering (ONERA).</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Expertise, Technology Transfer & Impact -->
    <section id="expertise-impact" class="mb-5">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase"><i class="fas fa-chart-line mr-2"></i> Expertise, Valorization &amp; Technology Transfer</h2>
      
      <!-- Scientific Event Organization (2-Column Grid) -->
      <h3 id="scientific-events" class="h6 font-weight-bold mb-3 small text-muted text-uppercase">Scientific Event Organization</h3>
      <div class="row small text-secondary mb-3">
        <div class="col-md-6 mb-3">
          <div class="pl-3 border-left border-primary h-100">
            <strong class="text-dark">DYN-UQ 2027 — Workshop « Incertitudes et systèmes dynamiques » (May 12–13, 2027)</strong><br>
            Co-organizer (with A. Gautier, ONERA) within <strong>RT-UQ CNRS</strong>, hosted at <strong>Sorbonne Université (Campus Jussieu &amp; SCAI), Paris</strong>. Two-day scientific workshop and training event on uncertainty quantification for dynamical systems, funded by <strong>Institut DataIA (Univ. Paris-Saclay / Inria)</strong> and <strong>ONERA</strong>.
          </div>
        </div>
        <div class="col-md-6 mb-3">
          <div class="pl-3 border-left border-primary h-100">
            <strong class="text-dark">SubstiMobili — British Council Springboard Workshop (Oct.–Nov. 2026)</strong><br>
            Co-organizer &amp; PI (with H. Mohammadi), hosted at the <strong>University of Exeter, UK</strong> (in partnership with Université Toulouse Capitole). Franco-British workshop on multi-scale agent-based simulations, frugal surrogates, and explainable digital twins for sustainable urban mobility.
          </div>
        </div>
        <div class="col-md-6 mb-3">
          <div class="pl-3 border-left h-100">
            <strong class="text-dark">MIMICO Launch Seminar (2025)</strong><br>
            Organizer at IRIT (Toulouse). Focus on Interpretable AI for agent-based models, bridging mathematics and computer science communities.
          </div>
        </div>
        <div class="col-md-6 mb-3">
          <div class="pl-3 border-left h-100">
            <strong class="text-dark">Surrogate Modeling Seminar (2021)</strong><br>
            Organizer at ISAE-SUPAERO (Toulouse). Exchange on open-source and industrial surrogate modeling tools for researchers and practitioners.
          </div>
        </div>
      </div>

      <!-- Economic Production -->
      <div class="card border-0 bg-light shadow-sm mb-0">
        <div class="card-body">
          <h3 class="h6 font-weight-bold mb-3 text-uppercase text-muted small">Economic Impact & Industrial Partnerships</h3>
          <p class="x-small text-justify text-secondary mb-3">
               Industrial collaborations conducted under confidentiality agreements with major aerospace partners:
          </p>
          <ul class="list-unstyled small text-secondary mb-0">
            <li class="mb-2"><i class="fas fa-industry mr-2 text-primary"></i> <strong>Bombardier (Canada)</strong>: Contributor to a contract utilizing <strong>SEGOMOE</strong> for vehicle design (2021).</li>
            <li class="mb-2"><i class="fas fa-industry mr-2 text-primary"></i> <strong>Airbus (France) & Embraer (Brazil)</strong>: Design of hybrid-electric aircraft and production chain planning for Global South logistics.</li>
            <li class="mb-0"><i class="fas fa-industry mr-2 text-primary"></i> <strong>SAAB (Sweden) & Tecnam (Italy)</strong>: Multimodal mobility and firefighting system optimization.</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Societal Impact, Outreach & Media -->
    <section id="media-press" class="mb-5">
      <div class="d-flex justify-content-between align-items-baseline flex-wrap mb-3">
        <h2 class="h5 font-weight-bold mb-0 text-primary text-uppercase"><i class="fas fa-newspaper mr-2"></i> Societal Impact, Outreach &amp; Media</h2>
        <a href="{{ '/contact/' | relative_url }}#press-photos" class="x-small text-muted text-underline-hover">Short Bio &amp; Press Photos &rarr;</a>
      </div>
      <p class="small text-justify text-secondary mb-3">
        I take part in open science dissemination and in discussions with industry and public actors — including speaker participation at the <strong>Towards Sustainable Aviation Summit</strong> (Airbus / Toulouse City Hall) on aviation decarbonization limits and frugal engineering.
      </p>

      <div class="small border-top">
        <!-- Jan 2027 L'Opinion year in review -->
        <div class="d-flex flex-column flex-md-row py-2 border-bottom">
          <div class="mr-md-4 mb-1 mb-md-0 flex-shrink-0" style="width: 225px;">
            <span class="text-primary font-weight-bold mr-1">Jan. 2027</span>
            <span class="text-dark font-weight-bold">&middot; L'Opinion Indépendante</span>
          </div>
          <div>
            <a href="https://lopinion.com/articles/actualite/36706_toulouse-dix-avancees-scientifiques-marque-annee-2026" target="_blank" rel="noopener noreferrer" class="text-dark font-weight-bold text-underline-hover">« Toulouse : les dix avancées scientifiques qui ont marqué l'année 2026 »</a>
            <span class="text-muted x-small ml-1">(Year in review, awards section: Grand Prix Pierre de Fermat &amp; IDA Frontier Prize)</span>
          </div>
        </div>

        <!-- Row 1: Dec 2026 L'Opinion Portrait + Prix Fermat -->
        <div class="d-flex flex-column flex-md-row py-2 border-bottom">
          <div class="mr-md-4 mb-1 mb-md-0 flex-shrink-0" style="width: 225px;">
            <span class="text-primary font-weight-bold mr-1">Dec. 2026</span>
            <span class="text-dark font-weight-bold">&middot; L'Opinion Indépendante</span>
          </div>
          <div>
            <a href="https://lopinion.com/articles/portraits/36553_portrait-mathematicien-informaticien-paul-saves-plus-jeune-toulousain-decrocher-grand-prix-scientifique-pierre-de-fermat" target="_blank" rel="noopener noreferrer" class="text-dark font-weight-bold text-underline-hover">« Mathématicien et informaticien, Paul Saves est le plus jeune Toulousain à décrocher le Grand Prix Scientifique Pierre de Fermat »</a>
            <span class="text-muted x-small ml-1">(Feature Portrait)</span>
            <div class="x-small text-muted mt-1">
              Award coverage:
              <a href="https://www.ladepeche.fr/2026/12/11/eric-neuhoff-parraine-la-136e-seance-de-lacademie-du-languedoc-et-celebre-limportance-des-arts-et-sciences-a-toulouse-13699000.php" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">La Dépêche du Midi</a> &middot;
              <a href="https://occitaniematin.fr/haute-garonne/toulouse/paul-saves-recompense-par-le-grand-prix-scientifique-pierre-de-fermat-2026" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Occitanie Matin</a> &middot;
              <a href="https://www.ird.fr/paul-saves-laureat-du-grand-prix-scientifique-pierre-de-fermat-2026" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">IRD</a> &middot;
              <a href="https://sciences.sorbonne-universite.fr/actualites/paul-saves-laureat-du-grand-prix-scientifique-pierre-de-fermat-2026" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Sorbonne Université</a> &middot;
              <a href="https://www.ut-capitole.fr/accueil/recherche/rayonnement/prix-et-distinctions/distinctions-academiques/paul-saves-chercheur-associe-a-lirit-et-a-ut-capitole-laureat-du-grand-prix-scientifique-pierre-de-fermat-2026" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">UT Capitole</a> &middot;
              <a href="https://intranet.irit.fr/Hebdo/Public/actus.php?numero=8368" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">IRIT</a> &middot;
              Académie du Languedoc (<a href="https://academiedulanguedoc.fr/26-11-23-prix-fermat-2026/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Éloge</a> &middot; <a href="https://academiedulanguedoc.fr/26-11-23-salle-des-illustres/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Séance solennelle</a>)
            </div>
          </div>
        </div>

        <!-- Row 2: 2026 IDA & JFSMA -->
        <div class="d-flex flex-column flex-md-row py-2 border-bottom">
          <div class="mr-md-4 mb-1 mb-md-0 flex-shrink-0" style="width: 225px;">
            <span class="text-primary font-weight-bold mr-1">2026</span>
            <span class="text-dark font-weight-bold">&middot; L'Opinion Indépendante</span>
          </div>
          <div>
            <a href="https://lopinion.com/articles/actualite/33576_ecole-toulousaine-brille-international-ia" target="_blank" rel="noopener noreferrer" class="text-dark font-weight-bold text-underline-hover">« L'école toulousaine brille à l'international en IA »</a>
            <span class="text-muted x-small ml-1">(IDA Frontier &amp; JFSMA Best Paper Awards)</span>
            <div class="x-small text-muted mt-1">
              Institutional releases:
              UT Capitole (<a href="https://www.ut-capitole.fr/accueil/recherche/prix-et-distinctions/distinctions-academiques/une-ia-plus-performante-pour-detecter-les-anomalies-recompensee-a-linternational" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">IDA</a> &middot; <a href="https://www.ut-capitole.fr/home/research/outreach/prizes-and-distinctions/institutional-recognition/the-best-ai-paper-award-presented-to-researchers-from-irit-ut-capitole-at-jfsma-2026" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">JFSMA</a>) &middot;
              <a href="https://www.irit.fr/une-ia-plus-performante-pour-detecter-les-anomalies-recompensee-a-linternational/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">IRIT</a>
            </div>
          </div>
        </div>

        <!-- Row 3: 2025 CNRS Info + Open Science Award -->
        <div class="d-flex flex-column flex-md-row py-2 border-bottom">
          <div class="mr-md-4 mb-1 mb-md-0 flex-shrink-0" style="width: 225px;">
            <span class="text-primary font-weight-bold mr-1">2025</span>
            <span class="text-dark font-weight-bold">&middot; CNRS Info (INSMI)</span>
          </div>
          <div>
            <a href="https://www.insmi.cnrs.fr/fr/cnrsinfo/science-ouverte-moteur-avions-eco-concus" target="_blank" rel="noopener noreferrer" class="text-dark font-weight-bold text-underline-hover">« La science ouverte, moteur des avions éco-conçus »</a>
            <span class="text-muted x-small ml-1">(Interview)</span>
            <div class="x-small text-muted mt-1">
              Open Science PhD Award coverage:
              <a href="https://www.ouvrirlascience.fr/remise-de-prix-science-ouverte-de-la-these-edition-2025/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Ministry of Research (MESR)</a> &middot;
              <a href="https://lopinion.com/articles/actualite/32805_toulouse-un-jeune-chercheur-recompense-these-eco-conception-avions-science-ouverte" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">L'Opinion Indépendante</a> &middot;
              <a href="https://www.isae-supaero.fr/isae-supaero-6/notre-newsroom/toutes-nos-actualites/un-prix-national-pour-la-science-ouverte-decerne-a-paul-saves/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">ISAE-SUPAERO</a> &middot;
              IRIT (<a href="https://www.irit.fr/paul-saves-laureat-du-prix-science-ouverte-de-la-these-2025/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Award</a> &middot; <a href="https://www.irit.fr/la-science-ouverte-moteur-pour-des-avions-eco-concus-avec-paul-saves-de-lirit/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">Interview</a>)
            </div>
          </div>
        </div>

        <!-- Row 4: 2025 Redoc SPI -->
        <div class="d-flex flex-column flex-md-row py-2 border-bottom">
          <div class="mr-md-4 mb-1 mb-md-0 flex-shrink-0" style="width: 225px;">
            <span class="text-primary font-weight-bold mr-1">2025</span>
            <span class="text-dark font-weight-bold">&middot; Redoc SPI</span>
          </div>
          <div>
            <a href="https://www.docteurs-spi.org/post/du-code-%C3%A0-l-avion-vert-ce-que-ma-th%C3%A8se-m-a-appris-sur-la-complexit%C3%A9-le-doute-et-le-collectif" target="_blank" rel="noopener noreferrer" class="text-dark font-weight-bold text-underline-hover">« Du code à l'avion vert : ce que ma thèse m'a appris sur la complexité, le doute et le collectif »</a>
            <span class="text-muted x-small ml-1">(Interview)</span>
          </div>
        </div>

        <!-- Row 5: 2022-24 AIAA -->
        <div class="d-flex flex-column flex-md-row pt-2 pb-1">
          <div class="mr-md-4 mb-1 mb-md-0 flex-shrink-0" style="width: 225px;">
            <span class="text-primary font-weight-bold mr-1">2022–24</span>
            <span class="text-dark font-weight-bold">&middot; EngineeringNet</span>
          </div>
          <div>
            <a href="https://engineeringnet.be/fr/actualites/item/20961/laiaa-recompense-des-travaux-sur-la-decarbonation-de-laviation" target="_blank" rel="noopener noreferrer" class="text-dark font-weight-bold text-underline-hover">« L'AIAA récompense des travaux sur la décarbonation de l'aviation »</a>
            <span class="text-muted x-small ml-1">(AIAA MDO Best Paper Awards)</span>
            <div class="x-small text-muted mt-1">
              Also covered by:
              Aerospace America (<a href="https://aerospaceamerica.aiaa.org/bulletin/november-2024-aiaa-bulletin/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">2024</a> &middot; <a href="https://aerospaceamerica.aiaa.org/bulletin/november-2023-aiaa-bulletin/" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">2023</a>) &middot;
              <a href="https://onera.fr/fr/actualites/un-doctorant-onera-obtient-un-prix-prestigieux" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">ONERA</a> &middot;
              <a href="https://www.isae-supaero.fr/en/isae-supaero/our-newsroom/news/work-on-decarbonising-aviation-recognised-by-the-american-institute-of-aeronautics-and-astronautics-aiaa" target="_blank" rel="noopener noreferrer" class="text-muted text-underline-hover">ISAE-SUPAERO</a> &middot;
              <a href="https://www.isae-alumni.net/fr/news/paul-saves-doctorant-isae-supaero-onera-remporte-le-prix-du-meilleur-papier-2022-delivre-par-l-aiaa-6791" target="_blank" class="text-muted text-underline-hover" rel="noopener noreferrer">ISAE Alumni</a>
            </div>
          </div>
        </div>
      </div>
    </section>



    <!-- Professional Service -->
    <section id="service" class="mb-5">
      <h2 class="h5 font-weight-bold mb-4 text-primary text-uppercase"><i class="fas fa-bullseye mr-2"></i> Professional Service</h2>
      <div class="row small">
        <div class="col-md-5 mb-4">
          <h3 class="h6 font-weight-bold mb-3 text-uppercase text-muted">Academic Committees &amp; Networks</h3>
          <ul class="list-unstyled text-secondary mb-0">
            <li class="mb-2"><strong>Ph.D. Monitoring Committee (CSI)</strong> — Member, IMT Mines Albi (CGI / ED EDSYS), <em>Decision-making under multidimensional uncertainty</em> (2026–Present).</li>
            <li class="mb-2"><strong>RT-UQ CNRS</strong> — Active Member.</li>
            <li class="mb-0"><strong>GDR I-GAIA</strong> — Active Member.</li>
          </ul>
        </div>
        <div class="col-md-7 mb-4">
          <h3 class="h6 font-weight-bold mb-3 text-uppercase text-muted">Program Committees &amp; Peer Reviewing</h3>
          <p class="small text-secondary mb-2">
            <strong class="text-dark">Program Committees:</strong> AAMAS 2027 &middot; ECAI 2027 &middot; RCIS 2026, 2027 &middot; RJCIA 2026 (PC &amp; Best Paper Award Jury) &middot; WISE 2026.
          </p>
          <p class="small text-secondary mb-2">
            <strong class="text-dark">Journals (14 venues · 60+ verified reviews total):</strong> <em>Structural and Multidisciplinary Optimization</em> &middot; <em>Journal of Global Optimization</em> &middot; <em>INFORMS Journal on Computing</em> &middot; <em>Computational Optimization and Applications</em> &middot; <em>Neurocomputing</em> &middot; <em>Nature Scientific Reports</em> &middot; <em>Journal of Computational Science</em> &middot; <em>The Journal of Supercomputing</em> &middot; <em>Optimization and Engineering</em> &middot; <em>Optics Letters</em> &middot; <em>Machine Learning and Knowledge Extraction</em> &middot; <em>Discover Applied Sciences</em> &middot; <em>Sensors</em> &middot; <em>Complexities</em>.
          </p>
          <p class="small text-secondary mb-0">
            <strong class="text-dark">Conferences &amp; Workshops (10 venues):</strong> AAMAS &middot; ECAI &middot; RCIS &middot; PRIMA &middot; PAAMS &middot; WISE &middot; MABS &middot; GAMA Days &middot; RJCIA &middot; JFSMA.
          </p>
        </div>
      </div>
    </section>

    <section id="qualifications" class="mb-4 pt-3 border-top">
      <div class="d-flex flex-column flex-md-row align-items-md-baseline justify-content-between small">
        <span class="font-weight-bold text-uppercase text-primary mr-3 mb-1 mb-md-0" style="letter-spacing: 0.5px;"><i class="fas fa-certificate mr-2"></i> French National Qualifications (CNU — Maître de Conférences)</span>
        <span class="text-secondary"><strong class="text-dark">Section 26</strong> Applied Mathematics (2025) &middot; <strong class="text-dark">Section 27</strong> Computer Science (2026) &middot; <strong class="text-dark">Section 61</strong> Control &amp; Signal (2026)</span>
      </div>
    </section>
  </div>
</div>