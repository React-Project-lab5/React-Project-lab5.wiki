### 13일 09:00까지 할 일

- [ ]  맡은 부분 다 해서 팀 repo develop 브랜치에 PR 올려두기(승인 NO)
- 자료조사 하기(설명할 수 있을 정도로)

김대웅

- [ ]  Firebase 이미지 데이터 주고받는 부분(storage이용)
- [ ]  Firebase CRUD 방법, 구성

김서현

- [ ]  Firebase DB 모델링
- [ ]  Firebase CRUD 방법, 구성

변혜빈

- [ ]  Firebase 채팅 방법, 구성

빈운기

- [ ]  네이버 API 맵 지도 어떻게 이용하는지 방법, 구성

원다함

- [ ]  Firebase 로그인/회원가입 기능 구현 방법, 구성

지도API는 네이버를 사용한다고 함 → 그때가서 찾아보고 생각하지 말고, 지금 먼저 찾아봐라

컴포넌트 쪼개서 하지 말고 전체 페이지에서 공통적인 것을 먼저 뽑아라

각자 한 페이지씩 담당해서 컴포넌트 나눠지는 것 표시하고 다같이 보면서 공통적인 것을 정리하기 → 공통적인 것 먼저 제작

파베도 미리 해놓는게 어떨지

DB 모델링을 처음부터 제대로 해야 함 아니면 후에 복잡해질 수도 있음
→ collection, documentation, field
→ 1depth or 2depth

```json
ex) .json
{}
[{}, {}]
```

배경 명도 대비 확인 필수 → 명도대비는 최소 4.5대 1을 준수해야 합니다. (24px, 18px Bold인 경우, 최소 3대 1까지 허용 → [[참고](https://www.w3.org/TR/WCAG22/#contrast-minimum)](https://www.w3.org/TR/WCAG22/#contrast-minimum))

- 지난 프로젝트 준수사항
    
    [https://husky-gruyere-8f2.notion.site/Vanilla-20cc10d7ee844479b56b69290fab02f5](https://www.notion.so/Vanilla-20cc10d7ee844479b56b69290fab02f5)
    
    프로젝트 요구사항을 분석해 구현하기 위한 가이드를 잘 참고해 진행해보세요.
    
    ### **웹 표준 마크업 & 스타일링**
    
    - 적절한 헤딩 사용 및 시맨틱 마크업에 신경써 주세요.
    예 - 버튼 기능을 하는 UI를 마크업 할 때 <div> 등 의미없는 요소를 사용하지 마세요. 
    다만 <div> 요소를 사용하지 말라는 의미가 아닙니다.
    - 유효성 검증을 통해 문법 오류가 발생하지 않도록 구현해야 합니다.
    - 페이지 단위로 구현해주세요. (컴포넌트 단위 구현은 React 프로젝트에서 진행됩니다)
    - 스타일 작성 시, [[Sass](https://sass-lang.com/)](https://sass-lang.com/) 등 프리프로세서 기술을 자유롭게 사용하셔도 좋습니다. (선택사항)
    - 네이밍 컨벤션은 [[BEM](https://getbem.com/)](https://getbem.com/) 방식을 사용해 주세요. (선택사항)
    
    ---
    
    ### 웹 접근성
    
    - 이미지의 경우, 대체 텍스트 제공이 필요합니다.
    - 마우스로 조작할 수 있는 기능은 키보드로도 접근 및 조작이 가능해야 합니다.
    - 폼 컨트롤은 식별 가능한 레이블이 필요합니다. 
    (시각적으로 표현되지 않더라도 스크린 리더가 읽을 수 있게 처리해야 합니다)
    - 명도대비는 최소 4.5대 1을 준수해야 합니다. (`24px`, `18px Bold`인 경우, 최소 3대 1까지 허용 → [[참고](https://www.w3.org/TR/WCAG22/#contrast-minimum)](https://www.w3.org/TR/WCAG22/#contrast-minimum))
    - 좀 더 상세한 웹접근성 가이드 라인 및 [[체크리스트](https://www.notion.so/32d50962016c4c90a04c8447298434fc)](https://www.notion.so/32d50962016c4c90a04c8447298434fc)는 사람인에서 공개한 정보를 참고해 주세요.
        
        [[소개 | 사람인 웹 접근성 교육](https://saramin.github.io/a11y)](https://saramin.github.io/a11y)
        
    

이미지 → firebase storage

chat → firebase