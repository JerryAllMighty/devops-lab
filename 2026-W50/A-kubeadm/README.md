# A. kubeadm 클러스터 - 워커 노드 복제

## 과제 1: 템플릿 9000 → 워커 VM 102 (k8s-w1)  — 7/10
- 상황: W49에 템플릿 9000과 cp1(101)을 만들었다. 같은 템플릿으로 워커를 복제한다.
- 해야 할 일: VM 102 k8s-w1 (메모리 3G, 디스크 +20G, 192.168.0.202/24) 복제 → 부팅 → 맥에서 SSH
- 완료 기준: 맥에서 `ubuntu@192.168.0.202` SSH 접속, hostname `k8s-w1`, IP `.202` 확인

### 단계 (pve 호스트, `root@pve`에서 실행)
```bash
# 0. 대상 확인: 프롬프트가 root@pve 인지, 기존 VM 목록
qm list

# 1. 템플릿 9000을 102로 전체 복제
#   9000 102      : 원본 VMID, 새 VMID
#   --name k8s-w1 : 새 VM 이름 (Proxmox 표시용, cloud-init이 게스트 hostname으로도 씀)
#   --full        : 링크드 클론이 아닌 디스크 전체 복사 (템플릿에 의존하지 않음)
qm clone 9000 102 --name k8s-w1 --full

# 2. 메모리 3G, 벌루닝 끔
#   --memory 3072 : MiB 단위 메모리
#   --balloon 0   : 메모리 벌루닝 비활성 (K8s 노드는 메모리가 고정인 편이 예측 가능)
qm set 102 --memory 3072 --balloon 0

# 3. 디스크 늘리기
#   scsi0 : 늘릴 디스크 슬롯, +20G : 현재 크기에 20G 추가 → 3.5G → 23.5G
qm resize 102 scsi0 +20G

# 4. 고정 IP (cloud-init 네트워크 설정)
#   --ipconfig0 : 첫 번째 NIC(net0)의 cloud-init IP 설정
#   ip=.../24,gw=... : 쉼표로만 구분, 공백 금지
qm set 102 --ipconfig0 ip=192.168.0.202/24,gw=192.168.0.1

# 5. 시작 (이때 cloud-init ISO가 생성됨)
qm start 102
```

### 확인 (맥에서)
```bash
# -i ~/.ssh/homelab : 사용할 개인키, ubuntu@ : cloud-init 기본 사용자
ssh -i ~/.ssh/homelab ubuntu@192.168.0.202
hostname; ip -4 a show; cat /etc/machine-id
```
결과: hostname `k8s-w1`, eth0 `192.168.0.202/24`, 루트 디스크 약 21.7GB, machine-id 값 확인.

### 장애 기록: 증상 → 가설 → 확인 근거 → 수정 → 재검증

**① `qm clone`에 설정 옵션을 넣음**
- 증상: `qm clone 9000 102 --name k8s-w1 --memory 3072 --ipconfig=...` → `Unknown option: memory`, `Unknown option: ipconfig`
- 원인: `qm clone`은 복제 관련 옵션(`--name`, `--full`, `--storage` 등)만 받는다. 하드웨어·cloud-init 설정은 `qm set`의 일
- 수정: clone은 `--name --full`만, 나머지는 `qm set`으로 분리
- 교훈: 에러 아래 출력된 usage(`qm clone <vmid> <newid> [OPTIONS]`)와 `qm help clone`이 근거

**② `--ipconfig0` 값에 공백 → too many arguments (W49와 같은 실수 재발)**
- 증상: `qm set 102 --ipconfig0 ip=192.168.0.202/24 , gw=192.168.0.1` → `400 too many arguments`
- 원인: 셸은 공백으로 인자를 나눈다. `,`와 `gw=...`가 별도 인자가 되어 `qm set`이 해석할 수 없음
- 수정: `ip=192.168.0.202/24,gw=192.168.0.1` (공백 없이)
- 재발 방지: `too many arguments`가 보이면 먼저 "공백으로 쪼개진 값이 있나"를 본다

**③ 콘솔(`qm terminal 102`) 로그인 계속 실패**
- 증상: `root`, `ubuntu` 어느 쪽도 `Login incorrect`
- 원인: 템플릿이 비밀번호 없이 SSH 키(`sshkeys`)로만 로그인하도록 cloud-init 설정되어 있음 (Ubuntu cloud image는 기본 비밀번호가 없음)
- 수정: 임시 비밀번호를 설정해 시도한 뒤 삭제(`qm set 102 --delete ciuser,cipassword`). 실제 접속은 맥에서 SSH 키로 성공
- 더 빨리 좁힐 방법: 콘솔을 계속 두드리기 전에 `qm config 102`로 `ciuser`, `sshkeys`, `cipassword` 유무를 먼저 봤으면 "비밀번호 로그인은 원래 안 되는 구성"임을 바로 알 수 있었다
- 참고: 콘솔 시리얼 접속을 빠져나오는 키는 `Ctrl+O` (`exit` 입력은 로그인 이름으로 들어감)

**④ pve 호스트에서 hostname 변경 (대상 혼동)**
- 증상: VM 이름을 바꾸려고 `hostnamectl set-hostname k8s-w1`을 실행했는데 프롬프트가 `root@pve` → Proxmox 호스트 이름이 바뀜
- 원인: 명령을 실행한 셸이 VM 안이 아니라 Proxmox 호스트였음
- 복구: 즉시 `hostnamectl set-hostname pve`로 되돌리고 `hostname`으로 재검증
- 재발 방지: 변경 명령 전에 프롬프트(`user@host`)로 대상 호스트를 확인한다. Proxmox 호스트 이름이 바뀌면 클러스터·인증서·`/etc/hosts` 해석에 영향을 줄 수 있음
- 참고: VM hostname은 이미 cloud-init이 `--name`(k8s-w1)으로 설정해 줌. 따로 바꿀 필요 없었음. `qm guest exec`는 게스트 안에 qemu-guest-agent가 있어야 동작

**⑤ ide2(cloud-init 드라이브) 삭제**
- 상황: 임시 설정 정리 중 `qm set 102 --delete ide2` 실행
- 영향: 지금은 없음 (첫 부팅 때 cloud-init이 이미 적용됨). 하지만 이후 `ipconfig0`·`sshkeys` 등을 바꿔도 VM에 전달할 통로가 없다
- 남은 일: `qm set 102 --ide2 local-lvm:cloudinit` 재부착 → `qm cloudinit dump 102 user`로 확인

### 배운 것: 복제 노드마다 달라야 하는 값
- hostname, IP, MAC, machine-id, product_uuid
- 근거: kubeadm 설치 문서 "Verify the MAC address and product_uuid are unique for every node"
- MAC이 같으면 같은 L2에서 ARP 테이블·스위치 MAC 테이블이 혼동되어 패킷이 엉뚱한 VM으로 간다
- machine-id가 같으면 DHCP 클라이언트 ID, systemd-journald 등 machine-id를 쓰는 곳이 충돌할 수 있다

### 채점 (7/10)
- 결과: 복제·부팅·SSH 접속·hostname/IP 확인 완료
- 감점 이유: 콘솔 로그인 실패 시 `qm config`(설정) 대신 시행착오로 시간을 씀, 변경 전 대상 호스트 확인 누락(pve hostname 변경), 정리 단계에서 ide2까지 삭제

## 다음 회차
- [ ] ide2 cloud-init 드라이브 재부착 (`qm set 102 --ide2 local-lvm:cloudinit`)
- [ ] cp1과 비교: `cat /etc/machine-id`, `sudo cat /sys/class/dmi/id/product_uuid`, `ip link show eth0`
- [ ] w2(103, .203)를 메모 없이 10분 안에 복제 (반복 숙달)
- [ ] kubeadm 노드 준비 (swap off, overlay/br_netfilter, sysctl, containerd)
