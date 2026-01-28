## TASKS

- [ ] **[TASK-001]** Generate UI reference images with NanoBanana (Gemini image)
  - Description:
    - Create a Node.js script at scripts/gen_design_refs.mjs
    - Read spec/pages.txt line by line
    - For each line, call Gemini image generation model (NanoBanana) using GEMINI_API_KEY
    - Save one image per line to design_refs/ as 001.png, 002.png, ...
    - Add usage instructions to README.md
  - Acceptance Criteria:
    - `node scripts/gen_design_refs.mjs` generates PNGs in design_refs/
    - Script fails gracefully if GEMINI_API_KEY is missing
    - No secrets are committed
