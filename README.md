<div align="center">

<img src="./assets/readme-cover.png" alt="Systems, networks, and practical software banner" width="100%" />

# Prince Kofi Frimpong Amissah

Most people call me **Kofi**.

**Cybersecurity · Network & Infrastructure Security · Full-Stack Engineering**

Founder & CEO, [PayGuard](https://payguardgh.com) · MSc Cybersecurity student, Academic City University · CCNA-trained

Accra, Ghana

[![Portfolio](https://img.shields.io/badge/Portfolio-prince--kofi--amissah.vercel.app-0c1f34?style=for-the-badge&logo=vercel&logoColor=white)](https://prince-kofi-amissah.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Prince%20Kofi%20Frimpong%20Amissah-119be8?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prince-kofi-frimpong-amissah/)
[![Email](https://img.shields.io/badge/Email-princeamissah0%40gmail.com-11bfe3?style=for-the-badge&logo=gmail&logoColor=001f4d)](mailto:princeamissah0@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-MrrAmissah-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MrrAmissah)

</div>

## About Me

I am **Prince Kofi Frimpong Amissah**, a cybersecurity-focused engineer and the founder and CEO of **PayGuard**, an escrow-protected commerce platform for Ghana. I am an Information Systems graduate, CCNA-trained, and studying for an **MSc in Cybersecurity at Academic City University** in Accra.

My work sits where security, networks and payments meet:
- **Network security and forensics:** PacketSage reconstructs flows from Wireshark, Suricata and Zeek data and flags suspicious signals.
- **Identity and access:** Keyhole is a self-hosted OpenID Connect provider with two-factor authentication, rate limiting and an audit trail.
- **Fraud and payments:** FraudCase GH turns scam evidence into case files, and PayGuard's payment engine records every movement of money in a double-entry ledger.

A payments business is a security business, so I build that way.

My MSc covers information security assurance and risk management (ISO/IEC 27001, NIST CSF, business continuity) and network and enterprise systems security (layered network defence, firewalls and intrusion detection, enterprise identity and access management).

Right now I am sharpening my work across **TypeScript**, **React**, **Next.js**, **Node.js**, **PostgreSQL/Prisma**, **Tailwind CSS**, and networking fundamentals.

## Current Focus

<table>
  <tr>
    <td width="33%">
      <strong>Cybersecurity</strong><br />
      Network security and forensics, identity and access, risk and assurance.
    </td>
    <td width="33%">
      <strong>PayGuard</strong><br />
      Escrow-protected payments for online trade in Ghana: built and tested, pilot next.
    </td>
    <td width="33%">
      <strong>Full-stack and Ghana tools</strong><br />
      Secure auth, databases and deployment; PAYE, FX and local workflows.
    </td>
  </tr>
</table>

## Featured Projects

<table>
  <tr>
    <td colspan="2">
      <h3>PayGuard · Founder & CEO</h3>
      <p>Escrow-protected commerce for Ghana's online buyers and sellers. Every online sale in Ghana starts with the same question: who pays first? With PayGuard, the buyer pays, a licensed financial partner holds the money, and the seller is paid when delivery is confirmed. I designed and built the platform and its payment engine, including its double-entry ledger and the dispute and evidence flows. PayGuard Ltd is registered in Ghana and is pre-launch, with a seller pilot next.</p>
      <p><strong>Private repository.</strong> <a href="https://payguardgh.com">payguardgh.com</a></p>
      <p><code>Fintech</code> <code>Escrow</code> <code>Payments Security</code> <code>Double-Entry Ledger</code> <code>TypeScript</code></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="https://raw.githubusercontent.com/MrrAmissah/PacketSage/main/docs/assets/packetsage-command-center.png" alt="PacketSage command center showing decoded packet evidence, protocol stats, signal counts, and investigation brief" width="100%" />
      <h3>PacketSage</h3>
      <p>A defensive network forensics sandbox for reviewing packet exports and decoded telemetry. It ingests Wireshark CSVs, Suricata EVE alerts, Zeek summaries, and structured logs, then reconstructs TCP/UDP flows, surfaces DNS/HTTP/TLS intelligence, flags suspicious signals with a deterministic rule engine, and drafts evidence-bound AI analyst memos through a redacting server-side proxy. Everything runs in an ephemeral in-memory sandbox and compiles into a report-ready incident timeline with a readiness score.</p>
      <p>
        <a href="https://packetsage.vercel.app">Live</a> ·
        <a href="https://github.com/MrrAmissah/PacketSage">Code</a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Vite</code> <code>Express</code> <code>Gemini</code> <code>Network Forensics</code></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="./assets/projects/keyhole-preview.png" alt="Keyhole: a self-hosted OpenID Connect identity provider, shown beside its sign-in screen with Continue with Google, email and password fields" width="100%" />
      <h3>Keyhole</h3>
      <p>A self-hosted OpenID Connect identity provider with its own login screen, so applications authenticate against infrastructure I run instead of a third-party auth service. Argon2id credentials, TOTP two-factor with single-use recovery codes, Google sign-in with pre-hijacking-safe account linking, step-up re-authentication, per-IP and per-account rate limiting, and revocable sessions — with an append-only audit trail behind all of it.</p>
      <p>Built deliberately: the OAuth2/OIDC protocol layer is a certified library, while identity storage, credential verification, lockout, second factors, and the interface are mine. Security properties are tested adversarially — account enumeration, token replay, 2FA bypass, and orphaned sessions after account deletion each have a test asserting they fail.</p>
      <p><strong>Private repository &middot; in active development.</strong> <em>Not yet independently reviewed, so there is no public code or demo while that remains true.</em></p>
      <p><code>TypeScript</code> <code>Node.js</code> <code>PostgreSQL</code> <code>OpenID Connect</code> <code>OAuth 2.0</code> <code>React</code> <code>Argon2id</code> <code>TOTP</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/MrrAmissah/fraudcase-gh/main/docs/screenshots/landing.png?v=2026-07-30" alt="FraudCase GH preview" width="100%" />
      <h3>FraudCase GH</h3>
      <p>A privacy-first, AI-assisted tool that turns scattered scam evidence (SMS, WhatsApp, links, Mobile Money receipts) into a structured case file with PII redaction, risk scoring, timelines, and PDF reports.</p>
      <p>
        <a href="https://fraudcase-gh.vercel.app/">Live</a> ·
        <a href="https://github.com/MrrAmissah/fraudcase-gh">Code</a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Express</code> <code>Firebase</code> <code>Gemini</code></p>
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/MrrAmissah/urbanflow-mvp/main/public/social-preview.png" alt="Team Urbanflow project preview" width="100%" />
      <h3>Team Urbanflow</h3>
      <p>AI-powered civic-tech inspection dashboard for classifying drone gutter images, processing batches, and routing uncertain results into human review.</p>
      <p>
        <a href="https://urbanflow-mvp.vercel.app">Live</a> ·
        <a href="https://github.com/MrrAmissah/urbanflow-mvp">Code</a>
      </p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>TensorFlow.js</code> <code>Supabase</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/MrrAmissah/MrrAmissah/main/assets/projects/livelayer-control.png?v=2026-12-18" alt="LiveLayer control dashboard preview" width="100%" />
      <h3>LiveLayer</h3>
      <p>Local-first OBS graphics control surface for live worship and productions, with browser-based control/output, presets, local assets, people, dynamic fields, and scripture lookup.</p>
      <p>
        <a href="https://github.com/MrrAmissah/Live-Layer">Code</a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Vite</code> <code>OBS</code></p>
    </td>
    <td width="50%">
      <img src="./assets/projects/ghana-paye-calculator.png" alt="Ghana PAYE Calculator project preview" width="100%" />
      <h3>Ghana PAYE Calculator</h3>
      <p>Payroll calculator for 2026 GRA bands, SSNIT Tier 1, Tier 3 relief, and printable payslips.</p>
      <p>
        <a href="https://ghana-paye-calculator.vercel.app/">Live</a> ·
        <a href="https://github.com/MrrAmissah/Ghana-Paye-Calculator">Code</a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Tailwind</code> <code>Payroll</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./assets/projects/subnet-calculator.png" alt="Subnet Calculator project preview" width="100%" />
      <h3>Subnet Calculator</h3>
      <p>IPv4 subnet/CIDR utility with binary breakdowns and subnet splitting.</p>
      <p>
        <a href="https://subnet-calculator-jade.vercel.app/">Live</a> ·
        <a href="https://github.com/MrrAmissah/Subnet-Calculator">Code</a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Vite</code> <code>Networking</code></p>
    </td>
    <td width="50%">
      <img src="./assets/projects/ghs-fx-converter.png" alt="GHS FX Converter project preview" width="100%" />
      <h3>GHS FX Converter</h3>
      <p>Live Ghana cedi exchange rates with offline cache for quick daily checks.</p>
      <p>
        <a href="https://ghs-fx-converter.vercel.app">Live</a> ·
        <a href="https://github.com/MrrAmissah/GHS-FX-Converter">Code</a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Vite</code> <code>Live API</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./assets/projects/snip.png" alt="Snip project preview" width="100%" />
      <h3>Snip</h3>
      <p>Full-stack URL shortener with persistent links and click analytics.</p>
      <p>
        <a href="https://snipnow.vercel.app">Live</a> ·
        <a href="https://github.com/MrrAmissah/Link-Shortener">Code</a>
      </p>
      <p><code>Next.js</code> <code>Prisma</code> <code>Neon</code> <code>Tailwind</code></p>
    </td>
    <td width="50%">
      <img src="./assets/projects/modl-storefront.png" alt="MOD.L storefront showing model-making essentials, a flowering tree, and the Landscaping, Woody, and Materials collections" width="100%" />
      <h3>MOD.L</h3>
      <p>A Ghanaian storefront for miniature model-making essentials, with searchable product codes, option variants, customer reviews, and WhatsApp enquiries. Studio supports catalogue management and sales administration.</p>
      <p>
        <a href="https://modlgh.onrender.com">Live</a> ·
        <a href="https://github.com/MrrAmissah/modl">Code</a>
      </p>
      <p><code>Python</code> <code>Django</code> <code>PostgreSQL</code> <code>Cloudflare R2</code> <code>Render</code></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>What I am building toward</h3>
      <p>A portfolio of tools that connects software engineering with Ghanaian business, payments, security, and infrastructure realities.</p>
      <p>
        <a href="mailto:princeamissah0@gmail.com">Start a conversation</a>
      </p>
      <p><code>Product Thinking</code> <code>Systems</code> <code>Delivery</code></p>
    </td>
  </tr>
</table>

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,nodejs,postgres,prisma,tailwind,git,github,vercel,vite" alt="TypeScript, React, Next.js, Node.js, PostgreSQL, Prisma, Tailwind CSS, Git, GitHub, Vercel, and Vite" />
</p>

**Security and networking:** Wireshark, Suricata and Zeek log analysis · Cisco routing and switching (CCNA) · OpenID Connect and OAuth 2.0 · Argon2id and TOTP · ISO/IEC 27001 risk assessment · NIST CSF

## GitHub Snapshot

<div align="center">

<img width="92%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=MrrAmissah&theme=github_dark" alt="Prince Kofi Frimpong Amissah GitHub contribution graph" />

<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MrrAmissah&theme=github_dark" alt="Prince Kofi Frimpong Amissah GitHub stats" />
<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=MrrAmissah&theme=github_dark" alt="Most committed languages" />

</div>

## Contact

I am open to cybersecurity, network security and full-stack opportunities, and to conversations with partners and investors about PayGuard.

- Portfolio: [prince-kofi-amissah.vercel.app](https://prince-kofi-amissah.vercel.app)
- LinkedIn: [linkedin.com/in/prince-kofi-frimpong-amissah](https://www.linkedin.com/in/prince-kofi-frimpong-amissah/)
- Email: [princeamissah0@gmail.com](mailto:princeamissah0@gmail.com)
- GitHub: [github.com/MrrAmissah](https://github.com/MrrAmissah)
