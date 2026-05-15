# TechJourney Agent Notes

## Workspace Shape
- This is a small demo workspace with loose, single-file examples rather than a packaged app.
- Treat each file independently unless the user asks for a broader cleanup.

## What To Focus On
- [calculator.html](calculator.html) is the main working page and is standalone.
- [todo.js](todo.js), [demo.js](demo.js), and [main.py](main.py) look like scratch or learning files and may be incomplete.

## Working Rules
- Prefer the smallest local change that solves the request.
- Do not add dependencies, build tooling, or framework scaffolding unless the user asks for it.
- Validate browser work by opening the HTML page directly or through a simple local HTTP server.
- Validate script changes with the narrowest direct run available.

## Current Constraints
- There is no package manager, test runner, or project config in this workspace.
- Keep edits simple and preserve the existing plain-file style.