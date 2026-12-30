Read to line 270

### 1
line: 13
kind: language
old: الصق
new: ألصق
why: Without hamza, "الصق" is the imperative of intransitive Form I "لصق" ("stick/adhere"); the transitive Form IV verb "ألصق" ("paste something") requires hamzat qat' ("ألصق"), matching the file's hamza spelling on other Form IV imperatives like "أضف", "أعد" and "أدخل".
back: **Paste a video link, and the AI assistant will watch it and start the work.**
sure: certain

### 2
line: 28
kind: language
old: الصق
new: ألصق
why: Same missing hamzat qat' on the transitive Form IV imperative "ألصق" ("paste") as on line 13.
back: Build what the video shows: paste a demo of an app or a lesson in programming and ask "Watch this and build me the same app."
sure: certain

### 3
line: 50
kind: meaning
old: الإضافة
new: الزائد (+)
why: "بزر الإضافة" can be read as "with the extension button" right after line 48 uses "الإضافة" for "the extension", and omits the visual "+" cue that English "plus button" gives users looking for the button in the UI.
back: ChatGPT desktop app (uv is needed here too): run this command, then restart the app and add reel-lens with the plus (+) button in Plugins → Personal:
sure: likely

### 4
line: 62
kind: language
old: أما التطبيقات
new: أما في التطبيقات
why: In Modern Standard Arabic, "أما ... فـ" requires the topic after "أما" to connect grammatically to the following clause; without a preposition ("في"), "أما التطبيقات الأخرى، فاتبع" leaves the topic unattached.
back: As for in the other apps, follow the setup guide (in English).
sure: certain

### 5
line: 88
kind: meaning
old: كإضافة
new: عبر الإضافة
why: "تطبيق Claude Desktop كإضافة" literally means "the Claude Desktop app as an extension", making it sound as if Claude Desktop itself is an extension instead of installing reel-lens via the extension.
back: Claude Desktop app via the extension: install uv first (see above, as Claude Desktop runs the reel-lens extension with it), then download reel-lens.mcpb then double-click on it or drag it into the Claude Desktop window, or install it from (Settings → Extensions → Advanced settings → Install Extension…).
sure: certain

### 6
line: 88
kind: language
old: هناك ملف الإعدادات
new: ملف الإعدادات على هذه الأجهزة
why: "استخدم هناك ملف الإعدادات" literally renders "Use the config file there", placing the spatial adverb "هناك" ("over there") awkwardly between the verb and its object to refer to Intel Macs.
back: Use the configuration file on these devices as explained in the devices it works on.
sure: likely

### 7
line: 111
kind: language
old: الصق
new: ألصق
why: Same missing hamzat qat' on the transitive Form IV imperative "ألصق" ("paste") as on lines 13 and 28.
back: Paste this prompt into Claude Code or into any other coding agent.
sure: certain

### 8
line: 141
kind: language
old: على ورقة
new: ضمن لوحة
why: "على ورقة واحدة" literally means "on one sheet of paper", a literal translation of "on one sheet" that sounds odd for a digital grid image returned by software.
back: between shows a whole clip in up to 64 small images within one sheet/board, to find a moment whose time you do not know
sure: certain

### 9
line: 150
kind: language
old: ماذا مكتوب
new: ما المكتوب
why: "ماذا مكتوب" is ungrammatical in Modern Standard Arabic because "ماذا" cannot directly precede a passive participle ("مكتوب"); "ما المكتوب" or "ماذا كُتب" is required.
back: Show me the moment 0:42 once again, what is written on the screen?
sure: certain

### 10
line: 152
kind: meaning
old: يعمل
new: يُشغَّل حينها
why: "لأن Whisper لا يعمل" easily reads in Arabic as "because Whisper is not working / broken" rather than "because Whisper does not run" for that request.
back: The answer comes within seconds because Whisper is not run then.
sure: likely

### 11
line: 164
kind: term
old: إطارات
new: لقطات
why: Uses "إطارات" for video frames here, while the rest of the file consistently uses "لقطات" across 17 occurrences (lines 1, 14, 37, 66, 139, 141, 152, 154, 194, 222, 236, 240, 241, 242, 244).
back: As for the video frames and the enlarged part of them, the reel-lens tool returned them.
sure: certain

### 12
line: 176
kind: language
old: نظيفًا
new: صافيًا
why: "نظيفًا" means hygienically clean and is a literal translation of English "clean" speech; in Arabic, clear audio without noise is described as "صافيًا" or "نقيًا".
back: On computer-generated experimental German speech (53 seconds, once clear and once with loud noise) small erred in 0 % and 4 % of the words, and medium in 1 % and 3 %.
sure: certain

### 13
line: 191
kind: language
old: كل كم ساعة يجوز
new: عدد الساعات التي يجوز بعدها
why: "كل كم ساعة" is colloquial Arabic and ungrammatical in Modern Standard Arabic, where interrogative "كم" cannot follow "كل" and a table description should use a noun phrase rather than a direct question.
back: The number of hours after which it is permitted for reel-lens to ask PyPI about its latest release during the download of a link (0 = never)
sure: certain

### 14
line: 214
kind: meaning
old: حزم من onnxruntime لهذا الإصدار، وهو ضروري
new: لهذا الإصدار حزم من onnxruntime الضروري
why: Putting "وهو ضروري للنص المفرّغ" ("and it is necessary for the transcript") right after "لهذا الإصدار" makes the pronoun "هو" refer to the too-new Python version (e.g. 3.15) instead of onnxruntime, contradicting what is actually needed.
back: uv chose a Python release newer than needed (such as 3.15), and there are not yet available for this release packages of onnxruntime which is necessary for the transcript.
sure: certain

### 15
line: 241
kind: term
old: الشخصي
new: الرئيسي
why: Uses "مجلدك الشخصي" ("your personal folder") for "home folder", while line 206 uses "مجلدك الرئيسي" ("your home folder") for the same technical term.
back: Your AI client passes the frames, transcript, metadata and local file path (in which your home folder is written ~) to its model, like any other content in the conversation.
sure: likely

### 16
line: 244
kind: meaning
old: تُحذف
new: تُستبعد
why: "تُحذف" means "are deleted", which can suggest parts of the video are deleted rather than simply skipped/omitted ("are left out") when choosing still frames; "تُستبعد" accurately means "are left out".
back: Still frames are chosen where the image changes, and the nearly identical moments are left out (by default from 4 to 12 frames as a maximum per video; and if you prefer evenly distributed frames, ask for that).
sure: likely

### overall
The Arabic translation is polished, accurate in its numbers and technical explanations, and written in clean Modern Standard Arabic overall. The weakest spots are a few colloquial or ungrammatical constructions ("ماذا مكتوب", "كل كم ساعة", "الصق" without hamza), a dangling pronoun on line 214 that misstates what is needed for transcripts, and minor term inconsistencies ("إطارات" vs "لقطات", "مجلدك الشخصي" vs "مجلدك الرئيسي").
