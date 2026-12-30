Read to line 270

### 1
line: 29
kind: term
old: Zeitangaben
new: Zeitstempeln
why: "Zeitangaben" ("time details") translates "timestamps" differently from "Zeitstempeln" on lines 1, 36 and 230 and "Zeitmarken" on line 160 for the exact same bug-report feature.
back: Make a bug report from a screen recording: steps to reproduce with timestamps and every error message verbatim.
sure: likely

### 2
line: 38
kind: language
old: Zusammenhang
new: Kontext
why: "Der Zusammenhang" means "connection" or "correlation" and is a dictionary translation of "context" that sounds unnatural as a label for video metadata (creator, caption, date, views and likes).
back: The context: creator, description, date, views and likes
sure: likely

### 3
line: 80
kind: meaning
old: Ohne Deno
new: Ohne eines davon
why: "Ohne Deno" ("Without Deno") drops the Node.js 22+ alternative named in the first sentence, misleading Node.js users into thinking they still get fewer YouTube video formats unless they install Deno.
back: Without one of them YouTube continues to work, but with fewer video formats, and according to yt-dlp that gets worse.
sure: certain

### 4
line: 88
kind: language
old: dorthin
new: zu dieser Version
why: "dorthin" ("to that place") is a spatial adverb and a literal rendering of "to it" that cannot refer to a software version in German.
back: The extension keeps yt-dlp current itself: at most every 6 hours (after a failed check after an hour) it asks PyPI in the background for a newer yt-dlp that has been published for at least a day, and switches at the next start of Claude Desktop to this version.
sure: certain

### 5
line: 105
kind: language
old: setzt der Download an der Stelle fort
new: wird der Download an der Stelle fortgesetzt
why: "fortsetzen" is transitive or reflexive in German, so "setzt der Download ... fort" without an object or "sich" is ungrammatical.
back: If the connection stalls, the download is continued at the spot where it stopped.
sure: certain

### 6
line: 135
kind: term
old: Werkzeuge
new: Tools
why: The heading uses "Werkzeuge", while the table header two lines below (line 137) and the rest of the file (lines 62, 88, 105) consistently use "Tool", which is also the standard German term for MCP tools.
back: ## Tools
sure: certain

### 7
line: 141
kind: language
old: Bogen
new: Übersichtsbild
why: "auf einem Bogen" literally means "on a sheet of paper" (or "on a bow/arch") and is a literal rendering of "on one sheet" that sounds strange for a digital overview image returned by software.
back: between shows an entire section as up to 64 small pictures on one overview image, in order to find a spot whose time one does not know
sure: likely

### 8
line: 150
kind: language
old: nochmal
new: noch mal
why: "nochmal" is a non-standard spelling in German; standard orthography requires "noch mal" as two words (or "noch einmal", as used on line 224).
back: Show me the spot at 0:42 again, what stands there on the screen?
sure: certain

### 9
line: 152
kind: language
old: und ohne Transkript,
new: ohne Transkript,
why: "frag nach wenigen Standbildern und ohne Transkript" literally renders "ask for a few frames and no transcript", creating ungrammatical German coordination between "nach ..." and "und ohne ...".
back: For screen recordings or clips without speech ask for a few still frames without transcript, for example "Look at C:\Videos\fehler.mp4 with 6 still frames and without transcript."
sure: certain

### 10
line: 160
kind: term
old: Zeitmarken
new: Zeitstempeln
why: "Zeitmarken" ("time markers") is a third word for "timestamps" in the same file, alongside "Zeitstempeln" (lines 1, 36, 230) and "Zeitangaben" (line 29, for the same bug-report feature).
back: The prompt bug_report makes from a screen recording a bug report: steps to reproduce with timestamps, expected and actual behaviour and every visible error message verbatim.
sure: likely

### 11
line: 190
kind: meaning
old: Bereinigung
new: Bereinigung von Downloads
why: "für die Bereinigung" ("for cleanup") omits "download" from "download cleanup", leaving out what gets deleted and risking the impression that Whisper models or transcripts of local files are also removed.
back: Age threshold in hours for the cleanup of downloads at startup and before downloads (0 = keep)
sure: likely

### 12
line: 206
kind: language
old: einen Blick braucht
new: du dir ansehen solltest
why: "was einen Blick braucht" ("what needs a look") is a literal calque of the English idiom that native German speakers do not say.
back: It lists what reel-lens finds on your computer (yt-dlp, JavaScript runtime, certificate list, cache folder and Whisper), and marks what you should look at.
sure: certain

### 13
line: 224
kind: language
old: ungefähr
new: nur Annäherungen
why: "Sie sind ungefähr" ("They are approximately") uses the German adverb "ungefähr" predicatively, which is ungrammatical and a literal rendering of English "they are approximate".
back: They are only approximations and can be wrong, and a dialect comes out as standard language.
sure: certain

### 14
line: 224
kind: language
old: wird benannt
new: wird vermerkt
why: Because German "Sprache" means both "speech" and "language", "Sprache ... wird benannt" reads like "the language is named" and is an unnatural literal translation of "Speech ... is named".
back: Speech that afterwards still has no text is noted, so that Claude says that it is missing instead of guessing.
sure: likely

### 15
line: 224
kind: language
old: nur benannt
new: nur vermerkt
why: Same ambiguity and literal rendering as "wird benannt" earlier in this line: "wird solche Sprache nur benannt" sounds like naming a language rather than noting missing speech in the report.
back: In videos over 10 minutes such speech is only noted, from 5 seconds on, and not transcribed once more, because on a CPU already the transcript alone takes about 2 minutes.
sure: likely

### overall
The German translation is natural, accurate and easy for non-developers to follow, with all numbers, warnings and the diagram faithfully preserved. The weakest parts are a handful of literal English calques and minor grammar slips in the Quick start, Tools and Troubleshooting sections, plus inconsistent terms for "Tools" and "timestamps".
