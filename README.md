# Skiidig

**Software Engineering · Full-Stack Web Applications · Creative Interactive 3D**

Independent developer building structured information systems, full-stack web applications, and creative interactive web experiences. Focuses on data integrity, predictable persistence, clean architecture, and performance-conscious 3D and editorial frontend engineering.

[Selected Projects](#selected-projects) · [Technical Toolkit](#technical-toolkit) · [Current Focus](#current-focus) · [Contact](#contact)

---

## Areas of Focus

- **Software Engineering & Information Systems** — Domain modeling, transactional consistency, role-based access control, and automated regression testing.
- **Full-Stack Web Applications** — End-to-end web tools combining TypeScript/JavaScript frontends, structured APIs, relational and document databases, and document export workflows.
- **Creative Frontend & Interactive 3D Engineering** — Editorial typography, static-first performance engineering, Blender-to-web visual pipelines, Three.js scenes, and input-aware scroll motion.

---

## Selected Projects

### Featured Interactive & Creative Engineering

#### 1. KEYFORM — KF—01

Interactive 3D product showcase for a fictional 75% ANSI CNC-machined 6063 aluminium mechanical keyboard concept. Built with a static-first editorial architecture that lazy-loads three Three.js stations (**Mechanical Anatomy**, **Switch Lab**, and **Build Studio**) sharing a single WebGL renderer lease, with Meshopt-compressed GLB partitions, synchronized force-travel curves, opt-in CC0 Web Audio previews, and static fallbacks for constrained environments.

- **Stack:** React 19, TypeScript, Vite, Three.js, Meshopt GLB, Web Audio API, CSS, Vercel
- **Links:** [Repository](https://github.com/Skiidig/KEYFORM) · [Live Demo](https://keyform-lake.vercel.app)

<table>
  <tr>
    <td width="50%">
      <img src="assets/projects/keyform-hero.webp" alt="KEYFORM KF-01 editorial desktop hero" width="100%" />
    </td>
    <td width="50%">
      <img src="assets/projects/keyform-anatomy.webp" alt="KEYFORM KF-01 9-layer exploded 3D mechanical anatomy" width="100%" />
    </td>
  </tr>
</table>

<sub><em>Left: Static-first editorial hero. Right: Interactive 9-layer exploded 3D mechanical anatomy station.</em></sub>

---

#### 2. TERRA

Editorial architectural web experience for a conceptual single-story coastal pavilion (`16 × 8 m`). Pairs quiet monograph typography and responsive AVIF/WebP photography with desktop-only Lenis smooth scrolling and a scroll-controlled exploded architectural assembly pre-rendered in Blender Cycles and rendered onto a bounded-memory 2D `<canvas>` sequence player with zero runtime WebGL overhead.

- **Stack:** React 19, TypeScript, Vite, GSAP (ScrollTrigger), Lenis, HTML5 Canvas, Blender Cycles, Vercel
- **Links:** [Repository](https://github.com/Skiidig/TERRA-Project) · [Live Demo](https://terra-project-six.vercel.app/)

<table>
  <tr>
    <td width="50%">
      <img src="assets/projects/terra-hero.webp" alt="TERRA architectural pavilion editorial hero" width="100%" />
    </td>
    <td width="50%">
      <img src="assets/projects/terra-anatomy.webp" alt="TERRA scroll-controlled exploded pavilion design anatomy" width="100%" />
    </td>
  </tr>
</table>

<sub><em>Left: Monumental editorial opening. Right: Unified sticky Design Anatomy rendered from original Blender Cycles geometry.</em></sub>

---

### Full-Stack & Information Systems Applications

#### 3. Asta RAB (RAB Mini)

Construction budget estimation (*Rencana Anggaran Biaya*) web application built for multi-project cost planning. Features a 3-level hierarchical RAB editor with an ordered autosave queue, AHSP (*Analisis Harga Satuan Pekerjaan*) unit-price analysis using `BigInt` integer arithmetic, hardened Excel import/export with locale-aware numeric parsing, client-side A4 PDF export, and per-user data isolation enforced by Supabase Auth and PostgreSQL Row Level Security (RLS).

- **Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Supabase (PostgreSQL, Auth, RLS), jsPDF, xlsx-js-style, Vercel
- **Links:** [Repository](https://github.com/Skiidig/asta-rab) · [Live Demo](https://asta-rab.vercel.app)

<img src="assets/projects/asta-rab-editor.png" alt="Asta RAB hierarchical budget editor with synthetic demo data" width="100%" />

<sub><em>Hierarchical RAB work-breakdown editor displaying synthetic construction demo data.</em></sub>

---

#### 4. KantinFlow SIM

Full-stack canteen inventory and expiry management web application. Tracks perishable inventory at the batch level with atomic cross-batch FEFO (*First Expired, First Out*) allocation inside MongoDB multi-document transactions, H-3 expiry alerts, JWT authentication with role-based access control (`admin` and `petugas`), idempotent stock receipts, operational WITA (`Asia/Makassar`) timezone handling, and admin waste-cost reporting.

- **Stack:** React 19, Vite, Node.js, Express 5, MongoDB 7 (Replica Set), JWT, bcryptjs, Vercel
- **Links:** [Repository](https://github.com/Skiidig/kantinflow-sim) · [Live Demo](https://kantinflow-sim.vercel.app/)

<img src="assets/projects/kantinflow-sim-dashboard.png" alt="KantinFlow SIM operational dashboard with low-stock and H-3 expiry alerts" width="100%" />

<sub><em>Operational dashboard summarizing low-stock items, H-3 near-expiry batches, and expired stock indicators using local demo data.</em></sub>

---

#### 5. KantinFlow PBO

Standalone Java desktop inventory management application built around object-oriented domain modeling, batch-level stock tracking, and automatic FEFO stock-out allocation. Pairs a seven-view Java Swing and FlatLaf desktop interface and interactive CLI mode with local SQLite persistence via JDBC, filtered CSV and A4 landscape PDF reporting (Apache PDFBox), and a 24-case automated regression suite.

- **Stack:** Java (JDK 25), Java Swing, FlatLaf, SQLite, JDBC, Apache PDFBox
- **Links:** [Repository](https://github.com/Skiidig/kantinflow-pbo)

<img src="assets/projects/kantinflow-pbo-dashboard.png" alt="KantinFlow PBO Java Swing desktop dashboard overview" width="100%" />

<sub><em>Desktop overview showing KPI summary cards and item stock status using bundled synthetic sample data.</em></sub>

---

## Technical Toolkit

Technologies used across the public repositories above (reflecting practical project usage rather than uniform proficiency):

| Category | Technologies |
| :--- | :--- |
| **Programming Languages** | TypeScript, JavaScript, Java, SQL, HTML, CSS |
| **Frontend & Interactive Graphics** | React, Next.js, Vite, Tailwind CSS, Three.js, GSAP, Lenis, HTML5 Canvas, Java Swing (FlatLaf) |
| **Backend & Databases** | Node.js, Express, Supabase (PostgreSQL, Auth, RLS), MongoDB (Replica Set & Transactions), SQLite (JDBC), REST APIs |
| **Design, 3D & Development Tools** | Blender (Cycles), Git & GitHub, Vercel, Postman, Node Test Runner (`node:test`), Supertest, ESLint |

---

## Current Focus

- Deepening software engineering fundamentals—particularly relational and document data modeling, transactional safety, and automated testing.
- Building full-stack web applications with clear security boundaries, predictable persistence, and clean user workflows.
- Refining performance-conscious creative frontend techniques, including static-first editorial layouts, Blender-to-web asset pipelines, and progressive 3D experiences.

---

## Contact

Projects and updates are published on GitHub at [github.com/Skiidig](https://github.com/Skiidig).
