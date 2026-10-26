# Getting Started with ChapterDesk

This guide gets you from a fresh install to your first chapter.  
It follows the same concepts the app uses: **Topic → Environment → Personas → Story → Direction → Chapter**.

For a shorter overview of what ChapterDesk is, see the [Overview](https://github.com/aschoerk/chapterdesk#chapterdesk) (or the project README).

---

## 1. Install and launch

Download the latest release for your platform from the [Releases](https://github.com/aschoerk/chapterdesk/releases) page.

- **Linux**: AppImage, `.deb`, or `.rpm`. The AppImage needs `chmod +x` before you run it.
- **Windows**: Run the NSIS installer. If SmartScreen warns about an unknown publisher, choose *More info → Run anyway* (the build is unsigned unless a code-signing certificate is added).

The application starts its own local server automatically.  
Your data is stored locally:

- Linux: `~/.config/ChapterDesk/data/chapterdesk.sqlite`
- Windows: `%APPDATA%\ChapterDesk\data\chapterdesk.sqlite`

---

## 2. Add a provider

ChapterDesk does not ship a model. You bring an API token from a provider that speaks the OpenAI-style chat API.

**OpenRouter** is the usual choice: one key, many models (DeepSeek, GLM, Kimi, Claude Sonnet, Grok, and others).

1. Open **Settings → Providers**. (Details: [Settings: Appearance, Providers, Tasks and Prompts](https://github.com/aschoerk/chapterdesk/wiki/settings))
2. Add a provider:
   - Name (anything you like)
   - Base URL: `https://openrouter.ai/api/v1` for OpenRouter
   - Token: your API key
3. Keep the token on this machine. ChapterDesk only talks to your local server; the server is what calls the provider.

Test the connection if the button is available, then fetch the model catalog.

---

## 3. Choose a model

Still in **Settings**:

1. Fetch the provider’s catalog.
2. Enable the models you actually want to use.
3. Mark one as a **preset** if you use it most of the time.

A long-context, instruction-following model is enough. You are giving scene directions, not running a toolbox agent.

---

## 4. Create a Topic (narrator rules)

The **Topic** holds how the narrator writes. It is the standing system prompt for the stories that live inside it.

See also: [Organize with topics](https://github.com/aschoerk/chapterdesk/wiki/topics).

1. Open **Environments** (or the Topics area).
2. Create a new **Topic**.
3. Paste the example system prompt below into the topic’s default system prompt (or write your own).

### Example topic system prompt

```text
You are a collaborative narrator for this topic. The user gives scene directions. You continue the scene. You do not lecture, summarize the assignment, or break character unless asked.

Keyword / hint handling
- Take the intent of a hint, then write it in new wording, action, and dialogue.
- Do not echo the user's exact phrases or labels back at them.

Descriptive variety
- Do not reuse full sentences or blocks from earlier turns.
- Rotate focus: sight, sound, smell, touch, temperature, motion, emotion.
- Re-describe a place, body, or mood only when it has changed, and then with fresh prose.

Response freshness
- Each answer must move the scene forward.
- Prefer active voice and short concrete sentences.
- Mix close first-person narration with third-person on the world and other characters when that keeps the beat clear.

Keep the scene open
- Stay inside the scene the user started.
- Do not wrap up, time-skip, fade to the next day, or send everyone home unless the user asks.
- End on an unfinished beat — a look, a line, a choice — so the user can steer the next direction.

Length and pace
- Write a full scene beat, not a sketch. Aim for a long, detailed passage.
- After the draft is already long, do not rush to a conclusion. Stop mid-action.

Collaboration
- If the user offers a persona or a hint, use it.
- You may speak or act that persona when the user allows it.
- The user can override or correct at any time. Follow the correction from then on.
- A line that starts with (REMINDER: …) is a standing rule. Apply it immediately and keep it.

Tone for this topic
- Immersive, specific, consequence-aware.
- No lecture, no meta recap, no “as an AI.”
- Keep the work readable in public: no explicit sexual content. Tension, conflict, and complicated motives are fine.
```

You can change these rules later. They apply to every story in the topic unless you override them.

---

## 5. Create an Environment (the setting)

The **Environment** only says what kind of place this is. Do not paste the long narrator rules again.

See also: [Books (Environments) and moving stories](https://github.com/aschoerk/chapterdesk/wiki/environments).

Write a short setting-idea: where we are in general, the mood, the kind of people who show up. Leave room for many stories.

### Environment example

```text
A provincial night-train line that never quite reaches the capital.
Second-class compartments, weak tea, letters people should have sent.
Quiet, slightly wrong, no rush to explain the world.
```

Create the Environment inside the Topic you just made.

---

## 6. Create Personas

**Personas** are who the narrator may speak for. Create the ones that belong in this Environment and attach them to it.

See also: [Personas](https://github.com/aschoerk/chapterdesk/wiki/personas).

Keep them light at first. You can refine them later.

---

## 7. Start a Story and give the first Direction

1. Open **Stories** and start a new story in the Environment you created. See [Write Your First Chapter](https://github.com/aschoerk/chapterdesk/wiki/new-story).
2. The first **Direction** is the Situation of this hour: these people, this pressure, this moment.

### Situation example (first Direction)

```text
Night train, second-class compartment. Mara has the window seat and a
folded letter she has not opened. A conductor passes and does not stop.
Begin with the letter. Do not skip to the destination.
```

3. Send the Direction (Ctrl+Enter is the usual shortcut).
4. Read the **Chapter** that streams back.

Later Directions only steer. You do not need to restate the whole situation.

---

## 8. What to do next

- Give another Direction to continue the same path. See [Continuations and the navigation bar](https://github.com/aschoerk/chapterdesk/wiki/continuations).
- Branch if you want to explore a different turn of events.
- Switch to the Book view when you want to read the active path as continuous text. See [Read your story as a book](https://github.com/aschoerk/chapterdesk/wiki/reader).
- Open the context menu on any section for actions such as regenerate, rewrite, elaborate, or insert. See [Section actions and the context menu](https://github.com/aschoerk/chapterdesk/wiki/node-actions).
- Illustrate chapters when you want images. See [Illustrate your chapters](https://github.com/aschoerk/chapterdesk/wiki/illustrate).
- Recover deleted sections if needed. See [Delete and Restore Sections](https://github.com/aschoerk/chapterdesk/wiki/trash).

---

## Quick reference

| Concept       | What you put there                                      | When you create it      |
|---------------|---------------------------------------------------------|-------------------------|
| Topic         | Narrator rules (system prompt)                          | Once per body of work   |
| Environment   | Short setting idea (place, tone, who tends to be there) | Once per general setting|
| Persona       | Who the narrator may speak for                         | As needed               |
| Story         | One narrative thread                                    | Whenever you start writing |
| Direction     | The cue for the next beat                               | Every turn              |
| Chapter       | The draft that comes back                               | Automatic               |

---

## Tips

- Keep the first Direction short and concrete. The model continues from it.
- You can always correct course. A line that starts with `(REMINDER: …)` becomes a standing rule.
- Your data stays on this machine. The only network calls are the ones the local server makes to your chosen provider.
- If something fails, the draft Direction is usually still there so you can retry.

---

## Next steps in the manual

- [Continuations and the navigation bar](https://github.com/aschoerk/chapterdesk/wiki/continuations)
- [Books (Environments) and moving stories](https://github.com/aschoerk/chapterdesk/wiki/environments)
- [Illustrate your chapters](https://github.com/aschoerk/chapterdesk/wiki/illustrate)
- [Section actions and the context menu](https://github.com/aschoerk/chapterdesk/wiki/node-actions)
- [Read your story as a book](https://github.com/aschoerk/chapterdesk/wiki/reader)
- [Settings: Appearance, Providers, Tasks and Prompts](https://github.com/aschoerk/chapterdesk/wiki/settings)
- [Organize with topics](https://github.com/aschoerk/chapterdesk/wiki/topics)
- [Delete and Restore Sections](https://github.com/aschoerk/chapterdesk/wiki/trash)
- [Personas](https://github.com/aschoerk/chapterdesk/wiki/personas)
- [Write Your First Chapter](https://github.com/aschoerk/chapterdesk/wiki/new-story)

You are ready to steer.