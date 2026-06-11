# 고은표 과학 허브 (Science Hub)

학생들이 주소 하나(`https://geungschool-hub.github.io/`)만 알면 고은표 선생님이 만든
과학 인터랙티브 학습 콘텐츠를 한곳에서 만날 수 있는 런처(대시보드) 사이트.

- 단일 `index.html` 파일로 완결 (빌드 단계 없음). GitHub Pages(조직 루트)로 배포.
- **콘텐츠 추가/수정**: `index.html` 안 `<script>`의 **`CONTENTS` 배열**에 카드 한 칸만 추가하면 됩니다.
  - `status: 'live'`(공개, `url` 필요) 또는 `'soon'`(준비 중, `url` 없이 가능)
  - `subject`(과목)는 자동으로 상단 필터 칩이 생성됩니다. 색상은 `SUBJECT_COLORS`에서 지정.
- 수정 후 `git add → commit → push` 하면 자동 반영됩니다.
