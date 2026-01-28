cat > .ralph/kanban.md << 'EOF'
## TASKS

- [ ] **[TASK-001]** Generate UI reference images with NanoBanana (Gemini image)
  - Description: Create a Node.js script to read spec/pages.txt, call Gemini image generation for each line using GEMINI_API_KEY, and save PNGs to design_refs/ as 001.png, 002.png... Also add usage instructions to README.md.
  - Priority: HIGH
  - Acceptance Criteria:
    - Running `node scripts/gen_design_refs.mjs` generates one PNG per line in design_refs/
    - Script fails gracefully if GEMINI_API_KEY is missing
    - No secrets are committed
  - Implementation Notes:
    - Create folders if missing: spec/, design_refs/, scripts/
    - Use a single prompt template that produces clean SaaS UI screenshots (desktop)
EOF
