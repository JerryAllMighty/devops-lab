# 의도
# 목표와 완료 기준
목표: compose 각 요소가 Azure에서 무엇이 되는지 매핑하고 (ACR, AKS, Azure Files RWX, PG Flexible Server, Workload Identity, Ingress),
관리자/사용자 분리를 kind에서 미리 해 보는 것
완료 기준: 매핑 표 1장과 두 경로가 다른 Pod로 가는 curl 결과
# 단계
실습: kind에 ingress-nginx를 올리고 /admin과 /를 서로 다른 Service로 라우팅, values-kind.yaml과 values-aks.yaml로 storageClass 차이를 나눠 보기
장애 내 보기: Ingress의 Service 이름을 틀려서 503 확인
# 장애 기록: 증상 → 가설 → 확인 근거 → 수정 → 재검증
# 결과와 아직 모호한 것






