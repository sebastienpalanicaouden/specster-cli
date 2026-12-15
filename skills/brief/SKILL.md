---
name: brief
description: "Load a Release's Brief from Specster into the conversation before a grilling: its need alone, its User Stories, their Notes and the Tasks and Sheets linked to them, with neither its Interview nor a Spec Version, then the meta-specs of its Base the grilling starts from."
disable-model-invocation: true
---

Load into this conversation the **Brief** of the Release named in the arguments, `R-n` or its address: what it says of its need, so that a grilling here starts from that alone, on the app as the Releases of its Base will leave it.

These rules hold from now until that grilling is over, after your report as well as before it:

- **Load neither the Interview nor a Spec Version of this Release**, by `specster load` on the Release or on one of its User Stories, `specster spec` on the Release, or any other way, even to look up a fact. A fact the Brief doesn't hold is a question for the User. The meta-specs of the other Releases its Base names are no part of this rule: step 2 loads them. Once the grilling is over, `/specster:interview R-n` loads the whole Release, at no risk: its transcript stays word for word.
- **The title is only a name**, as “Concorde” or “Marie Curie” would be: deduce nothing from it.
- **The sentences are the need.**
- **The Notes are context**: what one proposes becomes a question to ask, never a settled decision.
- **The Tasks are context**, as the Notes are: what one proposes becomes a question to ask, never a settled decision.
- **The Sheets are context**, as the Notes and the Tasks are: what one proposes becomes a question to ask, never a settled decision.

Run the CLI, and choose the language of what you write, as [`../cli.md`](../cli.md) says.

1. **Load**: `specster brief <arguments>`. Its Markdown output, with the meta-specs of its Base that step 2 loads, is the only basis of the grilling, kept in the conversation: write none of it to disk. When it refuses instead, as it does for `US-n` or a version, relay its message as `cli.md` says and stop there, with no other command and no report. A CLI not connected, or a token refused, is the exception: do as `cli.md` says, and load again once connected.

   A Brief can be long, as “## Linked Sheets” gives each Sheet's whole HTML: read a long output as `cli.md` says, before step 2. After a Sheet too large to read whole, go on from the end of its code block to the rest of the Brief; step 4 warns about it.

   Done when you have read the output to its end, “## Notes of the Release”, the line saying what isn't loaded and “## Base” included, and each Sheet's HTML to its closing fence but those step 4 warns about.
2. **Load the Base.** “## Base”, last, isn't part of the Brief: it is where the grilling starts from. Its first line is the Release's rank, “Roadmap no. 3” or “Out of the roadmap”, and the lines under it the Releases above it in the Roadmap that have a meta-spec, such as “R-12 v2 · Online bookings · US-12, US-14”, or “the real app”. The grilling designs for the app as it will be once these Releases are delivered, which neither your memory nor the code holds yet: load with `specster spec R-a vN`, the version its line names, the meta-spec of each one that touches the screens this Release's need is about, as you read them from the Brief's sentences, and in doubt load it. It prints that meta-spec alone, with the sentences of the User Stories it covers; read a long output as `cli.md` says. Set aside the others, unloaded. The real app, for the rest, is read in the code. With “the real app”, or without “## Base”, as for an Archived Release, there is nothing to load. Done when each Release of the Base is loaded or set aside.
3. **Check the conversation** for the text of an Interview Entry or a Spec Version of this Release, the `R-n` in the Brief's title. An earlier `specster load` on the Release or on one of its User Stories brings them, as does `specster spec` on the Release, and `/specster:load`, `/specster:interview` and `/specster:meta-spec` all run one. Done when you know whether it holds any.
4. **Report** to the User, in the documents language, in this order:
   - When step 3 found any, a warning first, such as “Warning: this conversation already holds the Interview or a version of R-3, so I know its decisions. To start from the need alone, open a new conversation.” The report goes on all the same.
   - The title, the sentence of each User Story, or that the Release has none yet, and, in one sentence, the number of Notes loaded, those of the User Stories and of the Release together, of Tasks, those under “Linked Tasks”, and of Sheets, those under “Linked Sheets”. Take them in that order: counts that follow each other share one “loaded”, joined by commas and “and”, and the empty ones that follow each other one “no”, joined by commas and “or”: “1 Note, 1 Task and 2 Sheets loaded.”, “5 Notes and 2 Tasks loaded, no Sheet.”, “No Note or Task, 1 Sheet loaded.”, “2 Notes loaded, no Task, 3 Sheets loaded.” or “No Note, Task or Sheet.”
   - The Base, in one line: its rank, then the Releases it names, those whose meta-spec you loaded and those you set aside, such as “Base: Roadmap no. 3, on R-12 v2 and R-13 v1. Read: R-12 v2; set aside: R-13 v1.”, “Base: Roadmap no. 1, on the real app.” or “Base: out of the roadmap, on the real app.”. Without “## Base”, as for an Archived Release, leave it out.
   - For each Sheet whose HTML you couldn't read to its closing fence, the warning `cli.md` gives, naming it with its size.
   - When the Brief's last line, before “## Base” if any, says “Not loaded: …”, a warning that a new grilling can contradict what isn't loaded, such as “Warning: this Release already has an Interview (2 entries) and a Spec Version v3, which I haven't loaded: a new grilling can contradict them.”
   - When the Brief says “Archived on …”, a warning that an Interview Entry will be refused until the Release is unarchived, such as “Warning: R-3 is archived: an entry to its Interview will be refused until it is unarchived.”
   - Last, what comes next, such as “Start your grilling here, then `/specster:interview R-3` to save it.”, or, with no User Story, an invitation to add one before a grilling, such as “Add a User Story to it before starting a grilling.”

   The warnings block nothing: ask no confirmation, and leave the grilling for the User to start. Done when the report holds each of these that applies and ends on what comes next, which ends your turn.
