# FITCODEX 1.0.3 (핏코덱스) — 웹(PWA)

구 **SETARC**가 **핏코덱스(FITCODEX) 1.0**으로 리뉴얼된 공식 웹 앱입니다.

- 웹 앱: https://bluerak2.github.io/fitcodex/
- 개인정보처리방침: https://bluerak2.github.io/fitcodex/privacy.html
- 이용약관: https://bluerak2.github.io/fitcodex/terms.html
- 안드로이드 APK(구 setarc-app): https://github.com/bluerak2/setarc-app/releases (같은 앱 ID `app.setarc.workout`로 덮어쓰기 업데이트)

## 데이터 이어 쓰기
- 기존 주소 `https://bluerak2.github.io/setarc-web/` 와 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 기존 주소에 남겨 둔 안내 페이지에서 백업 JSON을 내려받을 수도 있습니다.

## FITCODEX 1.0.3 특징
- `한 줄 식단`에 **내 식단** 추가: 오전(운동 전 · 4가지 조합 회전: 프로틴+바나나 / 그릭요거트+바나나 / 프로틴+그릭요거트 / 그릭요거트+견과+바나나) · 운동 후 28g(프로틴+크레아틴+하루견과) · 점심 39g(밥+닭가슴살 150g) 고정 + 간식(선택 회전: 커클랜드 프로틴바·삶은계란 2개·그릭요거트·하루견과) + 저녁은 하루 목표에서 고정 합계를 뺀 나머지를 집밥·알리오올리오·호주산 양념소불고기 200g+밥·참치캔+밥·달걀+그릭요거트에 달걀·참치캔·그릭요거트로 자동 매칭 (목표 단백질이 바뀌면 즉시 재계산)
- 오늘 탭 요약 바: `오전 25 · 후 28 · 점심 39 · 저녁 48` 컴팩트 표기(393·320px 한 줄)
- 2끼/3끼/4끼 프리셋 유지 · 단백질 빠른 추가에 커클랜드 프로틴바(21g)·호주산 양념소불고기 200g(30g) 추가(14종)
- 2×2 홈 위젯 다듬기: 안쪽 여백 18dp/16dp · 세로 중앙 정렬 · 제목 25sp · 본문 15sp · 22dp 라운드 · 은은한 테두리
- 241종 운동 일러스트(2프레임 WebP)+96px 썸네일 자극부위 `레드 #EF4444 계열`(배경 다크 차콜 #14161A 유지 · 1.0.2)
- 4탭: 오늘 / 운동 / 기록 / 프로필
- 2×2 홈 위젯(안드로이드): 작은 라벨 + 큰 제목 + 세로 포인트 막대 3줄, 기본 블루·6색 테마 연동
- 다크 차콜 기본 + 포인트 컬러 6종(블루 기본·에메랄드·오렌지·핑크·레드·옐로) · 라이트 모드 · WCAG AA 대비
- 운동 탭 초기 화면에서 바로 자유 운동(웨이트 자유 운동 / 유산소만 하기)

## 구성
- `index.html` — FITCODEX 1.0.3 (단일 파일 PWA)
- `manifest.json` — name/short_name 핏코덱스, version 1.0.3
- `sw.js` — 캐시 `fitcodex-v1.0.3`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
