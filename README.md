<div align="center">

# Hi, I'm Akif Keklik 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-akifkeklik-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/akifkeklik)
[![Medium](https://img.shields.io/badge/Medium-articles-000000?logo=medium&logoColor=white)](https://medium.com/@akifkeklik)
[![DEV.TO](https://img.shields.io/badge/DEV.TO-articles-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/akifkeklik)
![Profile Views](https://komarev.com/ghpvc/?username=akifkeklik&color=0e75b6&style=flat-square&label=PROFILE+VIEWS)

</div>

I build complete products, backend to web, with tests and CI from the first commit. I care about financial
correctness, data isolation between users and tenants, and AI features that stay honest when the model is
unavailable.

**How I work:** no claim without a test, every change through a reviewed pull request, decisions written down.

<table>
  <tr><td><b>Languages</b></td><td><b>Java</b> · Python · Typescript · JavaScript</td></tr>
  <tr><td><b>Frameworks</b></td><td><b>Spring Boot</b> · Next.js · Vue 3 </td></tr>
  <tr><td><b>Data and delivery</b></td><td><b>MySQL</b> · PostgreSQL · Docker · GitHub Actions</td></tr>
</table>

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/akifkeklik/jeweler-pro"><img src="https://raw.githubusercontent.com/akifkeklik/jeweler-pro/main/docs/images/dashboard.png" alt="Jeweler Pro dashboard" /></a>
      <h3><a href="https://github.com/akifkeklik/jeweler-pro">Jeweler Pro</a></h3>
      <p>Point of sale, stock and accounting for jewellery shops in Turkey.</p>
      <ul>
        <li>Gram pricing at live gold prices, <b>double-entry ledger</b>, one transaction per sale</li>
        <li>BigInt money math, tenant isolation on every query</li>
        <li><b>700+ tests</b>, end-to-end and accessibility checks on every pull request</li>
      </ul>
      <p><a href="https://jeweler-pro.vercel.app"><b>▶ Live demo</b></a> · <a href="https://medium.com/@akifkeklik/bir-kuyumcu-y%C3%B6netim-sistemi-geli%C5%9Ftirmek-finansal-do%C4%9Fruluk-veri-tutarl%C4%B1l%C4%B1%C4%9F%C4%B1-ve-ger%C3%A7ek-d%C3%BCnya-0aba9a233717">Article</a> · Vue 3 · Express 5 · MongoDB</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/akifkeklik/libris"><img src="https://raw.githubusercontent.com/akifkeklik/libris/main/docs/screenshots/home-desktop.png" alt="Libris home page" /></a>
      <h3><a href="https://github.com/akifkeklik/libris">Libris</a></h3>
      <p>Remember what you read: takeaways become AI recall questions, spaced review brings them back.</p>
      <ul>
        <li>Grounded AI answers from the catalogue (pgvector + Gemini), labelled fallback when offline</li>
        <li>Row-level security tested as two readers; Kindle, Readwise and Goodreads import</li>
        <li><b>1,300+ tests</b>, migrations validated on real PostgreSQL in CI</li>
      </ul>
      <p><a href="https://libris-pink.vercel.app"><b>▶ Live demo</b></a> · <a href="https://medium.com/@akifkeklik/rag-sistemleri-ger%C3%A7ekte-nas%C4%B1l-%C3%A7al%C4%B1%C5%9F%C4%B1r-5b7fb0436d14">Article</a> · Next.js · Flask · Supabase</p>
    </td>
  </tr>
</table>

## More projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[hospital-management-system](https://github.com/akifkeklik/hospital-management-system)** · [demo](https://hospital-management-system-rho-flax.vercel.app/) | Patient, doctor and admin workflows in eight languages: appointments, examinations, leave, AI department routing. [Postmortem of a production outage](https://medium.com/@akifkeklik/kod-de%C4%9Fi%C5%9Fmedi%C4%9Fi-halde-site-neden-%C3%A7%C3%B6kt%C3%BC-bir-hastane-randevu-sisteminden-ger%C3%A7ek-dersler-f712205ec386) | Java · Spring Boot · Next.js · MySQL |
| **[e-commerce](https://github.com/akifkeklik/e-commerce)** · [demo](https://e-commerce-pi-ten-60.vercel.app) | Full-stack shop: Next.js storefront on a Spring Boot API; row-locked stock, discount codes, payments with refunds, moderated reviews; tokens kept in httpOnly cookies | Java · Spring Boot · PostgreSQL · Next.js · TypeScript |
| **[weather-forecast-app](https://github.com/akifkeklik/weather-forecast-app)** · [demo](https://weather-forecast-app-gamma-seven.vercel.app) | Current weather and a five-day forecast by city; server-side Open-Meteo calls (no API key), caching and request coalescing | Next.js · TypeScript |
| **[scaled-decimal](https://github.com/akifkeklik/scaled-decimal)** · open-source library | Exact BigInt decimal arithmetic for money, extracted from the Jeweler Pro ledger: strict parsing, seven rounding modes, exact allocation; zero dependencies, CI on Node 18–24 | JavaScript · TypeScript types · node:test |
| **[data-analysis-and-ml](https://github.com/akifkeklik/data-analysis-and-ml)** | Two data projects: Amazon best-seller analysis (2009–2019) with a filterable Streamlit dashboard, and home price prediction comparing a baseline, linear regression and gradient boosting on a held-out test set (test R² 0.90) | Python · pandas · scikit-learn · SciPy · Streamlit |
| **[voice-interview-assistant](https://github.com/akifkeklik/voice-interview-assistant)** | Real-time Turkish voice assistant for mock AI-engineering interviews: JSON question bank, follow-ups on vague answers, transcript and response-latency logging, scored feedback written by Gemini | Python · ElevenLabs Agents · Gemini · pytest |

## Writing

Engineering write-ups on [Medium](https://medium.com/@akifkeklik), in Turkish, each about one of the projects above.

- [Building a jeweller management system: financial accuracy and data consistency](https://medium.com/@akifkeklik/bir-kuyumcu-y%C3%B6netim-sistemi-geli%C5%9Ftirmek-finansal-do%C4%9Fruluk-veri-tutarl%C4%B1l%C4%B1%C4%9F%C4%B1-ve-ger%C3%A7ek-d%C3%BCnya-0aba9a233717) · Jeweler Pro
- [How RAG systems really work: embeddings, pgvector and AI evaluation](https://medium.com/@akifkeklik/rag-sistemleri-ger%C3%A7ekte-nas%C4%B1l-%C3%A7al%C4%B1%C5%9F%C4%B1r-5b7fb0436d14) · Libris
- [Why did the site go down when the code had not changed?](https://medium.com/@akifkeklik/kod-de%C4%9Fi%C5%9Fmedi%C4%9Fi-halde-site-neden-%C3%A7%C3%B6kt%C3%BC-bir-hastane-randevu-sisteminden-ger%C3%A7ek-dersler-f712205ec386) A production postmortem · hospital-management-system
