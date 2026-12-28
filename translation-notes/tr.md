Read to line 268

### 1
line: 28
kind: meaning
old: büyütebilir
new: yakınlaştırabilir
why: "kodu büyütebilir" means "can make the code bigger" (expand the code or increase its font size), whereas English says Claude "can zoom in on code" shown on screen.
back: Claude sees what happens on the screen and can zoom in on the code.
sure: certain

### 2
line: 32
kind: language
old: Videolarınız için kopyalayabileceğiniz
new: Videoların için kopyalayabileceğin
why: Almost the entire README addresses the reader with informal `sen`, so switching to formal `siz` ("Videolarınız", "kopyalayabileceğiniz") here is jarring in Turkish.
back: Example prompts you can copy for your videos (English)
sure: certain

### 3
line: 48
kind: language
old: bilgisayarların
new: bilgisayarlarda
why: "hangi bilgisayarların çalıştığına" literally reads "which computers are running/functioning", whereas locative "hangi bilgisayarlarda çalıştığına" ("on which computers it works") matches "Intel işlemcili Mac'lerde çalışmaz" and English "which computers work".
back: Does not work on Intel-processor Macs: see on which computers it works.
sure: certain

### 4
line: 80
kind: meaning
old: orada
new: ardından
why: "orada" means "there", which sounds awkward right after the two terminal commands and drops English "then" ("uv then builds"), losing the step sequence.
back: On an Intel-processor Mac, first run the commands `xcode-select --install` and `brew install openssl@3 rust`: uv afterwards compiles one package (cryptography) from source code, and this takes a few minutes on first start.
sure: likely

### 5
line: 82
kind: meaning
old: Deno'yu
new: bunlardan birini
why: Saying yt-dlp uses "Deno" drops Node.js 22+ from the previous sentence, contradicting English "yt-dlp uses it" and implying Node.js 22 does not work for this.
back: yt-dlp uses one of these to solve YouTube's JavaScript challenges.
sure: certain

### 6
line: 82
kind: meaning
old: Deno olmadan
new: Bunlar olmadan
why: "Deno olmadan" ("Without Deno") omits Node.js 22+, misleading users who already have Node.js 22 into thinking they still get fewer YouTube formats without Deno.
back: Without these too YouTube works, however it offers fewer video formats.
sure: certain

### 7
line: 82
kind: meaning
old: Deno gerekmez
new: bunlara gerek yoktur
why: "Diğer siteler için Deno gerekmez" names only Deno and drops Node.js 22+, whereas English "Other sites don't need it" covers either JavaScript runtime.
back: For other sites there is no need for these.
sure: certain

### 8
line: 90
kind: meaning
old: en fazla 6 saatte bir
new: 6 saatte en fazla bir kez
why: "en fazla 6 saatte bir" easily reads in Turkish as "at most every 6 hours apart" (a shorter, more frequent interval), instead of English "at most every 6 hours" (at most once per 6 hours).
back: The extension keeps yt-dlp up to date on its own: at most once in 6 hours (one hour after a failed check) in the background it asks PyPI whether there is a newer yt-dlp that has been published for at least a day, and switches to that version on the next opening of Claude Desktop.
sure: certain

### 9
line: 90
kind: language
old: bilgisayarların
new: bilgisayarlarda
why: "hangi bilgisayarların çalıştığı" literally reads "which computers are running/functioning", instead of locative "hangi bilgisayarlarda çalıştığı" ("on which computers it works").
back: On these computers use the configuration file; details are in the on which computers it works section.
sure: certain

### 10
line: 92
kind: language
old: Desktop'ı
new: Desktop'u
why: In Turkish vowel harmony, a word ending in rounded back vowel `o` takes rounded `-u`, not `-ı` (line 90 already writes `Claude Desktop'un` correctly).
back: Claude Desktop with configuration file — add the following configuration to `claude_desktop_config.json` (Settings → Developer → Edit Config) and restart Claude Desktop.
sure: certain

### 11
line: 143
kind: term
old: iletisini
new: mesajını
why: Lines 29, 72, and 158 use "hata mesajı" (the standard Turkish software term); switching to "hata iletisi" here uses two words for the same thing in one file.
back: For example, to read a small-written error message you can enlarge a part of the image with `crop`
sure: certain

### 12
line: 154
kind: meaning
old: yalnızca
new: konuşma dökümü olmadan yalnızca
why: "yalnızca birkaç kare isteyebilirsin" ("you can ask for just a few frames") omits English "and no transcript"; asking only for a few frames without turning transcription off still runs Whisper.
back: For screen recordings or clips without speech you can ask for only a few frames without a speech transcript.
sure: likely

### 13
line: 156
kind: term
old: iletileri
new: mesajları
why: Lines 29, 72, and 158 (just two lines below) use "hata mesajı"; switching to "hata iletileri" here uses two words for the same thing in one file.
back: In the report, steps to reproduce the bug are given with timestamps, expected and actual behavior are explained, and all visible error messages are relayed verbatim.
sure: certain

### 14
line: 156
kind: meaning
old: büyütmesi
new: okumak için yakınlaştırması
why: "küçük yazıları büyütmesi" means "make small text bigger" (omitting "to read" and sounding like enlarging font size in the report), instead of English "zoom in to read small text".
back: Claude is asked to zoom in to read small text and to replace passwords, e-mail addresses and other private information with `[redacted]`.
sure: certain

### 15
line: 187
kind: language
old: ağınıza
new: ağına
why: The rest of the README and this table use informal `sen` ("yapılandırmandaki", "ayarla", "seçebilirsin"); switching to formal `siz` ("ağınıza") here breaks consistency.
back: Links going to your own network (router, home server, this computer) are not opened.
sure: certain

### 16
line: 187
kind: language
old: sunucunuzdaki videoları izlemek için buraya adresini veya adını yazın
new: sunucundaki videoları izlemek için buraya adresini veya adını yaz
why: Switches to formal `siz` ("sunucunuzdaki", "yazın") instead of matching the informal `sen` register used throughout the rest of the file.
back: To watch videos on your own server write its address or name here, e.g. `192.168.1.20`
sure: certain

### 17
line: 204
kind: language
old: alırsanız veya istek sınırına ulaşırsanız bir süre bekleyip yeniden deneyin
new: alırsan veya istek sınırına ulaşırsan bir süre bekleyip yeniden dene
why: Switches abruptly to formal `siz` ("alırsanız", "ulaşırsanız", "deneyin") while the very next paragraph on line 206 ("giriş yap", "kullan") and the rest of the README use informal `sen`.
back: If you get an HTTP 429 error or reach the request limit, wait a while and try again.
sure: certain

### 18
line: 204
kind: language
old: açmanızı gerektiriyorsa uygulayın
new: açmanı gerektiriyorsa uygula
why: Continues the abrupt formal `siz` switch ("açmanızı", "uygulayın") right before informal `sen` resumes on line 206.
back: Apply the steps below only if the site requires you to sign in.
sure: certain

### 19
line: 214
kind: language
old: `SSL_CERT_FILE` değerini bu dosyanın yoluna ayarla, MCP yapılandırmanın `env` bloğunda
new: MCP yapılandırmanın `env` bloğunda `SSL_CERT_FILE` değerini bu dosyanın yoluna ayarla
why: Placing ", MCP yapılandırmanın `env` bloğunda." after the final verb "ayarla" copies English word order and creates unnatural inverted Turkish syntax for technical instructions.
back: If this fails too, obtain the network's root certificate as a `.pem` file and in the `env` block of your MCP configuration set the `SSL_CERT_FILE` value to this file's path.
sure: certain

### 20
line: 236
kind: meaning
old: en fazla 6 saatte bir
new: 6 saatte en fazla bir kez
why: "en fazla 6 saatte bir" easily reads in Turkish as "at most every 6 hours apart" (a shorter, more frequent interval), instead of English "at most every 6 hours" (at most once per 6 hours).
back: uv asks PyPI for package versions when your app starts reel-lens with `uvx`; for the Claude Desktop extension's yt-dlp update check, it asks at most once in 6 hours (one hour after a failed check).
sure: certain

### overall
The Turkish translation is mostly idiomatic, readable, and consistent in terminology for non-developer readers. Its weakest spots are the Quick start and Troubleshooting sections, where three sentences on line 82 drop Node.js 22+ in favor of Deno alone, three isolated lines abruptly switch from informal `sen` to formal `siz`, and a few phrasing slips (`Desktop'ı`, `en fazla 6 saatte bir`, and inverted word order on line 214) stand out.
