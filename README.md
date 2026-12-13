<img src="https://raw.githubusercontent.com/isaiahrbs/images/main/Images/42Lausanne_Banner_withname.png" alt="42 Lausanne" width="100%">

<h1 align="center">Isaiah Robinson</h1>
<p align="center">
  <a href="https://github.com/isaiahrbs"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3500&pause=900&color=2EA44F&center=true&vCenter=true&width=560&lines=Backend-focused+developer;42+Lausanne+%C2%B7+common+core+completed;TypeScript+%C2%B7+C+%C2%B7+C%2B%2B+%C2%B7+PostgreSQL;Looking+for+a+4-6+month+internship" alt="Backend-focused developer · 42 Lausanne · TypeScript, C, C++, PostgreSQL · Looking for an internship"></a>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/isaiah-robinson011"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:rbs.isaiah@gmail.com"><img src="https://img.shields.io/badge/rbs.isaiah@gmail.com-333?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-internship-2ea44f?style=flat" alt="Open to internship">
</p>

---

I completed the 42 Lausanne common core in December 2026, after starting in October 2024: C and C++ projects written from scratch and reviewed by other students. A shell, an HTTP server, a raycasting engine, thread synchronisation, a Docker infrastructure, and to finish a real-time multiplayer web game built by a team of 5.

On the side I built **Dineza** alone, a restaurant ordering and payment platform.

I'm looking for a **4 to 6 month backend or fullstack internship**, available now. On-site preferred, so I can learn from an experienced team. Based in Lausanne, Swiss and British citizen (no work permit needed). I also want to learn more about security, networking and AI.

## Featured work

### Dineza · restaurant ordering & payments
`TypeScript` `Next.js` `PostgreSQL` `Supabase` `Stripe` `React` · solo project, Mar–Nov 2026 · [dineza.ch](https://www.dineza.ch) · source private · [how it works](https://github.com/isaiahrbs/dineza-overview)

Customers scan a QR code at their table, order and pay from their phone. The restaurant handles orders, kitchen, tables, staff and revenue from a dashboard. 135 database migrations and 100+ API routes.

- Each restaurant's data is isolated with PostgreSQL Row Level Security: a restaurant, a staff member or a customer only reaches their own rows. I later audited the API and tightened policies that were too permissive early on.
- Payments run through Stripe Connect (card and TWINT). The server recomputes every price from the database and never trusts the amount sent by the client.
- Table reservations go through a PL/pgSQL function with a transaction-level advisory lock, so two customers can't book the same slot.
- A watchdog job runs every 5 minutes: it compares what Stripe collected with what the database recorded, repairs orders whose webhook was lost, refunds duplicate charges and alerts me on Telegram. The Telegram bot also takes commands, protected by a PIN: system status, pause online ordering everywhere, block an IP.
- Over 1,100 Vitest tests run in GitHub Actions on every push; API errors are tracked in Sentry.

I abandoned it as a business: it never launched, and the only real payments were my own tests. Building it was the best way to learn how to create, deploy, secure and update a real application, and I keep [dineza.ch](https://www.dineza.ch) online to show what I can build.

### 42 Lausanne projects

| Project | What it is | Stack |
|---|---|---|
| [Webserv](https://github.com/isaiahrbs/Webserv) | HTTP/1.1 server: `select()` event loop, config file, virtual hosts, CGI, uploads. Team of 2 | C++98 |
| [Minishell](https://github.com/isaiahrbs/Minishell) | Bash-like shell: lexer, parser, pipes, redirections, heredoc, signals. Team of 2 | C |
| [Philosophers](https://github.com/isaiahrbs/Philosophers) | Dining philosophers: one thread per philosopher, a monitor thread, mutex-protected forks | C, pthreads |
| [Inception](https://github.com/isaiahrbs/inception42) | NGINX (TLS), WordPress and MariaDB in containers built from Debian | Docker Compose |
| [cub3D](https://github.com/RaulBatista1912/Cub3D) | Raycasting 3D engine. Team of 2 | C, MiniLibX |
| ft_transcendence *(private team repo)* | Real-time multiplayer web game, team of 5. My part: multiplayer networking over Express and Socket.IO (client/server sync, parties, reconnection) and JWT auth in an httpOnly cookie | TypeScript, Socket.IO |

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/isaiahrbs/42-Projects"><img src="https://raw.githubusercontent.com/isaiahrbs/images/main/Images/Github_Cursus.png" alt="All 42 projects with grades" width="100%"></a>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/isaiahrbs/42Piscine"><img src="https://raw.githubusercontent.com/isaiahrbs/images/main/Images/Github_Piscine.png" alt="42 Piscine" width="100%"></a>
    </td>
  </tr>
</table>

## Skills

<p>
  <img src="https://skillicons.dev/icons?i=c,cpp,ts,js,html,css,bash,git,github,vscode" alt="Languages and tools"><br>
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,windows,apple,docker" alt="Systems">
</p>

**What I use the most:** C, C++, TypeScript, Git, Linux, Bash

**What I've used in my projects:** PostgreSQL and Supabase, Next.js, React, Tailwind CSS, Stripe, Node.js, Express, Socket.IO, JWT, Docker and Docker Compose, GitHub Actions, Vitest, Valgrind, GDB

## How I work with AI

I build with Claude Code every day. I decide what to build and how it should work, test the result and read the changes before they go in. It's also how I learn: each feature of Dineza taught me something new about databases, deployment or security.

## Activity

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=isaiahrbs&layout=compact&theme=transparent&hide_border=true" height="150" alt="Top languages">
  <img src="https://github-readme-stats.vercel.app/api?username=isaiahrbs&show_icons=true&theme=transparent&hide_border=true&count_private=true" height="150" alt="GitHub stats">
</div>

## Languages

English and French (both native) · German (a little, and I want to learn it)
