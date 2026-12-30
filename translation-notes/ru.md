Read to line 270

### 1
line: 62
kind: language
old: более длинный
new: увеличенный
why: "более длинный лимит времени" ("a longer time limit") is a literal calque of English; in Russian a "лимит" cannot be "длинный" and instead takes "увеличенный" or "больший".
back: For VS Code there is no button here: its install link cannot set the increased time limit per tool call that reel-lens needs in Copilot.
sure: certain

### 2
line: 80
kind: meaning
old: Без Deno
new: Без него
why: "Без Deno" narrows English "Without it" (referring to either Deno or Node.js 22+) down to only Deno, contradicting the first sentence that Node.js 22 or newer works as an alternative.
back: Without it YouTube works, but with a smaller number of video formats, and, according to yt-dlp's assessment, over time it will get worse.
sure: certain

### 3
line: 88
kind: language
old: установлено разрешением
new: выяснено при разрешении
why: Right after "устанавливает" ("installs"), "установлено разрешением зависимостей" creates a confusing garden path ("installed by permission of dependencies") instead of "found when resolving dependencies".
back: The extension does not work on a Mac with an Intel processor: it installs the newest speech recognition packages, and for these computers they have no ready builds (found when resolving package dependencies, not tested on a Mac with an Intel processor).
sure: likely

### 4
line: 105
kind: language
old: более длинный
new: увеличенный
why: As on line 62, "более длинный лимит времени" is a literal calque of English "longer time limit"; in Russian a "лимит" is not "длинный" and should be "увеличенный".
back: For GitHub Copilot in VS Code another file and an increased time limit per tool call are needed: see the setup guide (in English).
sure: certain

### 5
line: 141
kind: language
old: в виде не более
new: — до
why: "в виде не более 64 маленьких кадров" is grammatically awkward in Russian because the preposition "в виде" requires a noun phrase in the genitive and does not govern the comparative quantifier "не более" cleanly.
back: between shows a whole segment — up to 64 small frames on one sheet, to find a moment whose time is unknown.
sure: certain

### 6
line: 152
kind: language
old: кадров и без
new: кадров без
why: "попросите несколько кадров и без расшифровки" is an ungrammatical literal coordination of English "ask for a few frames and no transcript", joining a direct object and a prepositional phrase with "и".
back: Quick look without transcript: for screen recordings or clips without speech, ask for a few frames without transcript, for example "Look at C:\Videos\bug.mp4: 6 frames, without transcript."
sure: likely

### 7
line: 158
kind: meaning
old: начиная с 10 минут
new: для видео от 10 минут
why: "начиная с 10 минут" reads in Russian as "starting from the 10-minute mark in the video", whereas English means "for videos of 10 minutes or longer" (compare "Видео от 10 минут" on line 244).
back: If a video already has subtitles: for videos from 10 minutes, reel-lens compares them with the sound in several places and takes them as a transcript only if they match there; this is much faster than transcribing.
sure: certain

### 8
line: 182
kind: term
old: Значение
new: Назначение
why: In a table of environment variables ("Переменная"), "Значение" is immediately read in Russian as "value (of a variable)" rather than "meaning"; "Назначение" is the standard header for what a variable does.
back: | Variable | Default | Purpose |
sure: certain

### 9
line: 190
kind: meaning
old: Возраст файлов
new: Возраст скачанных файлов
why: "Возраст файлов" omits "downloaded" from English "download cleanup", which can lead readers to think cleanup deletes other cached files rather than only downloaded videos.
back: Age of downloaded files in hours for cleanup at server startup and before each download (0 — keep)
sure: likely

### 10
line: 191
kind: language
old: Раз в сколько часов reel-lens может спрашивать у PyPI свою новейшую версию
new: Как часто (в часах) reel-lens может запрашивать у PyPI свою последнюю версию
why: "Раз в сколько часов" is colloquial question phrasing in a settings table, "спрашивать" + accusative ("версию") is ungrammatical Russian (unlike "запрашивать"), and "новейшую версию" is a literal calque for "последнюю версию".
back: How often (in hours) reel-lens may request its latest version from PyPI while downloading a link (0 — never)
sure: certain

### 11
line: 212
kind: language
old: успевает за ними
new: подстраивается
why: "быстро успевает за ними" ("quickly keeps up with them") is pleonastic and unidiomatic in Russian because "успевать" does not pair naturally with "быстро".
back: Sites change often, and yt-dlp adapts quickly.
sure: likely

### 12
line: 224
kind: meaning
old: начиная с 5 секунд
new: если она длится от 5 секунд
why: "начиная с 5 секунд" reads in Russian as "starting at timestamp 0:05 in the video", whereas English means untranscribed speech segments lasting 5 seconds or longer.
back: In videos longer than 10 minutes such speech is only indicated, if it lasts from 5 seconds, and is not transcribed again, because on a CPU the transcription alone already takes about 2 minutes.
sure: certain

### 13
line: 240
kind: language
old: спрашивает у PyPI свою новейшую версию
new: запрашивает у PyPI свою последнюю версию
why: As on line 191, "спрашивает" + accusative ("версию") is ungrammatical Russian (the same bullet uses "запрашивает у PyPI версии пакетов" two sentences earlier), and "новейшую версию" is an unnatural calque for "последнюю версию".
back: There is one more exception: while downloading a link, reel-lens at most once a day requests its latest version from PyPI so that you learn about a new or withdrawn version.
sure: certain

### 14
line: 244
kind: language
old: Видео от 10 минут вместо этого приходят в виде не более
new: Для видео от 10 минут вместо этого передаётся до
why: Like line 141, "в виде не более 256" is grammatically broken Russian ("в виде" cannot govern "не более"), and "Видео ... приходят в виде" is a literal calque of English "comes as".
back: For videos from 10 minutes, up to 256 small frames of the whole video are sent instead, each with its own time.
sure: certain

### 15
line: 245
kind: language
old: ваш собственный вход
new: вашу собственную авторизацию
why: "использовать ваш собственный вход в браузере" ("use your own logging-in in the browser") is a literal calque of English "use your own browser login"; in Russian "вход" is the act of signing in, not a session or authorization you can use.
back: reel-lens can use your own authorization in the browser if you set this up (see Configuration), but never bypasses account login and paid access.
sure: likely

### overall
The Russian translation is fluent and consistent across most of the README, handling the "at most every 6 hours" phrasing well and keeping key terms uniform. Its weakest areas are literal English calques in the Tools, Configuration, and Privacy sections, especially "начиная с 10 минут", "начиная с 5 секунд", "более длинный лимит", "в виде не более", and "спрашивает" with a direct object.
