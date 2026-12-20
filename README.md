# WebDev 3D — Multi-Agent Skills Pack

Portable Agent Skills (`SKILL.md`) and stack rules (`AGENTS.md`) for building **3D web applications** (Next.js + React Three Fiber + Drei + Tailwind CSS) and general web apps across **Antigravity, OpenAI Codex, Claude Code, Cursor, Windsurf, and Vercel `eve`**.

## Included Skills

| Skill | Role | What It Covers |
| :--- | :--- | :--- |
| [`web3d-architect`](./skills/web3d-architect/SKILL.md) | **Lead Web/3D Architect** | Next.js + R3F + Drei + Tailwind conventions, project layout, client boundaries, and multi-agent delegation map |
| [`threejs-r3f`](./skills/threejs-r3f/SKILL.md) | **3D Scene & Asset Specialist** | Modern Three.js / R3F / Drei rules, `useFrame` & GPU disposal discipline, `npx gltfjsx` / `gltf-transform` pipeline, and Tripo 3D → Blender → Web workflow |
| [`frontend-design`](./skills/frontend-design/SKILL.md) | **Frontend & UI/UX Engineer** | Distinctive, intentional UI design, typography, palette, layout, and anti-cliché visual direction |
| [`webgl-qa`](./skills/webgl-qa/SKILL.md) | **QA, Perf & Visual Debugger** | WebGL/R3F console & shader health, GPU memory leak checks, draw-call budgets, responsive canvas resize, and HUD pointer-events verification |

## Quick Usage (Remote / Other Machines / Other Repos)

### Option 1: Install via Skills CLI (Fastest)
```bash
npx skills add MathDestruction/webdev-3d-skills
```

### Option 2: Add Directly Into Another Project Repo (Works in Codex Web, Codespaces & Antigravity)
Copy `AGENTS.md` to your target repo's root and copy `skills/` into `.agents/skills/`:
```bash
# Inside your target project repo
mkdir -p .agents
git clone --depth 1 https://github.com/MathDestruction/webdev-3d-skills.git _tmp_skills
cp -r _tmp_skills/skills .agents/skills
cp _tmp_skills/AGENTS.md ./AGENTS.md
rm -rf _tmp_skills
```

### Option 3: Calling Individual Agents
- **Lead Architect**: `/web3d-architect Plan a 3D product viewer with saved presets.`
- **3D Scene**: `/threejs-r3f Build the R3F canvas and optimize public/models/item.glb.`
- **Frontend UI**: `/frontend-design Design a floating HUD overlay over the 3D canvas.`
- **QA & Perf**: `/webgl-qa Audit http://localhost:3000 for WebGL errors, draw calls, and leaks.`
