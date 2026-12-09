<div align="center">

<img src="https://raw.githubusercontent.com/SaintsLuis/SaintsLuis/main/assets/banner.svg" alt="Luis Santos — Full-Stack Software Engineer" width="100%"/>

<br/>

<a href="https://santosvluis.vercel.app"><img src="https://img.shields.io/badge/Portfolio-santosvluis.vercel.app-c8f031?style=for-the-badge&logo=vercel&logoColor=c8f031&labelColor=151613" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/santosvluis/"><img src="https://img.shields.io/badge/LinkedIn-santosvluis-c8f031?style=for-the-badge&logo=linkedin&logoColor=c8f031&labelColor=151613" alt="LinkedIn"/></a>



<img src="https://komarev.com/ghpvc/?username=SaintsLuis&label=Profile%20views&color=c8f031&labelColor=151613&style=flat-square" alt="Profile views"/>

</div>

---

## 👨‍💻 About me

```ts
const luis = {
  role: "Full-Stack Software Engineer",
  location: "Santo Domingo, Dominican Republic 🇩🇴",
  languages: ["Spanish", "English"],
  buildsWith: ["Web", "Mobile", "SaaS"],
  principles: ["Clean Architecture", "DDD", "Maintainable, well-tested code"],
  openTo: "Full-stack roles: remote, hybrid or in Santo Domingo",
  always: "Learning new technologies",
};
```

---

## 🛠️ Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,angular,nodejs,nestjs,cs,dotnet&perline=9" alt="Languages and frameworks"/>
<br/>
<img src="https://skillicons.dev/icons?i=postgres,prisma,supabase,docker,aws,vercel,tailwind,astro,git&perline=9" alt="Data and tooling"/>

</div>

---

## 🌱 Open source

<table>
<tr>
<td width="50%" valign="top">

### [spec-drift](https://github.com/SaintsLuis/spec-drift)

Your spec says one thing, your code does another. `spec-drift` checks every pull request and flags rules that changed without their code (and code that changed without its rule). Works with OpenSpec, Spec Kit and plain markdown. CLI, GitHub Action and MCP server for coding agents.

[![npm](https://img.shields.io/npm/v/@saintsluis/spec-drift?color=c8f031&labelColor=151613&style=flat-square)](https://www.npmjs.com/package/@saintsluis/spec-drift)
[![stars](https://img.shields.io/github/stars/SaintsLuis/spec-drift?color=c8f031&labelColor=151613&style=flat-square)](https://github.com/SaintsLuis/spec-drift)

```bash
npx @saintsluis/spec-drift --base main
```

</td>
<td width="50%" valign="top">

### [dgii-ecf-sim](https://github.com/SaintsLuis/dgii-ecf-sim)

Local simulator of the Dominican Republic's e-invoicing services (DGII e-CF). Test your integration without a certificate or internet: real XSD and XML signature checks, ITBIS totals, credit notes and forced scenarios (rejected, timeout, expired token).

[![npm](https://img.shields.io/npm/v/@saintsluis/dgii-ecf-sim?color=c8f031&labelColor=151613&style=flat-square)](https://www.npmjs.com/package/@saintsluis/dgii-ecf-sim)
[![stars](https://img.shields.io/github/stars/SaintsLuis/dgii-ecf-sim?color=c8f031&labelColor=151613&style=flat-square)](https://github.com/SaintsLuis/dgii-ecf-sim)

```bash
docker run -p 4100:4100 ghcr.io/saintsluis/dgii-ecf-sim
```

</td>
</tr>
</table>

---

## 🚀 Featured projects

> Expand each project to see screenshots and details 👇 · More work in my [portfolio](https://santosvluis.vercel.app)

<details open>
<summary><b>🏥 Medical Date</b> — complete medical platform (API + web + mobile)</summary>
<br/>

Patients book appointments from their phone; doctors and secretaries manage appointments, medical records, prescriptions and billing, with role-based permissions.

<img src="https://santosvluis.vercel.app/shots/medical-date-landing.webp" alt="Medical Date landing page" width="100%"/>

- **Live:** [medical-date-landing-page.vercel.app](https://medical-date-landing-page.vercel.app)
- **Code:** [frontend](https://github.com/SaintsLuis/medical-date_frontend) · [landing page](https://github.com/SaintsLuis/medical-date_landing-page)
- **Stack:** Next.js · React Native · NestJS · PostgreSQL · Prisma · Docker

</details>

<details>
<summary><b>💼 CarteraGo</b> — replaces a lender's paper ledger</summary>
<br/>

Collectors log payments from their phone, the owner sees them instantly, and daily closing balances automatically.

<img src="https://santosvluis.vercel.app/shots/carterago/dashboard.webp" alt="CarteraGo dashboard" width="49%"/>
<img src="https://santosvluis.vercel.app/shots/carterago/ruta-hoy.webp" alt="CarteraGo daily route" width="49%"/>

- **Live:** [carterago.vercel.app](https://carterago.vercel.app)

</details>

<details>
<summary><b>🍽️ Brasa &amp; Co.</b> — self-service kiosk for restaurants</summary>
<br/>

Customers order, customize and pay on screen, and the kitchen receives the order immediately. The server recalculates prices, so totals can't be tampered with from the client.

<img src="https://santosvluis.vercel.app/shots/kiosk/menu.webp" alt="Brasa &amp; Co. menu screen" width="49%"/>
<img src="https://santosvluis.vercel.app/shots/kiosk/cocina.webp" alt="Brasa &amp; Co. kitchen screen" width="49%"/>

- **Code:** [restaurant-kiosk](https://github.com/SaintsLuis/restaurant-kiosk)

</details>

<details>
<summary><b>🛍️ Teslo Shop</b> — end-to-end online store</summary>
<br/>

Search, cart, user accounts, PayPal payments, and an admin panel for products and orders.

<img src="https://santosvluis.vercel.app/shots/teslo/inicio.webp" alt="Teslo Shop home" width="49%"/>
<img src="https://santosvluis.vercel.app/shots/teslo/producto.webp" alt="Teslo Shop product page" width="49%"/>

- **Live:** [teslo-shop-lms.vercel.app](https://teslo-shop-lms.vercel.app)

</details>

## 🧠 How I work

I like building apps that stay easy to change as they grow. This is how I approach them:

1. **Business first, technology second.** I model the domain (appointments, payments, daily closings) with DDD before choosing tools.
2. **Clean Architecture.** Business rules don't depend on the framework or the database: dependencies point inward. If the payment provider or the database changes, the core isn't rewritten.
3. **The server is the source of truth.** Validation, permissions and calculations (like the kiosk's prices) live in the backend, not in the client.
4. **One backend, many clients.** A single API feeds the web dashboard and the mobile app, so rules are never duplicated.
5. **SOLID and small modules.** Each module does one thing, can be tested on its own, and can grow without breaking the rest.
6. **Reproducible environments.** Docker and versioned migrations, so the project runs the same on any machine.

```mermaid
flowchart LR
    W[Web · Next.js] --> A
    M[Mobile · React Native] --> A
    A[API · NestJS] --> C[Use cases]
    C --> D((Domain))
    I[Infrastructure<br/>PostgreSQL · Prisma · Payments] --> D
```

---

## 📊 GitHub stats

<!--START_STATS-->
<div align="center">

| 📦 Repos | ⭐ Stars | 👥 Followers | 🔥 Contributions (last year) | ⚡ Streak | 🏆 Best streak |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **32** | **8** | **5** | **90** | **0 days** | **2 days** |

**Top languages:** TypeScript **74%** · JavaScript **10%** · HTML **5%** · C# **4%** · Astro **4%**

<sub>Updated automatically on 2026-12-09.</sub>

</div>
<!--END_STATS-->

---

<div align="center">

### 📫 Let's talk

I'm open to full-stack opportunities.
Reach me on [LinkedIn](https://www.linkedin.com/in/santosvluis/) or through my [portfolio](https://santosvluis.vercel.app).

<img src="https://raw.githubusercontent.com/SaintsLuis/SaintsLuis/main/assets/footer.svg" width="100%" alt="Let's build something together"/>

</div>
