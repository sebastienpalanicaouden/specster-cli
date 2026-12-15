# Running Specster's CLI

The skills of this plugin read and write Specster through its CLI, `specster`, from this repo.

Run `specster` when the command exists (`command -v specster`); otherwise run `npx --yes github:sebastienpalanicaouden/specster-cli` in its place, with the same arguments.

The CLI needs:

- to be connected to Specster. When it says it isn't, “The CLI is not connected to …: run specster login.”, or that its stored token was refused, “The stored token was refused (deleted or revoked): run specster login.”, run `specster login` yourself, in the background. Give the User the code it prints, and ask them to check it on the page it opens in their browser, or at the address it prints when it opens none, then to approve it there. Once it prints “Signed in as …”, run the command again and carry on. When the CLI says Specster moved, “Specster has moved: …”, run the `specster init` it gives yourself, then `specster login` as just said, giving the User its code and waiting for their approval, then run the command again; when it gives a new address to use instead, “Use the new address: …”, run the command again with that address. When the CLI says “The token of SPECSTER_TOKEN is refused: remove it or replace it.”, ask the User to remove `SPECSTER_TOKEN` or replace its token, in their own terminal rather than in the conversation: it comes before the token `specster login` stores;
- for `R-n` and `US-n`, a `.specster.json` in the current folder or one above it, which `specster init <Project URL>` writes. An address works without it: a Release's, such as `https://specster.dev/projects/<id>/releases/3`, or a User Story's, such as `https://specster.dev/projects/<id>/us/2`.

When `load`, `brief`, `roadmap` or `spec` writes first, on the standard error, “The “Meta-specs” section of CLAUDE.md is older than this CLI: run specster init.”, its output is whole all the same: run `npx --yes github:sebastienpalanicaouden/specster-cli init` yourself, with no address, even where `specster` is installed, as an installed CLI may be older than the section. It replaces the “Meta-specs” and “Sheets” sections of this repo's `CLAUDE.md` with the CLI's, the latter in the place of an older “Fiches”: read them again there, as their rules hold from then on, and carry on. Should an installed `specster` still write the warning afterwards, it is the older one: tell the User to update it, and run the CLI through `npx` meanwhile.

When one of them writes first, there too, “The documents language of CLAUDE.md is no longer your account's: run specster init.”, its output is whole as well: run the same `init`, read again what it changed in `CLAUDE.md`, and carry on, your documents in the language that the line “Documents language” of “Meta-specs” then names.

Any other time the CLI exits with 1, `specster login` included, its standard error is a message for the User, in English: relay it as it is, with what to do when it says so (run `init`, for instance), and stop there.

**An output in French**: the CLI writes in English for every account, and these skills know that output alone, quoted as it prints it. Its own words in French, such as “## Tâches reliées” or “La CLI n'est pas connectée à …”, are those of an older `specster`, installed on this computer: ask the User to update it, with `npm install --global github:sebastienpalanicaouden/specster-cli`, and run the CLI through `npx`, as above, meanwhile. Run there again the command that answered in French, unless it has already written something, such as an Entry, which a second run would add twice. What the User wrote, a title or a sentence for instance, is printed in their own language, and says nothing of the CLI's age.

**A Sheet** is cited `S-n`. What was written when it was a « Fiche », such as a Note, a Task or an Interview, cites it `F-n`, which names the same one, `F-4` being `S-4`, and which the CLI takes too: leave it as it is there, and write `S-n` yourself.

**A long output**: when the harness saves the CLI's output to a file and shows only its start, such as “Output too large … Full output saved to: …”, read that file whole, in chunks if need be. A Sheet's HTML too large to read whole: read its start, measure its size in the file, and warn the User, naming the Sheet with its size, such as “Warning: S-3 is 4.2 MB, I could only read its start.”, where the skill running the command says.

Send text on its standard input through a quoted heredoc whose delimiter the text cannot contain, so the shell keeps every character as it is:

```sh
specster interview add R-2 <<'SPECSTER_END'
…
SPECSTER_END
```

## The documents language

The **documents language** is the one that the line “Documents language” of the “Meta-specs” section of `CLAUDE.md` names, French or English; without that line, English. Write in it:

- **what you keep**, in Specster or on GitHub. Its wording is given in both languages, French between « » and English between “ ”: take, word for word, that of the documents language. A document already written keeps its language;
- **your reports** to the User, with the warnings and questions these skills word. Their wording is given in English alone, as a model: say it in the documents language, what a report takes from the CLI's output included, such as a Release's state, while what the User wrote, such as a title or a sentence, stays as they wrote it. The rest of the conversation is in the language the User writes in.
