## 📌 Git Flow branch 전략

- **main** : 서비스 가능한 상태의 소스코드 (배포)
- **develop** : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 합(Merge)칩니다.
- **feature/** : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 합칩니다.
```
 ex)
 git flow feature start login 
 git flow feature start regist
```
- **release/** : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기위한 브랜치 입니다.
- **hotfix/** : main 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치 입니다.

> **main** 과 **develop** 브랜치가 중요한 매인 브랜치이고 나머지는 필요에 의해서 운영하는 브랜치.
