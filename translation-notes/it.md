Read to line 268

### 1
line: 14
kind: language
old: i fotogrammi
new: l'estrazione dei fotogrammi
why: The old text pairs the concrete noun "i fotogrammi" ("the frames") with the verb "avvengono" ("take place/happen"), which only fits actions; line 232 already uses "l'estrazione dei fotogrammi".
back: Free and open source, without API keys: the download, the extraction of frames and the transcription take place on your computer.
sure: certain

### 2
line: 29
kind: term
old: minutaggi
new: riferimenti temporali
why: The old text says "minutaggi", which in Italian primarily means running time in minutes rather than timestamps, and contradicts lines 1, 36 and 156 which all use "riferimenti temporali".
back: Turning a screen recording into a bug report: the steps to reproduce the problem with the timestamps and every error message word for word.
sure: certain

### 3
line: 80
kind: language
old: uv compila lì
new: poi uv compila
why: The old text says "uv compila lì" ("uv compiles there"), rendering English "then" as a place adverb "lì" that sounds awkward and unclear right after the two commands.
back: On an Intel Mac first run `xcode-select --install` and `brew install openssl@3 rust`: then uv compiles a package (cryptography) from source, and on the first start it takes a few minutes.
sure: likely

### 4
line: 82
kind: meaning
old: Senza Deno
new: Senza Deno o Node.js
why: The old text says "Without Deno", omitting Node.js 22+ from the first sentence whereas English says "Without it", which misleads readers who already have Node.js into thinking they still need Deno.
back: Without Deno or Node.js, YouTube still works, but the available video formats are fewer and the yt-dlp team expects further limitations.
sure: certain

### 5
line: 82
kind: meaning
old: richiedono Deno
new: richiedono né Deno né Node.js
why: The old text says "do not require Deno", omitting Node.js whereas English says "Other sites don't need it", leaving unclear whether Node.js is required for other sites.
back: The other sites do not require either Deno or Node.js.
sure: certain

### 6
line: 90
kind: language
old: uno yt-dlp più recente uscito da almeno un giorno, e passa a quello
new: una versione più recente di yt-dlp uscita da almeno un giorno, e passa a quella
why: The old text puts the indefinite article "uno" directly before the tool name ("uno yt-dlp più recente"), a literal rendering of English "a newer yt-dlp" that sounds unnatural in Italian.
back: The extension keeps yt-dlp updated by itself: at most every 6 hours (an hour after a failed check) it asks PyPI in the background if there is a newer version of yt-dlp released at least a day ago, and switches to that one at the next start of Claude Desktop.
sure: certain

### 7
line: 90
kind: language
old: Lì
new: Su quei Mac
why: The old text begins the sentence with "Lì" ("There"), a literal rendering of English "there" that sounds unnatural in Italian for referring to a group of computers rather than a physical place.
back: On those Macs use the configuration file, as described in which computers work.
sure: likely

### 8
line: 204
kind: meaning
old: questi passaggi
new: i passaggi di accesso qui sotto
why: The old text says "these steps", omitting "login" and "below", so it is not clear at once that it points to the login instructions in the following paragraph rather than the advice just given.
back: Follow the login steps below only if the site requires signing in.
sure: likely

### 9
line: 214
kind: language
old: anche con
new: anche rispetto a
why: The old text says "controlla il certificato anche con quelli" ("checks the certificate also with those"), which sounds ambiguous and overly literal instead of verifying the certificate against the trusted ones.
back: reel-lens then checks the certificate also against those that the computer trusts; it never disables the check.
sure: likely

### 10
line: 220
kind: language
old: esce come
new: viene trascritto in
why: The old text translates "comes out as" literally as "un dialetto esce come lingua standard", which sounds colloquial and unidiomatic in written Italian.
back: reel-lens finds the speech without text, transcribes it again in the language that it hears at that point and marks those lines, for example with `(de?)`: they are approximate and can be wrong, and a dialect is transcribed in standard language.
sure: likely

### 11
line: 220
kind: language
old: restare senza tempo già da circa 5 minuti
new: esaurire il tempo a disposizione già per video da circa 5 minuti in su
why: The old text translates "run out of time" literally as "restare senza tempo" ("remain without time", where "senza tempo" normally means "timeless" in Italian), and does not make clear that 5 minutes is the video duration.
back: On a 4-core CPU the check can run out of available time already for videos from about 5 minutes up, depending on the video; the report then says how many points were not checked.
sure: certain

### overall
The Italian translation is very clear, accurate and natural overall, with consistent terminology across almost the entire document. The weakest parts are the Deno/Node.js paragraph in Quick start, where two follow-up sentences drop Node.js, and the troubleshooting section on missing speech, which contains literal English calques such as "restare senza tempo".
