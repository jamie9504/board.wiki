# Branch WorkFlow

## 간단한 워크플로우 사용
- 항상 유지되는 메인 브랜치들(master, develop)
- 일정 기간동안만 유지되는 보조 브랜치(feature)
- 총 3개의 브랜치를 사용

## 종류

### Master Branch
- 제품으로 출시될 수 있는 브랜치
- 배포(Release) 이력을 관리하기 위해 사용
- 배포 가능한 상태만 관리

### Develop Branch
- 다음 출시 버전을 개발하는 브랜치
- 기능 개발을 위한 브랜치들을 병합하기 위해 사용
- develop 브랜치를 master 브랜치에 병합하는 경우
  - 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태
- 평소에 해당 브랜치 기반으로 개발 진행

### Feature branch
- 기능을 개발하는 브랜치
- 새로운 기능 개발 및 버그 수정이 필요할 때마다 'develop' 브랜치로부터 분기
- 기본적으로 해당 브랜치에서의 작업은 공유할 필요가 없으므로, 로컬 저장소에서 관리
- 개발 완료시 develop 브랜치로 병합(merge)하여 다른 사람들과 공유
- Flow
    1. 'develop' 브랜치에서 새로운 기능에 대한 feature 브랜치 분기
    2. 새로운 기능에 대한 작업 수행
    3. 작업이 끝나면 'develop' 브랜치로 PR
    4. Merge 후 더 이상 필요하지 않은 feature 브랜치 삭제
- 브랜치명 정하기
    - "feature/기능요약" 형식을 추천 (ex) feature/login
- feature 브랜치 생성 및 종료 과정
    ``` bash
    # feature 브랜치(feature/login)를 'develop' 브랜치에서 분기
    $ git checkout -b feature/login develop
    
    # ~ 새로운 기능에 대한 작업 수행 ~ #

    # 'feature/[기능]' 브랜치를 원격 중앙 저장소에 올림
    $ git push origin feature/[기능]

    # ~ PR 올리기 ~ #

    # -d 옵션 : feature/login에 해당하는 브랜치 삭제
    $ git branch -d feature/login
    ```