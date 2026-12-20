# A. kubeadm 클러스터 - 노드 3대 준비 마무리

## 과제 1-b: w1(102) ide2 재부착 — 9/10
- 상황: W50에 정리 중 `qm set 102 --delete ide2`로 cloud-init 드라이브를 뺐다. 이후 cloud-init 변경을 VM에 전달할 통로가 없다.
- 해야 할 일: 102에 cloud-init 드라이브를 다시 붙이고 설정에서 확인
- 완료 기준: `qm config 102`에 `ide2: ...cloudinit,media=cdrom` 표시

### 단계 (pve 호스트, `root@pve`)
```bash
# 1. 새 cloud-init 드라이브 생성 시도
#   --ide2              : IDE 버스 2번 슬롯
#   local-lvm:cloudinit : local-lvm 스토리지에 cloud-init 드라이브를 새로 만들라는 특수 값
qm set 102 --ide2 local-lvm:cloudinit
# → Logical Volume "vm-102-cloudinit" already exists

# 2. 창고(스토리지)에 볼륨이 정말 남아 있나 확인
#   lvs pve   : 볼륨 그룹 pve의 논리 볼륨 목록
#   grep 102  : VM 102 것만
lvs pve | grep 102

# 3. 남아 있는 볼륨을 슬롯에 다시 연결
#   local-lvm:vm-102-cloudinit : 새로 만들지 말고 기존 볼륨 이름을 지정
#   media=cdrom                : cloud-init 드라이브는 CD-ROM으로 붙는다
qm set 102 --ide2 local-lvm:vm-102-cloudinit,media=cdrom

# 4. 재검증
qm config 102 | grep ide2   # size=4M 확인
```

### 장애 기록: 증상 → 가설 → 확인 근거 → 수정 → 재검증
- 증상: `Logical Volume "vm-102-cloudinit" already exists`
- 가설: `--delete ide2`는 설정 파일에서 슬롯만 지웠고, 실제 볼륨은 스토리지에 남아 있다
- 확인 근거: `lvs pve | grep 102`에 `vm-102-cloudinit` 존재
- 수정: 기존 볼륨 이름으로 `--ide2 local-lvm:vm-102-cloudinit,media=cdrom`
- 재검증: `qm config 102`에 ide2 size=4M
- 감점(-1): 결과를 붙여넣을 때 명령 주석까지 섞여 결과 판독이 어려웠다 → 결과는 출력만

### 배운 것: 볼륨 vs 슬롯
- 볼륨 = 창고에 있는 실제 디스크 (`lvs`, `pvesm list local-lvm`)
- 슬롯 = VM 설정 파일 `/etc/pve/qemu-server/<id>.conf`의 한 줄 (`qm config`)
- 슬롯을 지워도 볼륨은 남을 수 있다 (Proxmox는 이런 볼륨을 `unused`로 남기기도 함)

## 과제 2-1: w2 대상 확인 — 10/10
- 해야 할 일: 만들기 전에 VMID 103과 IP .203을 이미 쓰는 게 있는지 확인
```bash
qm list                 # 103 없음
ping -c 3 192.168.0.203 # -c 3 : 3번만. 결과 Destination Host Unreachable → 미사용
```
- 좋았던 점: 새 규칙("이미 쓰는 게 있는지")을 그대로 적용

## 과제 2-2: 템플릿 9000 → VM 103 k8s-w2 — 8/10
```bash
# 9000 103 : 원본 템플릿, 새 VMID / --name : VM 이름(cloud-init hostname) / --full : 전체 복사
qm clone 9000 103 --name k8s-w2 --full

# --memory 3072 : 3GiB / --ipconfig0 : net0의 cloud-init IP (쉼표 구분, 공백 금지)
qm set 103 --memory 3072 --ipconfig0 ip=192.168.0.203/24,gw=192.168.0.1

qm config 103   # name, memory, ide2(vm-103-cloudinit), ipconfig0 확인
```
- W50에 겪은 `Unknown option`(clone에 설정 옵션), `too many arguments`(공백) 재발 없음
- 감점(-2): 이름 `k8s-w2`가 이미 쓰이는지 확인을 복제 **후에** 함 → 대상 확인은 변경 전에

### 배운 것: full vs linked clone
- full: 디스크 전체 복사, 템플릿과 독립
- linked: 템플릿 디스크를 공유하고 바뀐 부분만 따로 저장(CoW, Copy-on-Write). 빠르고 작지만 템플릿을 지울 수 없음

## 과제 2-3: 103 부팅·SSH — 10/10
```bash
qm start 103 && qm status 103          # status: running
# 맥에서
ssh -i ~/.ssh/homelab ubuntu@192.168.0.203 hostname   # → k8s-w2
```
- cloud-init 설정(hostname, IP, SSH 키)은 부팅할 때 적용된다

## 과제 3: 세 노드 고유값 비교 — 8/10
- 근거: kubeadm 설치 문서 "Verify the MAC address and product_uuid are unique for every node"
```bash
# 각 노드에서
hostname
cat /etc/machine-id
sudo cat /sys/class/dmi/id/product_uuid   # VM의 SMBIOS UUID, root 권한 필요
ip link show eth0                          # MAC
ip -4 a show eth0                          # IP
```
- 결과: 5개 값 모두 세 노드에서 서로 다름 (실제 값은 기록하지 않음)
  - MAC은 모두 `bc:24:11:` (Proxmox 기본 OUI 접두사)로 시작하고 뒷부분이 다름
  - machine-id가 product_uuid에서 파생된 값으로 보임(관찰)
- 감점(-2): 마지막 판정 한 줄("5개 모두 고유 → kubeadm 진행 가능") 누락
- 가설 교정: 처음엔 "MAC 중복이 가장 위험"이라고 봤지만, Proxmox는 복제 때 MAC을 새로 만든다. 가장 위험한 건 **디스크 안에 들어 있는 machine-id**다. 디스크를 통째로 복사하면 그대로 따라올 수 있다

## 다음 회차
- 과제 4-1: 세 노드 swap 확인 (`swapon --show`, `free -h`)
- 이어서 kubeadm 사전 작업: 커널 모듈(overlay, br_netfilter), sysctl(ip_forward 등), containerd 설치·SystemdCgroup
