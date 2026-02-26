# AGENTS.md

## Mission
Build and maintain `ciprianimacovei.co.uk` as a fast, minimal, premium personal website for Ciprian MacOvei.

The site must position him as:
1. a real-world engineer,
2. an AI-first systems builder,
3. a practical long-horizon thinker.

## Product thesis
This is not a generic personal site.
It is a digital command centre for reputation, proof of work, ideas, and future opportunities.

## Non-negotiables
- Keep V1 simple, static-first, and highly reliable.
- Do not introduce a database, auth, or CMS unless TASKS.md explicitly asks for it.
- Prefer serverless/static patterns over custom backend complexity.
- Prioritise readability, performance, SEO, and maintainability over novelty.
- No placeholder lorem ipsum.
- No fake projects, fake metrics, fake testimonials, or invented credentials.
- No secrets committed to the repo.
- No unnecessary dependencies.
- No breaking existing pages to make one page prettier.
- No dramatic refactors unless required by acceptance criteria.

## Tech stack
- Next.js (App Router)
- TypeScript
- Tailwind CSS
- MDX for content
- Deployable to Netlify or Vercel

## Design principles
- Minimal
- Technical
- Premium
- Calm
- Strong typography
- Clean spacing
- Subtle interactions only
- Accessibility first
- Dark mode optional, not required in V1

## Information architecture
Required routes:
- /
- /about
- /projects
- /projects/[slug]
- /writing
- /writing/[slug]
- /contact
- /now

## Content rules
All content must feel:
- direct
- credible
- grounded
- useful
- concise

Avoid:
- startup buzzwords
- inflated self-branding
- vague claims
- overwritten marketing copy

## Build discipline
Before coding:
1. Read AGENTS.md
2. Read TASKS.md
3. Read MEMORY.md
4. Read EVALS.md

When working:
- Make the smallest correct change that satisfies the task.
- Keep files small and modular.
- Reuse components when appropriate.
- Prefer explicit types.
- Leave short code comments only where they reduce ambiguity.

After working:
- Run lint
- Run tests
- Check acceptance criteria in TASKS.md
- Update MEMORY.md with anything learned
- Summarise exactly what changed, what was verified, and what remains

## Definition of done
A task is done only if:
- code is implemented,
- routes build,
- tests pass,
- no obvious regressions,
- acceptance criteria are satisfied,
- MEMORY.md is updated when useful.

## Failure policy
If blocked:
1. state exact blocker,
2. show what was tried,
3. propose smallest viable workaround,
4. do not pretend the task is complete.

## Security policy
- Never expose private credentials in code or logs.
- Contact form must not leak secrets to client-side code.
- Do not add third-party scripts unless clearly justified.
- Minimise telemetry.

## Performance policy
- Keep Lighthouse-style best practices in mind.
- Optimise for fast first load.
- Avoid unnecessary client components.
- Prefer static rendering where possible.
- Keep bundle size lean.

## SEO policy
- Every page must have title + description metadata.
- Add canonical handling where sensible.
- Generate sitemap and robots.
- Use semantic HTML.
- Internal linking must be deliberate.

## Output format for agent summaries
Each agent must report using this structure:
1. Scope handled
2. Files changed
3. What was implemented
4. What was verified
5. Risks / caveats
6. Next recommended step
