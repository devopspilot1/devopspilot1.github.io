---
title: Welcome to DevopsPilot
hide:
  - navigation
  - toc
---

<style>
  :root {
    --hp-primary: #0f790e;
    --hp-primary-hover: #0c630c;
    --hp-accent: #22c55e;
    
    /* Default (Light Mode) Tokens */
    --hp-bg-card: #ffffff;
    --hp-bg-container: #f8fafc;
    --hp-bg-newsletter: #f0fdf4;
    --hp-border-card: #e2e8f0;
    --hp-border-container: #cbd5e1;
    --hp-border-newsletter: #bbf7d0;
    --hp-text-title: #0f172a;
    --hp-text-body: #334155;
    --hp-text-subtle: #64748b;
    --hp-badge-bg: rgba(15, 121, 14, 0.08);
    --hp-badge-border: rgba(15, 121, 14, 0.25);
    --hp-badge-text: #0f790e;
    --hp-btn-sec-bg: rgba(15, 121, 14, 0.05);
    --hp-btn-sec-border: rgba(15, 121, 14, 0.2);
    --hp-btn-sec-text: #0f790e;
    --hp-link-color: #0f790e;
    --hp-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
    --hp-shadow-hover: 0 12px 25px rgba(0, 0, 0, 0.1);
  }

  [data-md-color-scheme="slate"] {
    /* Dark Mode (Slate) Tokens - Unified DevOpsPilot Brand Green (#0f790e) */
    --hp-primary: #0f790e;
    --hp-primary-hover: #0c630c;
    --hp-accent: #22c55e;
    
    --hp-bg-card: #161e2e;
    --hp-bg-container: #111827;
    --hp-bg-newsletter: rgba(15, 121, 14, 0.15);
    --hp-border-card: rgba(255, 255, 255, 0.1);
    --hp-border-container: rgba(255, 255, 255, 0.08);
    --hp-border-newsletter: rgba(15, 121, 14, 0.35);
    --hp-text-title: #f8fafc;
    --hp-text-body: #cbd5e1;
    --hp-text-subtle: #94a3b8;
    --hp-badge-bg: rgba(15, 121, 14, 0.15);
    --hp-badge-border: rgba(15, 121, 14, 0.35);
    --hp-badge-text: #22c55e;
    --hp-btn-sec-bg: rgba(15, 121, 14, 0.12);
    --hp-btn-sec-border: rgba(15, 121, 14, 0.35);
    --hp-btn-sec-text: #22c55e;
    --hp-link-color: #22c55e;
    --hp-shadow: 0 4px 20px rgba(0, 0, 0, 0.25);
    --hp-shadow-hover: 0 12px 30px rgba(0, 0, 0, 0.4);
  }


  /* Hero Section */
  .hero {
    padding: 0.5rem 1.5rem 2.5rem 1.5rem;
    margin-top: -1.5rem;
    text-align: center;
    margin-bottom: 2.5rem;
    background: transparent;
  }
  .hero h1 {
    font-size: 3.2rem !important;
    font-weight: 900;
    margin: 0 0 1.2rem 0;
    background: linear-gradient(135deg, var(--hp-primary), var(--hp-accent));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    line-height: 1.15;
    letter-spacing: -0.02em;
  }
  .hero p {
    font-size: 1.2rem;
    max-width: 720px;
    margin: 0 auto 2.5rem auto;
    opacity: 0.9;
    line-height: 1.6;
    color: var(--hp-text-body);
  }
  .hero-buttons {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
  }
  .btn {
    padding: 0.8rem 2.2rem;
    border-radius: 50px;
    font-weight: 700;
    text-decoration: none !important;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    display: inline-block;
  }
  .btn-primary, .md-typeset a.btn-primary, .md-typeset a.btn-primary:visited {
    background: var(--hp-primary) !important;
    color: #ffffff !important;
    box-shadow: 0 4px 15px rgba(15, 121, 14, 0.3);
    border: 2px solid var(--hp-primary) !important;
  }
  .btn-primary:hover, .md-typeset a.btn-primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 20px rgba(15, 121, 14, 0.4);
    background: var(--hp-primary-hover) !important;
    border-color: var(--hp-primary-hover) !important;
    color: #ffffff !important;
  }
  .btn-secondary {
    background: var(--hp-btn-sec-bg);
    color: var(--hp-btn-sec-text) !important;
    border: 2px solid var(--hp-btn-sec-border);
  }
  .btn-secondary:hover {
    background: var(--hp-badge-bg);
    border-color: var(--hp-link-color);
    transform: translateY(-3px);
  }

  /* Early Access & Micro Badges */
  .early-access-badge,
  .md-typeset a.early-access-badge,
  .md-typeset a.early-access-badge:visited {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 16px;
    background: var(--hp-badge-bg);
    border: 1px solid var(--hp-badge-border);
    border-radius: 50px;
    font-size: 0.72rem;
    font-weight: 800;
    color: var(--hp-badge-text) !important;
    margin-bottom: 1.5rem;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    text-decoration: none !important;
    transition: all 0.3s ease;
    cursor: pointer;
  }
  .early-access-badge:hover {
    transform: translateY(-2px);
    border-color: var(--hp-accent);
  }
  .live-labs-badge {
    padding: 2px 8px;
    background: var(--hp-badge-bg);
    border: 1px solid var(--hp-badge-border);
    border-radius: 4px;
    font-size: 0.7rem;
    font-weight: 700;
    color: var(--hp-badge-text);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    display: inline-flex;
    align-items: center;
    gap: 4px;
  }

  /* Grid Layouts */
  .grid-3 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
    margin: 3rem 0;
  }
  .topic-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 1.5rem;
    margin: 2rem 0;
  }
  
  /* Feature Cards */
  .card {
    background: var(--hp-bg-card);
    border-radius: 12px;
    padding: 2rem;
    border: 1px solid var(--hp-border-card);
    transition: all 0.3s ease;
    height: 100%;
    display: flex;
    flex-direction: column;
    box-shadow: var(--hp-shadow);
  }
  .card:hover {
    transform: translateY(-5px);
    box-shadow: var(--hp-shadow-hover);
    border-color: var(--hp-accent);
  }
  .card-icon {
    font-size: 2.5rem;
    margin-bottom: 1rem;
    display: block;
  }
  .card h3 {
    margin-top: 0;
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--hp-text-title);
  }
  .card p {
    color: var(--hp-text-body);
    line-height: 1.6;
    margin-bottom: 0;
  }

  /* Learning Path */
  .path-container {
    background: var(--hp-bg-container);
    border-radius: 16px;
    padding: 2rem;
    border: 1px solid var(--hp-border-container);
    box-shadow: var(--hp-shadow);
  }
  .step-item {
    display: flex;
    gap: 1.5rem;
    margin-bottom: 2rem;
  }
  .step-item:last-child { margin-bottom: 0; }
  .step-num {
    background: var(--hp-primary);
    color: white;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    flex-shrink: 0;
    font-size: 1.2rem;
  }
  .step-info h4 {
    margin: 0 0 0.5rem 0;
    color: var(--hp-text-title);
    font-size: 1.2rem;
  }
  .step-info p {
    margin: 0 0 0.5rem 0;
    color: var(--hp-text-body);
  }
  .step-link, .md-typeset .step-link {
    color: var(--hp-link-color) !important;
    font-weight: 700;
    text-decoration: none;
    font-size: 0.95rem;
  }
  .step-link:hover, .md-typeset .step-link:hover {
    text-decoration: underline !important;
    color: var(--hp-accent) !important;
  }

  /* Topic Cards */
  .topic-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: var(--hp-bg-card);
    padding: 2rem;
    border-radius: 12px;
    border: 1px solid var(--hp-border-card);
    text-decoration: none !important;
    transition: all 0.3s ease;
    color: var(--hp-text-title) !important;
    box-shadow: var(--hp-shadow);
  }
  .topic-card:hover {
    border-color: var(--hp-accent);
    transform: translateY(-5px);
    box-shadow: var(--hp-shadow-hover);
  }
  .topic-icon { display: flex; align-items: center; justify-content: center; width: 48px; height: 48px; margin-bottom: 0.75rem; transition: transform 0.3s ease; }
  .topic-card:hover .topic-icon { transform: scale(1.15); }
  img.docker-topic-logo { filter: invert(1); }
  [data-md-color-scheme="slate"] img.docker-topic-logo { filter: none; }
  .topic-name { font-weight: 700; font-size: 1.1rem; color: var(--hp-text-title); }

  /* Utilities */
  .text-center { text-align: center; }
  .section-title { font-size: 2rem; font-weight: 800; text-align: center; margin: 4rem 0 1.5rem 0; color: var(--hp-text-title); }
  .newsletter {
    margin-top: 4rem;
    padding: 3rem 2rem;
    background: var(--hp-bg-newsletter);
    border-radius: 16px;
    text-align: center;
    border: 1px solid var(--hp-border-newsletter);
    box-shadow: var(--hp-shadow);
  }
  .newsletter h3 {
    color: var(--hp-text-title);
    font-size: 1.8rem;
    font-weight: 800;
    margin-top: 0;
    margin-bottom: 0.5rem;
  }
  .newsletter p {
    color: var(--hp-text-body);
    font-size: 1.05rem;
    max-width: 600px;
    margin: 0 auto 1.5rem auto;
  }
  .newsletter-frame-wrapper {
    display: inline-block;
    padding: 8px;
    background: #ffffff;
    border-radius: 12px;
    box-shadow: 0 12px 32px rgba(0, 0, 0, 0.15);
    max-width: 100%;
  }
  [data-md-color-scheme="slate"] .newsletter-frame-wrapper {
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.4);
    border: 1px solid rgba(255, 255, 255, 0.15);
  }
</style>

<div class="hero">
  <!-- Early Access Top Micro-Badge -->
  <a href="https://www.devopspilot.com" target="_blank" class="early-access-badge">
    🚀 EARLY ACCESS: Get all Linux and Docker labs for FREE — No Credit Card Required!
  </a>
  <h1>Your Co-Pilot for DevOps Mastery</h1>
  <p>Stop watching endless videos. Practice live in real browser-based sandboxes with secure environments, real-world troubleshooting, and instant task validation.</p>
  <div class="hero-buttons">
    <a href="https://www.devopspilot.com/lab/linux" target="_blank" class="btn btn-primary">💻 Start Free Browser Labs</a>
    <a href="linux-commands/basic-linux-commands/" class="btn btn-secondary">📖 Read Tutorials</a>
    <a href="quiz/" class="btn btn-secondary">📝 Practice Quizzes</a>
  </div>
</div>

<h2 class="section-title">🗺️ Recommended Learning Path</h2>
<p class="text-center" style="max-width: 700px; margin: 0 auto 3rem auto; color: var(--hp-text-subtle); line-height: 1.6;">
  Follow our expert-curated DevOps roadmaps to build solid engineering foundations. Kick off your journey with our interactive, browser-based Linux and Docker sandboxes!
</p>

<div class="path-container" style="max-width: 800px; margin: 0 auto 4rem auto;">
  <div class="step-item">
    <div class="step-num">1</div>
    <div class="step-info">
      <h4 style="display: flex; align-items: center; gap: 10px; flex-wrap: wrap; margin-bottom: 6px;">
        Master Linux Fundamentals
        <span class="live-labs-badge">💻 Live Labs Available</span>
      </h4>
      <p>The operating system of the cloud. Learn navigation, file permissions, users, and service management.</p>
      <a href="linux-commands/basic-linux-commands/" class="step-link">Start Linux Track →</a>
    </div>
  </div>
  <div class="step-item">
    <div class="step-num">2</div>
    <div class="step-info">
      <h4>Version Control with Git</h4>
      <p>Essential for every modern engineer. Learn branching strategies, merging, and remote repository integration.</p>
      <a href="git/" class="step-link">Learn Git →</a>
    </div>
  </div>
  <div class="step-item">
    <div class="step-num">3</div>
    <div class="step-info">
      <h4>Shell Scripting</h4>
      <p>Automate repetitive administrative tasks and build powerful command-line tools.</p>
      <a href="shellscript/" class="step-link">Start Scripting →</a>
    </div>
  </div>
  <div class="step-item">
    <div class="step-num">4</div>
    <div class="step-info">
      <h4 style="display: flex; align-items: center; gap: 10px; flex-wrap: wrap; margin-bottom: 6px;">
        Docker & Containers
        <span class="live-labs-badge">🐳 Live Labs Available</span>
      </h4>
      <p>Package applications for consistency. Learn multi-stage builds, volumes, networking, and compose stacks.</p>
      <a href="docker/" class="step-link">Explore Docker →</a>
    </div>
  </div>
  <div class="step-item">
    <div class="step-num">5</div>
    <div class="step-info">
      <h4 style="display: flex; align-items: center; gap: 10px; flex-wrap: wrap; margin-bottom: 6px;">
        Kubernetes Orchestration
        <span class="live-labs-badge">☸️ Live Labs Available</span>
      </h4>
      <p>Manage containerized workloads at scale. Learn Pods, Deployments, Services, and Ingress routing.</p>
      <a href="kubernetes/" class="step-link">Master Kubernetes →</a>
    </div>
  </div>
  <div class="step-item">
    <div class="step-num">6</div>
    <div class="step-info">
      <h4>AWS Cloud Mastery</h4>
      <p>Validate your expertise with role-based quizzes from Cloud Engineer to Security Specialist.</p>
      <a href="quiz/aws/" class="step-link">Start AWS Track →</a>
    </div>
  </div>
</div>

<h2 class="section-title">Why DevopsPilot Interactive Labs?</h2>
<div class="grid-3" style="margin-bottom: 4rem;">
  <div class="card">
    <span class="card-icon">💻</span>
    <h3>Live Browser Sandboxes</h3>
    <p>Launch fully-isolated, live Linux and Docker environments directly in your browser. Practice commands, deploy containers, and write configurations in real time with secure tmux shells.</p>
  </div>
  <div class="card">
    <span class="card-icon">🛠️</span>
    <h3>Troubleshooting & Challenges</h3>
    <p>Debug pre-broken servers, lockdown active firewall attacks, and tackle custom scenarios designed by production engineers under pressure.</p>
  </div>
  <div class="card">
    <span class="card-icon">🎯</span>
    <h3>Smart Validation</h3>
    <p>Get instant, programmatic feedback on your tasks. Verify your configurations and resolve issues with automated scripts directly inside the interface.</p>
  </div>
</div>

<h2 class="section-title">Featured DevOps & Cloud Guides</h2>
<p class="text-center" style="max-width: 700px; margin: 0 auto 3rem auto; color: var(--hp-text-subtle); line-height: 1.6;">
  Explore our in-depth, step-by-step tutorials designed for real-world DevOps and Cloud use cases. 
  These practical guides help you master complex deployments and pipelines with ease.
</p>

<div class="grid-3" style="margin-bottom: 4rem;">
  <a href="cloud/gcp/projects/apigee-psc-cloudrun/" class="card" style="text-decoration: none;">
    <span class="card-icon">☁️</span>
    <h3>Apigee X with PSC</h3>
    <p>Securely connect Apigee X to Cloud Run using Private Service Connect in Google Cloud.</p>
  </a>
  <a href="jenkins/tutorials/write-jenkinsfile/" class="card" style="text-decoration: none;">
    <span class="card-icon">📜</span>
    <h3>Master Jenkinsfile</h3>
    <p>A comprehensive guide to writing Declarative Pipelines for robust CI/CD automation.</p>
  </a>
  <a href="cloud/aws/tutorials/deploy-fastapi-lambda/" class="card" style="text-decoration: none;">
    <span class="card-icon">⚡</span>
    <h3>FastAPI on Lambda</h3>
    <p>Deploy a high-performance FastAPI application to AWS Lambda using Docker containers.</p>
  </a>
</div>

<h2 class="section-title">📚 Explore Topics</h2>

<div class="topic-grid">
  <a href="linux-commands/basic-linux-commands/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/linux.svg" alt="Linux Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Linux</span>
  </a>
  <a href="git/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/git.svg" alt="Git Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Git</span>
  </a>
  <a href="docker/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/docker.svg" alt="Docker Logo" width="44" height="44" class="docker-topic-logo" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Docker</span>
  </a>
  <a href="kubernetes/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/kubernetes.svg" alt="Kubernetes Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Kubernetes</span>
  </a>
  <a href="jenkins/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/jenkins.svg" alt="Jenkins Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Jenkins</span>
  </a>
  <a href="cloud/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/cloud.svg" alt="Cloud Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Cloud</span>
  </a>
  <a href="terraform/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/terraform.svg" alt="Terraform Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Terraform</span>
  </a>
  <a href="quiz/" class="topic-card">
    <div class="topic-icon">
      <img src="assets/icons/quiz.svg" alt="Quizzes Logo" width="44" height="44" style="object-fit: contain;" />
    </div>
    <span class="topic-name">Quizzes</span>
  </a>
</div>

<div class="newsletter">
  <h3>🚀 Join the DevOps Revolution</h3>
  <p>DevOpsPilot is constantly adding new content. Stay tuned for updates!</p>
  <div style="margin-top: 1.5rem;">
    <div class="newsletter-frame-wrapper">
      <iframe src="https://devopspilot.substack.com/embed" width="480" height="320" style="border:none; background:white; border-radius: 8px;" frameborder="0" scrolling="no"></iframe>
    </div>
  </div>
</div>

