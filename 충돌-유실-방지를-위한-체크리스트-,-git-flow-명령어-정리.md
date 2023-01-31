## ✅ At first,
- vs 코드를 켜고,
- 프로젝 폴더에 들어오면,
- 자고 일어난 동안 merge 가 일어났을 수도 있으니, 
- develop 브랜치로 되어 있는 상태에서, 

`git pull upstream develop`

작업을 시작하기 전에, pull을 하는 습관을 가져보시는 게 어떨까요!(물론 저도 아직 안익숙합니다)

## ✅ When PR,
가장 최근 내 로컬 스토리지의 pull 시점 ~ 현재 사이에 merge가 일어났다면 충돌이 날 수도 있으므로, merge 타이밍을 인지하고 있기.

## ✅ When leave,
vs 코드를 종료하기 전, 코드 유실 방지를 위해 내 깃헙 리모트 저장소에 push 하기.
- commit까지만 하면, 브랜치가 의도치 않게 삭제되거나 오류가 발생했을 때 코드가 유실 될 수 있음(실제로 가끔 일어나는 일)


## git flow
https://youtu.be/0MeVEaDz2vQ
야무쌤영상에 잘 나와있습니다. 그냥 이거 정리 해 봤습니다.

develop 브랜치에서, 

`git flow feature start something`

: something 브랜치가 생성됩니다.
 실제 코딩은 이곳에서 합니다. develop 브렌치에서 코드를 수정하는 것이 아닙니다. 다 만들 때까지 계속 somethig 브랜치에서 작업합니다.
저희의 경우 header, main, banner 이런 식으로 네이밍 하면 되겠죠?  feature 브랜치는 내 원격 레포지토리에만 존재하기 때문에 이름(네임 컨벤션)이 중요하지 않습니다.

기능을 다 만들면(navigation 다만듦!)

`git flow feature finish something`

하면 브랜치 삭제와 동시에 develop 브랜치에 자동 merge 됩니다. 신기.. start이후, finish이전에 develop 브랜치에서  pull 을 통한 코드 변경이 있었다면 또 충돌이 날 수도 있겠죠?(제가 쓴 말인데도 말이 어렵네요 ㅋㅋ)

## 💥 pull 충돌이 일어났을 때 강제로 덮어쓰기

⚠ 아래 명령어는 upstream에 있는 내용을 강제로 내 로컬에 '덮어쓰기' 하는 코드입니다. 원래 로컬에서 작업하던 내용이 날라가 버리는 코드이므로 주의해서 사용해 주세요
(이하 명령어를 통해 유실된 코드는 백업이 안되어 있었다면 복구가.. 어렵습니다)

```
git fetch upstream
git reset --hard upstream/develop
git pull upstream develop
```
