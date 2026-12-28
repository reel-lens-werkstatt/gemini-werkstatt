Read to line 268

### 1
line: 14
kind: language
old: kadry i transkrypcja powstają
new: wyodrębnianie kadrów i transkrypcja odbywają się
why: The old text pairs "pobieranie" ("downloading") with "powstają" ("are created/arise"), which does not collocate in Polish because downloading is an action, not an artifact; line 232 already uses the natural phrasing "odbywają się".
back: Free and open source, without API keys: downloading, extracting frames and transcription take place on your computer.
sure: certain

### 2
line: 64
kind: language
old: Działa z
new: Z czym działa
why: The old heading renders English "Works with" word for word and ends on the bare preposition "z", which sounds incomplete and unnatural as a standalone Polish heading.
back: What it works with
sure: likely

### 3
line: 72
kind: meaning
old: czekają na testy
new: pozostają nieprzetestowane
why: The old text says "are waiting for tests", implying tests are pending or planned, whereas English "remain untested" simply states they have not been tested.
back: The remaining configurations are based on the vendors' documentation and remain untested.
sure: likely

### 4
line: 82
kind: meaning
old: Bez Deno
new: Bez Deno lub Node.js
why: The old text says "Without Deno", dropping Node.js 22+ from the first sentence whereas English says "Without it", misleading readers who already have Node.js into thinking they still need Deno.
back: Without Deno or Node.js YouTube still works, but fewer video formats are available.
sure: certain

### 5
line: 82
kind: meaning
old: nie wymagają Deno
new: nie wymagają żadnego z nich
why: The old text says "do not require Deno", omitting Node.js whereas English says "Other sites don't need it", leaving unclear whether Node.js is required for other sites.
back: Other services do not require either of them.
sure: certain

### 6
line: 90
kind: meaning
old: , a nie
new: , bez testowania
why: The old text drops "tested" and says "and not on a Mac with an Intel processor", making it sound as if package resolution merely happened on a different machine instead of stating it was not tested on an Intel Mac.
back: The extension does not work on Macs with an Intel processor: it installs the newest speech recognition packages, and those do not have ready-made versions for these computers (we established this by resolving package dependencies, without testing on a Mac with an Intel processor).
sure: certain

### 7
line: 172
kind: language
old: tak długo jak
new: dłużej niż
why: The old text translates "2.5 times as long as" literally as "2,5 raza tak długo jak", which is unidiomatic in Polish; multiplicative comparisons require the comparative "dłużej niż".
back: Processing using the `medium` model took 2.5 times longer than in the case of the smaller model.
sure: certain

### 8
line: 188
kind: meaning
old: plików w godzinach. Serwer sprawdza go
new: pobranych plików w godzinach; serwer usuwa starsze
why: The old text omits both "downloaded" and "cleanup/deletion", saying only that the server "checks" the age limit of "files", so the reader is not told what happens to old files or that transcripts and models stay untouched.
back: Age limit of downloaded files in hours; the server deletes older ones at startup and before each download (`0` keeps them indefinitely)
sure: certain

### 9
line: 206
kind: term
old: ciasteczek
new: plików cookie
why: The old text uses the colloquial "ciasteczek" here while line 185 uses the standard Polish technical term "pliki cookie" for the same concept, giving two words for "cookies" in one file.
back: On Windows yt-dlp often cannot read Chrome's cookie files.
sure: certain

### 10
line: 206
kind: term
old: Ciasteczka
new: Pliki cookie
why: The old text uses "Ciasteczka" here while line 185 uses "pliki cookie", giving two words for "cookies" in one file.
back: Cookie files enable access to the account.
sure: certain

### 11
line: 214
kind: language
old: z certyfikatami
new: na podstawie certyfikatów
why: The old text says "sprawdza certyfikat z certyfikatami" ("checks the certificate with the certificates"), a literal calque that does not mean checking against trusted certificates in Polish.
back: reel-lens then checks the certificate also based on the certificates that the computer trusts; it never switches off this check.
sure: certain

### 12
line: 220
kind: language
old: sprawdzaniu może brakować czasu już od około 5 minut
new: na sprawdzenie może zabraknąć czasu już przy filmach od około 5 minut
why: The old text uses dative "sprawdzaniu" with imperfective "brakować czasu" ("checking can be lacking time"), an unnatural calque of "the check can run out of time", and does not make clear that 5 minutes is the video duration.
back: On a processor with 4 cores time for checking can run out already for videos from about 5 minutes, depending on the video; the report then states how many places were not checked.
sure: certain

### 13
line: 220
kind: language
old: ile miejsc
new: ilu miejsc
why: The old text uses accusative "ile" as the object of the negated verb "nie sprawdzono", which requires the genitive "ilu" in Polish grammar.
back: On a processor with 4 cores checking can lack time already from about 5 minutes, depending on the video; the report then states how many places were not checked.
sure: certain

### 14
line: 239
kind: meaning
old: filmy
new: pobrane filmy
why: The old text says "delete videos" and omits "downloaded" ("pobrane"), which could make users of `watch_file` worry that local video files on their disk might be deleted.
back: On disk: At server startup and before each download reel-lens tries to delete downloaded videos older than the set limit (by default 24 hours, `REEL_LENS_KEEP_HOURS`).
sure: certain

### overall
The Polish translation is mostly fluent, clear and well suited to non-developers. The weakest parts are a few omitted details that alter meaning (especially in the Deno/Node.js note, the download-cleanup descriptions and the Intel Mac caveat) and several literal calques and a case error in the troubleshooting section.
