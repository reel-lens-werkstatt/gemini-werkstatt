Read to line 268

### 1
line: 28
kind: meaning
old: palakihin ang
new: mag-zoom in sa
why: "palakihin ang code" means "make the code bigger" (expand the code or increase its font size), whereas English says Claude "can zoom in on code" shown on screen.
back: Claude sees what happens on screen and he can zoom in on the code.
sure: certain

### 2
line: 48
kind: language
old: aling mga computer ang gumagana
new: mga suportadong computer
why: Putting `ang` directly before the question clause "aling mga computer ang gumagana" is ungrammatical in Filipino ("look at the which computers are functioning"), and "gumagana" alone sounds like computers that are not broken rather than supported computers.
back: Will not work on Intel Mac: see the supported computers.
sure: certain

### 3
line: 80
kind: meaning
old: doon
new: pagkatapos
why: "doon" means "there", which sounds awkward right after the two terminal commands and drops English "then" ("uv then builds").
back: On Intel Mac, first run `xcode-select --install` and `brew install openssl@3 rust`: afterwards uv will build one package (cryptography) from source code, which takes a few minutes on the first opening.
sure: likely

### 4
line: 82
kind: language
old: o ang
new: o ng
why: The actor-focus verb "mag-install" requires the object marker `ng`, not `ang`; writing "mag-install ng Deno (...), o ang Node.js" is ungrammatical in Filipino.
back: For YouTube, you can also install Deno (Windows: `winget install DenoLand.Deno`, macOS: `brew install deno`), or Node.js 22 or newer.
sure: certain

### 5
line: 90
kind: meaning
old: sa bawat
new: sa isang beses bawat
why: Without "isang beses" ("once"), "hindi hihigit sa bawat 6 na oras" literally says "not exceeding every 6 hours", sounding like an interval shorter than 6 hours instead of English "at most every 6 hours".
back: The extension automatically keeps yt-dlp new: not more than once every 6 hours (one hour after a failed check), it asks PyPI in the background if there is a newer yt-dlp that has been being released for at least a day, and it will switch there on the next opening of Claude Desktop.
sure: certain

### 6
line: 90
kind: language
old: nailalabas
new: nailabas
why: "nailalabas" is imperfective ("is being released"), whereas English "that has been out for at least a day" requires the completed form "nailabas" ("has been released").
back: The extension automatically keeps yt-dlp new: not exceeding every 6 hours (one hour after a failed check), it asks PyPI in the background if there is a newer yt-dlp that has been released for at least a day, and it will switch there on the next opening of Claude Desktop.
sure: certain

### 7
line: 90
kind: language
old: aling mga computer ang gumagana
new: mga suportadong computer
why: Placing `sa` directly before the question clause "aling mga computer ang gumagana" is ungrammatical in Filipino ("as stated in which computers are functioning") and makes "gumagana" sound like working/unbroken computers.
back: On those computers, use the config file as stated in supported computers.
sure: certain

### 8
line: 154
kind: meaning
old: ilang frame
new: ilang frame at walang transkripsiyon
why: "humiling lang ng ilang frame" ("just ask for a few frames") omits English "and no transcript"; asking only for a few frames still runs Whisper unless the user asks for no transcript.
back: For a screen recording or clip with no one speaking, just ask for a few frames and no transcript.
sure: certain

### 9
line: 156
kind: meaning
old: palakihin ang maliliit na letra
new: mag-zoom in para mabasa ang maliliit na teksto
why: "palakihin ang maliliit na letra" means "make small/lowercase letters bigger" (omitting "to read" and even sounding like capitalizing lowercase letters), instead of English "zoom in to read small text".
back: Claude is asked to zoom in to read small text and replace passwords, email addresses and other private data with `[redacted]`.
sure: certain

### 10
line: 172
kind: language
old: nang malinaw
new: nang malinaw ang audio
why: "Sinubukan namin ito nang malinaw" literally reads "we tested it clearly" (modifying the verb "tested"), instead of testing clean audio before testing with loud noise.
back: We tested it with clear audio and afterwards with loud noise.
sure: likely

### 11
line: 185
kind: language
old: nagpapasimula sa
new: nagpapatakbo ng
why: "nagpapasimula" means "pioneering" or "founding" (like a movement), not starting or launching software; "nagpapatakbo ng" is how Filipino says "runs/starts" an app or server (as on line 72).
back: To read Safari cookies on macOS, the app that runs reel-lens may need Full Disk Access permission.
sure: certain

### 12
line: 188
kind: meaning
old: Tagal ng pag-iimbak sa oras. Sinusuri ito
new: Tagal sa oras bago burahin ang mga na-download na video
why: "Tagal ng pag-iimbak sa oras. Sinusuri ito" ("Storage duration in hours. This is checked") omits "download cleanup" from English, hides that downloaded videos are deleted, and leaves "ang mga ito" ("them") without a plural noun to refer to.
back: Duration in hours before deleting downloaded videos when the server starts and before downloading (`0` to keep them)
sure: certain

### 13
line: 204
kind: meaning
old: na ito
new: sa pag-log in sa ibaba
why: "ang mga hakbang na ito" ("these steps") omits "login" and "below" from English ("the login steps below"), making it look like it refers back to waiting on HTTP 429 instead of the next paragraph.
back: Only follow the login steps below if you need to log in to the site.
sure: certain

### 14
line: 210
kind: meaning
old: Kailangan
new: Nangangailangan
why: With object-focus "Kailangan", the `ng` phrase is the needer and the `ang` phrase is what is needed, so the sentence literally says "another Python needs Intel Macs with macOS 11 or 12"; actor-focus "Nangangailangan" fixes the reversed subject and object.
back: Intel Macs with macOS 11 or 12 need a different Python: see the setup guide.
sure: certain

### 15
line: 212
kind: language
old: sila ng reel-lens
new: ng reel-lens ang mga ito
why: "sila" ("they/them") is strictly for people in Filipino, so "hinahanap din sila ng reel-lens" sounds like reel-lens is looking for people instead of `deno` or `node`; inanimate plural things take "ang mga ito".
back: Install Deno or Node.js 22 or newer and restart your MCP client so it can find `deno` or `node`; reel-lens also looks for them in the usual installation folders.
sure: certain

### 16
line: 220
kind: term
old: transcript
new: transkripsiyon
why: Every other mention in this file uses "transkripsiyon"; switching to English "transcript" here uses two words for the same thing in one file.
back: Videos longer than 10 minutes are not checked, because on a CPU the transcription alone already reaches about 2 minutes.
sure: certain

### 17
line: 220
kind: language
old: sasabihin noon ng ulat
new: sa ganoong kaso, sasabihin ng ulat
why: "noon" means "back then" (past time), not logical "then" ("in that case"), and clashes with the future verb "sasabihin" ("will say").
back: On a CPU with 4 cores, the check can run out of time starting around 5 minutes, depending on the video; in that case, the report will say how many parts were not checked.
sure: certain

### 18
line: 236
kind: term
old: mga tanong
new: mga request
why: "mga tanong" literally means "questions", which Filipino speakers do not use for network requests, and line 204 already uses "mga request".
back: Apart from downloading the video, the one-time download of the Whisper model and uv's requests to PyPI, reel-lens sends no data.
sure: likely

### 19
line: 236
kind: meaning
old: sa bawat
new: sa isang beses bawat
why: Without "isang beses" ("once"), "hindi hihigit sa bawat 6 na oras" literally says "not exceeding every 6 hours", sounding like an interval shorter than 6 hours instead of English "at most every 6 hours".
back: uv asks PyPI for the package versions when your app starts reel-lens with `uvx` and, for the Claude Desktop extension's yt-dlp update check, not more than once every 6 hours (one hour after a failed check).
sure: certain

### overall
The Filipino translation reads naturally in most sections and handles everyday Taglish software vocabulary well for non-developer readers. The weakest parts are Quick start, Tools, Configuration, and Troubleshooting, where several grammar slips reverse or distort meaning (such as `Kailangan`, `palakihin ang maliliit na letra`, `noon`, and the missing `isang beses` in the 6-hour interval).
