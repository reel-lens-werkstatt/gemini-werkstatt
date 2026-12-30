Read to line 270

### 1
line: 78
kind: meaning
old: allí
new: entonces
why: The old text says "uv compiles there a package", using the spatial adverb "allí" ("there") instead of English "then", which loses the sequence after the prerequisite commands and sounds unnatural for a platform.
back: On an Intel Mac, run `xcode-select --install` and `brew install openssl@3 rust` first: uv then compiles a package (cryptography) from the source code, which takes a few minutes on the first start.
sure: certain

### 2
line: 80
kind: meaning
old: espera que esto empeore
new: prevé que esto empeorará
why: The old text says "yt-dlp hopes/waits for this to get worse", because "esperar que" with a negative outcome is a false friend for English "expects" and reads as hoping or waiting rather than anticipating.
back: Without it, YouTube keeps working, but with fewer video formats, and yt-dlp foresees that this will get worse.
sure: certain

### 3
line: 88
kind: language
old: se inicia
new: se inicie
why: The old text uses the indicative "se inicia" ("starts") after "la próxima vez que" ("the next time that"), where Spanish grammar requires the subjunctive for a future event.
back: The extension keeps yt-dlp up to date by itself: at most every 6 hours (one hour after a failed check) it asks PyPI in the background for a newer yt-dlp that has been published for at least one day, and switches to it the next time Claude Desktop starts.
sure: certain

### 4
line: 152
kind: language
old: y ninguna
new: sin
why: The old text says "ask for few frames and no transcript", placing post-verbal "ninguna" without a negative verb ("no"), which is ungrammatical in Spanish and a literal calque of English.
back: Quick look without transcript: for screen recordings or clips without voice, ask for few frames without transcript, for example "Look at C:\Videos\error.mp4 with 6 frames and without transcript."
sure: certain

### 5
line: 190
kind: meaning
old: limpieza
new: limpieza de los archivos descargados
why: The old text says "for the cleanup ... (`0` keeps them)", omitting that only downloaded files are cleaned up ("download cleanup") and leaving the masculine plural pronoun "los" without an antecedent.
back: Age limit in hours for the cleanup of the downloaded files when starting the server and before each download (`0` keeps them)
sure: certain

### 6
line: 192
kind: meaning
old: vídeos de enlaces más largos
new: vídeos más largos procedentes de enlaces
why: The old text says "videos from longer links are rejected" because "más largos" ("longer") attaches directly to "enlaces" ("links") instead of "vídeos".
back: Longer videos coming from links are rejected; in your own files, the transcript covers these minutes (720 as a minimum)
sure: certain

### 7
line: 208
kind: meaning
old: estos pasos
new: los pasos de abajo
why: The old text says "Follow these steps only if the site requires signing in" without "below", so right before a paragraph break "these steps" appears to refer back to waiting on HTTP 429 instead of the login steps in the next paragraph.
back: Follow the steps below only if the site requires signing in.
sure: certain

### 8
line: 240
kind: language
old: retirada
new: versión retirada
why: The old text says "a newer one or a withdrawal/retreat", because bare "una retirada" reads first as the common noun "withdrawal/retreat" rather than a withdrawn package version.
back: There is one more exception: while it downloads a link, reel-lens asks PyPI at most once a day for its most recent version, so that you know if there is a newer one or a withdrawn version.
sure: likely

### 9
line: 243
kind: language
old: que contiene y
new: de esa carpeta
why: The old text says "deletes at once all videos and transcripts that it contains", where the implied subject of "contiene" reads as the command itself rather than the cache folder from the previous sentence.
back: `uvx --python=3.13 reel-lens-mcp --clear-cache` deletes at once all videos and transcripts of that folder that reel-lens with certainty created, and names the rest.
sure: likely

### 10
line: 244
kind: language
old: como hasta
new: en forma de hasta
why: The old text says "arrive, instead, like/as up to 256 small images", where "como hasta" is a literal rendering of English "as up to" that sounds unnatural in Spanish.
back: Videos of 10 minutes or more arrive, instead, in the form of up to 256 small images of the whole video, each one with its time.
sure: certain

### 11
line: 244
kind: language
old: tiempo
new: marca de tiempo
why: The old text says "each one with its time", a literal rendering of English that sounds like duration or pace in Spanish instead of a timestamp ("marca de tiempo", used elsewhere in the file).
back: Videos of 10 minutes or more arrive, instead, as up to 256 small images of the whole video, each one with its timestamp.
sure: certain

### overall
Overall, the Spanish translation is fluent, consistent in terminology and Peninsular register, and easy for non-developers to follow. The weakest parts are the Quick start, Configuration, and Privacy sections, which contain a few literal renderings from English ("espera que esto empeore", "allí", "como hasta", "su tiempo") and an omitted "download" qualifier in `REEL_LENS_KEEP_HOURS`.
