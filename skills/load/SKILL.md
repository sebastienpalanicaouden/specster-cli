---
name: load
description: "Load a Release from Specster into the conversation, by R-n or by US-n: whether it is frozen, where the Validation of its Current Spec Version stands, its User Stories, its Base, its Interview and one of its Spec Versions."
disable-model-invocation: true
---

Load into this conversation, from Specster, what the arguments name, then optionally a version `vN`:

- **`R-n` or a Release's address**: the Release, with its state, whether it is frozen, the Validation of its Current Spec Version once submitted to Collaborators, with the changes they requested, its User Stories, their sentences and Notes, its Base, its Interview and one of its Spec Versions: the Current Spec Version unless a version is given.
- **`US-n` or a User Story's address**, as older specs and tickets cite it: the same, for the Release it is in. In no Release, it has only its sentence and its Notes, and asking it for a version is refused.

Run the CLI, and choose the language of what you write, as [`../cli.md`](../cli.md) says.

1. **Load**: `specster load <arguments>`. Its Markdown output stays in the conversation as the source of truth for what comes next, such as writing a meta-spec, `/to-spec` or `/implement`; nothing is written to disk. Done when the CLI has printed the Release, or the User Story in no Release.
2. **Report** to the User, in the documents language, in a few lines:
   - For a Release: its title; its state, whole, as `load` writes it under the title, “Frozen on 8 December 2026 at 10:05: v2, on R-12 v2 and R-13 v1”, the same followed by “ · changed since”, “Not frozen” or “Not frozen · out of the roadmap”, and “Base not delivered yet: …” when the line under it says so; with it, the line “Validation of v2: changes requested by …; validated by …; pending: …”, whole, when `load` writes it under them, then each change requested under it, “Changes requested by sofia@studio.example on 16 December 2026 at 09:12:” and its text, word for word, in the language its Collaborator wrote it in; the sentence of each User Story; its Base, as “## Base” gives it, its rank, “Roadmap no. 3” or “Out of the roadmap”, then the Releases it names, each “R-12 v2”, or “the real app”; how many Interview Entries were loaded; and which Spec Version, written “R-n vN”. That is the exact reference specs and tickets cite: a Spec Version never changes, while the Current Spec Version can. When the state names another version than the one loaded, say so, naming both, as a ticket citing another version than the one its Release is frozen on isn't implemented. An Archived Release has neither a state, a Validation nor a Base, and a Current Spec Version never submitted has no Validation: leave them out. Repeat “The group has changed since vN: …” when the output ends with it.
   - For a User Story in no Release: its sentence, and that it has neither an Interview nor a Spec Version until it is in a Release.
