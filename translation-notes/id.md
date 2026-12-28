Read to line 268

### 1
line: 28
kind: meaning
old: memperbesar kode
new: memperbesar tampilan kode
why: "memperbesar kode" literally reads "make the code bigger" (which can sound like expanding the code or raising its font size), whereas English says Claude "can zoom in on code" shown on screen.
back: Claude sees what happens on the screen and can zoom in on the code display.
sure: likely

### 2
line: 29
kind: term
old: error
new: kesalahan
why: The rest of the file (lines 72, 143, 156, and 158) uses "pesan kesalahan"; writing "pesan error" here uses two words for the same thing in one file.
back: Turn a screen recording into a bug report: steps to reproduce the problem complete with timestamps and every error message word for word.
sure: certain

### 3
line: 40
kind: term
old: Instal
new: Pasang
why: Almost everywhere else in this file (including the matching heading on line 111, "Pasang dengan bantuan asisten AI", and lines 58, 60, 82, 90, 107, and 212) uses "pasang"/"pemasangan"; "Instal" mixes two terms for the same action.
back: Install with one command
sure: likely

### 4
line: 72
kind: language
old: obrolan di aplikasi desktop Codex pada Windows yang sudah terhubung
new: obrolan yang sudah terhubung di aplikasi desktop Codex pada Windows
why: Placing "yang sudah terhubung" ("that is already connected") right after "Windows" makes it modify Windows instead of the chat, whereas English says "an already connected Codex desktop chat on Windows".
back: In an already connected chat in the Codex desktop app on Windows, we could read an error message at 0:02 in a local video from the cropped image produced by `frames_at`.
sure: likely

### 5
line: 80
kind: meaning
old: uv membangun satu paket (cryptography) dari kode sumber di sana
new: uv lalu membangun satu paket (cryptography) dari kode sumber
why: "di sana" ("there") sounds awkward right after the two terminal commands and drops English "then" ("uv then builds"), losing the step sequence.
back: On Intel Mac, first run `xcode-select --install` and `brew install openssl@3 rust`: uv then builds one package (cryptography) from source code, which takes a few minutes when first run.
sure: likely

### 6
line: 82
kind: meaning
old: Tanpa Deno
new: Tanpanya
why: "Tanpa Deno" ("Without Deno") drops Node.js 22+ from the condition, contradicting the first sentence and English "Without it", and misleading Node.js 22 users into thinking they get fewer YouTube formats without Deno.
back: Without it, YouTube still works, but video format choices are fewer and the yt-dlp team expects these choices to become even more limited.
sure: certain

### 7
line: 90
kind: term
old: atau file
new: atau berkas
why: Most of this file (lines 1, 70, 142, 186, 188, 190, 214, 237, and 262) uses "berkas"; switching to "file" in the Quick start section uses two words for the same thing in one file.
back: Use the extension or the configuration file below, not both, because every tool will appear twice.
sure: certain

### 8
line: 90
kind: term
old: pakai file
new: pakai berkas
why: Most of this file uses "berkas"; switching to "file" here uses two words for the same thing in one file.
back: On those computers, use the configuration file as explained in which computers are supported.
sure: certain

### 9
line: 92
kind: term
old: file
new: berkas
why: Most of this file uses "berkas"; using "file" here mixes two terms for the same thing in one file.
back: Claude Desktop with configuration file — add the following configuration to `claude_desktop_config.json` (Settings → Developer → Edit Config), then restart Claude Desktop.
sure: certain

### 10
line: 107
kind: term
old: file
new: berkas
why: Most of this file uses "berkas"; using "file" here mixes two terms for the same thing in one file.
back: GitHub Copilot in VS Code needs another file and a longer time limit per tool call: see the setup guide (in English).
sure: certain

### 11
line: 154
kind: meaning
old: percakapan
new: ucapan
why: "percakapan" means "conversation/dialogue" (and is used for "chat" on lines 232 and 237), whereas English says "clips without speech" (which includes a solo speaker); the rest of the file uses "ucapan" for speech.
back: For screen recordings or clips without speech, ask for a few images only, for example "Look at C:\Videos\bug.mp4 with 6 images without transcript."
sure: certain

### 12
line: 154
kind: meaning
old: saja
new: dan tanpa transkrip
why: "minta beberapa gambar saja" ("just ask for a few images") omits English "and no transcript"; asking only for a few images without telling the assistant to skip the transcript still runs Whisper.
back: For screen recordings or clips without conversation, ask for a few images and without transcript, for example "Look at C:\Videos\bug.mp4 with 6 images without transcript."
sure: likely

### 13
line: 156
kind: meaning
old: memperbesar teks kecil
new: memperbesar tampilan untuk membaca teks kecil
why: "memperbesar teks kecil" means "make small text bigger" (omitting "to read" and sounding like enlarging text in the report), instead of English "zoom in to read small text".
back: Claude is asked to zoom in on the view to read small text and replace passwords, email addresses, and other private data with `[redacted]`.
sure: certain

### 14
line: 160
kind: term
old: Frame
new: Gambar
why: Every other place in this file translates "frames"/"still frames" as "gambar"; switching to English "Frame" here uses two words for the same thing in one file.
back: Video images and the enlarged part come from reel-lens.
sure: certain

### 15
line: 185
kind: term
old: kuki
new: cookie
why: Line 206 uses "cookie" ("cookie Chrome", "Cookie adalah kredensial"), and Indonesian users say "cookie" in software contexts rather than "kuki"; using both mixes two terms in one file.
back: To read Safari cookies on macOS, the app that runs reel-lens may need Full Disk Access permission.
sure: certain

### 16
line: 188
kind: meaning
old: berkas
new: berkas unduhan
why: "Batas usia berkas" ("file age limit") omits "download" from English "download cleanup", which can make readers worry that transcripts or models are deleted too instead of only downloaded videos.
back: Age limit of downloaded files in hours for cleanup when the server starts and before downloading (`0` to keep them)
sure: likely

### 17
line: 210
kind: term
old: Instalasi
new: Pemasangan
why: Almost everywhere else in this file (lines 58, 62, 113, and 212) uses "pemasangan"; using "Instalasi" here mixes two terms for the same thing in one file.
back: Installation stops with `No solution found`.
sure: likely

### 18
line: 214
kind: term
old: path-nya
new: jalurnya
why: Lines 105, 186, and 237 all translate "path" as "jalur"; switching to "path-nya" here uses two words for the same thing in one file.
back: If that fails too, request the network root certificate as a `.pem` file and fill `SSL_CERT_FILE` with its path, in the `env` block of your MCP configuration.
sure: certain

### 19
line: 220
kind: language
old: bisa sudah
new: sudah bisa
why: "bisa sudah" ("can already") reverses Indonesian auxiliary order and sounds like a literal foreign calque; natural Indonesian puts "sudah" before "bisa".
back: On a 4-core CPU, the check can already run out of time starting around 5 minutes, depending on the video; the report then mentions how many places were not checked.
sure: certain

### 20
line: 220
kind: language
old: tempat
new: bagian
why: "tempat" means a physical place or location, which Indonesian speakers do not use for passages in a video or audio track; "bagian" ("parts", matching "bagian itu hilang" earlier in the paragraph) fits here.
back: On a 4-core CPU, the check can already run out of time starting around 5 minutes, depending on the video; the report then mentions how many parts were not checked.
sure: certain

### 21
line: 239
kind: term
old: default
new: bawaan
why: Lines 164, 172, 180, and 240 ("Batas bawaan") use "bawaan"; switching to "default" here uses two words for the same thing in one file.
back: When the server starts and before each download, reel-lens tries to delete videos whose age exceeds the storage limit (default 24 hours, `REEL_LENS_KEEP_HOURS`).
sure: certain

### 22
line: 240
kind: term
old: default
new: bawaan
why: This same bullet mixes "secara default" with "Batas bawaan" three sentences later, and earlier sections (lines 164, 172, and 180) use "bawaan".
back: Limits: by default, maximum video duration is 20 minutes and its maximum size is 500 MB.
sure: certain

### overall
The Indonesian translation is fluent, clear, and well suited to non-developer readers across most sections. Its weakest aspect is inconsistent terminology between sections (mixing `file`/`berkas`, `cookie`/`kuki`, `default`/`bawaan`, `path`/`jalur`, `Frame`/`gambar`, and `error`/`kesalahan`), along with a few meaning slips such as `Tanpa Deno` omitting Node.js and `percakapan` for speech.
