# specster-cli

[Specster](https://specster.dev) from the command line, for a terminal or an agent such as Claude Code: connect it to Specster through your browser, link a folder to a Project, list its User Stories, create them and change their sentences, group them in Releases, read its Roadmap, read and add to a Release's Interview and Spec Versions, give it a Tag, write the Notes of a Release or a User Story, give them their Labels and archive them, and note the Project's Tasks, mark them done and link them to its User Stories, and list, read, create and change its Sheets, give them their Labels and link them to its Tasks and to its User Stories, those of a Release's User Stories named when it is loaded and given with their HTML in its Brief. A single file with no dependencies, for Node.js 20 or later.

## Run it

With no install, npx fetches it from this repo. Each command then takes a few seconds, as npm checks this repo for a newer version every time:

```sh
npx github:sebastienpalanicaouden/specster-cli <command>
```

Installed once, `specster` answers at once; run the same command again to update it:

```sh
npm install --global github:sebastienpalanicaouden/specster-cli
specster <command>
```

`specster --version` then says which version is installed, such as « specster 0.11.0 », read from the `package.json` installed beside `specster.mjs`, and exits with 0. It calls no Specster and reads no token, so it works in any folder, linked or not, and without a network. Only `--version` is known, neither `-v` nor `version`, and anything after it gets the usage on the standard error, with 1, as an unknown command does.

## Sign in

The CLI, and the plugin through it, act for you with a Personal Token, which `specster login` gets through your browser and stores itself, once on each computer:

```sh
specster login
```

It asks Specster for a code, opens your browser on the page of that code, « Connecter la CLI », and prints, line by line:

```
Opening the browser on https://specster.dev/cli?code=WDJB-MJHT
Check that the page shows the code WDJB-MJHT, then approve it there.
Waiting for your approval (10 minutes at most)…
```

On that page, signing in first if Specster asks, check that it shows the same code and the name of your computer, and click « Autoriser ». The terminal then says « Signed in as camille@popote.fr on https://specster.dev. Token stored in the Keychain. ». The token shows in « Mon compte », « Jetons personnels », under the name the page gave it, « CLI · <computer> » unless you changed it there, and is deleted there as the others are. « Refuser » ends `login` on « Sign-in refused in the browser. », and 10 minutes without an answer on « The code has expired: run specster login again. ». One address gets at most 10 codes an hour, past which `login` stops on « Too many code requests: try again in an hour. ».

The token is never printed, nor written in a program's arguments. On a Mac, unless `SPECSTER_CONFIG_DIR` is set, it goes to your default Keychain, as an entry of service `specster-cli` whose account is the address of Specster. Elsewhere, it goes to `~/.config/specster/tokens.json`, a file only you can read (0600), in a folder only you can open (0700), and the last line ends on « Token stored in ~/.config/specster/ ». Every command reads it back from there: there is no line to add to `~/.zshrc`, nor Claude Code to restart. Should the Keychain refuse the token, `login` revokes it at once, stores it nowhere else, and stops on « The Keychain refused the token: set SPECSTER_CONFIG_DIR to store it in a file. ».

`login`, `status` and `logout` take the address of a Specster, whose origin alone counts, such as `specster login http://localhost:3000`; without one, that of the folder's Project, linked by `init`, or else https://specster.dev. Anything else, `--help` included, gets « Give the address of Specster, such as https://specster.dev. » and the usage. The CLI stores one token for each address, and every other command sends the one of the address it acts on, that of the linked folder or of the Release or User Story given by its address, unless `SPECSTER_TOKEN` is set.

Already connected with a token that works, `login` says « Already signed in as camille@popote.fr on https://specster.dev. » and stops: to change accounts, run `specster logout`, then `specster login`. Without a token, a command says « The CLI is not connected to specster.dev: run specster login. », the host with its port, such as `localhost:3000`. When Specster refuses the stored token, deleted in « Mon compte » or by an Administrator's `user:reset-password`, which deletes them all, it says « The stored token was refused (deleted or revoked): run specster login. », and `login` connects again.

`specster status` says whose account the CLI is connected with, on which address, and where its token comes from: « Signed in as camille@popote.fr on https://specster.dev, with the token stored in the Keychain. », « …, with the token stored in ~/.config/specster/. » or « …, with the token of SPECSTER_TOKEN. ». Without a token, or with one refused, it says what any command would.

`specster logout` revokes the stored token in Specster, where it leaves « Jetons personnels », then erases it from this computer: « Signed out of https://specster.dev: the token is revoked and erased from this machine. ». A token already deleted in « Mon compte » is erased all the same. Should Specster not answer, `logout` keeps the token and stops on the error, to be run again; should the Keychain fail to erase it, it stops on « The token is revoked, but the Keychain did not erase it: run specster logout again. ». Without a stored token, it says « No token stored for https://specster.dev. ». With `SPECSTER_TOKEN` set, which it neither sends nor touches, it adds « SPECSTER_TOKEN is still set: remove it yourself. ».

What `login`, `status` and `logout` say goes to the standard output, line by line, « Already signed in » and « No token stored » included, with 0; what they refuse, to the standard error, with 1. An agent following the rules that `init` writes, or the plugin, runs `specster login` itself, in the background, when the CLI isn't connected: it gives you the code to check on the page before you click « Autoriser ».

### On Ubuntu

`specster login` works the same, the token going to `~/.config/specster/tokens.json`. With a screen, `DISPLAY` or `WAYLAND_DISPLAY` set, the CLI opens the page with `xdg-open`. Without one, as over SSH, it opens nothing, rather than start a text browser in the terminal, and its first line becomes:

```
Open https://specster.dev/cli?code=WDJB-MJHT in your browser.
```

Open that address in a browser on any computer, check the code and click « Autoriser »: the CLI only sends requests out to Specster, so no port needs forwarding over SSH. `specster login --no-browser` does the same anywhere, a Mac included, and a browser that fails to open counts as none.

### SPECSTER_TOKEN and SPECSTER_CONFIG_DIR

`SPECSTER_TOKEN`, when set and not empty, comes before the stored token, for CI or a computer that can reach no browser. Create its token in Specster: in « Mon compte », « Jetons personnels », name it after the computer or the job, click « Créer le jeton », and copy it at once: it starts with `specster_` and is shown only this once. Give it as a secret, out of commits and out of conversations with an agent, where it would stay in the transcript: whoever has it can read and change your Projects until you delete it. Refused, it makes every command say « The token of SPECSTER_TOKEN is refused: remove it or replace it. », which `login` can't help with, since `SPECSTER_TOKEN` comes first. `login` checks the stored token alone, whatever `SPECSTER_TOKEN` says, and `logout` revokes the stored token alone.

`SPECSTER_CONFIG_DIR` names the folder of `tokens.json`, in place of the Keychain or `~/.config/specster/`, as `GH_CONFIG_DIR` does for `gh`: with it, the CLI never runs the Keychain, and `login` ends on that folder, the home folder written `~`, such as « Token stored in ~/specster-essai/ » for `SPECSTER_CONFIG_DIR=~/specster-essai specster login`. It is what to set when the Keychain refuses the token.

### From the old setup

Before v0.11.0, you stored the token yourself, in the Keychain's `specster` entry or in plain text in `~/.zshrc`, which set `SPECSTER_TOKEN`. Once the CLI is updated, as « Run it » says, on each computer:

1. **Run `specster login`.** It checks the stored token alone, so it connects while `SPECSTER_TOKEN` is still set.
2. **Delete the old setup**: the Keychain's entry, if you made one, with `security delete-generic-password -a "$USER" -s specster`, and the line of `~/.zshrc` that sets `SPECSTER_TOKEN`, which `grep -n SPECSTER_TOKEN ~/.zshrc` shows.
3. **Restart Claude Code, one last time**, from a new terminal: a session keeps the `SPECSTER_TOKEN` it started with, as does the terminal it started from. Then `specster status` says « …, with the token stored in the Keychain. ».

The old token works until you delete it in « Mon compte », « Jetons personnels ».

### When Specster moves

The CLI follows no redirection. Should Specster answer with one to another origin, as its old address does once Specster is served at a new one, any command, `login`, `status` and `logout` included, stops there, on the standard error, with 1, whatever the new address. It sends nothing to the new address, its token least of all, rewrites no `.specster.json` and touches neither the Keychain nor `tokens.json`: the old token stays stored under the old address, and Specster still takes it until you revoke it.

What it says depends on where the address came from. From the folder's link, `.specster.json`, which `login`, `status` and `logout` also take when given no address in a linked folder, it gives the two commands to run, with the Project's whole address at the new origin, after which the command works again:

```
Specster has moved: <old origin> → <new origin>. Link this folder again with specster init <new origin>/projects/<id>, then connect the CLI again with specster login.
```

From an address given, a Release's, a User Story's or a Sheet's, or the one given to `login`, `status` or `logout`, it gives that address at the new origin, to use instead, without a word of `init`:

```
Specster has moved: <old origin> → <new origin>. Use the new address: <new origin>/projects/<id>/releases/5.
```

So does https://specster.dev, the address that `login`, `status` and `logout` take outside a linked folder when given none: « Use the new address: <new origin>. ». A redirection within the same origin is an answer the CLI doesn't expect, as any other: the command stops on « Specster answered 308. », with its code, and follows it no more.

An agent following the rules that `init` writes, or the plugin, acts on either message itself: it runs the `specster init` the first one gives, then `specster login` in the background, giving you the code to check before you click « Autoriser », then its command again; on the second one, it runs its command again at the new address.

## Commands

```sh
specster --version                         # prints the CLI's version, such as « specster 0.11.0 », without Specster
specster login [address] [--no-browser]    # connects the CLI to Specster through the browser, and stores its token
specster status [address]                  # says whose account, on which address and with which token the CLI is connected
specster logout [address]                  # revokes the stored token, then erases it from this computer
specster init <project URL>                # links this folder to the Project, in .specster.json, and writes « Meta-specs » and « Fiches » in CLAUDE.md, or replaces those that differ from the CLI's
specster init                              # keeps the linked folder's Project, and writes or replaces those sections the same way in its CLAUDE.md
specster us list                           # prints all the Project's User Stories, archived ones included, by number
specster us create                         # creates a User Story in the Project, with the standard input as its sentence
specster us edit US-n                      # replaces the User Story's sentence with the standard input
specster roadmap                           # prints the Project's Roadmap, its Releases in its order, each with its stage and its User Stories
specster release list                      # prints the Project's Releases, the most recent first
specster release create "<title>" [US-n…]  # creates a Release in the Project, and adds the User Stories to it
specster release add R-n US-n…             # adds User Stories to the Release
specster release remove R-n US-n…          # takes User Stories out of the Release, without deleting them
specster release tag R-n <text>            # sets the Release's Tag; an empty text takes it off
specster release archive R-n [vN]          # archives the Release with its User Stories, delivered of its Spec Version vN, or of its last Freeze's
specster release unarchive R-n             # unarchives them
specster interview add R-n                 # adds the standard input, word for word, to the Release's Interview
specster spec-version add R-n              # adds the standard input, HTML, as the Release's next Spec Version
specster note add US-n|R-n                 # adds the standard input, word for word, as the next Note
specster note edit US-n|R-n <N>            # replaces the text of Note N with the standard input
specster note list US-n|R-n                # prints the Notes, oldest first
specster label list                        # prints the Labels of the User Stories, those of the Releases, then those of the Sheets, with their colors
specster label add US-n|R-n|F-n <name>…    # gives Labels of its list to the User Story, the Release or the Sheet
specster label remove US-n|R-n|F-n <name>… # takes Labels off the User Story, the Release or the Sheet
specster archive US-n                      # archives the User Story, if it is in no Release
specster unarchive US-n                    # unarchives it, if it is in no Release
specster task list [--done]                # prints the Project's Tasks to do, or those done, in the order of their tab
specster task add                          # adds a Task to the Project, with the standard input as its text; prints its T-n
specster task edit T-n                     # replaces the Task's text with the standard input
specster task delete T-n                   # deletes the Task, with its links to User Stories
specster task done T-n                     # marks the Task done
specster task undone T-n                   # puts it back to do
specster task link T-n US-n…               # links the Task to the User Stories
specster task unlink T-n US-n…             # unlinks it from them
specster sheet list                        # prints the Project's Sheets, those in progress then the archived ones
specster sheet load F-n                    # prints the Sheet's HTML, alone
specster sheet create --title "<title>"    # creates a Sheet in the Project, with the standard input, HTML, as its content
specster sheet edit F-n [--title "<title>"]  # changes the Sheet's title, replaces its HTML with the standard input, or both
specster sheet link F-n T-n|US-n…          # links the Sheet to the Tasks and the User Stories
specster sheet unlink F-n T-n|US-n…        # unlinks it from them
specster load R-n [vN]                     # prints the Release, whether it is frozen, its User Stories, their Tasks, their Sheets without their HTML, its Base, its Interview and a Spec Version, the Current one by default
specster load US-n [vN]                    # prints the User Story's Release the same way, or, in none, its sentence, Notes and Tasks
specster brief R-n                         # prints the Release's Brief: its User Stories with their Notes and Tasks, their Sheets with their HTML, its own Notes, and what isn't loaded, then its Base
specster spec R-n [vN]                     # prints a meta-spec alone: the sentences of the User Stories it covers, then its HTML, the Current one by default
```

`init` takes the Project's address as your browser shows it, such as `https://specster.dev/projects/<id>`, and writes `.specster.json` in the current folder. It also writes the « Meta-specs » and « Fiches » sections of that folder's `CLAUDE.md`, the agent's rules on meta-specs and on Sheets, adding those it lacks and replacing those that differ from the CLI's, as « Link a repo » says; with no address, in a linked folder, it keeps its link and does the same. The other commands then find it in that folder or the nearest one above, as git does, so `R-3` or `US-2` is enough. A command acting on one Release or User Story also takes its address instead, such as `https://specster.dev/projects/<id>/releases/3` or `https://specster.dev/projects/<id>/us/2`, which needs no linked folder, and `label add` and `label remove` take a Sheet's too, such as `https://specster.dev/projects/<id>/fiches/4`. Each of these addresses is taken in French as well, `https://specster.dev/projets/<id>…`, as an older Specster's pages have it; the CLI itself calls the routes of Specster's API in English alone, `/api/projects/<id>/…`. The User Stories that `release create`, `release add` and `release remove` name go by `US-n` alone, and `release create`, `us create` and `us list` need the link.

`us create`, `us edit`, `interview add`, `spec-version add`, `note add`, `note edit`, `task add`, `task edit`, `sheet create` and `sheet edit` read the standard input, for instance from a heredoc, so nothing needs to be saved to a file, and an apostrophe needs no quoting:

```sh
specster us create <<'EOF'
En tant que rédactrice, je veux publier un article, afin d'être lue.
EOF
specster interview add R-2 <<'EOF'
Question : quel bouton ?
Réponse : « Copier », après la phrase.
EOF
```

`us create` prints the new User Story's number and its sentence as Specster saved it, such as « US-37 created: “En tant que rédactrice, je veux publier un article, afin d'être lue.”. », and `us edit` prints « US-37 edited. ». As on Specster's pages, the spaces and blank lines around the sentence are taken off and the rest is kept as written, line breaks included; an empty sentence, or one over 500 characters, prints Specster's refusal, such as « The User Story is 612 characters long, for 500 at most. ». Neither the CLI nor Specster checks the form « En tant que …, je veux …, afin de … »: like the web form, they take any sentence that isn't empty, of 500 characters at most. `us create` puts the User Story in no Release: `release add R-n US-n` does that next. Neither command takes the sentence as an argument, and the CLI deletes no User Story. `us edit` may run again without risk; an Archived User Story refuses it, with Specster's message saying what to unarchive, the User Story itself or its Release.

`us list`, in a linked folder, prints all the Project's User Stories, in progress and archived, in the order of their numbers, with no filter, so that an agent about to write a new one can take up the words of the others and see whether one already says the same, a need already delivered included. Each is « US-12 · » or, once archived, « US-3 · archived · », then its sentence as written, line breaks included, and a blank line parts two of them; neither its Release, nor its Labels, nor its dates are printed:

```
US-3 · archived · En tant qu'utilisateur, je veux catégoriser mes User Stories avec des Labels, afin de les différencier dans les listes.

US-12 · En tant qu'utilisateur, je veux mettre une User Story en favorite, afin de la retrouver en tête de liste.

US-14 · En tant qu'utilisateur, je veux que l'agent crée une User Story,
afin de ne pas la recopier à la main.
```

Without any, it prints « This Project has no User Story yet. ». It takes no argument: given one, whatever it is, it prints the usage. Against a Specster older than the CLI, which serves only the creation of a User Story there, it prints « Specster, at https://specster.dev, does not know this command yet: it is older than the CLI. », as any command newer than Specster does.

`roadmap`, in a linked folder, prints the Project's Roadmap: the Releases in progress you put on its « Roadmap » page, in the order you will build them, one line each, its rank, its number, its title, its stage and its User Stories:

```
1 · R-12 · Réservations en ligne · meta-spec v2 frozen · US-12, US-14
2 · R-13 · Paiement · meta-spec v1 frozen · changed since · US-15
3 · R-14 · Avis · meta-spec v1 · US-16
4 · R-15 · Recherche · grilled · US-17
5 · R-16 · Export · brief · no User Story
```

The stage is written by Specster in the words of the Release's badge on that page: « meta-spec v2 frozen » once you froze it on its v2, followed by « · changed since » once it no longer is what you froze, « meta-spec v1 » with a meta-spec, its Current Spec Version, « grilled » with an Interview alone, and « brief » where the page shows no badge, so that an agent doesn't read a stage from a blank. A Release without a User Story has « no User Story », as in `release list`. Neither a Release out of the Roadmap nor an archived one is there, the delivered ones included, which the page lists apart under « Livrées »; an empty Roadmap prints « This Project's roadmap is empty. ». It takes no argument: given one, it prints the usage. It only reads the Roadmap: no command puts a Release in it, takes one out, moves, freezes or unfreezes one, which you do on Specster's pages. Against a Specster older than the Roadmap, it says Specster is older than the CLI.

`release list` prints a line per Release, in progress or archived, skipping what it lacks, such as « R-3 · Écrire et publier · archived · tag v1.2.0 · US-2, US-3, US-5 · merged », with « no User Story » for an empty one. `release create` sends two requests: when the User Stories are refused, the Release stays, already announced, and the command exits with 1. `release add` and `release remove` change all the User Stories named or none, and print a line for each, then the warning when the group now differs from what the Current Spec Version covers: « The group has changed since v1: US-8 added, US-5 removed. Add a meta-spec so that it covers the current group. ». A User Story is in one Release at most, and leaves it before entering another. `release tag` takes its text as one argument, between quotes when it has spaces, and `""` takes the Tag off. `release add`, `release remove`, `release tag`, `release archive` and `release unarchive` may run again without risk: nothing changes the second time.

`release archive R-12 v2` notes the Spec Version the Release is delivered of, which it must have, and says so: « R-12 archived from its v2, with US-12 and US-14. ». A version it doesn't have is refused, « R-12 has no v5. », exiting with 1, and nothing is archived; one written otherwise than `vN`, or `N`, gets the refusal of `load`, « Name the Spec Version by vN, such as v2. ». Without a version, it prints what it always has, « R-12 archived, with US-12 and US-14. », and Specster notes the version of the Release's last Freeze, even lifted since, or none. A Release already archived keeps the version it was delivered of: « R-12 was already archived. ». Only a delivered Release, archived with « merged », shows that version on its page, « Livrée de sa v2 », and the Releases frozen under it on that version aren't marked « changed since » by its delivery. Against a Specster older than the CLI, which reads no version, it archives as without one, and says so the same way.

`load R-n` prints Markdown: the Release's title, when it was archived if it is, its state, « Tag: v1.2.0 » or « Tag: none », « Labels: À relire, bug » if it has any, its User Stories, each with its sentence and Notes, « ## Linked Tasks », « ## Linked Sheets », « ## Base », each Interview Entry with its date, then the Spec Version's HTML under a heading saying what it covers, and last that same warning. `load US-n` first says « US-2 is in R-3. », then prints its Release the same way, and is what keeps older citations such as `US-2 v1` readable; a User Story in no Release has only its sentence, « No Release. », its Notes and « ## Linked Tasks » with its own Tasks, and no Sheet, and asking it for a version is refused.

The state of a Release in progress, right under its title, is written by Specster in the words of its pill on the Release's page: « Frozen on 8 December 2026 at 10:05: v2, on R-12 v2 and R-13 v1 » once you froze it on its v2 and the Releases above it, or « …: v2, on the real app », the same followed by « · changed since » once it no longer is what you froze, still on the version and the Base you froze, so that the agent can compare that version with the one a spec cites, « Not frozen » in the Roadmap, or « Not frozen · out of the roadmap ». Under it, in the same block, « Base not delivered yet: R-12 », or « …: R-12 and R-13 », names the Releases of the Base it froze not yet delivered of the version it names; once they are, the line goes. `load` refuses nothing for its state: it serves the grilling and the meta-spec too. The CLI never freezes a Release nor unfreezes it, and neither puts it in the Roadmap, takes it out nor moves it: you do, with « Figer », « Défiger », « Ajouter à la roadmap » and « Retirer de la roadmap » on the Release's page, and by moving its card on the Roadmap page. An agent that follows the rules `init` writes never freezes nor unfreezes one either, even when you ask it: it writes no spec until you freeze the Release, and archiving, which unfreezes it and takes it out of the Roadmap, is its only exception.

« ## Base », which `load` prints right before « ## Interview » and `brief` last, says what the Release is drawn on: its rank, « Roadmap no. 3 » or « Out of the roadmap », then, on the lines that follow, one line per Release above it in the Roadmap that has a meta-spec, in the Roadmap's order, « R-12 v2 · Réservations en ligne · US-12, US-14 », its Current Spec Version, its title and its User Stories, « no User Story » for an empty one, or « the real app » without any. A Release above without a meta-spec isn't in it. An Archived Release has neither a state nor « ## Base ». Against a Specster older than the Roadmap, whose Release has neither, `load` and `brief` print what they always have.

« ## Linked Tasks » holds the Tasks linked to the User Stories, each once, even when several of them link it, those to do first, the most recently added first, then those done, the most recently done first. Each is a block as `task list` prints it, a level lower: « ### T-7 · To do » or « ### T-3 · Done on 7 November 2026 », its gray line ending, in a Release, with the User Stories of that Release that link it, « User Stories: US-28, US-38 », then its whole text. Without any, it says « No linked Task. ». Against a Specster older than the Tasks, `load` and `brief` leave the section out.

« ## Linked Sheets », right after « ## Linked Tasks », holds the Sheets linked to the Release's User Stories, archived or not, each once, even when several of them link it, by number, and none linked to its Tasks alone. Each is « ### F-3 · Landing page », then a line such as « Added on 2 November 2026 · edited on 10 November 2026 · archived on 11 November 2026 · User Stories: US-4, US-5 », « edited » once its title or its HTML has been changed and « archived » while it is archived, the days Paris's, without the time, and the User Stories those of the Release that link it, by number, never one of another Release or of none; nothing says whether it is a Favorite. `load` names them so, a blank line between two, without their HTML, which `sheet load F-n` prints and `brief` gives. Without any, it says « No linked Sheet. », for a Release without a User Story too. Against a Specster older than the Sheets, `load` and `brief` leave the section out.

`load` leaves out a Release's own Notes, which `note list` prints, each under « ### Note 2 · added on … (edited on …) ». A Note is named by its number, as its page shows it, numbered apart on a Release and on each of its User Stories; deleting one is done on that page.

`brief R-n` prints a Release's Brief, what it says of its need, to read alone before a grilling. It is Markdown: the Release's title, when it was archived if it is, « ## User Stories » with each one's sentence and Notes, as `load` prints them, or « This Release has no User Story yet. », « ## Linked Tasks » and « ## Linked Sheets », as `load` prints them, each Sheet's line followed here by a blank line and its whole HTML, then « ## Notes of the Release » with its own Notes, oldest first, each as « Note 1: … », or « This Release has no Note yet. ». A line then says what it leaves out, by a count and a number and nothing of their content: « Not loaded: Interview (2 entries), Spec Version v3. », or, when only one exists, « Not loaded: Interview (1 entry). » or « Not loaded: Spec Version v3. », naming the Current Spec Version alone. With neither, there is no such line. Last comes « ## Base », as `load` prints it, which isn't part of the Brief: it is where a grilling starts from. `brief` never prints the Interview's text, which it reads only to count its Entries, a Spec Version, the Tag, the Labels, the warning about the group or whether the Release is frozen.

A Sheet's HTML comes as Specster keeps it, byte for byte as `sheet load` prints it, in a code block opened with ```` ```html ````. Its fences are one backtick longer than the longest run of backticks in the HTML, three at least, so that neither a heading nor a code block written in the HTML passes for a part of the Brief, and a line break is added before the closing one only when the HTML ends without one. Nothing is cut, whatever its size, up to a Sheet's 5 MB, images in base64 included. `brief` reads each Sheet's HTML once the Release has named it; when one of them can't be read, such as a Sheet deleted in between, it prints nothing but Specster's refusal, « Sheet not found. ».

The Brief loads all the Notes, the linked Tasks and the linked Sheets, whole and unfiltered, as the CLI can't sort free text: a Note, such as a delivery Note citing a meta-spec or one proposing a lead, can hold a decision, and so can a Task or a Sheet. `brief` takes one Release, by `R-n` or its address: `US-n`, a version after the Release, or anything else gets « Name the Release by R-n or by its address. » and the usage. For a User Story in no Release, `load US-n` already gives its sentence, Notes and Tasks and nothing more.

`spec R-n` prints a meta-spec alone, so that an agent loads that of a Release of its Base without its Interview: the Current Spec Version, or, with `spec R-n vN`, the Spec Version vN, with what it covered. It is Markdown: « # R-12 · Réservations en ligne · meta-spec v2 », « ## User Stories covered » with, on lines that follow each other, the sentence of each User Story the version covers, in the order of their numbers, « US-12 · En tant que … », then its HTML, byte for byte as `load` prints it. Each sentence is the one the User Story has now in the Project, even taken out of the Release since; one deleted since reads « US-12 · deleted since ». It prints neither the Interview, nor Notes, Tasks, Sheets, Labels or Tag, and only reads. A Release without a meta-spec gets « R-15 has no meta-spec yet. », and a version it doesn't have « R-12 has no v5. », both exiting with 1; a version written otherwise than `vN`, or `N`, gets the refusal of `load`, « Name the Spec Version by vN, such as v2. », and anything after the version the usage.

`label list` prints a Project's three lists apart, under « User Story Labels: », « Release Labels: » and « Sheet Labels: », each line such as « merged · green », in alphabetical order, or « No Label. ». The same name in two of them is two Labels. Against a Specster older than the Sheets' Labels, which answers 404 to their list, it prints the first two alone. `label add` and `label remove` choose the list from `US-n`, `R-n` or `F-n`, or from the address given, take one name or more, a name with spaces between quotes, such as `specster label add R-5 bug "À relire"`, recognized whatever their case, and print a line for each Label, such as « Label “Lu” added to F-3. » or « Label “Lu” removed from F-3. ». They may run again without risk: they then say the User Story, the Release or the Sheet already was as asked, « F-3 already had the Label “Lu”. » or « F-3 did not have the Label “Lu”. ». A name that list doesn't have refuses them all and changes nothing, and the message lists its Labels, such as « The Sheets have no Label “Relu”. Their Labels: À revoir, Lu and Obsolète. No Label was changed. ». Anything else than one of them gets « Name the User Story, the Release or the Sheet by US-n, R-n, F-n or its address. ». The CLI creates, renames, recolors and deletes no Label: that is done in Specster, on the Project's « Labels » page, the « Labels des Releases » page or the « Labels des fiches » page.

`archive` and `unarchive` may run again without risk, as above. A User Story in a Release is archived and unarchived with it: both print Specster's refusal, which gives the command to use.

A Task, something to do in the Project, goes by `T-n`, in a linked folder only: it has no address of its own. `task list` prints the Tasks to do, the most recently added first, or, with `--done`, those done, the most recently done first, as the « Tâches » page's tabs list them. Each is a block of Markdown: « ## T-3 · To do », or « ## T-3 · Done on 7 November 2026 », then « Added on 2 November 2026 · edited on 4 November 2026 · User Stories: US-26 · Archived, US-30 », « · edited on … » only once its text has been changed, and each User Story written as its pill on the page, « US-36 · R-15 », « US-26 · Archived » or « US-35 », or « User Stories: none », the line ending with the Sheets linked to the Task when it has some, « · Sheets: F-3, F-5 · Archived », an Archived Sheet said so, and with nothing more against a Specster older than the Sheets, then its whole text, without the line breaks that end it. The days are Paris's, without the time. Without any, it says so: « This Project has no Task yet. », « No Task to do. » or « No Task done. ».

`task add` prints the new Task's number alone, such as « T-8 », and `task edit` « T-8 edited. »: the text is kept as written, blank lines and spaces included, under a Note's rules, and an empty one prints Specster's refusal, « Write the Task. ». Neither takes the text as an argument. `task delete` prints « T-8 deleted. ». `task done` and `task undone` print « T-8 marked as done. » and « T-8 put back to do. », `task link T-8 US-5…` and `task unlink T-8 US-5…` a line per User Story, such as « T-8 linked to US-5. » or « T-8 unlinked from US-5. », archived ones included, all of them or none. The four of them may run again without risk: they then say the Task already was as asked, such as « T-8 was already done. » or « T-8 was not linked to US-5. ».

A Sheet, a document kept in the Project outside any Release, a title and an HTML, goes by `F-n`, in a linked folder; only `label add` and `label remove` take its address too. `sheet list` prints the Sheets in progress in the order of the « Fiches » page, the Favorites first, then the Archived Sheets, the most recently archived first, two lines each and a blank line between them: « F-3 · Audit de sécurité », then « Created on 2 November 2026 at 18:05 · edited on 10 November 2026 at 11:20 · Favorite · Archived on 11 November 2026 at 09:12 · Tasks: T-3, T-6 · User Stories: US-15 · Labels: À revoir, Lu », each part after the creation only when it applies, the Labels in alphabetical order. The dates are Paris's. Against a Specster older than the Sheet Labels, it prints the Sheets without « Labels: ». Without any Sheet, it prints « This Project has no Sheet yet. ». `sheet load F-n` prints the Sheet's HTML alone, byte for byte, with nothing around it, so that `specster sheet load F-3 > audit.html` saves it as it is.

`sheet create --title "<title>"` takes the HTML on the standard input, such as `specster sheet create --title "Audit de sécurité" < audit.html`, and prints « F-4 created. »; without `--title`, it is refused before anything is sent. `sheet edit F-n` replaces the Sheet's HTML with the standard input, when it is neither a terminal nor empty, `sheet edit F-n --title "<title>"` changes its title, and both together change both or neither; each prints « F-3 edited. », and with neither a title nor an HTML it is refused before anything is sent. The HTML a Sheet had is lost once replaced: the CLI asks no question and has no option to confirm, so an agent asks you in the conversation first. Specster's refusals print as they are: a title that is empty, over 200 characters or on several lines, an HTML that is empty, not UTF-8 or over 5 MB, the limit of 30 HTMLs an hour, shared with Specster's pages, « F-4 is archived: unarchive it to edit it. » and « Sheet not found. ». The CLI neither marks a Sheet as a Favorite, nor archives, unarchives or deletes one: that is done on its page.

`sheet link F-n` links the Sheet, archived or not, to the Tasks and the User Stories named after it by `T-n` or `US-n`, in any order and whatever their state, and `sheet unlink F-n` unlinks it from them, in one request: all or nothing, so « Task not found. » or « User Story not found. » changes nothing for the others. Each prints a line for each, in the order given: « F-3 linked to T-5. » or « F-3 was already linked to T-5. », « F-3 unlinked from US-2. » or « F-3 was not linked to US-2. », so asking again is no error. `task list` then names the Sheets of each Task; `load` and `brief` name those of a Release's User Stories under « Linked Sheets », and never a Task's, even under « Linked Tasks ».

`interview add` and `spec-version add` take a Release: given a User Story, they print Specster's refusal, which names its Release or says how to create one. A Release with no User Story refuses both. An Archived Release is read-only but for its Tag, its Notes and its Labels, an Archived User Story but for its Notes and its Labels, and an Archived Sheet but for its links and its Labels: what they no longer accept prints Specster's refusal.

Everything the CLI prints is in English, whatever the language of your account: its usage, its messages, the names of a Label's colors and the texts Specster sends it. Its dates are written as in Britain, on 24 hours and in Paris time, such as « 8 December 2026 at 10:05 ». What you wrote, such as a title, a sentence, a Note or a Label's name, is printed as you wrote it.

Errors, such as a missing token, a folder linked to no Project or Specster's own refusals, are printed on the standard error, and the command exits with 1.

## Claude Code plugin

This repo is also a Claude Code plugin, `specster`, which runs the CLI for you. Install it in Claude Code:

```
/plugin install specster --marketplace sebastienpalanicaouden/specster-cli
```

It adds four commands, each run by hand:

- `/specster:brief R-n`, before a grilling: loads the Release's Brief into the conversation, the Tasks and the Sheets linked to its User Stories included, reading it whole even when Claude Code saves so long an output to a file and shows only its start, then starts from its « ## Base », which isn't part of the Brief: it loads with `spec` the meta-spec of each Release of the Base that touches the screens the need is about, in doubt loading it, as the grilling designs for the app those Releases will leave, which neither its memory nor the code holds yet. It reports its title, the sentence of each User Story and how many Notes, Tasks and Sheets it loaded, in one sentence, such as « 1 note, 1 tâche et 2 fiches chargées. » or « Aucune note, tâche ni fiche. », then the Base, such as « Base : Roadmap n° 3, sur R-12 v2 et R-13 v1. Lues : R-12 v2 ; écartées : R-13 v1. » or « Base : hors de la roadmap, sur l'app réelle. ». It warns, naming it with its size, about each Sheet too large for it to read whole, such as « Attention : F-3 fait 4,2 Mo, je n'ai pu en lire que le début. », when a new grilling can contradict what isn't loaded, when the Release is archived, as an Interview Entry is then refused until it is unarchived, and when the conversation already holds that Interview or a Spec Version, advising a new one. It blocks nothing, asks no confirmation, and ends on what comes next, leaving the grilling for you to start. Until the grilling is over, the agent loads neither the Interview nor a Spec Version of that Release, even to look up a fact; it takes the title for a mere name, the sentences for the need, and what a Note, a Task or a Sheet proposes for a question to ask, never a settled decision: it treats the Tasks and the Sheets as it does the Notes.
- `/specster:interview R-n`, at the end of a grilling: saves its questions and answers, word for word, as the next Entry of the Release's Interview. When the grilling presented a recap of its decisions for you to confirm, the recap is saved at its place, as presented, as a question, followed by your answer as typed, empty if you hadn't answered it yet; each recap presented, such as a new one after a correction, has its place. A grilling with no recap gets none, and the Entries already saved stay as they are.
- `/specster:meta-spec R-n ["change request"]`: writes the Release's meta-spec, a functional spec holding a mockup of each screen it changes, from its Interview; or, given a sentence, its next version, changed only where the request reaches. Of the Sheets linked to the Release's User Stories, which its load names, it reads with `sheet load` the HTML of those the Interview's decisions name, such as a mockup the page follows, and only those, takes from each only what the Interview decided of it, and tells you, naming it, when one is too large to read whole. It draws the app as the Releases of its Base will leave it, never from its memory nor the code, where they aren't yet: of those its load names under « ## Base », it loads with `spec` the meta-spec of each one that touches the screens its content touches, in doubt loading it, takes from it what it changes there, reads the real app in the code for the rest, and writes under the meta-spec's header those it read and those it set aside, such as « Lues : R-12 v2 ; écartées : R-13 v1 », with no such line on a Base of « the real app ». Right after the meta-spec's header and that line, « Écrans touchés » lists each screen whose look changes, a page, a dialog, an e-mail or a PDF, found by searching the code for every place that uses what changes, so that a screen changed as a side effect, through a shared component for instance, is listed too. Then come « Essayez », with an interactive mockup of each screen a feature is used on; « Autres écrans », with each screen changed as a side effect, still, as it will be; then « Comportement », « Les états », « Hors périmètre », which names the neighbouring screens left as they are, and « Versions ». Each mockup reproduces its whole screen to place it, with no before and no mark on what changes, but only what its line in « Écrans touchés » describes changes: the real app is authoritative for the rest. A Release that changes no screen gets « Aucun écran ne change. », with neither « Essayez » nor « Autres écrans ». You try the draft in your browser, checking « Écrans touchés » on it, and it is added to Specster as a Spec Version once you approve it; the report then reminds you that no spec is written until you freeze the Release on that version, on its page, which the agent never does. Every next version takes this format, even from a Current Spec Version in an older one, while the versions already sent stay as they are. After a change of the group, it writes the next version: it adds to the Interview the questions and answers of a User Story added, notes the change in the « Versions » section, such as « Depuis v1 : US-33 retirée. », and has the open tickets cite the new version, a closed one keeping its citation. When two Entries of the Interview contradict each other, it shows you both decisions with their dates and asks which holds, then saves the question and your answer as a new Entry, so the question doesn't come back at the next version, and the content follows your answer; a change request draws on no Entry, so it asks nothing of the kind. A later Entry that already chose between them holds, and it asks nothing; otherwise the most recent doesn't win by itself, as a grilling from a Brief can contradict by ignorance, not by choice. It recognises a recap, which nothing marks, as the last question of an Entry restating its decisions for you to confirm, and of several in a row, only the last one you answered holds. Once you confirm it, it is the Entry's final decision, and the details it leaves out of the fuller answers before it still hold; a « oui, sauf … » applies your correction over it; a recap with an empty answer validates nothing, and the answers before it hold. A recap that holds and contradicts an answer above it in its own Entry is settled as two Entries are: it asks you which holds, as a recap can drop a detail by oversight, and saves your answer as a new Entry.
- `/specster:load R-n [vN]`: loads the Release, its User Stories, its Base, its Interview and a Spec Version, the Current one by default, into the conversation, before `/to-spec` or `/implement` for instance, and reports its state in the words of `load`, such as « Frozen on 8 December 2026 at 10:05: v2, on R-12 v2 · changed since » or « Not frozen · out of the roadmap », with « Base not delivered yet: … » when `load` writes it, and its Base, its rank and the Releases it names, or « the real app », saying so when the version loaded isn't the one it is frozen on. It also takes `US-n`, and loads the Release it is in.

`/specster:interview` and `/specster:meta-spec` confirm the Release by reading the sentences of all its User Stories. Given `US-n`, they propose its Release, or to create one.

They need a folder linked with `specster init` for `R-n` and `US-n`. When the CLI isn't connected, they run `specster login` themselves, in the background, and give you the code to check on its page before you click « Autoriser ». When Specster moved, they run the `specster init` the CLI gives, then `specster login` the same way, or their command again at the new address the CLI gives instead. When a command says the « Meta-specs » section of `CLAUDE.md` is older than the CLI, they run `specster init` themselves, with no address, through `npx` even where `specster` is installed, read the sections it wrote, and carry on.

To grill a Release from its need alone, take three steps, in a new conversation:

1. `/specster:brief R-n`.
2. The grilling, which you start yourself.
3. `/specster:interview R-n`, which saves it as the next Entry of the Interview.

A grilling works with what its conversation holds, so the Brief and the grilling follow each other in one conversation. That conversation is a new one because an Interview or a Spec Version already in it would guide the agent with decisions already made: `/specster:brief` says so, and gives the Brief all the same. `/specster:interview` then loads the whole Release, at no risk, as the grilling is over and its transcript stays word for word. `/specster:meta-spec R-n` can follow there or elsewhere, as it reloads the whole Release.

## Link a repo

In each repo whose features you keep in Specster:

1. Run `specster init <project URL>` at its root, and commit `.specster.json`. It holds no secret, and every computer then knows the Project.
2. Commit the `CLAUDE.md` of that folder too: `init` writes two sections in it, « ### Meta-specs » then « ### Fiches », the CLI's rules for the agent, and prints a line for each one it writes. A section whose heading `CLAUDE.md` lacks is added, « The “Meta-specs” section is added to CLAUDE.md. »: « Meta-specs » at the end of the file, and « Fiches » right after the « Meta-specs » section, in a `CLAUDE.md` that `init` creates if missing. A section that differs from the CLI's, written by an older CLI or changed by hand, is replaced whole, without a question, from its heading to the next heading of its level or above, or to the end of the file, the blank lines that part it from what follows staying: « The “Meta-specs” section of CLAUDE.md is replaced by this CLI's. », and the same for « Fiches »; what it said shows in git's diff. A section the same as the CLI's, blank lines after it aside, is left as it is and said nothing of, and the rest of the file stays byte for byte: when nothing differs, the file isn't written at all, so `init` can be run again at any time. Your project's own rules for the agent live outside these two sections, which `init` replaces.

   Run again with no address, in a linked folder or a folder below it, `init` keeps the link and brings the sections of the linked folder's `CLAUDE.md`, the one beside `.specster.json`, up to date the same way, first saying « This folder is linked to project … of … »; outside a linked folder, it asks for the address. That is what a repo linked with an older CLI runs once the CLI is updated, and the CLI says so: `load`, `brief`, `roadmap` and `spec` compare the « Meta-specs » section of the linked folder's `CLAUDE.md` with theirs, as `init` does, and when it differs write first, on the standard error, « The “Meta-specs” section of CLAUDE.md is older than this CLI: run specster init. ». It refuses nothing: their standard output and their exit code stay the same. Without that file or that section, or given the address of a Release or a User Story, they compare nothing, and no other command does.

   « Meta-specs » has specs and tickets name the meta-spec they come from, the version its Release is frozen on, and `/implement` load it, stopping to tell you when the Release is frozen on another version than the ticket cites. It has the agent write no spec of a Release that `load` doesn't show frozen, « Not frozen · out of the roadmap », « Not frozen », « … · changed since » or with « Base not delivered yet: … » under it, telling you instead what to do on Specster's pages, a spec already written going to its end; never freeze nor unfreeze a Release, nor take a frozen one out of the Roadmap, even when you ask it, as you do that on the Release's page, archiving alone unfreezing a Release and taking it out; and draw a grilling and a meta-spec of a Release in the Roadmap on the app as the Releases of its Base will leave it, read in « ## Base » and loaded with `spec` for those that touch its screens, never from its memory nor the code, naming them under the meta-spec's header, « Lues : R-12 v2 ; écartées : R-13 v1 ». It also has the agent run `init` itself when a command says the section is older than the CLI, through `npx` even where `specster` is installed, as an installed CLI can be the older one, connect the CLI when it isn't, running `specster login` itself in the background and giving you the code to check before you click « Autoriser », or ask you to remove or replace a `SPECSTER_TOKEN` refused, link the folder again when Specster moved, running the `specster init` the CLI gives then `specster login`, create User Stories and change their sentences, written as « En tant que …, je veux …, afin de … », in the words of the existing ones, which it reads with `us list` before each creation, naming one that already seems to say the same and creating only once you agree, note Tasks when you ask or once you agree, and link each Task to the User Stories it draws from it, archive a Release once a merge finishes it, with `release archive R-n vN`, the version it was built from, or without one when `load` says « Not frozen », its spec written before it could be frozen, a Note on what delivered it and the « merged » Label on it and on each of its User Stories, archive without a version a Release you have it cancel, and give a delivered Release its Tag after a successful deployment (the plugin's commands are run by hand, so the agent runs the CLI itself). « Fiches » says when the agent creates a Sheet or changes one, at your request or once you agree to its « Enregistrer une Fiche : … ? », that it asks you before each replacement of a Sheet's HTML, as the old one is lost, when it reads one, that it links on its own the Tasks and the User Stories it draws from one, that it gives a Sheet a Label or takes one from it only when you ask, and that marking a Sheet as a Favorite, archiving and deleting it stay yours.
