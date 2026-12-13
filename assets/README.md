## 14주차 사용성 개선

### QA-01 · 새로고침 복구

2단계에서 3단계에서 다시 새로고침했습니다.
[해당 단계에서 입력한 값과 선택, 현재 단계 요약이 모두 들어왔습니다.]

### QA-02 · 처음부터 입력한 뒤 초점

'처음부터 입력하기'를 눌렀습니다.
[제목 칸에 바로 커서가 들어 왔습니다.]

### QA-03 · 저장한 계획 찾기

'내 계획'목록 위에 '취소됨'을 누르고 새 계획을 저장했습니다.  
['내 계획 보기'를 눌렀을 때 선택된 보기와 방금 저장한 카드가 보였습니다.]

- 수정한 파일 : scripts.js
- 기말까지 더 수정 및 개선할 부분
- github 주소
- 배포 주소

1. 발견한 주요 문제점 및 개선 내역
① JavaScript 치명적 버그 수정 (script_b.js)
계획 취소/되돌리기 버튼 먹통 오류 (오타): 카드 목록에서 '계획 취소하기' 또는 '취소 되돌리기' 버튼을 클릭했을 때 button.dataset.action !== "tiggle"로 오타가 나 있어 조건문이 항상 종료되어 기능이 전혀 작동하지 않았습니다. ("tiggle" → "toggle"로 수정)

ESC 키로 모바일 메뉴 닫기 오류: event.key !== "escape"로 소문자 비교를 하고 있어 키보드의 Esc 키를 눌러도 메뉴가 닫히지 않았습니다. ("Escape"로 수정)

포커스 이동 및 오탈자 수정: 취소 상태 변경 후 포커스 복귀 로직(nextButton || selecterFilter?.focus())이 동작하도록 수정하고, 저장 중 안내 문구의 오타(임력한 → 입력한)를 바로잡았습니다.
 575  const selecterFilter = document.querySelector(`.filter-button[aria-pressed="true"]`);
 576  (nextButton || selecterFilter)?.focus();



② HTML 마크업 및 중복 요소 정리 (index_b.html)
임시보관 영역 불필요한 따옴표 제거: .draft-notice 닫는 태그(</div>") 뒤에 오타로 들어간 큰따옴표(")가 화면에 그대로 노출되던 문제를 제거했습니다.

3단계(내용 확인) 중복 저장 버튼 제거: id="save-plan"을 가진 '계획 저장하기' 버튼이 type="button"과 type="submit"으로 두 개 중복 생성되어 있었습니다. 동작하지 않는 type="button" 요소를 제거하고 type="submit" 버튼 하나만 남겨 정상 제출되도록 수정했습니다. (속성 오타 aaria-hidden도 aria-hidden으로 수정)

③ CSS 레이아웃 및 가독성 개선 (style_b.css)
좁은 화면(601px~900px) 헤더 배치 및 다크모드 버튼 여백: 태블릿 크기 화면에서 모바일 메뉴(menu-toggle)와 theme-button이 붙어 보이거나 메뉴가 열릴 때 간격이 어색한 부분을 정돈하고, 901px 이상 데스크톱 사이드바에서 다크 모드 버튼이 하단에 자연스럽게 자리 잡도록 margin-top: auto를 적용했습니다.

601px~900px 태블릿 구간 헤더 간격(gap: 10px 12px; padding-block: 12px;) 및 메뉴 버튼 정렬 보완

선택된 라디오 카드 가시성 강화: 훈련 조건(3분/5분/10분) 선택 시 테두리만 바뀌어 어떤 항목이 선택되었는지 한눈에 들어오지 않던 문제를 해결하기 위해, 선택된 카드의 배경색을 var(--surface-soft)로 강조했습니다.

CSS 속성 오타 수정: .button-primary:disabled의 outline: 3px solide var(--perwinkle); 오타를 solid 및 var(--periwinkle)로 수정했습니다.