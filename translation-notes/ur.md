Read to line 268

### 1
line: 14
kind: term
old: کلید
new: key
why: "کلید" in "API کلید" means a physical lock key or a literary key; in Urdu software usage people say "API key", and writing "API کی" here would collide awkwardly with the following postposition "کی" ("API کی کی ضرورت نہیں").
back: This is free and open source and there is no need for any API key: the work of downloading video, extracting images and converting speech into text happens on your own computer.
sure: certain

### 2
line: 29
kind: term
old: ہر ایرر میسج
new: خرابی کا ہر پیغام
why: The rest of the file consistently uses "خرابی کا پیغام" / "خرابی کے پیغامات" for "error message" (lines 72, 143 and 156), while only line 29 uses "ایرر میسج".
back: Turn a screen recording into a bug report: steps to repeat the problem with timestamps and every error message word for word.
sure: likely

### 3
line: 48
kind: language
old: کون سے کمپیوٹر چلتے ہیں
new: کن کمپیوٹرز پر reel-lens چلتا ہے
why: "کون سے کمپیوٹر چلتے ہیں" literally asks which computers operate or function, instead of which computers reel-lens runs on.
back: It does not run on Intel Macs: see on which computers reel-lens runs.
sure: likely

### 4
line: 62
kind: language
old: وہ لمبی وقت کی
new: وقت کی وہ لمبی
why: "وقت" ("time") is masculine and "حد" ("limit") is feminine, so placing feminine "لمبی" directly before masculine "وقت" is ungrammatical in Urdu; the adjective must stand before "حد".
back: There is no button for VS Code here: its install link cannot set that long time limit per tool call which reel-lens needs in Copilot, so follow the Copilot steps (in English).
sure: certain

### 5
line: 72
kind: term
old: مصنوعی ذہانت والی
new: AI
why: Every other occurrence in the file uses "AI" ("AI اسسٹنٹس", "AI کلائنٹ", "AI سروس"), so switching to the literal phrase "مصنوعی ذہانت والی ایپس" ("apps with artificial intelligence") for one label is inconsistent and unnatural.
back: AI apps: tested on Claude Code and Claude Desktop (Windows 11).
sure: likely

### 6
line: 90
kind: language
old: ایکسٹینشن کے طور پر Claude Desktop
new: Claude Desktop میں ایکسٹینشن کے طور پر
why: Placing "ایکسٹینشن کے طور پر" before "Claude Desktop" reads as "Claude Desktop acting as an extension" instead of installing reel-lens as an extension in Claude Desktop.
back: As an extension in Claude Desktop: install uv first (see above, Claude Desktop runs reel-lens with this), then download reel-lens.mcpb and double-click it or drag and drop it into the Claude Desktop window (or Settings → Extensions → Advanced settings → Install Extension…).
sure: certain

### 7
line: 90
kind: term
old: ترتیب
new: کنفیگریشن
why: Singular "ترتیب" means "order" or "sequence" rather than "Configuration", and lines 92, 178 and 214 already call it "کنفیگریشن".
back: Claude Desktop shows reel-lens with an icon and asks permission before installing; the settings from Configuration appear in the shape of a form.
sure: certain

### 8
line: 90
kind: language
old: تازہ
new: اپ ڈیٹ
why: "تازہ رکھتی ہے" means "keeps fresh" (like food) rather than keeping software current; Urdu software usage is "اپ ڈیٹ رکھتی ہے", matching "اپ ڈیٹ" on lines 208 and 236.
back: The extension keeps yt-dlp updated by itself: at most every 6 hours (one hour after a failed check) it asks PyPI in the background whether a newer yt-dlp exists that has been released for at least one day, and switches to it the next time Claude Desktop starts.
sure: certain

### 9
line: 90
kind: meaning
old: زیادہ سے زیادہ ہر 6 گھنٹے میں
new: ہر 6 گھنٹے میں زیادہ سے زیادہ ایک بار
why: Without "ایک بار" ("once"), "زیادہ سے زیادہ ہر 6 گھنٹے میں" can be misread as "within at most 6 hours" instead of "no more often than once every 6 hours".
back: The extension keeps yt-dlp fresh by itself: at most once every 6 hours (one hour after a failed check) it asks PyPI in the background whether a newer yt-dlp exists that has been released for at least one day, and switches to it the next time Claude Desktop starts.
sure: certain

### 10
line: 90
kind: term
old: پس منظر
new: بیک گراؤنڈ
why: "پس منظر" means historical or contextual background (used for "The context" on line 38); in Urdu software usage, a background process runs "بیک گراؤنڈ میں".
back: The extension keeps yt-dlp fresh by itself: at most every 6 hours (one hour after a failed check) it asks PyPI in the background whether a newer yt-dlp exists that has been released for at least one day, and switches to it the next time Claude Desktop starts.
sure: certain

### 11
line: 90
kind: language
old: کون سے کمپیوٹر چلتے ہیں
new: کن کمپیوٹرز پر reel-lens چلتا ہے
why: Same literal phrasing as line 48: "کون سے کمپیوٹر چلتے ہیں" asks which computers function rather than which computers reel-lens runs on.
back: Use the config file there, as told in on which computers reel-lens runs.
sure: likely

### 12
line: 107
kind: language
old: لمبی وقت کی
new: وقت کی لمبی
why: Same Urdu grammar error as line 62: feminine "لمبی" directly precedes masculine "وقت" instead of standing next to feminine "حد".
back: GitHub Copilot in VS Code needs a separate file and a long time limit per tool call: see the setup guide (in English).
sure: certain

### 13
line: 107
kind: language
old: پیکیج
new: پیکج
why: Inconsistent spelling of "package" in the same file: lines 80, 90, 210 and 236 spell it "پیکج"/"پیکجز", whereas lines 107 and 262 spell it "پیکیج".
back: Starting for the first time takes about one minute because uv installs all required packages.
sure: certain

### 14
line: 176
kind: term
old: ترتیب
new: کنفیگریشن
why: Singular "ترتیب" means "order" or "sequence" rather than "Configuration", and the very next line (178) uses "کنفیگریشن" for the same concept.
back: Configuration
sure: certain

### 15
line: 184
kind: meaning
old: دقت
new: درستگی
why: In Urdu "دقت" means "difficulty" or "trouble" (a false friend with Arabic "دقة" meaning precision), so "حساب کی عددی دقت" reads as "numerical difficulty of calculation" instead of "Precision".
back: Numerical precision of calculation. On CPU int8 is fastest
sure: certain

### 16
line: 185
kind: term
old: ڈسک تک مکمل رسائی
new: Full Disk Access
why: macOS has no Urdu interface, and the rest of the file keeps English UI menu names, so translating the macOS permission "Full Disk Access" makes that setting harder for users to locate.
back: To read Safari cookies on macOS, the app running reel-lens may need Full Disk Access permission.
sure: likely

### 17
line: 188
kind: meaning
old: پرانی فائلیں
new: ڈاؤن لوڈ شدہ پرانی ویڈیوز
why: "پرانی فائلیں" says "old files" and omits "download" from "download cleanup", suggesting that any old cached files (such as transcripts or Whisper models) are deleted.
back: Limit in hours for deleting old downloaded videos at server startup and before every download (at 0 they will be kept)
sure: certain

### 18
line: 191
kind: language
old: طویل ترین ضلع
new: سب سے لمبے کنارے
why: Although "ضلع" means a geometric side in school textbooks, in everyday Urdu it almost always means an administrative "district", which makes "ساکن تصویر کے طویل ترین ضلع" confusing for non-technical readers.
back: Length of the longest edge of a still image, in pixels
sure: likely

### 19
line: 220
kind: meaning
old: اس کا وقت بتایا جاتا ہے
new: اس کی نشاندہی کی جاتی ہے
why: "اس کا وقت بتایا جاتا ہے" ("its time is told") adds a timestamp detail that is not stated in the English ("Speech that still has no text is named").
back: The speech whose text still does not get made is pointed out, so that Claude instead of guessing says that that part is missing.
sure: likely

### 20
line: 236
kind: meaning
old: زیادہ سے زیادہ ہر 6 گھنٹے میں
new: ہر 6 گھنٹے میں زیادہ سے زیادہ ایک بار
why: Same ambiguity as line 90: without "ایک بار" ("once"), "زیادہ سے زیادہ ہر 6 گھنٹے میں" can be misread as "within at most 6 hours" rather than "at most once every 6 hours".
back: When your app starts reel-lens through uvx, uv asks PyPI for package versions, and for the Claude Desktop extension's yt-dlp update check it asks at most once every 6 hours (one hour after a failed check).
sure: certain

### 21
line: 239
kind: meaning
old: عام طور پر
new: ڈیفالٹ
why: "عام طور پر" means "usually" or "generally" rather than "default", making the 24-hour cleanup threshold sound variable instead of a fixed default setting.
back: At server startup and before every download, reel-lens tries to delete those downloaded videos whose set period has passed (default 24 hours, REEL_LENS_KEEP_HOURS).
sure: likely

### 22
line: 241
kind: term
old: ترتیب
new: کنفیگریشن
why: Same mismatch as lines 90 and 176: singular "ترتیب" means "order" or "sequence" and conflicts with "کنفیگریشن" used in the body.
back: If you enable this feature, reel-lens can use your own login session in the browser (see Configuration).
sure: certain

### 23
line: 262
kind: language
old: پیکیج
new: پیکج
why: Same spelling inconsistency as line 107: lines 80, 90, 210 and 236 spell "package" as "پیکج"/"پیکجز", while lines 107 and 262 spell it "پیکیج".
back: Every related package has its own license (yt-dlp: Unlicense, faster-whisper: MIT, PyAV: BSD, Pillow: MIT-CMU, NumPy: BSD, MCP SDK: MIT).
sure: certain

### overall
The Urdu translation is fluent, polite, and accurate on commands, numbers, and most explanations, making it genuinely usable for non-developers. Its weakest parts are a handful of literal or Arabic-influenced mistranslations in Quick start and Configuration (most notably "عددی دقت" meaning "numerical difficulty" instead of precision, "تازہ رکھتی ہے", and "لمبی وقت کی حد") along with inconsistent terms and spellings.
