# MiMi US Sticker Hub · 미미 미국 횡단 스티커 허브

샴고양이 미미의 **미국 대륙횡단 스티커 시리즈**(2안 · 풀확장 시리즈형) 작업판입니다.
GitHub Pages에서 바로 열립니다 → **https://aloha-aha.github.io/mimi-us-sticker-hub/**

## 화면

1. **로드맵 & 마켓 규격** — 1단계 무료(WhatsApp 10장 · GIPHY 5개+) → 2단계 유료(Etsy 29장 $5.99 · 42장 $8.99, Gumroad) → 3단계 확장(iMessage 30장 $0.99 · LINE 미국판 32장 190엔). 단계별 체크리스트와 진행률, 채널별 규격·수수료 표.
2. **미국 횡단 1탄(북부 13장)** — 샌프란시스코에서 버팔로까지 12개 주 13장. 주별 미미 컨셉·관광지/특산품·영어 공유 문구(책 링크 포함)와 제작 상태(미제작/시안/완료). 완성된 캘리포니아·콜로라도 시안 미리보기.
3. **미국 횡단 2탄(남부 11주 13장) & GIF 5종** — 텍사스에서 시작하는 남부 루트 초안과, 제작 완료된 미국향 GIF 5종 갤러리(원본 다운로드 포함).
4. **리서치 & 알로하 보고** — 빠른 리서치 드롭다운(ChatGPT·Gemini·Claude·GIPHY·Etsy·Google US), 메모, JSON 백업/복원, `.txt` 내보내기, `📤 알로하~♡` 보고 패킷 복사.

## 저장

체크·상태·메모·책 링크는 브라우저 `localStorage`(`mimi-us-sticker-hub-v1`)에만 저장됩니다. 서버로 보내는 것은 없습니다.
기기를 바꾸면 4번 탭의 **JSON 백업 → 복원**을 쓰세요.

## 파일

- `index.html` — 앱 본체(단일 파일, 외부 CDN 없음)
- `manifest.json` · `sw.js` — PWA 설치·오프라인 (캐시 `mimi-us-sticker-hub-v2`)
- `icon-book-192.png` · `icon-book-512.png` · `icon-book-maskable-192/512.png` · `apple-touch-icon-v2.png` — KDP 1권 표지 `Graceful days with MiMi`(JiSan) 기반 앱 아이콘. `any`(정사각)와 `maskable`(가장자리 여백) 분리
- `assets/img/book_cover_v2.jpg` — 1권 표지 썸네일(상단 헤더용, 480×768)
- `assets/img/` — 캘리포니아·콜로라도 시안(WebP), 오리지널 16종 시트
- `assets/gifs/originals/` — GIF 5종 원본(480×480, 각 1.8~2.9MB)
- `assets/gifs/prev_*.webp` — 갤러리용 움직이는 WebP 미리보기(각 100~240KB)

## 시리즈 원칙

오리지널 16종 위에 주별 13장을 얹어 **29장($5.99)**, 소품 13장을 더해 **42장($8.99)**. 2탄도 같은 사다리를 씁니다.
채널이 WhatsApp → Etsy → iMessage로 옮겨 가도 16·29·42라는 숫자는 바뀌지 않습니다.

---
기획·제작: 지산(JiSan) · for 아나하타님 & 알로하~♡
