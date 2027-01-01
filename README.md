# paktinker-skills

Koleksi resmi **AI Agent Skills** dari **@paktinker** — siap dipasang di **Antigravity, Claude Code, Cursor, Codex, atau Gemini CLI** tanpa perlu menghafal cheatsheet atau PDF.

---

## Available Skills

### Video Making

| Skill | Isi & Cakupan | Status |
|---|---|---|
| [`camera-skills`](skills/camera-skills/SKILL.md) | Prompting sinematografi untuk AI image & video (progressive-disclosure `references/`):<br>&bull; **Part 1:** Camera Angles (`references/01_camera_angles.md`) — ✅ Ready<br>&bull; **Part 2:** Camera Movement (`references/02_camera_movement.md`) — ⏳ Coming soon<br>&bull; **Part 3:** Shot Sizes &amp; Framing (`references/03_shot_framing.md`) — ⏳ Coming soon | ✅ Part 1 Ready |

---

## Cara Install

### 1. Via `npx skills` (Recommended — setelah push ke GitHub)

```bash
npx skills add linkors/paktinker-skills
```

Atau install spesifik 1 skill saja:

```bash
npx skills add linkors/paktinker-skills --skill camera-skills
```

### 2. Install Manual (Copy Folder)

Salin folder skill di dalam `skills/` (mis. `skills/camera-skills/`) ke lokasi skills agent kamu:

- **Antigravity (Global):** `~/.gemini/config/skills/`
- **Claude Code (Global):** `~/.claude/skills/`
- **Workspace / Project-local:** `.agents/skills/`

Contoh untuk Antigravity:

```bash
cp -r skills/camera-skills ~/.gemini/config/skills/
```

---

## Struktur Repo

```text
paktinker-skills/
├── README.md
└── skills/
    └── camera-skills/
        ├── SKILL.md
        └── references/
            └── 01_camera_angles.md
```

---

## Private Mentoring

Mau belajar bikin video AI & workflow produksi bareng Pak Tinker 1-on-1?
👉 **https://lynk.id/paktinker/d7rjwoxlpdrl**
