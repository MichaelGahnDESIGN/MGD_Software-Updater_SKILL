<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD Software Updater" width="100%"></p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD_Software-Updater_SKILL?label=Lizenz">
  <img alt="Sprache" src="https://img.shields.io/badge/Sprache-TypeScript-2f6fed">
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# MGD Software Updater Skill Assistent

**Ein KI-Assistent, der Update-Systeme plant UND implementiert.**

Der Skill begleitet dich in 2 Phasen:
1. **Phase 1 — Planung** (10 Schritte): Anforderungen, Sicherheit, Architektur analysieren
2. **Phase 2 — Umsetzung** (Agent-Mode): Claude Code/Codex/Cursor schreibt Code, testet, debuggt zusammen mit dir

Für Desktop-Apps (Flutter, Electron, Tauri, Swift), Mobile Apps, Web-Apps, SaaS und Backend-Systeme.

Neu: [CMS-Plugin-Updates für WordPress, Shopware und JTL Shop](wiki/17-CMS-Plugin-Updates.md) sowie die [konkrete In-App-Update-Strecke von MGD Academy](wiki/18-MGD-Academy-In-App-Updates.md). Beide Anleitungen trennen Erkennung, Paket, Backend-Installation und realen Funktionstest.

---

## Was ist dieser Skill?

Der **MGD Software Updater Skill Assistent** ist ein strukturiertes System, um professionelle Update-Mechanismen zu bauen. Update-Systeme sind kritisch für User-Experience, Sicherheit und Vertrauen — aber oft werden sie improvisiert.

Dieser Skill bietet:
- **10 Planungsschritte** zur Analyse deines Projekts (Plattform, Technologie, Sicherheit, Datenmodell)
- **Maturity-Level 1–5** um realistisch zu starten und schrittweise zu professionalisieren
- **Agent-Integration** zum Implementieren, Testen und Debuggen zusammen mit Claude Code/Codex/Cursor
- **Vorlagen & Checklisten** für häufige Update-Szenarien

Der Skill ist **technologie-neutral**: Electron, Flutter, React Native, Tauri, Swift, Node.js, PHP, Go — egal.

---

## Für wen?

- **Einzelne Entwickler** mit einer App und "wie baue ich Updates?"
- **Startup-Teams** die von "Nutzer prüft selbst" zu automatischen Updates wechseln
- **Enterprise-Teams** die Rollout-Strategien, Lizenzierung, und Compliance brauchen
- **KI-Agenten** (Claude Code, Codex, Cursor, Windsurf) zum Automatisieren von Implementierung & Testing

---

## Die zwei Phasen

### Phase 1 — Planung (du + Skill)

Du durchlaufst 10 strukturierte Schritte:

1. **Projekt-Typ** analysieren (Desktop, Mobile, Web, Game, Backend)
2. **Update-Anforderungen** klären (automatisch? wie oft? Rollback?)
3. **Sicherheit** prüfen (Signing, Checksums, TLS, Hacker-Szenarien)
4. **DSGVO/Datenschutz** — welche Telemetrie, Nutzer-Opt-out?
5. **Update-Quelle** planen (GitHub Releases, CDN, eigener Server, App Stores)
6. **Update-Workflow** zeichnen (Dialog, Download-Fortschritt, Installation, Rollback)
7. **Datenmodell** (JSON-Struktur für Manifest, Version-Format, Changelog)
8. **Backend-Infrastruktur** (Server notwendig? Admin-Panel? Logging?)
9. **Testing-Strategie** (lokal, Staging, Rollout-Prozess, Rollback)
10. **Release-Planung** (Automation, Version-Tagging, Release-Notes)

Das Ergebnis: Ein klarer Plan ohne Code-Chaos.

### Phase 2 — Umsetzung (du + Agent)

Mit dem Plan startest du einen KI-Agent:

```
/software-updater implement
```

Der Agent:
- Generiert boilerplate Code für deine Plattform
- Integriert Update-Logik in deine App
- Schreibt Unit & Integration Tests
- Testet lokal (Simulator, Emulator, oder real device)
- Testet auf Staging-Server
- Debuggt mit dir Fehler
- Erstellt GitHub Release
- Schreibt Release-Notes und User-Docs

---

## Maturity-Level

Die meisten Projekte starten auf Level 1 oder 2. Mit der Zeit professionalisieren sie sich.

| Level | Name | Beschreibung |
|-------|------|-------------|
| **1** | Manual Notice | Nutzer prüft selbst auf Updates oder wird benachrichtigt. Keine Automation. |
| **2** | Guided | App zeigt Update an mit Dialog. Nutzer lädt herunter, installiert manuell. |
| **3** | Automatic | App lädt & installiert automatisch. Nutzer bestätigt Neustart. |
| **4** | Secure | Mit Code-Signing, Checksums, TLS, Rollback-Funktion. Enterprise-ready. |
| **5** | Enterprise | Lizenzierung, Channels (Beta/Stable), Staged Rollout, Admin Dashboard. |

**Wann welcher Level?**
- Level 1–2: Indie Apps, Early Stage
- Level 3: Reife Apps, viele Nutzer
- Level 4: Sicherheit-sensitiv (Banking, Health, Productivity)
- Level 5: Große Teams, Unternehmen, viele Update-Kanäle

---

## Unterstützte Technologien

| Kategorie | Technologien | Code-Beispiele |
|-----------|-------------|---|
| **Desktop** | Electron, Tauri, Flutter Desktop, WPF (.NET), SwiftUI, Java Swing | ✓ ja |
| **Mobile** | Flutter, React Native, Swift (iOS), Kotlin (Android) | ✓ ja |
| **Web** | React, Vue, Next.js, Nuxt, Svelte, plain HTML/JS | ✓ ja |
| **Backend** | Node.js, Python, Go, Rust, PHP, Java, .NET | ✓ ja |
| **Games** | Unity, Unreal, Godot, HTML5 Games | ✓ ja |
| **SaaS** | Any stack (Update-Server design) | ✓ ja |

Jeder Technologie-Stack hat Template-Code in `examples/` und ein Implementierungs-Template in `templates/`.

---

## Quick Start

### 1. Dieses Repo klonen
```bash
git clone https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL.git
cd MGD-Software-Updater-Skill-Assistent
```

### 2. Phase 1 starten
Lese [`wiki/01-Einfuehrung.md`](wiki/01-Einfuehrung.md) und folge den 10 Planungsschritten in [`skill/SKILL.md`](skill/SKILL.md).

```bash
# Checklist ausdrucken
cat checklists/planning-checklist.md
```

### 3. Planung dokumentieren
Speichere deine Planungs-Ergebnisse in:
```
examples/[dein-projekt]/PLAN.md
```

### 4. Agent starten (Phase 2)
```bash
# Mit Claude Code
/software-updater implement

# Mit Cursor/Codex/Windsurf (analog)
```

Der Agent liest deine PLAN.md und schreibt Code.

---

## Wie benutze ich den Skill?

### Mit Claude Code

```
Du: /software-updater analyse

Claude Code:
1. Analysiert dein Projekt
2. Fragt die 10 Planungsschritte
3. Erstellt einen Bericht
4. Sagt: "Bereit für Phase 2?"
```

### Mit Cursor / Windsurf

Analog zu Claude Code — derselbe Skill, same 10 Schritte, andere IDE.

### Als Standalone

Lese `skill/SKILL.md` selbst durch, beantworte die 10 Fragen in einer Datei, und gib sie einem Agent (Claude, ChatGPT mit Codex, Gemini CLI, etc.).

---

## Dateien & Struktur

```
MGD-Software-Updater-Skill-Assistent/
├── README.md                          ← Du liest das gerade
├── LICENSE                             ← MIT
├── IMPRESSUM.md                        ← Kontakt & Datenschutz
├── .gitignore
│
├── skill/
│   └── SKILL.md                        ← Die 10 Planungsschritte + Agent-Regeln
│
├── wiki/
│   ├── 01-Einfuehrung.md               ← Start hier
│   ├── 02-Update-Typen.md
│   ├── 03-Sicherheit.md
│   ├── 04-Datenschutz-DSGVO.md
│   └── ...
│
├── checklists/
│   ├── planning-checklist.md           ← 10 Schritte zum Abhaken
│   ├── security-checklist.md
│   └── release-checklist.md
│
├── examples/
│   ├── flutter-desktop-updater/        ← Flutter Desktop (macOS/Windows/Linux)
│   ├── electron-app-updater/           ← Electron (macOS/Windows/Linux)
│   ├── react-web-updater/              ← Web-App (React)
│   ├── nodejs-backend-updater/         ← Backend (Node.js)
│   └── ...
│
└── templates/
    ├── update-manifest.json            ← JSON-Schema für Update-Info
    ├── update-client.ts                ← TypeScript Update-Client
    ├── update-server.js                ← Node.js Update-Server
    └── ...
```

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

Passt gut dazu:

| Skill | Befehl | Wofür |
|---|---|---|
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) holst du alle lokal installierten MGD-Skills auf den neuesten Stand.
<!-- MGD-RELATED:END -->

---

## Lizenz

MIT License. Siehe [`LICENSE`](LICENSE).

---

## Impressum

Angaben gemäß § 5 DDG — Siehe [`IMPRESSUM.md`](IMPRESSUM.md).

---

**Fragen?** Öffne ein Issue auf GitHub oder kontaktiere mich über meine Website [michael-gahn.de](https://michael-gahn.de).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](https://opensource.org/license/mit). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Steuernummer: 223/222/02451  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->
