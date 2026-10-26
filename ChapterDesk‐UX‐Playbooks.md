# ChapterDesk UX Playbooks

**Version:** 1.0  
**Date:** 2026-10-26  
**Purpose:** Structured UX guidance for designing, evaluating, and improving the ChapterDesk local writing studio. These playbooks are derived from the project’s README, wiki structure, E2E test coverage, and core user flows (Topics → Environments → Stories → Directions → Chapters).

## Playbook Index

1. [Onboarding & Time-to-First-Chapter](#1-onboarding--time-to-first-chapter)
2. [Core Story Steering Loop](#2-core-story-steering-loop)
3. [Organization: Topics, Environments, Personas](#3-organization-topics-environments-personas)
4. [Settings, Providers & Trust](#4-settings-providers--trust)
5. [Navigation, Continuity & Book View](#5-navigation-continuity--book-view)
6. [Illustration & Multimodal Moments](#6-illustration--multimodal-moments)
7. [Accessibility, Language & Appearance](#7-accessibility-language--appearance)
8. [Error Recovery & Confidence](#8-error-recovery--confidence)

---

## How to Use These Playbooks

- **Product / Design:** Use the “UX Goals”, “Happy Path”, “Friction Points”, and “Heuristics” sections to audit or redesign flows.
- **Development:** Align implementation with the “Key UI Moments” and “Success Criteria”.
- **Testing:** Convert the scenarios into additional Playwright manual or E2E cases.
- **User Documentation:** Adapt the step-by-step guidance for the wiki (currently auto-generated from E2E scenarios).

Each playbook ends with measurable success criteria.

---

## 1. Onboarding & Time-to-First-Chapter

### UX Goal
Get a new user from “app launched” to “first readable chapter returned” in under 10 minutes, with clear mental model of Topic / Environment / Story / Direction / Chapter.

### Happy Path
1. Launch ChapterDesk (local server starts automatically).
2. Land on a clear empty or seeded state with a prominent “Start your first story” call-to-action.
3. Guided or optional wizard: Add provider (OpenRouter recommended) → Enable one model → Create Topic with example system prompt → Create Environment (short setting idea) → Attach 1–2 Personas → Create Story → Enter first Direction.
4. Streamed chapter appears; user can immediately give the next direction or switch to Book View.

### Key UI Moments
- Empty state that explains the five concepts without jargon.
- Inline examples (the night-train environment and Mara letter situation from the README).
- Provider token entry with clear “stored only on this machine” reassurance.
- Model catalog fetch with “Mark as preset” affordance.
- Progressive disclosure: advanced settings hidden until first chapter is generated.

### Friction Points to Avoid
- Forcing long system prompt editing before any generation.
- Unclear difference between Topic (narrator rules) and Environment (setting).
- Silent failure if no model is selected.
- Overwhelming sidebar on first launch.

### Heuristics Checklist
- [ ] Time-to-first-chapter < 10 min for a technical user with an existing API key.
- [ ] Mental model mapping visible in the UI (or one-click help).
- [ ] Example content can be inserted with one click.
- [ ] User can skip guidance and still succeed.

### Success Criteria
- ≥ 80 % of new users complete a first chapter without external docs.
- Support questions about “what is a Topic vs Environment” drop after onboarding improvements.

---

## 2. Core Story Steering Loop

### UX Goal
Make the primary loop (Direction → Chapter → next Direction) feel like steering a narrative rather than chatting with an AI. Support branching without cognitive overhead.

### Happy Path
1. User is inside a Story.
2. Composer (draft leaf) is obvious; user types a short direction.
3. Ctrl+Enter (or clear button) sends; chapter streams in.
4. User can:
   - Continue with a new direction on the same path.
   - Fork / branch from any point.
   - Regenerate, rewrite, elaborate, or insert via context menu.
5. Navigation bar shows the active path clearly.

### Key UI Moments
- Distinction between “Direction” (user cue) and “Chapter” (model draft) in visual hierarchy.
- Streaming indicator that feels progressive, not blocked.
- Context menu (section actions) that surfaces common operations without hunting.
- Fork creates a visible sibling path; user can switch between versions.

### Friction Points to Avoid
- Treating the interface like a generic chat (history dump, no path awareness).
- Losing the active path when switching stories.
- Branching that feels destructive or irreversible.
- Overly long system prompts leaking into every generation without user control.

### Heuristics Checklist
- [ ] Active path is always visible in the navigation bar.
- [ ] One-keystroke send for experienced users.
- [ ] Branching is reversible and labeled.
- [ ] User can stop generation mid-stream if desired.

### Success Criteria
- Users report “I am directing the story” rather than “I am chatting with an AI”.
- Branch usage increases without support tickets about lost work.

---

## 3. Organization: Topics, Environments, Personas

### UX Goal
Make Topics, Environments, and Personas the durable spine of longer works while keeping the day-to-day interface focused on Stories.

### Happy Path
- Sidebar or dedicated views for Topics → Environments → Stories.
- Create Topic → paste or choose narrator rules (system prompt).
- Create Environment inside Topic with short setting idea.
- Create Personas and attach them to the Environment.
- Move stories between Environments when the setting changes.

### Key UI Moments
- Clear ownership: Personas belong to Environments; Environments belong to Topics.
- Drag-and-drop or explicit “Move” for stories between Environments.
- Topic-level default system prompt that can be overridden per story if needed.
- Search / filter when the library grows.

### Friction Points to Avoid
- Flat list of everything that loses hierarchy.
- Difficulty attaching or detaching Personas.
- No way to see which stories use which Environment.

### Success Criteria
- Users can reorganize a multi-story project without data loss.
- Average time to create a new Environment + Persona set < 2 minutes after first use.

---

## 4. Settings, Providers & Trust

### UX Goal
Make provider and model configuration trustworthy, reversible, and non-blocking for the writing flow.

### Happy Path
1. Settings → Providers: add name, base URL, token.
2. Test connection + Fetch Models.
3. Enable desired models; mark one as preset.
4. Per-task overrides (writer, illustrator, etc.) available but optional.
5. Prompt versions can be saved, renamed, and scoped to topic or global.

### Key UI Moments
- Token masked by default; clear “local only” messaging.
- Connection test result visible immediately.
- Model catalog with modality indicators (text, image, vision).
- Reset-to-inherit for task-specific settings.
- Appearance (theme, language) changes apply instantly and persist.

### Friction Points to Avoid
- Silent token validation failures.
- Catalog fetch that hangs without feedback.
- Accidental overwrite of carefully crafted prompt versions.
- Language switch that loses unsaved work.

### Success Criteria
- Provider setup succeeds on first attempt for OpenRouter users.
- Zero data-loss reports related to settings changes.

---

## 5. Navigation, Continuity & Book View

### UX Goal
Let users move freely between the steering (composer + tree) view and a continuous reading (Book) view without losing place or context.

### Happy Path
- Navigation bar shows path of current story.
- Click any section to jump.
- “Read as book” opens a clean continuous text view of the active path.
- Return to steering view restores exact position.
- Continuations / next-direction suggestions stay available.

### Key UI Moments
- Persistent nav path.
- Book view that hides composer chrome.
- Ability to highlight or jump back to a specific chapter from the book.

### Success Criteria
- Users switch between steering and reading modes multiple times per session.
- No “I lost my place” reports.

---

## 6. Illustration & Multimodal Moments

### UX Goal
Support image generation and interpretation as optional enrichments, not interruptions to the text flow.

### Happy Path
- From a chapter or selection: “Illustrate” or “Create image of selection”.
- Planning step (optional) → render.
- Images appear as thumbnails attached to the relevant section.
- Vision models can interpret uploaded or generated images when needed.

### Key UI Moments
- Clear separation between text generation and image generation tasks.
- Progress indication for multi-step illustration flows.
- Ability to regenerate a single image without redoing the whole chapter.

### Success Criteria
- Illustration features are discovered by ≥ 30 % of active users without documentation.
- Image failures do not block text continuation.

---

## 7. Accessibility, Language & Appearance

### UX Goal
Support dark/light/system themes, English/German (and future languages), and basic keyboard + screen-reader usability.

### Recommendations
- Theme and language controls in Settings with instant preview.
- Sufficient color contrast in both themes.
- Keyboard shortcuts documented (Ctrl+Enter already used).
- Focus management when dialogs and context menus open.
- Localizable strings for all user-facing text.

### Success Criteria
- Theme and language preferences survive restart.
- No contrast failures in either theme.

---

## 8. Error Recovery & Confidence

### UX Goal
When something fails (network, provider, model, validation), the user always knows what happened and can recover without losing the current direction or chapter.

### Recommendations
- Inline, non-modal errors near the point of failure.
- Retry affordances for transient provider errors.
- Draft directions preserved if send fails.
- Trash / soft-delete with restore for sections and stories.
- Clear distinction between “model refused” and “technical error”.

### Success Criteria
- Users can recover from a failed generation in ≤ 2 clicks.
- Soft-delete + restore is used and trusted.

---

## Next Steps

1. Map each playbook to existing E2E specs (chat-create-navigate, settings-*, personas-crud, etc.).
2. Identify gaps where new manual scenarios or UI improvements are needed.
3. Convert high-priority playbook steps into wiki pages or in-app empty-state guidance.
4. Instrument key success criteria (time-to-first-chapter, branch rate, error recovery) if analytics are added later.

---

*These playbooks are living documents. Update them as the UI evolves.*