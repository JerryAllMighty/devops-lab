# 의도
- 2026 50주차 프로젝트 진행
- W49에 만든 템플릿 9000으로 워커 노드를 복제하고, kubeadm 3노드 클러스터(컨트롤 1 + 워커 2)를 만든다.
- 이번 주부터 진행 방식 변경: **작은 과제 + 10점 채점** (결과 정확성 3 / 근거를 어디서 찾았나 3 / 변경 전 대상 확인 2 / 복구·재검증 2)

# 목표와 완료 기준
- 목표: 워커 102/103 복제 → 노드 준비(swap, 커널 모듈, sysctl, containerd) → kubeadm init/join → taint + nodeSelector
- 완료: 각 과제의 완료 기준 충족

# 환경
- 미니PC Proxmox VE 9.3 (pve, 192.168.0.39), 맥은 SSH 단말로만 사용
- 노드 계획: k8s-cp1 101 (.201, 4G) / k8s-w1 102 (.202, 3G) / k8s-w2 103 (.203, 3G)

# 과제 목록과 점수
| 과제 | 트랙 | 내용 | 점수 | 상태 |
|---|---|---|---|---|
| 1 | A | 템플릿 9000 → 워커 VM 102 k8s-w1 복제·부팅·SSH 접속 | 7/10 | 완료 |
| 2 | A | cp1과 machine-id / product_uuid / MAC 비교 | - | 다음 회차 |
| 3 | A | w2(103, .203)를 메모 없이 10분 안에 복제 (반복 숙달) | - | 다음 회차 |
| 4 | A | kubeadm 노드 준비 → init/join | - | 다음 회차 |

상세 단계와 장애 기록: [A-kubeadm](./A-kubeadm/README.md)

# 장애 기록 요약: 증상 → 원인 → 해결
- `qm clone`에 `--memory`, `--ipconfig` → `Unknown option` → clone은 복제 옵션만 받음, 설정은 `qm set`으로
- `qm set --ipconfig0 ip=.../24 , gw=...` → `400 too many arguments` → 값 안에 공백이 있어 인자가 쪼개짐 (W49와 같은 유형 재발)
- 콘솔 로그인 계속 실패 → 템플릿이 비밀번호 없이 SSH 키만 쓰도록 cloud-init 설정됨 → 임시 비밀번호 설정 후 삭제, 맥에서 SSH 키로 접속
- pve 호스트에서 `hostnamectl set-hostname k8s-w1` 실행 → Proxmox 호스트 이름이 바뀜 → 즉시 `pve`로 되돌림
- 정리 중 `ide2`(cloud-init 드라이브) 삭제 → 지금은 영향 없음, 이후 cloud-init 변경이 반영 안 됨 → 재부착 필요(남은 일)

# 결과와 아직 모호한 것
- k8s-w1(102, 192.168.0.202, 3G, 23.5G) 복제·부팅 완료, 맥에서 `ssh -i ~/.ssh/homelab ubuntu@192.168.0.202` 접속 성공
- 설명할 수 있게 된 것: 복제 노드마다 달라야 하는 값(hostname, IP, MAC, machine-id, product_uuid)과 이유
- 아직 모호한 것: cloud-init 드라이브(ide2)가 언제 다시 읽히는지, `qm guest exec`가 왜 qemu-guest-agent를 필요로 하는지
- 환경 상태: 템플릿 9000 + VM 101 k8s-cp1 + VM 102 k8s-w1 실행 중 (102는 ide2 없음). 유료 클라우드 리소스 없음
