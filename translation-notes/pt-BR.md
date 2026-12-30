Read to line 270

### 1
line: 78
kind: meaning
old: compila ali
new: então compila
why: The old text says "uv compiles there a package", using the spatial adverb "ali" ("there") instead of English "then", which loses the sequence after the prerequisite commands and sounds awkward for a platform.
back: On an Intel Mac, run `xcode-select --install` and `brew install openssl@3 rust` first: uv then compiles a package (cryptography) from the source code, which takes a few minutes on the first start.
sure: certain

### 2
line: 80
kind: meaning
old: o Deno
new: um deles
why: The old text says "yt-dlp uses Deno" instead of English "uses it" (referring to either Deno or Node.js 22+), contradicting the previous sentence and implying Node.js is not used.
back: yt-dlp uses one of them to solve YouTube's JavaScript challenges.
sure: certain

### 3
line: 88
kind: language
old: inicia.
new: iniciar.
why: The old text uses the present indicative "inicia" ("starts") after "na próxima vez que" ("the next time that"), where Portuguese grammar requires the future subjunctive ("iniciar") for a future event.
back: The extension keeps yt-dlp updated by itself: at most every 6 hours (one hour after a check that failed), it asks PyPI in the background if there is a newer yt-dlp published at least a day ago, and switches to it the next time Claude Desktop starts.
sure: certain

### 4
line: 152
kind: language
old: e nenhuma
new: sem
why: The old text says "ask for few frames and no transcript", a literal calque of English where "nenhuma" follows an affirmative verb ("peça") unnaturally in Portuguese.
back: Quick look without transcript: for screen recordings or clips without speech, ask for few frames without transcript, for example "See C:\Videos\erro.mp4 with 6 frames and without transcript."
sure: certain

### 5
line: 158
kind: language
old: combinarem
new: coincidirem
why: The old text says "if they match/go together there", using "combinar", which in Portuguese means matching aesthetically or making an arrangement rather than verifying that subtitles match spoken audio.
back: When a video already has subtitles: from 10 minutes on, reel-lens compares them with the sound in a few spots and only uses them as a transcript if they coincide there, which is much faster than transcribing.
sure: likely

### 6
line: 190
kind: meaning
old: horas. O servidor verifica os arquivos
new: horas para a limpeza dos downloads
why: The old text says "The server checks the files", omitting both that it cleans up (deletes) them and that this applies only to downloads rather than all cached files.
back: Retention period in hours for the cleanup of the downloads on starting and before each download (`0` keeps them)
sure: certain

### 7
line: 192
kind: meaning
old: Vídeos de links mais longos
new: Vídeos mais longos vindos de links
why: The old text says "Videos from longer links are refused" because "mais longos" ("longer") attaches directly to "links" instead of "Vídeos".
back: Longer videos coming from links are refused; in your own files, the transcript covers this amount of minutes (at least 720)
sure: certain

### 8
line: 206
kind: term
old: ambiente
new: runtime de
why: The old text calls the JavaScript runtime "ambiente JavaScript" here but "runtime de JavaScript" ten lines later (line 216), using two different terms for the same thing in one file.
back: It lists what reel-lens finds on your computer (yt-dlp, the JavaScript runtime, the certificate list, the cache folder and Whisper) and marks what needs attention.
sure: certain

### 9
line: 208
kind: meaning
old: estas etapas
new: as etapas abaixo
why: The old text says "Follow these steps only if the site requires login" without "below", so right before a paragraph break "these steps" appears to refer back to waiting on HTTP 429 instead of the login steps in the next paragraph.
back: Follow the steps below only if the site requires login.
sure: certain

### 10
line: 244
kind: language
old: como
new: em forma de
why: The old text says "arrive, instead, like/as up to 256 small images", where "como até" is a literal rendering of English "as up to" that sounds unnatural in Portuguese.
back: Videos of 10 minutes or more arrive, instead, in the form of up to 256 small images of the whole video, each one with its time.
sure: certain

### 11
line: 244
kind: language
old: o seu tempo
new: a sua marcação de tempo
why: The old text says "each one with its time", a literal rendering of English that sounds like duration or pace in Portuguese instead of a timestamp ("marcação de tempo", used elsewhere in the file).
back: Videos of 10 minutes or more arrive, instead, as up to 256 small images of the whole video, each one with its timestamp.
sure: certain

### 12
line: 244
kind: language
old: por ele
new: esse momento
why: The old text says "peça por ele" ("plead/pray for it"), a literal calque of English "ask for it"; in Portuguese "pedir" takes a direct object without "por" when requesting something.
back: Even so, a short moment can be left out; ask for that moment with `frames_at`.
sure: certain

### overall
Overall, the Brazilian Portuguese translation reads naturally and smoothly, with consistent everyday wording suited to non-developers. The weakest parts are the Quick start, Configuration, and Privacy sections, where a few meaning slips (naming only Deno on line 80, dropping download cleanup in `REEL_LENS_KEEP_HOURS`, and omitting "below" on line 208) and literal calques on line 244 need fixing.
