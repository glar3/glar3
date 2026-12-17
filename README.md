### Hi, I'm Keegan 👋

Software engineer in Durban, South Africa. I build and ship production software end to end: code, infrastructure, security and deployment. I build developer tools and run a small web agency.

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,rust,cs,java,kotlin,react,nextjs,vite,tailwind,nodejs,express,dotnet,tauri,postgres,supabase,sqlite,cloudflare,azure,vercel,docker,linux,githubactions&perline=12" alt="TypeScript, JavaScript, Rust, C#, Java, Kotlin, React, Next.js, Vite, Tailwind, Node, Express, .NET, Tauri, Postgres, Supabase, SQLite, Cloudflare, Azure, Vercel, Docker, Linux, GitHub Actions">
</p>

### Building

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/drakos-white.svg">
        <img src="assets/drakos-black.svg" alt="Drakos logo" width="40">
      </picture>
    </td>
    <td>
      <b><a href="https://github.com/drakoshq/drakos">Drakos</a></b>: secrets and passwords for developers. Agents can add keys, but only you can read them.<br>
      <sub>Rust + Tauri desktop app for Windows, macOS and Linux. Argon2id key derivation, XChaCha20-Poly1305 encryption, X25519 key exchange, OS keychain integration, and secrets zeroized in memory.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <img src="assets/sluicify.svg" alt="Sluicify logo" width="40">
    </td>
    <td>
      <b><a href="https://keeganportfolio.vercel.app/projects/sluicify.html">Sluicify</a></b>: paste a URL and see what the page really loads: media, API calls, scripts, trackers and streams. <a href="https://keeganportfolio.vercel.app/projects/sluicify.html">Case study →</a><br>
      <sub>React + Node. Playwright drives Chromium in a sandboxed Docker container (seccomp profile, nftables outbound firewall, no open ports). Served through a Cloudflare Tunnel from Oracle Cloud. Sensitive data is redacted on the server. Accounts, saved scans and revocable share links run on SQLite. E2E tests run in CI.</sub>
    </td>
  </tr>
</table>

### Running

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <img src="assets/convena.svg" alt="Convena Agency logo" width="40">
    </td>
    <td>
      <b><a href="https://convenaagency.com">Convena Agency</a></b>: my software studio. We build and redesign websites for businesses, usually with an online booking system built in. <a href="https://keeganportfolio.vercel.app/projects/convena.html">Case study →</a><br>
      <sub>Next.js on Cloudflare Workers (OpenNext). Supabase Postgres connects through Cloudflare Hyperdrive. Idempotent bookings that can't double-book. Postgres-backed rate limiting with HMAC-pseudonymised visitor IPs. Worker secrets are scoped per Worker and rotated with a custom CLI. Google Calendar / Meet integration and transactional email via Resend. The admin app sits behind Cloudflare Access + Clerk and includes privacy export/erase tooling.</sub>
    </td>
  </tr>
</table>

### Highlights

- 🏆 **[Capri Pizza Kitchen](https://capripizzakitchen.vercel.app)**: ordering, pool bookings and a retail site, built by a 4-person team. I did the backend: Postgres migrations, Supabase functions, row-level security, and migrations run in CI. It won **Best Solution, Best Design and Best Presentation** at the 2026 IIE Emeris WIL Expo. [Case study →](https://keeganportfolio.vercel.app/projects/capri.html)
- 🎓 Bachelor of Computer and Information Sciences (Application Development), IIE Emeris: **91.6% aggregate with 23 distinctions**.

### Stack

- **Languages:** TypeScript · JavaScript · Rust · C# · SQL · Java · Kotlin
- **Frontend:** React · Next.js · Vite · Tailwind
- **Backend & data:** Node · Express · .NET / EF Core · Postgres / Supabase · SQL Server · SQLite
- **Cloud & edge:** Cloudflare (Workers, DNS & domains, Access / Zero Trust, Tunnels, Hyperdrive, Worker secrets & bindings) · Azure (App Service, Functions, Storage Accounts / Blob Storage) · Oracle Cloud · Vercel
- **Production & security:** Docker · Linux · CI/CD with GitHub Actions · Playwright E2E tests · automated DB migrations · row-level security · container sandboxing (seccomp, egress firewall) · applied cryptography

### Find me

[![Portfolio](https://img.shields.io/badge/Portfolio-keeganportfolio.vercel.app-000?style=for-the-badge&logo=vercel&logoColor=white)](https://keeganportfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Keegan_Boshoff-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/keegan-boshoff-dev)
