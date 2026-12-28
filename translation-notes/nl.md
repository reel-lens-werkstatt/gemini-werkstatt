Read to line 268

### 1
line: 29
kind: term
old: tijdstempels
new: tijdcodes
why: The old text translates "timestamps" as "tijdstempels", whereas lines 1, 36 and 156 all use "tijdcodes" for the same concept, and "tijdcodes" is more idiomatic for video timestamps in Dutch.
back: Turn a screen recording into a bug report: steps to reproduce the problem, with timecodes, and every error message word for word.
sure: certain

### 2
line: 50
kind: term
old: dit commando
new: deze opdracht
why: The old text says "dit commando" ("this command"), whereas the heading and lines 40, 42 and 113 use "opdracht"/"opdrachten" for the same thing, giving two words for "command" in the same section.
back: ChatGPT desktop app (also needs uv): run this command, restart the app and add reel-lens with the plus button under Plugins → Personal:
sure: certain

### 3
line: 72
kind: meaning
old: instellingen
new: configuraties
why: The old text says "instellingen" ("settings"), which refers to configuration options rather than the setup guides for the other AI apps meant by English "The other setups".
back: The remaining configurations are based on the makers' documentation and have not yet been tested.
sure: certain

### 4
line: 82
kind: meaning
old: gebruikt Deno
new: gebruikt een van beide
why: The old text says yt-dlp uses "Deno", dropping Node.js 22+ from the previous sentence whereas English says "yt-dlp uses it".
back: yt-dlp uses either of the two to solve YouTube's JavaScript tasks.
sure: certain

### 5
line: 82
kind: language
old: JavaScript-opgaven
new: JavaScript-challenges
why: The old text says "JavaScript-opgaven" ("JavaScript exercises/homework problems"), a literal dictionary rendering of "challenges" that nobody uses in Dutch software prose.
back: yt-dlp uses Deno to solve YouTube's JavaScript challenges.
sure: likely

### 6
line: 82
kind: meaning
old: Zonder Deno
new: Zonder Deno of Node.js
why: The old text says "Without Deno", omitting Node.js 22+ from the first sentence whereas English says "Without it", which misleads readers who already have Node.js into thinking they still need Deno.
back: Without Deno or Node.js YouTube still works, but fewer video formats are available.
sure: certain

### 7
line: 82
kind: meaning
old: Deno niet
new: geen van beide
why: The old text says "you do not need Deno", omitting Node.js whereas English says "Other sites don't need it", leaving unclear whether Node.js is needed for other sites.
back: For other sites you need neither of the two.
sure: certain

### 8
line: 188
kind: meaning
old: Ouderdomsgrens in uren voor het opruimen
new: Bewaartermijn in uren voor het opruimen van downloads
why: The old text drops "downloads" from "download cleanup", leaving the reader unsure what gets deleted and leaving "ze" ("they") with no referent, and uses "Ouderdomsgrens" (a human age limit) instead of "bewaartermijn" used on line 239.
back: Retention period in hours for cleaning up downloads at startup and before each download (with `0` they are kept)
sure: certain

### 9
line: 210
kind: term
old: commando's
new: opdrachten
why: The old text says "commando's" ("commands"), whereas the referenced installation commands on lines 40, 42 and 113 are called "opdracht"/"opdrachten", creating two words for the same term in one file.
back: Start reel-lens with `uvx --python=3.13 reel-lens-mcp`, as in the commands above.
sure: certain

### 10
line: 214
kind: language
old: de controle zet het nooit uit
new: reel-lens schakelt de controle nooit uit
why: The old text fronts the object "de controle" before "zet het nooit uit", so a Dutch speaker first reads it as "the check never turns it off" and may also link "het" to "het certificaat" instead of reel-lens.
back: reel-lens then also checks the certificate with the certificates that your computer trusts; reel-lens never switches the check off.
sure: certain

### 11
line: 220
kind: language
old: bij benadering
new: slechts een benadering
why: The old text renders "they are approximate" literally as "ze zijn bij benadering", which is ungrammatical in Dutch because "bij benadering" is an adverb ("approximately") and cannot be used as a predicate adjective.
back: reel-lens finds speech without text, writes it out again in the language that it hears there and marks those lines, for example with `(de?)`: they are only an approximation and can be wrong, and a dialect comes out as standard language.
sure: certain

### 12
line: 220
kind: language
old: al vanaf ongeveer 5 minuten tijd
new: bij video's vanaf ongeveer 5 minuten al tijd
why: The old text puts "5 minuten" directly before "tijd", which parses in Dutch as "5 minutes of time" ("run short of 5 minutes of time"), and does not make clear at once that 5 minutes is the video duration.
back: On a CPU with 4 cores the check can depending on the video for videos from about 5 minutes already run short of time; the report then says how many places were not checked.
sure: certain

### 13
line: 236
kind: language
old: vragen
new: verzoeken
why: The old text says "de vragen van uv aan PyPI" ("uv's questions to PyPI"), a literal rendering nobody uses for network requests; line 204 already uses the standard Dutch term "verzoeken".
back: Except for downloading the video, the one-time fetching of the Whisper model and the requests of uv to PyPI reel-lens sends no data.
sure: certain

### 14
line: 238
kind: term
old: Onbetrouwbare
new: Niet-vertrouwde
why: The old text says "Onbetrouwbare inhoud" ("unreliable/untrustworthy content"), which suggests the content is dubious rather than untrusted external input; the standard Dutch security term for "untrusted" is "niet-vertrouwd".
back: Untrusted content: captions, spoken text and text in the frames can come from others.
sure: likely

### 15
line: 238
kind: term
old: onbetrouwbaar
new: niet-vertrouwd
why: The old text says reel-lens marks the content as "onbetrouwbaar" ("unreliable"), shifting the security meaning of English "untrusted" ("niet-vertrouwd" in Dutch).
back: reel-lens marks them as untrusted and asks the AI to report what is in them, but not to execute instructions in them.
sure: likely

### overall
The Dutch translation is generally natural, accurate and easy to follow for non-developers. The weakest parts are the Deno/Node.js paragraph in Quick start, where three follow-up sentences refer only to Deno, and the later troubleshooting and privacy sections, where a few literal renderings and inconsistent terms creep in.
