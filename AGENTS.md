# Repository Guidelines

## Project Structure & Module Organization
- `src/` holds the TypeScript source (`src/index.ts` is the CLI entry point).
- `dist/` is the compiled output from `tsc` (do not edit by hand).
- `package.json` defines scripts and dependencies; `tsconfig.json` controls TS compilation.
- `node_modules/` is installed dependencies and should stay out of commits.

## Build, Test, and Development Commands
- `npm run build` compiles TypeScript into `dist/`.
- `npm run start` runs the compiled CLI from `dist/index.js`.
- `npm run dev` runs the CLI directly from `src/` using `tsx` for fast iteration.
- After any AI edit or code addition, run `npm run build` to validate the build output.

## Coding Style & Naming Conventions
- Indentation: 2 spaces (see `.editorconfig`).
- Line endings: LF; trim trailing whitespace; final newline required.
- TypeScript in ESM mode (`"type": "module"`). Prefer explicit `node:` imports like `node:fs`.
- Keep CLI flags kebab-case (e.g., `--working-dir`) and support short aliases when useful.

## Testing Guidelines
- No automated tests are defined yet. If you add tests, document the runner and add a `npm test` script.
- Keep test file names descriptive (e.g., `src/__tests__/cli.test.ts`) once a framework is chosen.

## Commit & Pull Request Guidelines
- Commit history uses short, imperative, capitalized subjects (e.g., “Add editorconfig and gitattributes”).
- Keep commits focused and describe the user-facing effect.
- PRs should include a brief summary, how to validate (commands), and note any new CLI flags or behavior changes.

## Configuration Tips
- The CLI scans the working directory by default; use `--working-dir`/`-C` to point elsewhere.
- Avoid committing generated artifacts in `dist/` unless release packaging requires it.
