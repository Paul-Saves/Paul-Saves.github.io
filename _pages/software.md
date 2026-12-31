---
permalink: /software/
layout: page
title: Scientific Software
description: "Open-source scientific software developed by Dr. Paul Saves: SMT 2.0, smt-explainability, smt-design-space-ext, smt-optim, SEGOMOE, and GAMA Platform."
---

<div class="row fade-in">
  <div class="col-12">
    <p class="text-justify mb-5">
      I develop and maintain open-source software tools for surrogate modeling, Bayesian optimization, and explainable machine learning. Developing robust, reproducible software is an important part of my work. Many of the algorithms and numerical experiments discussed in my publications are implemented across these frameworks, to support transparency and reproducibility.
    </p>

    <!-- SMT 2.0 -->
    <div class="card border-0 shadow-sm bg-light mb-3" style="border-left: 5px solid #28a745 !important;">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-start flex-wrap mb-2">
          <div>
            <h2 class="h4 font-weight-bold mb-1 text-dark">
              SMT 2.0: Surrogate Modeling Toolbox
            </h2>
            <div class="mb-2">
              <span class="badge badge-success mr-2"><i class="fas fa-lock-open mr-1"></i> Open Source (BSD-3)</span>
              <span class="badge badge-warning text-dark shadow-sm"><i class="fas fa-trophy mr-1"></i> French Open Science PhD Award 2025</span>
            </div>
          </div>
          <div class="text-md-right">
            <span class="text-muted small font-weight-bold text-uppercase">Role</span><br>
            <span class="font-weight-bold text-primary">Lead Developer &amp; Maintainer</span>
          </div>
        </div>

        <p class="small text-justify text-secondary mb-2">
          SMT is a Python toolbox for surrogate modeling, Bayesian optimization, and design-space exploration, developed for researchers and engineers. The framework has been applied to diverse high-stakes engineering problems including rocket engine injectors, aircraft fuel consumption modeling, high-order finite element methods, solar energy planning, and wind turbine design.
        </p>
        <p class="small text-secondary mb-3">
          <strong>Interoperability:</strong> Includes a <code>scikit-learn</code> interface bridging SMT surrogate models with the broader Python <code>sklearn</code> machine learning ecosystem.
        </p>
        <p class="small text-secondary mb-3">
          <strong>Usage (December 2026):</strong> 935 stars and 239 forks on GitHub; about 300 citations of the SMT 2.0 paper on Google Scholar.
        </p>

        <div class="mt-2 border-top pt-3">
          <a href="https://github.com/SMTorg/smt" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark mr-2 shadow-sm"><i class="fab fa-github mr-1"></i> Source Code</a>
          <a href="https://smt.readthedocs.io/" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-primary shadow-sm"><i class="fas fa-book mr-1"></i> Documentation</a>
        </div>
      </div>
    </div>

    <!-- SMT Official Extensions (3-Column Grid) -->
    <div class="row mb-5">
      <div class="col-md-4 mb-3 mb-md-0">
        <div class="card border-0 shadow-sm bg-light h-100" style="border-top: 3px solid #6f42c1 !important;">
          <div class="card-body py-3 px-3 d-flex flex-column justify-content-between">
            <div>
              <div class="d-flex justify-content-between align-items-center mb-1">
                <span class="badge text-white" style="background-color: #6f42c1;">BSD-3</span>
                <span class="x-small font-weight-bold text-primary">Core Developer</span>
              </div>
              <h3 class="h6 font-weight-bold text-dark mb-2">smt-explainability</h3>
              <p class="x-small text-justify text-secondary mb-3">
                Standalone SMT extension for mixed-hierarchical Explainable AI (XAI), providing automated XAI metrics, global sensitivity analysis, and visualization workflows to interpret expensive surrogate models.
              </p>
            </div>
            <div class="pt-2 border-top">
              <a href="https://github.com/SMTorg/smt-explainability" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark mr-1"><i class="fab fa-github mr-1"></i> Code</a>
              <a href="https://doi.org/10.2514/6.2025-0777" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-primary"><i class="fas fa-file-alt mr-1"></i> Paper</a>
            </div>
          </div>
        </div>
      </div>

      <div class="col-md-4 mb-3 mb-md-0">
        <div class="card border-0 shadow-sm bg-light h-100" style="border-top: 3px solid #fd7e14 !important;">
          <div class="card-body py-3 px-3 d-flex flex-column justify-content-between">
            <div>
              <div class="d-flex justify-content-between align-items-center mb-1">
                <span class="badge text-white" style="background-color: #fd7e14;">BSD-3</span>
                <span class="x-small font-weight-bold text-primary">Core Developer</span>
              </div>
              <h3 class="h6 font-weight-bold text-dark mb-2">smt-design-space-ext</h3>
              <p class="x-small text-justify text-secondary mb-3">
                Standalone SMT extension providing robust support for mixed-discrete, conditional, and hierarchical design variables essential for high-dimensional system architecture engineering problems.
              </p>
            </div>
            <div class="pt-2 border-top">
              <a href="https://github.com/SMTorg/smt-design-space-ext" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark mr-1"><i class="fab fa-github mr-1"></i> Code</a>
              <a href="https://doi.org/10.1007/s00158-026-04249-2" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-primary"><i class="fas fa-file-alt mr-1"></i> Paper</a>
            </div>
          </div>
        </div>
      </div>

      <div class="col-md-4">
        <div class="card border-0 shadow-sm bg-light h-100" style="border-top: 3px solid #20c997 !important;">
          <div class="card-body py-3 px-3 d-flex flex-column justify-content-between">
            <div>
              <div class="d-flex justify-content-between align-items-center mb-1">
                <span class="badge text-white" style="background-color: #20c997;">Apache-2.0</span>
                <span class="x-small font-weight-bold text-primary">Core Developer</span>
              </div>
              <h3 class="h6 font-weight-bold text-dark mb-2">smt-optim</h3>
              <p class="x-small text-justify text-secondary mb-3">
                Standalone SMT extension for constrained and multi-fidelity Bayesian optimization across mixed-variable spaces (MFSEGO, VF-PI for nested/non-nested spaces, equality/inequality constraints with feasibility penalization).
              </p>
            </div>
            <div class="pt-2 border-top">
              <a href="https://github.com/SMTorg/smt-optim" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark mr-1"><i class="fab fa-github mr-1"></i> Code</a>
              <a href="https://smtorg.github.io/smt-optim/" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-primary"><i class="fas fa-book mr-1"></i> Docs</a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SEGOMOE -->
    <div class="card border-0 shadow-sm bg-light mb-5" style="border-left: 5px solid #dc3545 !important;">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-start mb-2">
          <div>
            <h2 class="h4 font-weight-bold mb-1 text-dark">
              SEGOMOE: Mixture-of-Experts Bayesian Optimizer
            </h2>
            <div class="mb-3">
              <span class="badge badge-danger mr-2"><i class="fas fa-lock mr-1"></i> Proprietary</span>
              <span class="badge badge-secondary shadow-sm"><i class="fas fa-stamp mr-1"></i> Inventeur-Auteur Répub. Fr. (#2948)</span>
            </div>
          </div>
          <div class="text-right">
            <span class="text-muted small font-weight-bold text-uppercase">Role</span><br>
            <span class="font-weight-bold text-primary">Lead Developer & Co-Inventor</span>
          </div>
        </div>

        <p class="small text-justify text-secondary mb-3">
          High-performance constrained Bayesian optimization framework co-developed by ISAE-SUPAERO and ONERA. I restructured the core architecture and integrated advanced capabilities including multi-fidelity evaluation, multi-objective optimization, heterogeneous variable handling, and scalable surrogate-assisted exploration algorithms.
        </p>
        <p class="small text-justify text-secondary mb-0 border-left border-warning pl-3">
          <strong>Framework Interoperability:</strong> Led software integrations bridging ONERA's optimization capabilities (SEGOMOE/SMT) with major aerospace design and system architecture frameworks. This includes developing interfaces for the <strong>FAST-OAD</strong> overall aircraft design framework, as well as <strong>DLR</strong> (German Aerospace Center) tools like <strong>SBArchOpt</strong> and <strong>OpenTurbofanArchitecting</strong>, enabling the resolution of realistic, hierarchical aircraft problems under hidden constraints.
        </p>

        <div class="mt-3 border-top pt-3">
          <a href="https://hal.science/hal-05636767" target="_blank" class="btn btn-sm btn-outline-secondary shadow-sm"><i class="fas fa-file-pdf mr-1"></i> Technical Reference</a>
        </div>
      </div>
    </div>

    <!-- GAMA Platform -->
    <div class="card border-0 shadow-sm bg-light mb-5" style="border-left: 5px solid #17a2b8 !important;">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-start mb-2">
          <div>
            <h2 class="h4 font-weight-bold mb-1 text-dark">
              GAMA Platform: Agent-Based Modeling & Simulation
            </h2>
            <div class="mb-3">
              <span class="badge badge-info mr-2"><i class="fas fa-lock-open mr-1"></i> Open Source (GPL-3)</span>
              <span class="badge badge-warning text-dark shadow-sm"><i class="fas fa-trophy mr-1"></i> French Open Science Software Award 2022 (Jury Prize Accessit)</span>
            </div>
          </div>
          <div class="text-right">
            <span class="text-muted small font-weight-bold text-uppercase">Role</span><br>
            <span class="font-weight-bold text-primary">Regular Developer</span>
          </div>
        </div>

        <p class="small text-justify text-secondary">
          GAMA is an open-source modeling and simulation development environment (initiated in 2007) providing field experts, modelers, and computer scientists with a complete framework for building large-scale, GIS-integrated, spatially explicit multi-agent simulations using the high-level GAML language.
        </p>
        
        <p class="small text-justify text-secondary mb-4">
          My work primarily focuses on developing Python interfaces for surrogate modeling, sensitivity analysis, and multi-agent reinforcement learning, alongside exploration tools and agro-ecological GAML models — including annual <strong>GAMA coding camps in Vietnam</strong> (Hanoi &amp; Ninh Bình, 2025, 2026, and 2027).
        </p>

        <div class="mt-3 border-top pt-3">
          <a href="https://github.com/gama-platform/gama" target="_blank" class="btn btn-sm btn-outline-dark mr-2 shadow-sm"><i class="fab fa-github mr-1"></i> Source Code</a>
          <a href="https://gama-platform.org/" target="_blank" class="btn btn-sm btn-outline-primary shadow-sm"><i class="fas fa-globe mr-1"></i> Website</a>
        </div>
      </div>
    </div>

  </div>
</div>
