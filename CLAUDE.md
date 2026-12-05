# Rules for Claude Code

## Websites
For any website / landing / invitation / web app request, start with the `project-director` skill: it picks the site type, design, stack and the few skills actually needed, and makes a plan first.

Default stack:
- Simple static sites and invitations: HTML + Tailwind CSS (or Astro for multi-page). No heavy stack.
- Web apps: Next.js + TypeScript + Tailwind CSS + shadcn/ui + Motion, Supabase for database/RSVP/auth.
- Testing: Playwright.

## Saving tokens / credits
- Do not launch several agents without a real need.
- Plan first, then code — fewer rewrites.
- Do not read the whole project every time; read only the files involved.
- Use ready-made components instead of writing everything from scratch.
- Do not rewrite working files; make targeted edits.
- Verify only the parts that changed.
- Load only the skills the task needs.
- Answer the user in their language (Russian/Kyrgyz).
