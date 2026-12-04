# 골핑 기말발표 HTML — 변경 요약

## 짧은 계획

인터뷰를 진행하지 않아 어색한 플레이스홀더/질문·안내 문구만 제거하고, 나머지 구조·DS·레이아웃은 유지.

## 이번 수정 (콘텐츠 정리)

1. **01 서비스 소개** — 하단 질문 박스 삭제  
2. **04 서베이·인터뷰 결과** — 인터뷰 박스(인용 플레이스홀더) 삭제  
3. **07 TO-BE 시연** — “스크린 기록 없어도 직접 선택” 문구, “다음 3장…나란히 비교” 안내 삭제 (Live demo 링크는 유지)  
4. **08** — 근거 영역의 인터뷰 플레이스홀더 문구 삭제 (가설 H1 근거는 유지)  
5. **09** — “인터뷰 인용문” 문구 삭제 (서베이 근거는 유지)


## 추가 정리 (인터뷰 잔여 문구)
- **04** 태그: `서베이 · 인터뷰 결과` → `서베이 결과`
- **05** 인사이트 표 1행: 인터뷰 인용 플레이스홀더 삭제 → AS-IS/서베이 기반 관찰 문장으로 교체
- 온슬라이드 `인터뷰` 라벨/인용 잔여분 재검수·제거

## 유지
- Golfzon DS, full-bleed 반응형, PPT 애니, 용어 비주얼, 미디어/수직정렬, 11번 성과 카드, Q1/Q2·잔여 과제 없음

## 산출물
- `/cursor/stores/self/docs/golping-final-presentation.html`
- `/cursor/stores/self/docs/golping-presentation-changelog.md`

## PDF export
- `/cursor/stores/self/docs/golping-final-presentation.pdf`
- Method: Chrome headless (Playwright) screenshot each `.slide` at 1920×1080 landscape → `img2pdf` merge
- Pages: 11 (one slide per page)
