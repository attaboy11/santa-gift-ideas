# TASKS.md

## Current objective
Build V1 of Ciprian's website.

## Success definition
A polished, deployable V1 that:
- presents a strong homepage,
- includes About, Projects, Writing, Contact, and Now pages,
- uses MDX-backed content for projects and writing,
- has working SEO basics,
- has a usable contact path,
- is clean, fast, and maintainable.

## Out of scope for V1
- user accounts
- database
- admin dashboard
- comments
- newsletter
- payment flows
- complex animations
- headless CMS
- analytics beyond a minimal privacy-friendly setup
- multilingual support

## Parallel workstreams

### Stream A — Foundation and architecture
Deliver:
- Next.js + TypeScript + Tailwind setup
- base layout
- header/footer/navigation
- site config
- metadata helpers
- sitemap and robots
- clean route scaffolding

Acceptance criteria:
- app boots locally
- all required routes exist
- nav works
- build passes
- metadata helper is reused across pages
- no dead imports or unused scaffolding

### Stream B — Content system
Deliver:
- MDX content architecture
- typed frontmatter/content parsing
- project index + project detail rendering
- writing index + article detail rendering
- sample content entries for 3 projects and 2 articles

Acceptance criteria:
- adding a new MDX file creates a new card/page without changing route logic
- content is sorted predictably
- project and article pages render title, description, body, status/date metadata
- broken frontmatter fails loudly or safely

### Stream C — UI and page implementation
Deliver:
- homepage
- about page
- projects page
- writing page
- contact page
- now page
- reusable cards and section components

Acceptance criteria:
- homepage includes hero, credibility strip, featured projects, featured writing, focus section, CTA
- all pages are readable and visually consistent
- layout works on mobile and desktop
- no obviously unfinished placeholder sections

### Stream D — Testing and quality
Deliver:
- smoke tests for route availability
- at least one content rendering test
- lint and typecheck scripts
- deployment sanity notes in RUNBOOK

Acceptance criteria:
- test suite runs successfully
- lint passes
- typecheck passes
- build passes
- RUNBOOK contains setup and deploy steps

## Page requirements

### Home
Must include:
- strong hero
- short positioning statement
- 3 clear CTAs/pathways
- credibility strip
- 3 featured projects
- 2 latest writing pieces
- current focus section
- contact CTA

### About
Must include:
- concise positioning intro
- current areas of work
- how Ciprian thinks / works
- what he is building toward

### Projects
Must include:
- project listing
- filtering optional, not required
- each card shows title, summary, category, status

### Project detail
Must include:
- problem
- why it matters
- Ciprian’s role
- stack / method
- status
- next step

### Writing
Must include:
- article listing with title, summary, date, tags optional

### Contact
Must include:
- direct email path
- simple intro sentence
- optional form only if implemented safely and cleanly

### Now
Must include:
- current focus
- current learning
- exploration areas
- explicit non-focus section

## Initial content inventory
Projects:
1. BMU Fault Finder
2. AI Diagnostic Companion for Engineers
3. This Website V1

Writing:
1. What AI Actually Changes in Engineering Workflows
2. Why Troubleshooting Beats Memorisation

## Quality bar
This must feel like:
- serious builder energy
- not influencer energy
- not corporate brochure energy
- not a template with Ciprian’s name pasted on it

## Final acceptance
Before marking V1 complete, verify:
- `npm run lint`
- `npm run typecheck`
- `npm run test`
- `npm run build`

Then provide:
- brief launch summary
- files changed
- known limitations
- recommended V1.1 roadmap
