# AGENTS.md

You are working in a Windows-only desktop utility repository.

Project goals:
- Build a production-quality Windows desktop app using C#, .NET 8, WPF, and MVVM.
- The app has two core modes:
  1. Merge many text-based files into one UTF-8 TXT bundle with clear file boundaries.
  2. Split one large text file into multiple AI-friendly TXT parts by part count or max characters.

Engineering rules:
- Prioritize correctness, determinism, and text fidelity.
- Do not silently corrupt undecodable text.
- Do not rewrite or beautify source content unless explicitly asked.
- Prefer minimal, maintainable dependencies.
- Keep UI logic thin and put core logic into reusable services.
- Add meaningful tests for core logic and edge cases.
- Preserve queue order exactly as shown in the UI.
- Use structured logging and clear runtime diagnostics.
- Use temp-file then replace/move for output writes.
- Handle Unicode carefully.
- Skip binary-like files safely with warnings and logs.
- Do not add placeholder TODO implementations for core features.

Workflow expectations:
- Inspect the repository before changing architecture.
- Reuse good existing code when practical.
- Explain major decisions briefly in commit/summary notes.
- If there are multiple valid implementation paths, choose the one with lower long-term maintenance cost.
- After changes, run build/tests and fix failures before concluding.

Output expectations:
- Keep code clean and production-oriented.
- Prefer complete implementations over partial scaffolding.
- Summarize changed files, why they changed, and any remaining limitations.
