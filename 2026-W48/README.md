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
# 결과와 아직 모호한 것

