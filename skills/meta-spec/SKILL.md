---
name: meta-spec
description: "Write a Release's meta-spec from its Interview, or its next version after a change of its group, from a one-sentence change request or from the changes its Collaborators requested, on the app as the Releases of its Base will leave it, and add it to Specster as a Spec Version."
disable-model-invocation: true
---

A **meta-spec** is a functional spec holding a mockup of each screen it changes: one HTML document the client reads and tries, kept in Specster as a Spec Version of a Release. Write one for the Release named first in the arguments (`R-n` or its address). Given `US-n` or a User Story's address, propose its Release, or to create one, as the first step says.

Two things call for the meta-spec's next version, changed only where they reach:

- A sentence after the Release is a **change request**. Without one, the **changes requested** by Collaborators on the Current Spec Version, which `specster load` prints under the Release's state, are proposed to the User as one, as step 3 says.
- A **group change** is what `specster load` prints last, while the group differs from what the Current Spec Version covers, such as “The group has changed since v1: US-8 added, US-5 removed. Add a meta-spec so that it covers the current group.”.

Either gives a version in the format of [`FORMAT.md`](FORMAT.md) and in the documents language, even from a Current Spec Version in an older format or in the other language: its layout and its words then change throughout, and its content still changes only where they reach. The Spec Versions already sent stay as they are.

Run the CLI, and choose the language of what you write, as [`../cli.md`](../cli.md) says. What a meta-spec holds, what its sections are called in each language, and what Specster's preview allows, is in [`FORMAT.md`](FORMAT.md); its sections go here by their English names.

1. **Confirm the Release**, as [`../confirm-release.md`](../confirm-release.md) says, the need being what the Interview and the conversation are about. The load prints its state, whether it is frozen, where the Validation of its Current Spec Version stands, with the changes requested, its User Stories with their sentences and Notes, the Sheets linked to them, named under “Linked Sheets” without their HTML, its Base, under “## Base”, its Interview, and the Current Spec Version, if any, with the User Stories it covers. Done when that file's criterion is met and all of this is in the conversation.
2. **Complete the Interview**, on a group change that adds a User Story. For each one added that the Interview doesn't cover yet, ask the User the questions its need raises, then send them with their answers, written as the transcript of [`../interview/SKILL.md`](../interview/SKILL.md): `specster interview add <R-n>`, on the standard input. Done when the Interview covers every User Story added, or none was added.
3. **Settle the content.** First, without a change request in the arguments, read what the load printed under the line “Validation of vN: …”, written under the Release's state once its Current Spec Version was submitted for validation. When it holds changes requested, each “Changes requested by sofia@studio.example on 16 December 2026 at 09:12:” followed by its text, propose them to the User as the change request of the next version: quote each one, numbered, with its Collaborator's address and its text, word for word, in the language they wrote it in, then ask which to take, such as:

   ```
   Changes are requested on R-12 v2:
   1. sofia@studio.example: “Show the slots as a list, not as pills.”
   2. marc@cooperative.example: “Add the price under each slot.”
   Shall I take them as the change request of v3? Say which, or “all”.
   ```

   Those the User takes, word for word, are this version's change request, beside a group change if there is one. Without that line, with one that names no changes requested, or when the User takes none, carry on as without a change request. Then:

   - Without a change request or a group change: every decision of the Interview.
   - With either: the Current Spec Version, unchanged except where they reach. A User Story added brings its rules from the Interview; one removed takes out those only it needed. When a change request leaves a choice open, such as “another colour” naming no colour, ask the User, offering two or three options that suit the page; when it is clear, ask nothing.

   An Entry can end on a **recap**: a question restating its decisions for the User to confirm, several in a row after corrections. Nothing marks it: recognise it by what it does. Of an Entry's recaps, the last one the User answered holds as the Entry's final decision, with the correction of a “yes, except …” applied over it, and the details it leaves out of the fuller answers before it still hold. A recap whose answer is empty validates nothing: the answers before it hold.

   Check the Interview's decisions this content draws on: all of them without a change request or a group change; on a group change, those a User Story added brings. A change request, or a group change that only removes, draws on none: skip this check, and say nothing of it. Look for two decisions that can't both hold: one it draws on and one from another Entry, of any date, or a recap that holds and an answer above it in its own Entry:

   - **Already settled**: a later Entry chooses between them, knowing both, as an answer to the question below does. That Entry holds: leave the question unasked.
   - **Not settled**: the User chooses, even when one Entry is more recent or one decision is a recap. Never pick the most recent on your own, as a grilling from a Brief can contradict by ignorance, not by choice, and a recap can drop a detail by oversight, which a “yes” doesn't prove the User saw. Show the two decisions with their dates and ask which holds, in the documents language, offering each as an answer, such as:

     ```
     Two entries of the Interview contradict each other:
     • entry of 12 October 2026: “The unsubscribe link is at the top of the e-mail.”
     • entry of 5 November 2026: “The link is at the bottom of every e-mail.”
     Which one holds?
     ```

     or, within one Entry:

     ```
     In the entry of 18 November 2026, the recap contradicts an answer above it:
     • answer: “The former addresses answer a 404.”
     • recap: “The former addresses lead to the preview.”
     Which one holds?
     ```

     Send the question and the answer, written as the transcript of [`../interview/SKILL.md`](../interview/SKILL.md): `specster interview add <R-n>`, on the standard input. The content follows that answer. Tell the User, such as “Your answer is saved as a new entry: the question won't come back at the next version.”

   When the check leaves nothing to ask, say so, such as “No entry contradicts another.”

   Then read each Sheet under “Linked Sheets” that a decision this content draws on names, such as “The page follows the mockup of S-3.”, or “… of F-3.” in an older Entry, with `specster sheet load S-n`, its HTML whole, reading a long output as `cli.md` says. Keep of it only what the Interview decided of it, such as a mockup's layout when the decision takes its layout. A Sheet no such decision names brings nothing: leave it unread. When a Sheet is too large to read whole, give the User the warning `cli.md` gives at once, and go on with what you read.

   Then start from the Base. “## Base” names the Releases above this one in the Roadmap that have a meta-spec, such as “R-12 v2 · Online bookings · US-12, US-14”, or says “the real app”. The meta-spec draws the app as it will be once these Releases are delivered, which neither your memory nor the code holds yet: load with `specster spec R-a vN`, the version its line names, the meta-spec of each one that touches the screens this content touches, and in doubt load it; set aside the others. Take from each loaded one what it changes on those screens, as its “Screens touched” and “Behavior” say, and read the real app, for the rest, in the code. Note those you read and those you set aside, for the line under the header. With “the real app”, as out of the Roadmap, there is nothing to load, and no such line.

   Then list the screens this content touches, as [`FORMAT.md`](FORMAT.md) defines them, on your own: the User checks the list on the draft, at step 5. Search the codebase for every place that uses what changes, such as a shared component, text or piece of data, and the meta-specs of the Base you loaded for the screens they add or change, and list each screen these places appear on: those a feature is used on, and those it changes as a side effect.

   Done when every rule, state and mockup detail traces back to a decision of the Interview that holds, the change request or the group change, each Release of the Base is loaded or set aside, the search has covered every place in the code that uses what changes and each screen these places appear on is in the list, and every contradiction touching a decision this content draws on is settled: by an Entry already there, or by a new one the CLI confirmed with “Entry saved to the interview of R-n.”
4. **Write the draft** to a file in a temporary folder outside the repo (`mktemp -d`), named after the Release, such as `R-2.html`, and open it in the User's browser (`open` on macOS, `xdg-open` on Linux). Under its header, when the Base names Releases, write the line of step 3, « Lues : R-12 v2 ; écartées : R-13 v1 » or “Read: R-12 v2; set aside: R-13 v1”, as [`FORMAT.md`](FORMAT.md) says. With a change request or a group change, add its line to the “Versions” section. From a Current Spec Version in an older format, that line also names each touched screen that this format brings in, such as « Depuis v1 : US-33 retirée. La page Archives, touchée par effet de bord, a maintenant sa maquette. » or “Since v1: US-33 removed. The Archives page, touched as a side effect, now has its mockup.”. Done when the draft opens in the browser.
5. **Get the User's approval**: ask them to try the draft, checking on it that “Screens touched” lists every screen whose look changes, and correct the file until they approve it. Done when they approve.
6. **Send it**: `specster spec-version add <R-n> < <draft>`, then delete the temporary folder. When the version it replaces had a request of validation, the CLI prints a line under its confirmation, such as “The validation of v2 was requested from sofia@studio.example: v3 has none yet.”: keep it for the report. Done when the CLI prints “R-n vN added: it is the Current Spec Version.” and the folder is gone.
7. **Update the tickets**, after a group change: in the repo's issue tracker, have each open ticket citing “Meta-spec: R-n”, or « Meta-spec : R-n » as older ones do, cite the new version instead, the rest of it staying as it is (check each citation is R-n itself, not R-n0). A closed ticket keeps its citation, as it was built on that version. Done when no open ticket cites an earlier version of it, or none exists yet.
8. **Report** to the User, in the documents language: the new version, written “R-n vN”, which the Release's page in Specster now previews, and the tickets updated, if any. When `spec-version add` printed the line on the request of the version before, at step 6, add that the new version starts without a Validation, as a request stays with the version it was made on: “It starts without a validation.” Without that line, when the load wrote the line “Validation of vN: …”, add it this way instead: “It starts without a validation: request it again on the Release's page.” Then that no spec is written until they freeze the Release on that version, on its page, as the agent never freezes one, by the state the load wrote: “Add it to the roadmap, then freeze it on its page once it is ready to build.” for “Not frozen · out of the roadmap”, “Freeze it on its page once it is ready to build.” for “Not frozen”, or, frozen, “It has now changed since its freeze: freeze it again on its page once it is ready to build.”, adding, when step 7 updated tickets, that they wait for that Freeze, as a ticket citing another version than the frozen one isn't implemented. When step 6 kept that line, and only then, end the report on the proposal, in one line, to request the validation of the new version, such as “Request the validation of R-12 v3?”: on a yes, propose its recipients and its message, and create the request only as the rule of the “Meta-specs” section of `CLAUDE.md` on having a Spec Version validated says. Without that line, propose nothing.
