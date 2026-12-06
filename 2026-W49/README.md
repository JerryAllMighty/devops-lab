# 의도
- 2026 49주차 프로젝트 진행
- 실습 환경을 맥 Multipass에서 미니PC + Proxmox VE로 이전한다. 맥은 SSH/브라우저 단말로만 쓴다.
- kind(컨테이너 노드) 대신 실제 VM 3대로 kubeadm 클러스터를 만들어, 노드 단위 스케줄링(taint/toleration, nodeSelector)을 직접 다뤄 본다.

# 목표와 완료 기준
- 목표: Ubuntu cloud-init 템플릿 → 복제 3노드 → kubeadm K8s → taint/toleration + nodeSelector
- 완료: 각 세부 단계 Task의 완료 기준 충족

# 환경
- 미니PC: Ryzen 7 8745HS(8C16T), RAM 16GB, SSD 512GB, Proxmox VE 9.3 (Debian + KVM 기반 Type-1 하이퍼바이저 OS)
- 네트워크: 공유기 GW 192.168.0.1, Proxmox 호스트 192.168.0.39
- IP 설계: DHCP 범위 .2~.199 / 고정 IP 전용 .200~.254
- 노드 계획: cp1 .201 / w1 .202 / w2 .203

# 단계
- [B-proxmox-template](./B-proxmox-template/README.md) : DHCP 범위 정리 + Ubuntu cloud-init 템플릿 만들기 + 컨트롤 플레인 노드 복제 (완료)
- 워커 2대 복제 + kubeadm 클러스터 (다음 주)
- A 필수: taint/toleration + nodeSelector, Pending 이벤트 설명 (다음 주)

# 장애 기록: 증상 → 원인 → 해결
- 여러 줄 명령이 중간에 끊김 → `\` 줄 이음 뒤에 주석을 붙여서 줄 이음이 깨짐 → 한 줄로 실행
- `qm set` too many arguments → `--ipconfig0` 빠뜨려 `ip=...`가 남는 인자가 됨 → 옵션 이름 추가
- 맥에서 SSH Permission denied (publickey) → 키 쌍을 pve에서 만들어 맥에 개인키가 없었음 → 개인키를 맥으로 옮기고 600, pve 쪽 키 삭제
- 상세는 [B-proxmox-template](./B-proxmox-template/README.md)

# 결과와 아직 모호한 것
- 템플릿 9000 완성, k8s-cp1(101, 192.168.0.201) 복제·부팅·맥에서 SSH 접속까지 완료
- 남은 것: 워커 102/103(.202/.203, 3G)을 메모 없이 다시 복제(반복 숙달) → kubeadm → taint/toleration
- 환경 상태: Proxmox에 템플릿 9000 + VM 101 실행 중. 유료 클라우드 리소스 없음
