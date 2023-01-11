### 🤙 Git-Flow 적용

main - dev - feature ...
- main 브랜치는 한 스프린트가 끝난 후에만 merge한다.
- 기본적으로 dev 브랜치를 default 브랜치로 취급한다.
- 별도의 release 브랜치는 사용하지 않는다.


### 🤙 branch 종류와 설명
- main : 제품으로 출시될 수 있는 브랜치, 배포 Release(Prod) 버전의 소스가 들어있는 branch
기본적으로 github 저장소를 생성하면 있는 branch이다. 배포이력을 관리하기 위한 용도로 사용한다.
- dev : 다음 출시 버전을 개발하는 브랜치, 개발버전의 소스가 들어있는 branch
일반적으로 Master branch에 병합하기 전 최종 개발버전의 소스가 들어있다. 다음 Release될 버전의 소스라고 생각하면 된다.
- feature : 기능을 개발하는 브랜치
개발자들이 기능개발을 위하여 생성/이용 하는 branch이다. 개발이 완료되면 develop와 병합하여 다른 사람들과 공유한다.
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치, Master branch의 오류사항을 수정하는 branch
Feature > Develop > Master의 병합순이 아니라 Master에서 급하게 수정해야하는 경우에 사용한다. Master에서 직접 branch를 분기하여 생성하며 수정 후 Develop가 아닌 Master에 병합하여 배포한다.


### 🤙 branch naming rule
이슈 추적을 사용한다면 이와 같은 형식을 따른다.

feature/{issue-number}-{feature-name}

ex) feature/1-init-project, feature/2-build-gradle-script-write

모든 브랜치 네임은 영어 소문자로 작성한다.
브랜치의 이름에 띄어쓰기가 필요한 경우에는 -(하이픈)을 사용하여 구분한다.
단어 축약을 지양한다.


### 🤙 reference
https://github.com/DeveloperAcademy-POSTECH/MacC-GetARock/wiki/1%EF%B8%8F%E2%83%A3%C2%A0Git-branch-%EC%A0%84%EB%9E%B5

https://techblog.woowahan.com/2553

https://iamcho2.github.io/2021/03/22/branch-rule-git-flow