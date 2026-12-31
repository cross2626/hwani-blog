# 화니배꾸마당 아카이브 (웹 공개판)

박영환님의 네이버 블로그 **화니배꾸마당**(https://m.blog.naver.com/byh0990)의 산행·여행 기록 625편(2015년 6월~2026년 12월 31일 수집 기준)과 대표 명소 33곳의 위치 지도를 모아 둔 아카이브입니다.

- 공개 주소: https://cross2626.github.io/hwani-blog/
- 구성 파일: `index.html` (단일 파일, 외부 스크립트·폰트 없음)

## 무엇을 담았나

- 글마다 제목·작성일·지역·유형·계절·미리보기 요약과 **원문 보기** 링크
- 길 안내용 **네이버지도 · 카카오맵 · 구글지도** 검색 링크
- 대표 명소 33곳의 위치 지도(Google Maps 임베드)와 관련 글 모아 보기
- 브라우저에서 검색·필터(유형/지역/연도)·정렬, **찜/가봤어요** 표시(이 브라우저의 `localStorage`에만 저장)

## 저작권과 출처

- 글과 사진의 저작권은 원작자 **화니배꾸마당(박영환님)**에게 있습니다.
- 이 아카이브는 글 본문과 사진을 옮기지 않고 제목·작성일·목록 미리보기 요약·원문 링크·지도 링크만 정리한 것입니다. 전문은 각 글의 **원문 보기**에서 봅니다.
- 모든 외부 링크는 새 탭(`target="_blank" rel="noopener"`)에서 열립니다.

## 기술 메모

- 원본은 피클(Pickle) 미니앱용 화면(`work/hwani-blog/index.html`)이며, 웹 공개용으로 아래를 바꾼 것이 이 파일입니다.
  - 명소 지도: 미니앱 전용 상대 경로 `embed/googlemap/위도,경도,줌` → 표준 웹용 `https://maps.google.com/maps?q=위도,경도&z=줌&output=embed&hl=ko`
  - 외부 링크에 `target="_blank" rel="noopener"` 추가
  - 미니앱 플랫폼 배경 이미지 → CSS 그라디언트로 대체
  - 검색엔진·SNS 공유용 `<meta name="description">`, Open Graph 태그 추가
- GitHub Pages(`main` 브랜치, 루트 디렉터리)로 무료 호스팅됩니다.

## 갱신 방법

새 글이 늘면 상위 폴더의 `fetch_list.py` → `build_data.py` → `build.py`를 돌린 뒤 `python3 make_site.py`로 `site/index.html`을 다시 만들고, `site/`의 두 파일을 `main` 브랜치에 올리면 됩니다.
