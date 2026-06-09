# Example: Poppler Gap In A PDF Reading Task

## Observed Detour

A user asked an agent to read a PDF.

During the task, the agent discovered the local environment did not have:

- `pdfinfo`
- `pdftotext`

The agent did not stop. It fell back to a Python PDF library and wrote a
temporary extraction script.

## Decision

This is usually not a reason to create a new PDF skill.

It is better treated as an environment capability gap:

- PDFs, papers, reports, and filings are common high-value inputs.
- `pdfinfo` and `pdftotext` are mature command-line tools.
- A Python fallback can work, but it may be slower, more brittle, and noisier in the trace.

## Smallest Durable Form

- Form: `install_tool` + `skill_preflight`
- Tool: Poppler
- Example commands:

```bash
brew install poppler
pdfinfo -v
pdftotext -v
```

## Recommended Landing Places

- Environment: install Poppler so `pdfinfo` and `pdftotext` are available.
- Skill: update the relevant reading or PDF workflow to probe Poppler first.
- Fallback: keep the Python extraction path, but record why fallback was used.

## Verification Signals

- `which pdfinfo` returns an executable path.
- `which pdftotext` returns an executable path.
- `pdfinfo -v` and `pdftotext -v` print versions.
- The next PDF task trace shows Poppler as the preferred path, or clearly says why it fell back.

## Out Of Scope

- Do not create an independent PDF skill just because `pdfinfo` was missing.
- Do not mix OCR into this gap. OCR needs different tools, such as `ocrmypdf` or `tesseract`.
- Do not treat a temporary worktree setup issue as a durable main-environment fact.
