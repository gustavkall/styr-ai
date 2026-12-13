# Memory Integrity Report
*2026-12-13T16:58:45.536Z*

## Sammanfattning
- HIGH: 11
- MEDIUM: 4

## Analys
# Analysresultat: Minnesleck

**Kritisk situation**: 11 saknade högprioritetsfiler fördelade på 2 projekt.

## Prioriterade åtgärder:

**1. Omedelbar (Fas 1 - State-filer)**
- Skapa `state/session_handoff.md` och `state/work_queue.md` för båda projekten
- Möjliggör sessionsöverföring och arbetsflödesspårning

**2. Högt (Fas 2 - Projektminne)**
- Skapa `project_memory/project_context.md` för båda projekten
- Skapa `project_memory/goals.md` och `cross_project_learnings.md` (styr-ai)

**3. Viktigt (Fas 3 - Governance)**
- Skapa `governance/system_rules.md`, `approvals.md`, `architecture_changelog.md` (styr-ai)

**Rekommendation**: Implementera automatisk filskapning vid projektinitiering för att förhindra framtida läckor.

## ⚠️ styr-ai
- **[HIGH]** Saknad fil: state/session_handoff.md
  → *Skapa state/session_handoff.md*
- **[HIGH]** Saknad fil: state/work_queue.md
  → *Skapa state/work_queue.md*
- **[HIGH]** Saknad fil: project_memory/project_context.md
  → *Skapa project_memory/project_context.md*
- **[HIGH]** Saknad fil: project_memory/goals.md
  → *Skapa project_memory/goals.md*
- **[HIGH]** Saknad fil: governance/system_rules.md
  → *Skapa governance/system_rules.md*
- **[HIGH]** Saknad fil: governance/approvals.md
  → *Skapa governance/approvals.md*
- **[HIGH]** Saknad fil: governance/architecture_changelog.md
  → *Skapa governance/architecture_changelog.md*
- **[HIGH]** Saknad fil: project_memory/cross_project_learnings.md
  → *Skapa project_memory/cross_project_learnings.md*
- **[MEDIUM]** session_handoff.md ej uppdaterad på 251 dagar
  → *Kör session close*

## ⚠️ savage-roar-music
- **[MEDIUM]** session_handoff.md ej uppdaterad på 265 dagar
  → *Kör session close*

## ⚠️ tradesys1337
- **[HIGH]** Saknad fil: state/session_handoff.md
  → *Skapa state/session_handoff.md*
- **[HIGH]** Saknad fil: state/work_queue.md
  → *Skapa state/work_queue.md*
- **[HIGH]** Saknad fil: project_memory/project_context.md
  → *Skapa project_memory/project_context.md*
- **[MEDIUM]** session_handoff.md ej uppdaterad på 251 dagar
  → *Kör session close*

## ⚠️ adminassistent
- **[MEDIUM]** session_handoff.md ej uppdaterad på 256 dagar
  → *Kör session close*
