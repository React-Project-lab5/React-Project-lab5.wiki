## GIT 브랜치 전략
브랜치 전략이란 여러 개발자가 하나의 저장소를 사용하는 환경에서 저장소를 효과적으로 활용하기 위한 work-flow다. 
브랜치의 생성, 삭제, 병합 등 git의 유연한 구조를 활용해서, 각 개발자들의 혼란을 최대한 줄이며 다양한 방식으로 소스를 관리하는 역할을 한다.

즉, 브랜치 생성에 규칙을 만들어서 협업을 유연하게 하는 방법론을 말한다.

## GIT-FLOW 전략

![스크린샷 2023-03-10 오후 6 55 17](https://user-images.githubusercontent.com/104710243/224285234-fb48f915-1c5f-4b50-bb31-f248316757cb.png)

- **main** : 서비스 가능한 상태의 소스코드 (배포)
- **develop** : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 합(Merge)칩니다.
- **feature/** : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 합칩니다.
- **release/** : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기위한 브랜치 입니다.
- **hotfix/** : main 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치 입니다.

```
 ex)
 git flow feature start feature_branch

 git checkout develop
 git merge feature_branch

 git flow feature finish feature_branch
```


> **main** 과 **develop** 브랜치가 중요한 매인 브랜치이고 나머지는 필요에 의해서 운영하는 브랜치.
