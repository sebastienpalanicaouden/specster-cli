---
name: load
description: "Load a Release from Specster into the conversation, by R-n or by US-n: whether it is frozen, its User Stories, its Base, its Interview and one of its Spec Versions."
disable-model-invocation: true
---

Load into this conversation, from Specster, what the arguments name, then optionally a version `vN`:

- **`R-n` or a Release's address**: the Release, with its state, whether it is frozen, its User Stories, their sentences and Notes, its Base, its Interview and one of its Spec Versions: the Current Spec Version unless a version is given.
- **`US-n` or a User Story's address**, as older specs and tickets cite it: the same, for the Release it is in. In no Release, it has only its sentence and its Notes, and asking it for a version is refused.

Run the CLI as [`../cli.md`](../cli.md) says.

1. **Load**: `specster load <arguments>`. Its Markdown output stays in the conversation as the source of truth for what comes next, such as writing a meta-spec, `/to-spec` or `/implement`; nothing is written to disk. Done when the CLI has printed the Release, or the User Story in no Release.
2. **Report** to the User, in French, in a few lines:
   - For a Release: its title; its state, in the words `load` writes under the title, « Figée le 8 décembre 2026 à 10:05 : v2, sur R-12 v2 et R-13 v1 », the same followed by « · changée depuis », « Pas figée » or « Pas figée · hors de la roadmap », and « Base pas encore livrée : … » when the line under it says so; the sentence of each User Story; its Base, as « ## Base » gives it, its rank, « Roadmap n° 3 » or « Hors de la roadmap », then the Releases it names, each « R-12 v2 », or « l'app réelle »; how many Interview Entries were loaded; and which Spec Version, written « R-n vN ». That is the exact reference specs and tickets cite: a Spec Version never changes, while the Current Spec Version can. When the state names another version than the one loaded, say so, naming both, as a ticket citing another version than the one its Release is frozen on isn't implemented. An Archived Release has neither a state nor a Base: leave them out. Repeat « Le groupe a changé depuis vN : … » when the output ends with it.
   - For a User Story in no Release: its sentence, and that it has neither an Interview nor a Spec Version until it is in a Release.
