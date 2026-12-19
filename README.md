# FITCODEX 1.0.2 (핏코덱스) — 웹(PWA)

구 **SETARC**가 **핏코덱스(FITCODEX) 1.0**으로 리뉴얼된 공식 웹 앱입니다.

- 웹 앱: https://bluerak2.github.io/fitcodex/
- 개인정보처리방침: https://bluerak2.github.io/fitcodex/privacy.html
- 이용약관: https://bluerak2.github.io/fitcodex/terms.html
- 안드로이드 APK(구 setarc-app): https://github.com/bluerak2/setarc-app/releases (같은 앱 ID `app.setarc.workout`로 덮어쓰기 업데이트)

## 데이터 이어 쓰기
- 기존 주소 `https://bluerak2.github.io/setarc-web/` 와 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 기존 주소에 남겨 둔 안내 페이지에서 백업 JSON을 내려받을 수도 있습니다.

## FITCODEX 1.0.2 특징
- 241종 운동 일러스트(2프레임 WebP)+96px 썸네일 자극부위를 `레드 #EF4444 계열`로 전환(배경은 다크 차콜 #14161A 유지 · 2026-12-19, 1.0.2)
- 4탭: 오늘 / 운동 / 기록 / 프로필
- 2×2 홈 위젯(안드로이드): 작은 라벨 + 큰 제목 + 세로 포인트 막대 3줄, 기본 블루·6색 테마 연동
- 다크 차콜 기본 + 포인트 컬러 6종(블루 기본·에메랄드·오렌지·핑크·레드·옐로) · 라이트 모드 · WCAG AA 대비
- 운동 탭 초기 화면에서 바로 자유 운동(웨이트 자유 운동 / 유산소만 하기)

## 구성
- `index.html` — FITCODEX 1.0.2 (단일 파일 PWA)
- `manifest.json` — name/short_name 핏코덱스, version 1.0.2
- `sw.js` — 캐시 `fitcodex-v1.0.2`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
