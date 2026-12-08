<!-- prettier-ignore -->
<div align="center">

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│               ██████╗ ████████╗ ███╗   ███╗  ██████╗                │
|              ██╔════╝ ╚══██╔══╝ ████╗ ████║ ██╔════╝                │
│              ██║  ███╗   ██║    ██╔████╔██║ ██║                     │
│              ██║   ██║   ██║    ██║╚██╔╝██║ ██║                     │
│              ╚██████╔╝   ██║    ██║ ╚═╝ ██║ ╚██████╗                │
│               ╚═════╝    ╚═╝    ╚═╝     ╚═╝  ╚═════╝                │
│                                                                     │
│                    Graduate Texts in Minecraft                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Community-driven open textbook on Technical Minecraft.**

Tutorials · Mechanics Explanations · Source-Code Analysis

[![Website](https://img.shields.io/badge/▸_beta.techmc.wiki-60708F?style=flat-square&labelColor=4A5A78)](https://beta.techmc.wiki)
[![Discussions](https://img.shields.io/badge/▸_Discussions-60708F?style=flat-square&labelColor=4A5A78)](https://github.com/orgs/gtmchq/discussions)
[![License](https://img.shields.io/badge/Articles-CC--BY--NC--SA%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

</div>

---

### `>> ABOUT`

GTMC is an open, community-driven knowledge base for the technical side of Minecraft — redstone, game mechanics, and engine internals. We write the textbook that the community deserves: rigorous, accessible, and free.

All content is collaboratively written, openly reviewed, and published under Creative Commons.

---

### `>> REPOSITORIES`

| Repository | Description |
| :--- | :--- |
| [`gtmc`](https://github.com/techmc-wiki/gtmc) | The website — Next.js 16, React 19, TypeScript. The reader, draft editor, and content pipeline. |
| [`articles`](https://github.com/gtmchq/articles) | Article storage — Markdown chapters, frontmatter schema, custom extensions. The textbook content. |
| [`translation`](https://github.com/gtmchq/translation) | AI-assisted translation workflow — Minecraft-context-aware, integrated with TechMC glossary. |
| [`features`](https://github.com/gtmchq/features) | Feature reports and data for the GTMC website. |
| [`discussions`](https://github.com/gtmchq/discussions) | Organization discussion panel. |

---

### `>> CONTRIBUTE`

We welcome writers, translators, reviewers, and developers.

- **Write an article** — Sign in at [beta.techmc.wiki](https://beta.techmc.wiki), draft in the browser editor, and submit. Or fork [`articles`](https://github.com/gtmchq/articles) and open a PR.
- **Improve the site** — Check open issues on [`gtmc`](https://github.com/gtmchq/gtmc/issues). The stack is Next.js + TypeScript + Tailwind.
- **Translate** — Help bring technical Minecraft knowledge across language barriers.
- **Review** — Fact-check mechanics, verify redstone builds, improve clarity.

> [!TIP]
> Read [`CONTRIBUTING.md`](https://github.com/gtmchq/articles/blob/main/CONTRIBUTING.md) in the articles repo before your first submission.

---

### `>> TECH STACK`

```
Framework     Next.js 16 (App Router) + React 19
Language      TypeScript
Styling       Tailwind CSS v4 + custom blueprint tokens
Content       Markdown + remark/rehype, KaTeX, Shiki
Auth          NextAuth v5 (GitHub)
Database      Prisma + Supabase Postgres
i18n          next-intl (en, zh)
Hosting       Vercel
```

---

<div align="center">

<sub>Code: Apache-2.0 · Articles: CC BY-NC-SA 4.0</sub>

<sub>Built by the Technical Minecraft community. 🧱</sub>

</div>
