# 의도
- 2026 51주차 프로젝트 진행
- W50에 이어 kubeadm 3노드 클러스터의 노드 준비를 마친다: w1 cloud-init 드라이브 재부착 → w2 복제 → 세 노드 고유값 비교
- 진행 방식: **5~10분짜리 작은 과제 + 10점 채점** (결과 정확성 3 / 근거를 어디서 찾았나 3 / 변경 전 대상 확인 2 / 복구·재검증 2)
- 새 규칙: 무언가 설정하기 전에 "그 정보(VMID·IP·이름 등)를 이미 쓰는 게 있는지" 먼저 확인한다

# 목표와 완료 기준
- 목표: 노드 3대(cp1 / w1 / w2)를 kubeadm 사전 작업 직전 상태로 만든다
- 완료: 세 노드 모두 맥에서 SSH 접속 가능, cloud-init 드라이브 연결, 고유값(hostname, machine-id, product_uuid, MAC, IP) 중복 없음

# 환경
- 미니PC Proxmox VE 9.3 (pve, 192.168.0.39), 맥은 SSH 단말로만 사용
- 노드: k8s-cp1 101 (.201, 4G) / k8s-w1 102 (.202, 3G) / k8s-w2 103 (.203, 3G)

# 과제 목록과 점수
| 과제 | 트랙 | 내용 | 점수 | 상태 |
|---|---|---|---|---|
| 1-b | A | w1(102) ide2(cloud-init 드라이브) 재부착 | 9/10 | 완료 |
| 2-1 | A | w2 대상 확인 (VMID 103, IP .203 미사용) | 10/10 | 완료 |
| 2-2 | A | 템플릿 9000 → VM 103 k8s-w2 복제·설정 | 8/10 | 완료 |
| 2-3 | A | 103 부팅 → 맥에서 SSH, hostname 확인 | 10/10 | 완료 |
| 3 | A | 세 노드 고유값 5개 비교 | 8/10 | 완료 |
| 4-1 | A | swap 확인 → kubeadm 사전 작업(모듈, sysctl, containerd) | - | 다음 회차 |

평균 9.0/10. 상세 단계와 장애 기록: [A-kubeadm](./A-kubeadm/README.md)

# 장애 기록 요약: 증상 → 원인 → 해결
- `qm set 102 --ide2 local-lvm:cloudinit` → `Logical Volume vm-102-cloudinit already exists` → W50에 슬롯(설정)만 지웠고 볼륨(LV)은 창고에 남아 있었음 → `lvs`로 확인 후 기존 LV를 `media=cdrom`으로 연결

# 결과와 아직 모호한 것
- 노드 3대 준비 완료: k8s-cp1(.201), k8s-w1(.202), k8s-w2(.203), 모두 맥에서 SSH 접속, 고유값 중복 없음
- 설명할 수 있게 된 것
  - 볼륨(스토리지의 실제 디스크, `lvs`) vs 슬롯(VM 설정 파일 `/etc/pve/qemu-server/<id>.conf`, `qm config`)
  - full clone vs linked clone(CoW), cloud-init 설정은 다음 부팅 때 적용
- 아직 모호한 것: machine-id가 어떤 조건에서 product_uuid에서 파생되는지(이번에 관찰만 함)
- 환경 상태: 템플릿 9000 + VM 101/102/103 실행 중 (102 ide2 재부착됨). 유료 클라우드 리소스 없음
