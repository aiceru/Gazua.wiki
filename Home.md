# Dev. Process
- VCS: Git and Github hosting
- Kanban based with Github project
- issue 계층구조
  - Milestone (진행 단계 구분)
  - issue (실제 task 등록)
- Branching:
  - master (release 브랜치 역할을 겸함)
  - hotfix (당장은 쓸일이 없다.. 추후 유지보수시 필요)
  - develop (main 브랜치가 됨)
  - feature branch
    - 모든 feature 는 issue 로 등록하여 개발
    - {developer}/issue# 형식의 naming (개발자는 나 혼자지만, 1인 프로젝트라도 이런 naming rule 을 정해 두고 익숙해지는 편이 좋음)
    - 반드시 pull request - review - merge commit 을 거쳐 main branch 에 통합시킨다. (history 유지 + 위와 같은 이유)

# Programming Language
- Golang (개인적 선호, 애초에 go backend 해볼려고 시작한거임...)

# Authentication
- HTTP's Authorization header with JWT

# Infrastructure (Cloud service)
- GCP (개인적 선호, 1인/학습용 개발 규모에서는 AWS 나 GCP 나 별 차이 없음)

# Database
- MySQL (어차피 현업으로 해본 적이 거의 없어서 뭘 해도 바닥부터 공부해야 함. NoSQL 은 용도에 비해 learning burden (용어가 맞나;;) 이 너무 커질 것 같아 나중에 필요할 일이 있거나 한가해질 때 해보기로..)