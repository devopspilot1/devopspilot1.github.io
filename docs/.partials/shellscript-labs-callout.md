<style>
  .sleek-callout-shell {
    margin: 2.5rem 0;
    padding: 2rem;
    background: linear-gradient(145deg, #ffffff, #f8fafc);
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    box-shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.05);
    position: relative;
    overflow: hidden;
  }
  .sleek-callout-shell::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; height: 4px;
    background: linear-gradient(90deg, #10b981, #059669);
  }
  .sleek-header-shell {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 1rem;
  }
  .sleek-icon-shell {
    width: 48px;
    height: 48px;
    background: #ecfdf5;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24px;
    box-shadow: 0 4px 10px rgba(16, 185, 129, 0.1);
  }
  .sleek-callout-shell h3 {
    margin: 0;
    font-size: 1.3rem;
    font-weight: 800;
    color: #1e293b;
    letter-spacing: -0.02em;
  }
  .sleek-callout-shell p {
    margin: 0 0 1.5rem 0;
    font-size: 0.95rem;
    line-height: 1.6;
    color: #475569;
  }
  .sleek-btn-group-shell {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
  }
  .sleek-btn-shell {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 10px 20px;
    border-radius: 8px;
    font-size: 0.9rem;
    font-weight: 600;
    text-decoration: none !important;
    transition: all 0.2s ease;
  }
  .sleek-btn-primary-shell {
    background: #10b981;
    color: white !important;
    box-shadow: 0 4px 12px rgba(16, 185, 129, 0.25);
  }
  .sleek-btn-primary-shell:hover {
    background: #059669;
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(16, 185, 129, 0.35);
  }
</style>

<div class="sleek-callout-shell">
  <div class="sleek-header-shell">
    <div class="sleek-icon-shell">💻</div>
    <h3>Practice Live in Your Browser</h3>
  </div>

  <p>
    Stop reading and start scripting! Launch a live Linux terminal environment directly in your browser with automated task verification.
  </p>

  <div class="sleek-btn-group-shell">
    <a href="https://www.devopspilot.com/lab/shellscript" target="_blank" class="sleek-btn-shell sleek-btn-primary-shell">
      ▶ Start Guided Lab
    </a>
  </div>
</div>
