# adversAItion Skill Library

Claude-Skills für Web- und Gastronomie-Projekte. Jeder Ordner ist ein eigenständiger Skill (`SKILL.md` + `references/` + `assets/`), installierbar in Claude Code (`~/.claude/skills/` oder `.claude/skills/` im Projekt) oder als `.skill`-Datei in claude.ai hochladbar.

## Skills im Überblick

| Skill | Wofür | Trigger-Stichworte |
|---|---|---|
| [`lusion-grade-webgl`](./lusion-grade-webgl) | Echtzeit-interaktive 3D-Websites auf Lusion/Awwwards-Niveau — physikbasierte Objekte, GLSL-Shader, WebGL↔DOM-Scroll-Sync, magnetische Cursor | "wie Lusion", "3D-Hero", Three.js, WebGL, GLSL, Awwwards, FWA |
| [`editorial-brand-motion`](./editorial-brand-motion) | Agentur-/Portfolio-Sites mit typografiegetriebener DOM-Motion (Kurppa-Hosk-Style Marquees, Studio-Kiln-Style Scroll-Systeme) — kein WebGL nötig | "editorial", "Swiss style", Logo-Animation, Marquee, Portfolio-Site |
| [`cinematic-webgl-direction`](./cinematic-webgl-direction) | Die Regie-Ebene über 3D-Sites: Scroll-als-Drehbuch, Kamerafahrten, filmischer Post-Pipeline (Bloom/Grain/Grade), Atmosphäre & Licht | "cinematic", "wie ein Trailer", Scroll-Story, dunkler Premium-Hero |
| [`gastro-menu-boards`](./gastro-menu-boards) | Speisekarten & digitale Menüboards im Bold-Editorial-Stil (BULLIT-Ästhetik): Farbcodierung, Signature-Sterne, KI-generierte Charaktere | "Speisekarte", "Menüboard", "clean, minimalistisch", Kebab/Burger/Café |

**Kombinierbar**: `lusion-grade-webgl` (Objektverhalten) + `cinematic-webgl-direction` (Kamera/Licht/Grade) + `editorial-brand-motion` (Typografie) ergeben zusammen eine vollständige Premium-Web-Experience-Toolbox.

## Struktur pro Skill

```
skill-name/
├── SKILL.md          ← Anleitung + Trigger-Beschreibung (das liest Claude zuerst)
├── references/        ← vertiefende Dokus (Technik, Copy, Design-System)
└── assets/             ← lauffähige HTML-Templates zum Anpassen
```

## Installation (Claude Code — Terminal, VS Code, JetBrains)

```bash
# Einzelnen Skill klonen/kopieren, z. B. personal (für alle Projekte):
git clone https://github.com/DEIN-USERNAME/adversaition-skills.git
mkdir -p ~/.claude/skills
cp -r adversaition-skills/lusion-grade-webgl ~/.claude/skills/
cp -r adversaition-skills/editorial-brand-motion ~/.claude/skills/
cp -r adversaition-skills/cinematic-webgl-direction ~/.claude/skills/
cp -r adversaition-skills/gastro-menu-boards ~/.claude/skills/

# ODER projektspezifisch (landet im jeweiligen Repo, Team sieht's mit):
mkdir -p .claude/skills
cp -r adversaition-skills/<skill-name> .claude/skills/
```

Claude Code danach neu starten — Skills werden beim Start eingelesen. Aufruf automatisch (Beschreibung matcht die Anfrage) oder explizit per `/skill-name`.

## Installation (claude.ai — Chat)

Unter `releases/` liegen die fertig gepackten `.skill`-Dateien — die direkt in claude.ai hochladen.

## Mitwirken

Neue Skills als eigenen Ordner mit `SKILL.md` anlegen, in diese Tabelle eintragen, committen.
