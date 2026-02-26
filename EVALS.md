# EVALS.md

## Goal
Prevent fake-done outcomes.

## Required checks

### Route checks
- / returns 200
- /about returns 200
- /projects returns 200
- /writing returns 200
- /contact returns 200
- /now returns 200

### Content checks
- project cards render from MDX content
- article cards render from MDX content
- project detail page renders title and body
- writing detail page renders title and body

### Metadata checks
- homepage title present
- page descriptions present
- sitemap generated
- robots generated

### UI checks
- navigation visible
- footer visible
- homepage hero visible
- featured sections visible
- mobile layout not broken

### Regression checks
- adding a new MDX file should not require new route code
- deleting one content file should not break unrelated pages
- no hydration mismatch on core routes

## Human review questions
- Does the site feel credible?
- Does it clearly show who Ciprian is?
- Is the homepage too vague?
- Is any section trying too hard?
- Would a serious technical person trust this after 60 seconds?
