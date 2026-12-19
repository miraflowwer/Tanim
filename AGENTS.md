# TANIM

Use Node.js 20+, pnpm 9.15.9 and Python 3.11+.
The frontend has its own lockfile.
The local app uses FastAPI and SQLite.
The hosted demo uses a static data bundle.

## Checks

- Install frontend packages with `pnpm install:frontend`.
- Run `pnpm lint:frontend` for TypeScript.
- Run `pnpm --dir frontend test` for drafts and the static API.
- Run `pnpm build` to build the frontend.

## Data and interface

Keep historical PSA observations distinct from local plans.
Preserve missing observations separately from zero values.
Keep planting areas in tenths of a hectare.
Preserve English and Tagalog labels when editing shared controls.
Check the header at 320 px with both language controls visible.
Keep interactive targets at least 44 px wide and tall.
Scope plant animations to the brand mark.

## Walkthroughs

Keep the README focused on decisions visitors can try.
Use captioned GIFs of the working demo for featured workflows.
Keep FAQ answers in individual details elements.
Omit directory trees and repository structure sections.
Check relative media links after renaming assets.
