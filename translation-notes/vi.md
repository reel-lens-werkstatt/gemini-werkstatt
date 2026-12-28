Read to line 268

### 1
line: 1
kind: meaning
old: tệp trên máy tính của bạn, hoàn toàn miễn phí
new: tệp cục bộ, miễn phí và ngay trên máy tính của bạn
why: Putting "trên máy tính của bạn" only after "tệp" turns "local files, free and on your PC" into just "files on your computer, completely free", dropping the point that watching online videos also runs on your PC.
back: Let Claude watch any video from TikTok, Instagram, YouTube, X or local files, free and right on your computer.
sure: likely

### 2
line: 32
kind: term
old: câu lệnh mẫu
new: mẫu yêu cầu
why: The rest of the file calls terminal commands "lệnh" and AI prompts "mẫu yêu cầu" / "yêu cầu mẫu" (lines 145, 156 and 254), so "câu lệnh mẫu" is inconsistent and overlaps with shell commands.
back: Sample prompts that can be copied to analyze videos (English)
sure: likely

### 3
line: 82
kind: meaning
old: dùng Deno
new: dùng một trong hai công cụ này
why: "dùng Deno" says yt-dlp uses Deno, omitting Node.js 22+ which was just offered as an alternative in the first sentence (English says "uses it").
back: yt-dlp uses either of these two tools to solve YouTube's JavaScript challenges.
sure: certain

### 4
line: 82
kind: meaning
old: thiếu Deno
new: thiếu cả hai
why: "Nếu thiếu Deno" says that without Deno you get fewer YouTube video formats, which misleads users who already installed Node.js 22+ into thinking they still need Deno.
back: If missing both, YouTube still works but has fewer video formats.
sure: certain

### 5
line: 82
kind: meaning
old: không cần Deno
new: không cần hai công cụ này
why: "Các trang khác không cần Deno" mentions only Deno instead of both Deno and Node.js 22+ (English says "Other sites don't need it").
back: Other sites do not need these two tools.
sure: certain

### 6
line: 90
kind: language
old: dưới dạng tiện ích mở rộng
new: với tiện ích mở rộng
why: "Claude Desktop dưới dạng tiện ích mở rộng" literally reads as "Claude Desktop in the form of an extension", rather than using reel-lens as an extension in Claude Desktop (compare line 92: "Claude Desktop với tệp cấu hình").
back: Claude Desktop with the extension — Install uv first (see above) because Claude Desktop uses uv to launch reel-lens.
sure: certain

### 7
line: 90
kind: meaning
old: 6 giờ một lần
new: một lần mỗi 6 giờ
why: Placing "tối đa" ("at most") before "6 giờ một lần" reads as an interval of at most 6 hours (checking at least once every 6 hours), reversing the English meaning "at most once every 6 hours".
back: The extension keeps yt-dlp always fresh by itself: at most once every 6 hours (one hour after a failed check), it asks PyPI in the background whether there is a newer yt-dlp version released at least one day ago, and switches to that version on the next Claude Desktop start.
sure: certain

### 8
line: 172
kind: term
old: phương ngữ
new: tiếng địa phương
why: Line 220 uses "tiếng địa phương" twice for "dialect" while line 172 uses the more academic "phương ngữ" for the same concept in one file.
back: Try medium with dialects, fast speech or noisy audio.
sure: likely

### 9
line: 188
kind: meaning
old: Thời hạn lưu tệp tính bằng giờ
new: Ngưỡng thời gian tính bằng giờ để dọn các video đã tải về
why: "Thời hạn lưu tệp" ("file storage duration") omits both "download" and "cleanup" from "Age threshold in hours for download cleanup", suggesting all cached files (including transcripts and Whisper models) expire after 24 hours.
back: Time threshold in hours for cleaning up downloaded videos. The server checks at startup and before each download (0 to keep)
sure: certain

### 10
line: 210
kind: language
old: onnxruntime, thứ cần cho bản chép lời,
new: onnxruntime (thư viện cần cho việc chép lời)
why: "onnxruntime, thứ cần cho bản chép lời," is a stiff literal calque of English ", which the transcripts need," that breaks Vietnamese sentence flow and uses casual "thứ" ("thing") for a software package.
back: uv picked a Python version that is too new (for example 3.15), and onnxruntime (the library needed for transcription) does not yet have a package for that version.
sure: likely

### 11
line: 214
kind: language
old: kiểm tra chứng chỉ thêm với
new: cũng kiểm tra chứng chỉ đối chiếu với
why: "kiểm tra chứng chỉ thêm với" is unnatural word order translated literally from "also checks the certificate against" and makes a native reader stumble.
back: Then reel-lens also checks the certificate against the certificates that your computer trusts; it never turns off checking.
sure: certain

### 12
line: 220
kind: meaning
old: tùy video, bước kiểm tra có thể hết thời gian từ khoảng 5 phút
new: bước kiểm tra có thể hết thời gian với video dài từ khoảng 5 phút trở lên, tùy từng video
why: Without saying "video dài" ("videos long"), "hết thời gian từ khoảng 5 phút" reads as the check timing out after running for 5 minutes rather than for videos of about 5 minutes or longer.
back: On a 4-core CPU, the check can run out of time for videos from about 5 minutes long and up, depending on the video; then the report tells how many places were not checked.
sure: certain

### 13
line: 236
kind: meaning
old: 6 giờ một lần
new: một lần mỗi 6 giờ
why: Same reversal as line 90: "tối đa 6 giờ một lần" reads as "at intervals of at most 6 hours" instead of "no more often than once every 6 hours".
back: uv asks PyPI about package versions when your app starts reel-lens with uvx, and for checking yt-dlp updates of the Claude Desktop extension it asks at most once every 6 hours (one hour after a failed check).
sure: certain

### 14
line: 241
kind: term
old: tường phí
new: tường thu phí
why: Bare "tường phí" is an awkward literal calque of "paywall" that can confuse non-developer readers; standard Vietnamese usage is "tường thu phí".
back: The tool never bypasses login requirements or paywalls.
sure: likely

### overall
The Vietnamese translation reads smoothly and naturally overall, with accurate numbers, clear instructions, and good software terminology in most sections. Its weakest spots are a few high-impact meaning errors in Quick start, Configuration, and Troubleshooting, especially repeating "Deno" after adding Node.js 22+, reversing "at most every 6 hours", and turning the 5-minute video length into a timeout.
