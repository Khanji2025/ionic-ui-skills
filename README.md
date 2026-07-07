# 🧩 Ionic Architect — AI Agent Skill

<p align="center">
  <img src="https://img.shields.io/badge/Ionic-3880FF?style=for-the-badge&logo=ionic&logoColor=white" alt="Ionic"/>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular"/>
  <img src="https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/iOS%20%26%20Android-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Mobile"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI%20Skill-Antigravity-blueviolet?style=for-the-badge" alt="Antigravity"/>
  <img src="https://img.shields.io/badge/AI%20Skill-Claude-orange?style=for-the-badge" alt="Claude"/>
  <img src="https://img.shields.io/badge/AI%20Skill-Codex-green?style=for-the-badge" alt="Codex"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License"/>
</p>

<p align="center">
  <strong>A production-grade AI agent skill that turns any LLM into an expert Ionic + Angular mobile UI engineer.</strong><br/>
  Zero guessing. Zero wrong tags. Pure Ionic, pure Angular, pure results.
</p>

---

## 📖 What Is This?

`ionic-architect.md` is a **skill file**. It is a structured prompt instruction set that teaches an AI coding agent (Antigravity, Claude, GitHub Copilot, OpenAI Codex, etc.) to act as a **strict, opinionated Ionic + Angular mobile UI architect**.

When this skill is active, the agent will:

- ✅ **Only generate Angular code** — Standalone Components, TypeScript, RxJS-ready
- ✅ **Always prefer Ionic components** over raw HTML equivalents
- ✅ **Use Ionic's CSS utility classes** instead of writing custom CSS
- ✅ **Use `@capacitor/*` plugins** for all native device features (Camera, GPS, Network…)
- ✅ **Output both** `.ts` (Angular component logic) **and** `.html` (Ionic template) files
- ❌ **Never** use React/Vue syntax
- ❌ **Never** invent or hallucinate component names outside the authorized dictionary

This makes your AI agent dramatically **smarter**, **faster**, and **more reliable** when building Ionic mobile apps — especially for developers who want to avoid debugging wrong component choices or broken native API calls.

---

## 🏗️ Skill Architecture

The skill is built around **three pillars**:

### 1. 📐 Core Architectural Rules

Hard constraints the agent must follow on every generation:

| Rule | Enforcement |
|------|-------------|
| Angular-only (Standalone Components preferred) | Strict |
| Zero custom CSS — use `ion-padding`, `ion-text-wrap`, `color="primary"` etc. | Strict |
| Use Ionic tags over native HTML (`<ion-button>` not `<button>`) | Strict |
| Grid layouts via `<ion-grid>`, `<ion-row>`, `<ion-col>` | Strict |
| Native APIs via `@capacitor/*` plugins only | Strict |

### 2. 📦 Component Dictionary

An **authorized vocabulary** of every Ionic component the agent is permitted to use, organized into 6 categories:

| Category | Components |
|----------|-----------|
| 🏠 Root & Layout | `ion-app`, `ion-header`, `ion-content`, `ion-footer`, `ion-grid`, `ion-split-pane` |
| 🧭 Navigation | `ion-tabs`, `ion-tab-bar`, `ion-menu`, `ion-router-outlet`, `ion-segment` |
| 📝 Forms & Input | `ion-input`, `ion-textarea`, `ion-select`, `ion-checkbox`, `ion-toggle`, `ion-datetime` |
| 📋 Lists & Data | `ion-list`, `ion-item`, `ion-item-sliding`, `ion-reorder-group` |
| 💬 Overlays | `ion-modal`, `ion-alert`, `ion-toast`, `ion-action-sheet`, `ion-loading` |
| 🎨 Media & Display | `ion-card`, `ion-fab`, `ion-icon`, `ion-badge`, `ion-chip`, `ion-accordion` |

### 3. 📤 Output Format

Every generation returns:
```
component.ts   → Angular TypeScript logic (class, signals, DI)
component.html → Ionic HTML template (strict Ionic tags only)
```
> `.css` files are **never generated** unless explicitly commanded.

---

## ⚡ Quick Example

**Prompt:**
> "Create a login screen."

**Agent output (with this skill active):**

```html
<!-- login.component.html -->
<ion-header>
  <ion-toolbar color="primary">
    <ion-title>Sign In</ion-title>
  </ion-toolbar>
</ion-header>

<ion-content class="ion-padding">
  <ion-list>
    <ion-item>
      <ion-input type="email" label="Email" labelPlacement="floating" />
    </ion-item>
    <ion-item>
      <ion-input type="password" label="Password" labelPlacement="floating">
        <ion-input-password-toggle slot="end" />
      </ion-input>
    </ion-item>
  </ion-list>
  <ion-button expand="block" class="ion-margin-top" (click)="login()">
    Sign In
  </ion-button>
</ion-content>
```

```typescript
// login.component.ts
import { Component } from '@angular/core';
import { IonHeader, IonToolbar, IonTitle, IonContent,
         IonList, IonItem, IonInput, IonInputPasswordToggle,
         IonButton } from '@ionic/angular/standalone';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  standalone: true,
  imports: [IonHeader, IonToolbar, IonTitle, IonContent,
            IonList, IonItem, IonInput, IonInputPasswordToggle, IonButton],
})
export class LoginComponent {
  login() {
    // handle authentication
  }
}
```

---

## 📂 Where to Install the Skill

This skill file follows the **Antigravity Skills** specification and is compatible with multiple AI coding environments.

---

### 🟣 Antigravity IDE

Antigravity auto-discovers skills from two roots. Place the skill in **either** location:

```
# Option A — Global (applies to all your projects)
C:\Users\<you>\.gemini\config\skills\ionic-architect\SKILL.md

# Option B — Project-only (recommended for Ionic projects)
<your-ionic-project>\.agents\skills\ionic-architect\SKILL.md
```

> **Rename `ionic-architect.md` → `SKILL.md`** and place it inside a `ionic-architect/` folder.

```
.agents/
└── skills/
    └── ionic-architect/
        └── SKILL.md          ← rename ionic-architect.md to this
```

The skill **auto-triggers** based on its `name` and `description` frontmatter — no manual registration needed. The agent will activate it whenever you ask to design or generate mobile UI screens, tabs, or components.

---

### 🟠 Claude (Anthropic — Projects / System Prompt)

Paste the contents of `ionic-architect.md` directly into your **Claude Project's Custom Instructions**:

1. Open [claude.ai](https://claude.ai) → **Projects** → Select or create your Ionic project
2. Click **"Set project instructions"**
3. Paste the full content of `ionic-architect.md`

For Claude API users, add it as the `system` message:

```json
{
  "system": "<paste full contents of ionic-architect.md here>",
  "messages": [
    { "role": "user", "content": "Create a profile settings page." }
  ]
}
```

---

### 🟢 GitHub Copilot / VS Code

Create this file at the root of your Ionic project:

```
your-ionic-project/
└── .github/
    └── copilot-instructions.md   ← paste the skill content here
```

GitHub Copilot Chat will automatically apply these instructions to every interaction in the workspace.

---

### 🔵 OpenAI Codex / GPT (Custom GPT or API)

**Custom GPT:**
1. Go to [ChatGPT](https://chatgpt.com) → **Explore GPTs** → **Create**
2. In the **"Instructions"** field, paste the content of `ionic-architect.md`
3. Name it `Ionic Architect` and save

**API:**
```python
from openai import OpenAI

with open("ionic-architect.md") as f:
    skill = f.read()

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": skill},
        {"role": "user", "content": "Create a profile settings page."}
    ]
)
```

---

### 🛠️ Cursor / Windsurf

Create a rules file at your Ionic project root:

```bash
# Cursor
.cursorrules

# Windsurf
.windsurfrules
```

Paste the full contents of `ionic-architect.md` into that file. The AI will automatically use it as context for all code generation in the project.

---

## 🗂️ File Structure

```
inoic_comps/
├── README.md                ← you are here
└── ionic-architect.md       ← the skill file (rename to SKILL.md for Antigravity)
```

---

## 🤝 Contributing

Have a missing Ionic component? A better rule? Open a PR!

1. Fork this repo
2. Edit `ionic-architect.md`
3. Submit a pull request describing what changed and why

---

## 📄 License

MIT — free to use in personal and commercial projects.

---

<p align="center">
  Made for Ionic developers who want their AI agent to <strong>actually know Ionic</strong>. 🚀<br/>
  <sub>Built with ❤️ using the <a href="https://ionicframework.com">Ionic Framework</a> + <a href="https://angular.dev">Angular</a></sub>
</p>
