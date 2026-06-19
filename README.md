<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NetZero Intelligence Platform - Implementation Blueprint</title>

<style>
:root {
  --red: #d6001c;
  --ink: #101828;
  --muted: #667085;
  --line: #d9dee7;
  --bg: #f6f7f9;
  --card: #ffffff;
  --blue: #175cd3;
  --green: #027a48;
  --amber: #b54708;
  --purple: #6938ef;
  --dark: #0b1220;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: "Segoe UI", Arial, sans-serif;
  background: var(--bg);
  color: var(--ink);
}

.app {
  display: grid;
  grid-template-columns: 280px 1fr;
  min-height: 100vh;
}

/* SIDEBAR */
.sidebar {
  background: #ffffff;
  border-right: 1px solid var(--line);
  padding: 18px;
  position: sticky;
  top: 0;
  height: 100vh;
  overflow: auto;
}

.brand {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-bottom: 22px;
}

.logo {
  width: 48px;
  height: 48px;
  border-radius: 16px;
  border: 1px solid var(--line);
  display: grid;
  place-items: center;
  box-shadow: 0 10px 28px rgba(16, 24, 40, 0.1);
  animation: logoFloat 4s ease-in-out infinite;
  background: #ffffff;
}

.logo svg {
  width: 38px;
  height: 38px;
}

.logo-ring {
  stroke-dasharray: 160;
  stroke-dashoffset: 160;
  animation: drawRing 1.4s ease forwards;
}

.logo-leaf {
  stroke-dasharray: 90;
  stroke-dashoffset: 90;
  animation: drawLeaf 1.5s ease forwards 0.35s;
}

.logo-line {
  opacity: 0;
  animation: fadeLine 0.8s ease forwards 0.75s;
}

.logo-dot {
  transform-origin: center;
  animation: pulseDot 2.4s ease-in-out infinite 1.2s;
}

.brand h1 {
  font-size: 17px;
  margin: 0;
}

.brand p {
  font-size: 12px;
  color: var(--muted);
  margin: 3px 0 0;
}

.nav-title {
  font-size: 11px;
  font-weight: 900;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin: 18px 0 8px;
}

.search-box {
  margin-bottom: 14px;
}

.search-box input {
  width: 100%;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid var(--line);
  font-size: 13px;
}

.nav a {
  display: block;
  text-decoration: none;
  color: #344054;
  padding: 10px 12px;
  border-radius: 10px;
  font-weight: 700;
  margin-bottom: 5px;
  border: 1px solid transparent;
  font-size: 14px;
}

.nav a:hover,
.nav a.active {
  background: #f8fafc;
  border-color: var(--line);
  color: var(--ink);
}

/* MAIN */
.main {
  min-width: 0;
}

.topbar {
  height: 66px;
  background: #ffffff;
  border-bottom: 1px solid var(--line);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  position: sticky;
  top: 0;
  z-index: 10;
  animation: headerSlideDown 0.5s ease both;
}

.topbar strong {
  font-size: 15px;
}

.top-actions {
  display: flex;
  gap: 8px;
  align-items: center;
}

.pill {
  font-size: 12px;
  font-weight: 900;
  border-radius: 999px;
  padding: 7px 11px;
  background: #eef4ff;
  color: var(--blue);
  border: 1px solid #d1e0ff;
}

.btn {
  border: 0;
  border-radius: 8px;
  padding: 8px 12px;
  font-weight: 800;
  cursor: pointer;
  background: var(--ink);
  color: #ffffff;
}

.btn.secondary {
  background: #e9edf2;
  color: #111827;
}

.content {
  max-width: 1320px;
  margin: 0 auto;
  padding: 24px;
}

/* HERO */
.hero {
  background: linear-gradient(135deg, #101828, #1d2939 55%, #182230);
  color: #ffffff;
  border-radius: 22px;
  padding: 34px;
  position: relative;
  overflow: hidden;
  margin-bottom: 18px;
  animation: pageFade 0.6s ease both;
}

.hero::after {
  content: "";
  position: absolute;
  right: -80px;
  top: -100px;
  width: 260px;
  height: 260px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(105, 56, 239, 0.5), transparent 65%);
}

.hero h2 {
  font-size: 36px;
  line-height: 1.08;
  margin: 0 0 10px;
  letter-spacing: -0.03em;
}

.hero p {
  margin: 0;
  color: #d0d5dd;
  font-size: 16px;
  max-width: 820px;
}

.hero .tag {
  display: inline-flex;
  margin-bottom: 14px;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 999px;
  padding: 7px 10px;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.07);
  font-weight: 800;
  font-size: 12px;
}

/* KPI */
.kpi-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin: 18px 0;
}

.kpi {
  background: #ffffff;
  border: 1px solid var(--line);
  border-left: 4px solid var(--blue);
  border-radius: 14px;
  padding: 15px;
  animation: cardRise 0.45s ease both;
}

.kpi:nth-child(2) {
  border-left-color: var(--green);
}

.kpi:nth-child(3) {
  border-left-color: var(--amber);
}

.kpi:nth-child(4) {
  border-left-color: var(--red);
}

.kpi small {
  display: block;
  color: var(--muted);
  font-weight: 800;
}

.kpi strong {
  font-size: 23px;
  display: block;
  margin-top: 5px;
}

/* SECTIONS */
.section {
  background: #ffffff;
  border: 1px solid var(--line);
  border-radius: 16px;
  margin-bottom: 16px;
  overflow: hidden;
  animation: cardRise 0.45s ease both;
}

.section-head {
  padding: 18px 20px;
  border-bottom: 1px solid var(--line);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.section-head h3 {
  margin: 0;
  font-size: 18px;
}

.section-head span {
  font-size: 12px;
  color: var(--muted);
  font-weight: 800;
}

.section-body {
  padding: 20px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.grid-2 {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.card {
  border: 1px solid var(--line);
  border-radius: 14px;
  padding: 14px;
  background: #ffffff;
}

.card h4 {
  margin: 0 0 7px;
  font-size: 15px;
}

.card p,
.card li {
  color: #475467;
  font-size: 14px;
  line-height: 1.55;
}

.card ul {
  margin: 8px 0 0 18px;
  padding: 0;
}

.timeline {
  display: grid;
  gap: 10px;
}

.step {
  display: flex;
  gap: 12px;
  align-items: flex-start;
  border: 1px solid var(--line);
  border-radius: 13px;
  padding: 13px;
  background: #fbfbfc;
}

.num {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: var(--red);
  color: #ffffff;
  font-weight: 900;
  flex: 0 0 auto;
}

.matrix-wrap {
  overflow-x: auto;
}

.matrix {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.matrix th,
.matrix td {
  border: 1px solid var(--line);
  padding: 10px;
  text-align: left;
  vertical-align: top;
}

.matrix th {
  background: #f8fafc;
}

.yes {
  color: var(--green);
  font-weight: 900;
}

.no {
  color: #98a2b3;
  font-weight: 900;
}

.code {
  background: #111827;
  color: #e5e7eb;
  border-radius: 13px;
  padding: 14px;
  overflow: auto;
  font-family: Consolas, Monaco, monospace;
  font-size: 13px;
  line-height: 1.45;
}

.badge {
  display: inline-flex;
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: 5px 9px;
  font-size: 12px;
  font-weight: 800;
  color: #344054;
  background: #ffffff;
}

/* FOOTER */
.footer {
  margin: 26px 0 8px;
  padding: 18px 20px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: linear-gradient(135deg, #ffffff, #f8fafc);
  display: flex;
  justify-content: space-between;
  gap: 12px;
  align-items: center;
  color: var(--muted);
  font-size: 13px;
}

.footer strong {
  display: block;
  color: var(--ink);
  margin-bottom: 3px;
}

/* ANIMATIONS */
@keyframes logoFloat {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-3px);
  }
}

@keyframes drawRing {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes drawLeaf {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes fadeLine {
  to {
    opacity: 1;
  }
}

@keyframes pulseDot {
  0%, 100% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.22);
    opacity: 0.75;
  }
}

@keyframes headerSlideDown {
  from {
    opacity: 0;
    transform: translateY(-14px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes pageFade {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes cardRise {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media(max-width:1050px) {
  .app {
    grid-template-columns: 1fr;
  }

  .sidebar {
    position: relative;
    height: auto;
  }

  .grid,
  .grid-2,
  .kpi-row {
    grid-template-columns: 1fr 1fr;
  }
}

@media(max-width:700px) {
  .content {
    padding: 14px;
  }

  .topbar {
    height: auto;
    align-items: flex-start;
    gap: 10px;
    flex-direction: column;
    padding: 14px;
  }

  .grid,
  .grid-2,
  .kpi-row {
    grid-template-columns: 1fr;
  }

  .hero {
    padding: 24px;
  }

  .hero h2 {
    font-size: 27px;
  }

  .footer {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media print {
  .sidebar,
  .topbar,
  .top-actions {
    display: none;
  }

  .app {
    display: block;
  }

  .content {
    max-width: 100%;
    padding: 0;
  }

  .section,
  .hero,
  .kpi {
    break-inside: avoid;
  }
}
</style>
</head>

<body>

<div class="app">

  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="brand">
      <div class="logo" aria-label="NetZero Intelligence Platform logo">
        <svg viewBox="0 0 64 64" aria-hidden="true">
          <defs>
            <linearGradient id="logoGradient" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0" stop-color="#d6001c"/>
              <stop offset="0.55" stop-color="#6938ef"/>
              <stop offset="1" stop-color="#027a48"/>
            </linearGradient>
          </defs>

          <circle class="logo-ring" cx="32" cy="32" r="25" fill="none" stroke="url(#logoGradient)" stroke-width="4"/>
          <path class="logo-leaf" d="M18 39 C22 27, 34 19, 48 18 C46 31, 38 43, 22 44" fill="none" stroke="url(#logoGradient)" stroke-width="4" stroke-linecap="round"/>
          <path class="logo-line" d="M20 23 L44 41" stroke="#101828" stroke-width="4" stroke-linecap="round"/>
          <circle class="logo-dot" cx="47" cy="18" r="4" fill="#027a48"/>
        </svg>
      </div>

      <div>
        <h1>NetZero Intelligence Platform</h1>
        <p>Implementation Blueprint</p>
      </div>
    </div>

    <div class="search-box">
      <input id="searchInput" type="search" placeholder="Search blueprint..." oninput="filterSections()" />
    </div>

    <div class="nav-title">Blueprint</div>
    <nav class="nav" id="sideNav">
      <a href="#overview">Overview</a>
      <a href="#hosting">GitHub Hosting</a>
      <a href="#repository">Repository Structure</a>
      <a href="#roles">Role Access</a>
      <a href="#workflow">Workflow</a>
      <a href="#data-model">Data Model</a>
      <a href="#versioning">Version Control</a>
      <a href="#audit">Audit Trail</a>
      <a href="#validation">Validation</a>
      <a href="#pages">Page Blueprint</a>
      <a href="#roadmap">Roadmap</a>
      <a href="#checklist">Deployment Checklist</a>
    </nav>
  </aside>

  <!-- MAIN -->
  <main class="main">

    <header class="topbar">
      <strong>Professional Implementation Blueprint</strong>

      <div class="top-actions">
        <span class="pill">GitHub-ready prototype</span>
        <button class="btn secondary" onclick="expandAll()">Show All</button>
        <button class="btn" onclick="window.print()">Print / Save PDF</button>
      </div>
    </header>

    <section class="content">

      <!-- HERO -->
      <section class="hero blueprint-section" id="overview" data-title="overview product vision netzero intelligence platform">
        <span class="tag">Enterprise Climate Data Workflow</span>
        <h2>NetZero Intelligence Platform</h2>
        <p>
          From emissions data to actionable net-zero insights. A role-based blueprint for climate target collection,
          review, assurance, sampling, publishing, and client-ready reporting.
        </p>
      </section>

      <!-- KPI -->
      <div class="kpi-row">
        <div class="kpi">
          <small>Phase 1</small>
          <strong>GitHub Demo</strong>
        </div>
        <div class="kpi">
          <small>Phase 2</small>
          <strong>Role Pages</strong>
        </div>
        <div class="kpi">
          <small>Phase 3</small>
          <strong>Database</strong>
        </div>
        <div class="kpi">
          <small>Phase 4</small>
          <strong>Enterprise</strong>
        </div>
      </div>

      <!-- HOSTING -->
      <section class="section blueprint-section" id="hosting" data-title="github hosting static prototype pages">
        <div class="section-head">
          <h3>1. GitHub Hosting Strategy</h3>
          <span>Static prototype</span>
        </div>

        <div class="section-body grid-2">
          <div class="card">
            <h4>Purpose</h4>
            <p>
              Host the current HTML, CSS, and JavaScript prototype on GitHub Pages so stakeholders can access
              a live demo URL.
            </p>
            <ul>
              <li>Suitable for proof-of-concept and stakeholder review.</li>
              <li>Not suitable for confidential data or real access control.</li>
              <li>Use only mock or sample company data in this phase.</li>
            </ul>
          </div>

          <div class="card">
            <h4>GitHub Pages Setup</h4>
            <ul>
              <li>Create repository: <b>netzero-intelligence-platform</b></li>
              <li>Upload <b>index.html</b> and supporting files.</li>
              <li>Go to <b>Settings → Pages</b>.</li>
              <li>Select <b>Deploy from branch → main → root</b>.</li>
              <li>Open the generated GitHub Pages URL.</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- REPOSITORY -->
      <section class="section blueprint-section" id="repository" data-title="repository structure files folders github">
        <div class="section-head">
          <h3>2. Repository Structure</h3>
          <span>Recommended files</span>
        </div>

        <div class="section-body">
          <div class="code">netzero-intelligence-platform/
├── index.html
├── data-entry.html
├── qc-review.html
├── qa-review.html
├── sampling-review.html
├── publish.html
├── client-view.html
├── admin.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── assets/
│   ├── logo.svg
│   └── screenshots/
├── docs/
│   ├── implementation-blueprint.md
│   ├── role-access-matrix.md
│   ├── data-model.md
│   ├── workflow.md
│   ├── version-control.md
│   └── deployment-guide.md
├── README.md
├── CHANGELOG.md
└── LICENSE</div>
        </div>
      </section>

      <!-- ROLES -->
      <section class="section blueprint-section" id="roles" data-title="role access matrix permissions admin data entry qc qa sampling publisher client">
        <div class="section-head">
          <h3>3. Role-Based Access Matrix</h3>
          <span>Target production model</span>
        </div>

        <div class="section-body">
          <div class="matrix-wrap">
            <table class="matrix">
              <thead>
                <tr>
                  <th>Role</th>
                  <th>Create</th>
                  <th>Edit Data Entry</th>
                  <th>Review</th>
                  <th>Publish</th>
                  <th>Client View</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Admin</td>
                  <td class="yes">Yes</td>
                  <td class="yes">Yes</td>
                  <td class="yes">Yes</td>
                  <td class="yes">Yes</td>
                  <td class="yes">Yes</td>
                </tr>
                <tr>
                  <td>Data Entry Analyst</td>
                  <td class="yes">Yes</td>
                  <td>Draft only</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                </tr>
                <tr>
                  <td>QC Reviewer</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td>QC only</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                </tr>
                <tr>
                  <td>QA Reviewer</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td>QA only</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                </tr>
                <tr>
                  <td>Sampling Reviewer</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td>Sampling only</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                </tr>
                <tr>
                  <td>Publisher</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td>View only</td>
                  <td class="yes">Yes</td>
                  <td class="yes">Yes</td>
                </tr>
                <tr>
                  <td>Client Viewer</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td class="no">No</td>
                  <td>Published only</td>
                </tr>
              </tbody>
            </table>
          </div>

          <p>
            <span class="badge">Prototype note</span>
            GitHub Pages cannot enforce real role security. Role access in GitHub-hosted HTML is visual only.
            Production requires authentication and backend authorization.
          </p>
        </div>
      </section>

      <!-- WORKFLOW -->
      <section class="section blueprint-section" id="workflow" data-title="workflow status draft submitted qc qa sampling published">
        <div class="section-head">
          <h3>4. Workflow Status Design</h3>
          <span>Lifecycle</span>
        </div>

        <div class="section-body">
          <div class="timeline">
            <div class="step">
              <div class="num">1</div>
              <div>
                <b>Draft</b><br>
                Data Entry Analyst creates or edits the record.
              </div>
            </div>

            <div class="step">
              <div class="num">2</div>
              <div>
                <b>Submitted</b><br>
                Data Entry fields are locked and sent to review.
              </div>
            </div>

            <div class="step">
              <div class="num">3</div>
              <div>
                <b>QC Review</b><br>
                QC checks source consistency, calculation, evidence, scope, and format.
              </div>
            </div>

            <div class="step">
              <div class="num">4</div>
              <div>
                <b>QA Review</b><br>
                QA validates QC decision, evidence quality, and publishing readiness.
              </div>
            </div>

            <div class="step">
              <div class="num">5</div>
              <div>
                <b>Sampling Review</b><br>
                Sampling reviewer performs independent sample checks and records findings.
              </div>
            </div>

            <div class="step">
              <div class="num">6</div>
              <div>
                <b>Published</b><br>
                Publisher finalizes the record and enables Client View.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- DATA MODEL -->
      <section class="section blueprint-section" id="data-model" data-title="data model company reporting period target review version history audit log">
        <div class="section-head">
          <h3>5. Data Model</h3>
          <span>Production tables</span>
        </div>

        <div class="section-body grid">
          <div class="card">
            <h4>Company</h4>
            <p>
              CompanyID, CompanyName, Country, Continent, SubRegion, Sector, Industry,
              CompanyType, Website, Revenue, Currency, EstablishedYear.
            </p>
          </div>

          <div class="card">
            <h4>Reporting Period</h4>
            <p>
              ReportingPeriodID, CompanyID, FYStart, FYEnd, ReportingPeriodDataYear,
              NZTargetsAvailable, InterimTargetAvailable, SourceType, SourceURL,
              SourcePage, Comments, VersionID, WorkflowStatus.
            </p>
          </div>

          <div class="card">
            <h4>Target</h4>
            <p>
              TargetID, ReportingPeriodID, target identity fields, scope fields, reduction fields,
              baseline/report emissions, offset/removal, SBTi, methodology, strategy, VersionID, RowNumber.
            </p>
          </div>

          <div class="card">
            <h4>Review</h4>
            <p>
              QC fields, QA fields, Sampling fields, Publish fields, ClientStatus, PublishNotes.
            </p>
          </div>

          <div class="card">
            <h4>Version History</h4>
            <p>
              VersionID, RecordID, VersionNumber, VersionStatus, PreviousVersionID,
              IsCurrentVersion, ChangeReason, timestamps, user fields.
            </p>
          </div>

          <div class="card">
            <h4>Audit Log</h4>
            <p>
              AuditID, VersionID, TableName, FieldName, OldValue, NewValue,
              ChangedBy, ChangedAt, UserRole, ChangeReason.
            </p>
          </div>
        </div>
      </section>

      <!-- VERSIONING -->
      <section class="section blueprint-section" id="versioning" data-title="version control entries overwrite rework submitted published superseded">
        <div class="section-head">
          <h3>6. Version Control for Entries</h3>
          <span>Do not overwrite</span>
        </div>

        <div class="section-body grid-2">
          <div class="card">
            <h4>Core Rule</h4>
            <p>
              Never overwrite submitted or published records. Create a new version for corrections,
              rework, or post-publication changes.
            </p>
            <ul>
              <li>Version 1 → Submitted</li>
              <li>Version 2 → QC Rework</li>
              <li>Version 3 → QA Passed</li>
              <li>Version 4 → Published</li>
            </ul>
          </div>

          <div class="card">
            <h4>Version Fields</h4>
            <p>
              VersionNumber, VersionStatus, PreviousVersionID, IsCurrentVersion, ChangeReason,
              CreatedBy, CreatedDate, SubmittedBy, SubmittedDate, PublishedBy, PublishedDate.
            </p>
          </div>
        </div>
      </section>

      <!-- AUDIT -->
      <section class="section blueprint-section" id="audit" data-title="audit trail accountability old value new value changed by role">
        <div class="section-head">
          <h3>7. Audit Trail</h3>
          <span>Accountability</span>
        </div>

        <div class="section-body">
          <div class="card">
            <h4>Audit Questions the System Must Answer</h4>
            <ul>
              <li>Who created or updated a record?</li>
              <li>When was a field changed?</li>
              <li>What was the old value?</li>
              <li>What is the new value?</li>
              <li>Which role performed the change?</li>
              <li>What reason was given for the change?</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- VALIDATION -->
      <section class="section blueprint-section" id="validation" data-title="validation rules standardisation calculation target reduction value units">
        <div class="section-head">
          <h3>8. Validation and Standardisation Rules</h3>
          <span>Data quality</span>
        </div>

        <div class="section-body grid">
          <div class="card">
            <h4>Company</h4>
            <ul>
              <li>Company Name required</li>
              <li>Country required</li>
              <li>Continent and Sub-region required</li>
              <li>Sector required</li>
              <li>Website must be a valid URL if entered</li>
            </ul>
          </div>

          <div class="card">
            <h4>Reporting Period</h4>
            <ul>
              <li>FY Start required</li>
              <li>FY End required</li>
              <li>FY Start cannot be after FY End</li>
              <li>If NZ Targets = No, Comments required</li>
            </ul>
          </div>

          <div class="card">
            <h4>Targets</h4>
            <ul>
              <li>Baseline Year cannot exceed Horizon Year</li>
              <li>Reduction % must be 0–100</li>
              <li>Offset % must be 0–100</li>
              <li>If field = Other, Other text required</li>
            </ul>
          </div>

          <div class="card">
            <h4>Standardisation</h4>
            <ul>
              <li>Reduction Value = Baseline Emissions × Reduction % / 100</li>
              <li>Flag unit mismatch</li>
              <li>Convert units in production</li>
              <li>Keep calculation notes</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- PAGES -->
      <section class="section blueprint-section" id="pages" data-title="page blueprint dashboard data entry qc qa sampling publish client view">
        <div class="section-head">
          <h3>9. Page Blueprint</h3>
          <span>Role screens</span>
        </div>

        <div class="section-body grid">
          <div class="card">
            <h4>Dashboard</h4>
            <p>
              Overall status, role navigation, total records, pending QC/QA, ready to publish,
              published records.
            </p>
          </div>

          <div class="card">
            <h4>Data Entry</h4>
            <p>
              Company, Reporting Period, Target table, Calculate, Save, Submit, validations, help guidance.
            </p>
          </div>

          <div class="card">
            <h4>QC Review</h4>
            <p>
              Read-only submitted data, QC status, reviewer, date, category, comments.
            </p>
          </div>

          <div class="card">
            <h4>QA Review</h4>
            <p>
              Read-only submitted data, QA status, reviewer, date, comments.
            </p>
          </div>

          <div class="card">
            <h4>Sampling</h4>
            <p>
              Independent check, sampling status, finding, reviewer, review date, comments.
            </p>
          </div>

          <div class="card">
            <h4>Publish</h4>
            <p>
              Publish status, published by, published date, client visibility, publish notes.
            </p>
          </div>

          <div class="card">
            <h4>Client View</h4>
            <p>
              Published data only, company summary, target summary, charts, compact published targets.
            </p>
          </div>
        </div>
      </section>

      <!-- ROADMAP -->
      <section class="section blueprint-section" id="roadmap" data-title="roadmap prototype github demo internal production architecture">
        <div class="section-head">
          <h3>10. Roadmap</h3>
          <span>Build plan</span>
        </div>

        <div class="section-body timeline">
          <div class="step">
            <div class="num">0.1</div>
            <div>
              <b>UI Prototype</b><br>
              Single HTML page with Data Entry, Review, Client View, localStorage.
            </div>
          </div>

          <div class="step">
            <div class="num">0.5</div>
            <div>
              <b>GitHub Hosted Demo</b><br>
              README, docs, hosted GitHub Pages URL.
            </div>
          </div>

          <div class="step">
            <div class="num">1.0</div>
            <div>
              <b>Internal Demo</b><br>
              Sample company, stakeholder-ready workflow demonstration.
            </div>
          </div>

          <div class="step">
            <div class="num">2.0</div>
            <div>
              <b>Production Architecture</b><br>
              Database, authentication, role access, audit, version history, attachments.
            </div>
          </div>
        </div>
      </section>

      <!-- CHECKLIST -->
      <section class="section blueprint-section" id="checklist" data-title="deployment checklist github upload testing main branch changelog">
        <div class="section-head">
          <h3>11. GitHub Deployment Checklist</h3>
          <span>Ready to host</span>
        </div>

        <div class="section-body grid-2">
          <div class="card">
            <h4>Before Upload</h4>
            <ul>
              <li>Rename final HTML file to <b>index.html</b>.</li>
              <li>Open locally and test Save, Submit, Review, Publish, Client View.</li>
              <li>Use sample/mock data only.</li>
              <li>Confirm footer copyright is visible.</li>
            </ul>
          </div>

          <div class="card">
            <h4>Repository Controls</h4>
            <ul>
              <li>Protect the main branch.</li>
              <li>Use dev branch for changes.</li>
              <li>Use pull requests for updates.</li>
              <li>Maintain CHANGELOG.md.</li>
              <li>Create release tags for stable versions.</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- FOOTER -->
      <footer class="footer">
        <div>
          <strong>NetZero Intelligence Platform</strong>
          <span>From emissions data to actionable net-zero insights.</span>
        </div>

        <div>
          © <span id="copyrightYear"></span> Kondaraju Sandeep Royal. All rights reserved.
        </div>
      </footer>

    </section>
  </main>
</div>

<script>
function setCopyrightYear() {
  const yearElement = document.getElementById("copyrightYear");
  if (yearElement) {
    yearElement.textContent = new Date().getFullYear();
  }
}

function activateNavigationOnScroll() {
  const sections = document.querySelectorAll(".blueprint-section");
  const navLinks = document.querySelectorAll("#sideNav a");

  let currentSectionId = "overview";

  sections.forEach(section => {
    const sectionTop = section.offsetTop - 120;

    if (window.scrollY >= sectionTop) {
      currentSectionId = section.getAttribute("id");
    }
  });

  navLinks.forEach(link => {
    link.classList.remove("active");

    if (link.getAttribute("href") === "#" + currentSectionId) {
      link.classList.add("active");
    }
  });
}

function filterSections() {
  const query = document.getElementById("searchInput").value.toLowerCase().trim();
  const sections = document.querySelectorAll(".blueprint-section, .section");

  if (!query) {
    sections.forEach(section => {
      section.style.display = "";
    });
    return;
  }

  sections.forEach(section => {
    const text = section.innerText.toLowerCase();
    const title = section.getAttribute("data-title") || "";
    const isMatch = text.includes(query) || title.includes(query);

    section.style.display = isMatch ? "" : "none";
  });
}

function expandAll() {
  document.getElementById("searchInput").value = "";
  filterSections();
  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });
}

window.addEventListener("scroll", activateNavigationOnScroll);

window.addEventListener("DOMContentLoaded", function () {
  setCopyrightYear();
  activateNavigationOnScroll();
});
</script>

</body>
</html>
