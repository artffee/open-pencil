---
name: design-review
description: Review an OpenPencil screen for mobile fit, localization and brand consistency before implementation.
---

Use the open-pencil MCP connection. Start by reading the current selection and document name. If disconnected, report the missing connection and stop. If selection is ambiguous ask which frame to review.

Preserve the original. For edits duplicate the selected frame first. Keep each project's fonts, artwork, colors and components separate. Use existing assets and styles. Check the primary action, type hierarchy, spacing and contrast. Test 360, 390 and 1440 px layouts on copies where responsive variants are requested. For bilingual projects use realistic Bulgarian and English labels, including long button labels. Inspect exports for clipping, overflow and misplaced controls. Report verified issues with frame names and proposed fixes. Distinguish canvas observations from browser tests. Leave publishing to a separate explicit request.

## First run

Use the design/codex-open-pencil branch with Node.js, npm and Codex CLI installed. Install the desktop bridge with npm install -g @open-pencil/mcp@0.19.0 and reopen OpenPencil Desktop with a document open and MCP enabled. Start Codex from the trusted repository root. Check /mcp and ask Codex to read the selected frame name before editing. The project config uses the scoped package via npx. No API keys belong in the repository.
