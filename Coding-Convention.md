## <React 코드컨벤션>

1. space 2칸 = 1탭 = tabsize
2. 작은따옴표 (’)로 사용 통일
3. Component 파일명 = 파스칼케이스(**PascalCase**)

    
    ```jsx
    Header.js
    Banner.js
    BlogList.js
    ```
    
4. Non-component 파일명, 속성명, 변수명, 컴포넌트 내 함수명 = 카멜케이스(**camelCase**)
5. 컴포넌트 **내** 함수는 모두 화살표 함수로 선언함. 
    
    ```jsx
    //Non-component 파일명
    fetchApi.js
    useMakeProducts.js
    utils.js
    
    //속성명
    className
    onClick
    
    //변수명
    let variableBoolean = true;
    
    //컴포넌트 내 함수 (카멜케이스, 화살표함수 사용)
    const handleDeleteFile = () => {
    }
    ```
    
6. 함수이름은 [동사+명사] 의 형태로 나타내기.
    
    ```jsx
    //예시
    
    hasNotLoginUserData()
    getUserData()
    setUserDate()
    hasNumber()
    isNumber()
    ```
    
7. test파일명은 대상 파일명과 동일하게 작성
8. CSS 파일명은 컴포넌트 이름과 동일하게 작성
9. 컴포넌트가 여러파일(css, test)을 필요한 경우, 하나의 폴더 안에 위치시키기.
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/306b571c-5475-4ac2-a6f3-957dac49b161/Untitled.png)
    
10. var은 사용 금지
11. inline CSS 사용 금지
12. js와 jsx 확장자 명확히 구분하기
13. 설명이 필요한 기능들에 주석 작성하고 기능구현 완료시 **“주석 삭제하기”**
    
    ```jsx
    **// 기본 주석** - 자유롭게 작성
    
    **// ?** 의견을 묻는 주석 예시입니다.
     → 의견을 구해야하거나, 피드백을 구하려할때 사용해주세요
    
    **// !** 주의해주세요
    → 신경쓸 부분이나 중요한 이야기가 있을 때 사용해주세요
    
    ** 모든 주석은 **기능 구현 중**일때에만 작성, 전달 => **기능 구현 완료시** **주석 무조건 삭제**
    ```
    
14. **함수**는 단일행동을 추상화 해야함 ⇒ **최대한 컴포넌트화 시키기**
(재사용성과 쉬운 테스트를 위해 함수를 쪼개자)
15. **Tab depth는 4로 제한** (이 이상으로 depth가 깊어지면 함수를 통해 나누기)
    
    ```jsx
    function func () {
      //tab1
      if() {
        //tab2
        array.reduce((pre, cur) => {
          //tab3
          if(cur == status) {
            //tab4
           }
         }
       }
     }
    ```
    
16. else if 는 최대한 줄이기
17. 4개 이상 연결된 삼항 연산자 사용은 지양하기
18. async, await를 기본적으로 사용.  프로미스를 사용해야한다면 주석에 남기기.
19. 함수 파라미터 개수는 3개까지로 제한
20. 함수 파라미터에 props인자로 받는 경우 → 객체를 구조분해 할당하여 작성하기
    
    ```jsx
     // 규칙 준수한 경우
     function Counter({ key, id, value }){
    }
    
     // 규칙 준수하지 않은 경우
     function Counter(props){
    }
     
    ```
    

## <TypeScript 코드컨벤션>

1. any는 사용 금지 → TS를 사용하는 의미를 잃음
2. unknown은 어쩔수 없는 상황 발생시 사용
3. 함수의 타입은 **type** alias 사용
    
    ```jsx
    type TCounterContext = {
      value: number;
    }
    
    const CounterContextProvider:FC<ICounterContext> = ({value, children}) => {
      const [number, setNumber] = useState(value);
    
      return (
        <CounterContext.Provider value={context}>
          {children}
        </CounterContext.Provider>
      )
    }
    ```
    
4. type의 이름은 T로 시작
interface의 이름은 I로 시작
    
    ```jsx
    type TButtonProps = {
      onClick: MouseEventHandler<HTMLButtonElement>
    }
    
    interface ICounterProps = {
    	value: string;
    }
    ```