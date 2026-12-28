Read to line 268

### 1
line: 14
kind: language
old: বিনামূল্যে
new: ফ্রি
why: "বিনামূল্যে" is an adverb ("for free") and cannot be paired directly with the adjective "ওপেন সোর্স" ("বিনামূল্যে ও ওপেন সোর্স") without a verb.
back: Free and open source, no API key is needed: video download, still-frame collection and transcript creation happen on your own computer.
sure: likely

### 2
line: 80
kind: language
old: তার নতুন
new: তার চেয়ে নতুন
why: "তার নতুন সংস্করণ" means "its new version" (an update of macOS 14) instead of "a newer version than it" ("macOS 14 or newer").
back: On an Apple-silicon Mac, macOS 14 or a newer version than it will be needed.
sure: certain

### 3
line: 82
kind: meaning
old: Deno ছাড়াও
new: এগুলোর কোনোটিই না থাকলেও
why: "Deno ছাড়াও" says "even without Deno", which contradicts offering Node.js 22+ in the first sentence and implies Node.js 22+ users still get fewer formats without Deno.
back: Even if neither of these is present, YouTube works, though fewer video formats are available.
sure: certain

### 4
line: 90
kind: language
old: এক্সটেনশন হিসেবে Claude Desktop
new: Claude Desktop-এ এক্সটেনশন হিসেবে
why: Placing "এক্সটেনশন হিসেবে" directly before "Claude Desktop" reads as "Claude Desktop acting as an extension", rather than installing reel-lens as an extension inside Claude Desktop.
back: As an extension in Claude Desktop — install uv first (see above, Claude Desktop runs reel-lens with this), then download reel-lens.mcpb and double-click, or drag it into the Claude Desktop window (or Settings → Extensions → Advanced settings → Install Extension…).
sure: certain

### 5
line: 90
kind: term
old: পটভূমিতে
new: ব্যাকগ্রাউন্ডে
why: "পটভূমি" means a historical or narrative background or stage backdrop; in Bengali software usage, a background process runs "ব্যাকগ্রাউন্ডে".
back: The extension keeps yt-dlp updated by itself: at most once every 6 hours (one hour after a failed check) it searches PyPI in the background for whether there is a new yt-dlp released at least one day ago, and when Claude Desktop starts next time it changes to it.
sure: certain

### 6
line: 90
kind: language
old: সেটিতে বদলে নেয়
new: সেটি ব্যবহার শুরু করে
why: "সেটিতে বদলে নেয়" is an unnatural literal translation of "switches to it" ("বদলে নেয়" with locative "সেটিতে" sounds ungrammatical or like transforming into it).
back: The extension keeps yt-dlp updated by itself: at most once every 6 hours (one hour after a failed check) it searches PyPI in the background for whether there is a new yt-dlp released at least one day ago, and when Claude Desktop starts next time it starts using it.
sure: certain

### 7
line: 158
kind: term
old: CSV রপ্তানির
new: CSV এক্সপোর্টের
why: "রপ্তানি" means commercial export of goods abroad; in Bengali software contexts, exporting a file is called "এক্সপোর্ট".
back: At 2 seconds in the video, reel-lens enlarges the error message that appeared briefly during CSV export.
sure: certain

### 8
line: 158
kind: term
old: রপ্তানির আগে
new: এক্সপোর্টের আগে
why: "রপ্তানি" refers to international trade export rather than software data export ("এক্সপোর্ট").
back: Before exporting, at least one column must be chosen.
sure: certain

### 9
line: 172
kind: term
old: আঞ্চলিক ভাষা
new: উপভাষা
why: "আঞ্চলিক ভাষা" often means "regional language" rather than "dialect", and line 220 uses "উপভাষা" twice for "dialect" in the same file.
back: Try using medium for dialects, fast speech or noisy audio.
sure: likely

### 10
line: 188
kind: meaning
old: পুরোনো ফাইল
new: ডাউনলোড করা পুরোনো ভিডিও
why: "পুরোনো ফাইল" says "old files" and omits "download" from "download cleanup", which suggests any old cached files (including transcripts or models) might be deleted.
back: Time limit used to delete old downloaded videos at server startup and before downloads (in hours) (giving 0 keeps them)
sure: certain

### 11
line: 214
kind: term
old: সই
new: সাইন
why: "সই করা" means writing a handwritten signature on paper; cryptographic certificate signing in Bengali software usage is "সাইন করা".
back: Some proxy, VPN, antivirus or company network re-signs HTTPS with its own certificate.
sure: certain

### 12
line: 220
kind: language
old: লেখা ছাড়া থাকা
new: প্রতিলিপি না হওয়া
why: "লেখা ছাড়া থাকা কথা" ("speech existing without writing") is an awkward literal translation of "speech without text" that forces a native speaker to re-read the clause.
back: reel-lens finds untranscribed speech, transcribes it again in the language it hears there, and puts marks like (de?) on those lines: these are approximate and can also be wrong, and a dialect comes out as standard language.
sure: certain

### 13
line: 220
kind: meaning
old: যে কথার লেখা হয় না, তার সময় জানানো হয়
new: যে কথার প্রতিলিপি তৈরি হয় না, তা উল্লেখ করা হয়
why: "যে কথার লেখা হয় না" is awkward phrasing for untranscribed speech, and "তার সময় জানানো হয়" ("its time is reported") adds a timestamp detail not stated in the English ("is named").
back: Even after this, speech whose transcript is not produced is mentioned, so that Claude says the part is missing instead of guessing.
sure: likely

### 14
line: 262
kind: meaning
old: নির্ভরশীল প্যাকেজগুলোর
new: যেসব প্যাকেজের ওপর এটি নির্ভর করে, সেগুলোর
why: "নির্ভরশীল প্যাকেজগুলো" means "dependent packages" (packages that depend on reel-lens), reversing the meaning of "Dependencies" (packages reel-lens depends on).
back: The packages that it depends on have their own licenses (yt-dlp: Unlicense, faster-whisper: MIT, PyAV: BSD, Pillow: MIT-CMU, NumPy: BSD, MCP SDK: MIT).
sure: certain

### overall
The Bengali translation is clear, accurate on numbers and technical steps, and reads naturally in most sections for non-developer users. Its weakest parts are literal translations of computing terms (such as "রপ্তানি", "পটভূমিতে", "সই", and "নির্ভরশীল প্যাকেজ") and a few awkward or stale clauses in Quick start and Troubleshooting.
