Read to line 270

### 1
line: 29
kind: language
old: 모든 오류 메시지를 원문 그대로
new: 원문 그대로의 모든 오류 메시지
why: The old text leaves the object particle "를" dangling without a verb and groups both reproduction steps and error messages under "원문 그대로" ("word for word"), whereas only the error messages are verbatim.
back: Turn a screen recording into a bug report: reproduction steps with timestamps and every error message verbatim.
sure: likely

### 2
line: 80
kind: meaning
old: Deno를
new: 이를
why: The old text says yt-dlp uses "Deno" specifically to solve YouTube's JavaScript challenges, narrowing English "it" and contradicting the preceding sentence that Node.js 22 or newer is also supported.
back: yt-dlp uses it when solving YouTube's JavaScript challenges.
sure: certain

### 3
line: 88
kind: meaning
old: 최대 6시간마다
new: 6시간에 최대 한 번
why: "최대 6시간마다" means at intervals of at most 6 hours (every 6 hours or more often), reversing English "at most every 6 hours" (no more than once per 6 hours; compare "하루에 최대 한 번" on line 240).
back: At most once in 6 hours (1 hour later if a check fails), it checks in the background whether PyPI has a new yt-dlp released more than a day ago, and switches to that version the next time Claude Desktop starts.
sure: certain

### 4
line: 141
kind: language
old: 정확한 순간의 정지 이미지로 무언가를
new: 지정한 시점의 정지 이미지로 세부 내용을
why: "정확한 순간의" ("of an exact moment") and "무언가를" ("something") are a stiff literal rendering of English that native Korean readers do not naturally use in tool descriptions.
back: Look closely at details with still images at specified timestamps.
sure: likely

### 5
line: 143
kind: term
old: 질문
new: 프롬프트
why: "질문 예시:" means "question examples", whereas English says "Ideas for prompts:", the rest of the file consistently uses "프롬프트" (including "프롬프트 예시" on line 32), and most items below are commands rather than questions.
back: Prompt examples:
sure: certain

### 6
line: 208
kind: language
old: "rate-limit"가
new: "rate-limit"이
why: In Korean pronunciation ("리밋"), "rate-limit" ends with a final consonant (batchim), so grammar requires the subject particle "이" rather than "가".
back: When "login required" or "rate-limit" appears (Instagram, X, Reddit, etc.)
sure: certain

### 7
line: 218
kind: language
old: HTTPS를
new: HTTPS에
why: In Korean, the verb "서명하다" ("to sign") takes the particle "에", not the object particle "를"; "HTTPS를 다시 서명하고" is an ungrammatical calque of English transitive "re-signs HTTPS".
back: A proxy, VPN, antivirus program, or company network is re-signing HTTPS with its own certificate.
sure: certain

### 8
line: 240
kind: meaning
old: 최대 6시간마다
new: 6시간에 최대 한 번
why: As on line 88, "최대 6시간마다" means at intervals of 6 hours or less instead of at most once every 6 hours, clashing directly with "하루에 최대 한 번" later in the same bullet.
back: uv asks PyPI for package versions when an app starts reel-lens with uvx, and when the Claude Desktop extension checks for yt-dlp updates (at most once in 6 hours, or 1 hour later if a check fails).
sure: certain

### 9
line: 243
kind: meaning
old: 보관 기간(`REEL_LENS_KEEP_HOURS`, 기본값 24시간)이 지난 동영상을
new: 다운로드한 동영상 중 보관 기간(`REEL_LENS_KEEP_HOURS`, 기본값 24시간)이 지난 것을
why: The old text omits "downloaded", stating that reel-lens tries to delete videos older than the retention period in general, which can mislead readers into worrying about their own local videos.
back: At server startup and before downloading, reel-lens tries to delete those among downloaded videos that are past the retention period (REEL_LENS_KEEP_HOURS, default 24 hours).
sure: certain

### 10
line: 244
kind: language
old: 256개로, 각각 시각과 함께 옵니다
new: 256장(각각 시각 표시)으로 전달됩니다
why: Saying a video "comes as up to 256 small images, each with a time" ("이미지로 ... 옵니다") is a literal English calque with an awkward comma break, and switches the image counter from "장" in the previous sentence to "개".
back: A video of 10 minutes or more is instead delivered as up to 256 small images covering the whole video (each showing its timestamp).
sure: likely

### overall
The Korean translation reads smoothly overall, maintains a clear distinction between "전사" (process) and "전사문" (transcript), and keeps the diagram aligned and natural. The weakest part is the setup and privacy prose, where a few key conditions were narrowed, reversed, or omitted ("Deno를", "최대 6시간마다", and the missing "downloaded" qualifier) alongside two Korean particle errors in Troubleshooting.
