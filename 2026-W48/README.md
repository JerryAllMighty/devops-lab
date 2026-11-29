# 의도 
- 2026 48주차 프로젝트 진행
- 다음주부터 예정인 docker compose로 띄운 vm 기반 서비스를 aks 로 이관하는 작업을 대비해 미리 분리 포인트(관리자, 사용자) 등을 예습
- 미리 만들어보는 과정에서 문제가 되었던 공유 볼륨 권한 등을 재현하며 이해도 향상
# 목표와 완료 기준
- 목표: uid 불일치로 생기는 Permission denied의 원인을 숫자로 설명/ compose 요소별 Azure 매핑 정리
- 완료: 각 세부 단계 Task의 완료 기준 충족
# 단계
- [A-compose](./A-compose/README.md)
- [B-linux-perm](./B-linux-perm/README.md)
- [C-azure-prep](./C-azure-prep/README.md)
# 장애 기록: 증상 → 가설 → 확인 근거 → 수정 → 재검증
## 환경 준비
- multipass를 활용하여 ubuntu 위에서 작업 중, kind로 클러스터를 생성하다 cluster 생성 실패
- 로그에는 no space left on device 가 찍힘
- 가설 : 사용중인 맥, 활용중인 vm 중 남은 욜량이 얼마이고, kind로 설치하는데 필요한 이미지의 용량은 어느 정도가 필요한지 파악 필요
- 확인 근거 : 맥에서는 멀티 패스, vm 안에서는 루트 디스크와 도커가 용량을 얼마나 사용하는지 체크.
루트 디스크 4G 용량에 217M만 남아서 kind 노드 이미지를 위한 1~2G를 만족하지 못함.
또한 cpu와 메모리도 각각 현재 기준으로 1개와 943M인데 이것도 역시 부족.
- 수정 : multipassfh 로 활용하는 vm의 cpu와 메모리, 저장 용량을 각각 2, 4G, 20G로 바꿔 설정, stop 후 다시 시작. 
- 재검증 : 루트에 마운트된 파일시스템 조회 시 의도한 대로 자원 할당 확인. 다시 kind cluster 재생성 시도 후 정상 생성 확인.
# 결과와 아직 모호한 것

