Read to line 270

### 1
line: 80
kind: language
old: lui
new: l'un des deux
why: "Sans lui" ("Without him/it") uses a singular masculine pronoun whose nearest masculine antecedent is "yt-dlp" in the preceding sentence, and does not cover both alternatives (Deno or Node.js 22+).
back: Without one of the two, YouTube still works, but with fewer video formats, and yt-dlp expects that to get worse.
sure: certain

### 2
line: 88
kind: language
old: lance reel-lens avec
new: s'en sert pour lancer reel-lens
why: Ending a clause with the bare preposition "avec" ("launches reel-lens with") is colloquial spoken French and ungrammatical in standard written French.
back: install uv first (see above, Claude Desktop uses it to launch reel-lens), then download reel-lens.mcpb then double-click on it or drag it into the Claude Desktop window (or Settings → Extensions → Advanced settings → Install Extension…).
sure: certain

### 3
line: 88
kind: language
old: Utilisez-y
new: Sur ces Mac, utilisez
why: "Utilisez-y" ("Use there") is a literal rendering of English "Use ... there" that no native French speaker would write to refer to Intel Macs.
back: On these Macs, use the configuration file, as described in which computers work.
sure: certain

### 4
line: 141
kind: meaning
old: l'heure exacte
new: le minutage exact
why: "l'heure exacte" means the exact time of day (clock time), not a position or timestamp inside a video; "le minutage exact" clearly refers to a video timestamp.
back: between shows a whole passage in at most 64 small images on a single sheet, to find a moment whose exact timestamp one does not know
sure: certain

### 5
line: 182
kind: term
old: Défaut
new: Par défaut
why: Bare "Défaut" in French means "flaw" or "defect" rather than "default value"; French documentation uses "Par défaut", matching lines 168, 176, 243 and 244 of this file.
back: | Variable | By default | Meaning |
sure: certain

### 6
line: 190
kind: meaning
old: nettoyage
new: nettoyage des fichiers téléchargés
why: "pour le nettoyage" ("for cleanup") omits "download" from "download cleanup" and leaves the plural pronoun "les" in "0 les conserve" with no matching plural noun to refer back to (other than "heures").
back: Age limit in hours for the cleanup of downloaded files at startup and before each download (0 keeps them)
sure: certain

### 7
line: 191
kind: language
old: en heures auquel reel-lens peut demander à PyPI
new: minimal en heures entre deux demandes de reel-lens à PyPI pour connaître
why: "Intervalle en heures auquel reel-lens peut demander" is ungrammatical in French because "demander" does not take the preposition "à" with "intervalle".
back: Minimum interval in hours between two requests from reel-lens to PyPI to know its most recent version during the download of a link (0 = never)
sure: certain

### 8
line: 214
kind: language
old: lui
new: cette version
why: "pour lui" ("for him") uses an animate personal pronoun after "pour" to refer to an inanimate Python version, which sounds awkward in French.
back: uv chose a too recent Python (for example 3.15), and onnxruntime, which the transcripts need, does not yet have packages for this version.
sure: likely

### 9
line: 244
kind: language
old: temps
new: horodatage
why: "avec son temps" literally translates "with its time", which in French means "with its weather" or "with its era" rather than a video timestamp; the rest of the file uses "horodatage".
back: Videos of 10 minutes and more arrive instead in the form of at most 256 small images of the whole video, each with its timestamp.
sure: certain

### overall
The French translation reads very smoothly, preserves every technical fact, number and diagram accurately, and stays consistent in tone throughout. The weakest part is the Configuration table together with a few literal pronoun and time renderings ("Sans lui", "Utilisez-y", "l'heure exacte", "avec son temps").
