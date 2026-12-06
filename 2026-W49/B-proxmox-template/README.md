# 의도
VM을 매번 설치하지 않고, cloud image + cloud-init 템플릿 하나를 복제해서 IP·hostname만 다른 노드를 빠르게 찍어 내고 싶다.
그 전에 고정 IP와 DHCP가 겹치지 않도록 공유기 설정부터 정리한다.

# 목표와 완료 기준
- 목표: 브리지(vmbr0)·DHCP/고정 IP 관계를 설명하고, Ubuntu 24.04 cloud-init 템플릿(VM 9000)을 만든다
- 완료 기준: `qm cloudinit dump`로 사용자·SSH 키·네트워크가 들어간 것을 확인하고 `qm template`으로 변환
- 장애 내 보기: 디스크 없는 VM을 부팅해 보기(부팅 불가 예측 → 확인)

# 단계
## 0. 네트워크 정리 (B 기초)
- 공유기 DHCP 범위를 .2~.254 → .2~.199로 줄이고 .200~.254는 고정 IP 전용으로 남김
- 이유: DHCP 서버는 VM 안에 직접 넣은 고정 IP를 모른다 → 같은 IP를 다른 기기에 줄 수 있음 → IP 충돌, ARP 엇갈림으로 간헐 장애
- Proxmox 호스트 확인 결과
  - `vmbr0` = 192.168.0.39 : 리눅스 브리지(가상 스위치). 호스트 IP는 여기에 붙는다
  - `nic0` : `master vmbr0` = 브리지의 포트. L2로 프레임만 넘기므로 IP가 없다
  - `nic1` : DOWN (미사용)
  - VM의 가상 NIC도 vmbr0에 꽂혀서 공유기 LAN에 직접 붙은 것처럼 동작

## 1. cloud image 받기
```bash
cd /var/lib/vz/template/iso
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```
- `/var/lib/vz/template/iso` : Proxmox `local` 저장소의 ISO/이미지 보관 경로
- `noble` = Ubuntu 24.04, `server-cloudimg` = 설치 과정 없이 바로 부팅되는 cloud-init용 이미지
- 결과: 593M

## 2. 빈 VM 만들기
```bash
qm create 9000 --name ubuntu-2404-tpl --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci
```
- `9000` : VM ID (템플릿은 큰 번호로 구분)
- `--memory 2048` : 메모리 MB / `--cores 2` : vCPU 수
- `--net0 virtio,bridge=vmbr0` : 첫 번째 NIC, 반가상화 드라이버(virtio), vmbr0 브리지에 연결
- `--scsihw virtio-scsi-pci` : 디스크 컨트롤러 종류
- 이 시점엔 디스크가 없어서 부팅 불가 (예측과 일치)

## 3. 이미지를 디스크로 가져와 꽂기
```bash
qm set 9000 --scsi0 local-lvm:0,import-from=/var/lib/vz/template/iso/noble-server-cloudimg-amd64.img
qm set 9000 --boot order=scsi0
qemu-img info /var/lib/vz/template/iso/noble-server-cloudimg-amd64.img
```
- `--scsi0` : VM의 SCSI 0번 슬롯
- `local-lvm:0` : local-lvm 저장소에 새 볼륨 생성(크기 0 = 가져온 이미지 크기 사용)
- `import-from=` : 이 이미지 파일 내용을 새 볼륨으로 복사
- `--boot order=scsi0` : scsi0으로 부팅
- 결과: `scsi0 local-lvm:vm-9000-disk-0,size=3584M`
- `qemu-img info`: format qcow2, virtual size 3.5GiB, disk size 593MiB → 파일 크기와 펼친 크기가 다르다(qcow2 씬/압축)
- 정리: VM 디스크 = Proxmox 저장소(local-lvm) 안의 볼륨, 그걸 VM의 scsi0 슬롯에 꽂는 구조

## 4. cloud-init 드라이브와 시리얼 콘솔
```bash
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --serial0 socket --vga serial0
```
- `--ide2 local-lvm:cloudinit` : 설정값(사용자, 키, IP)을 담는 작은 cloud-init 드라이브를 IDE 2번에 연결
- `--serial0 socket` : 시리얼 포트 생성 / `--vga serial0` : 화면 출력을 시리얼로 (cloud image 권장 설정)
- 복제할 때 VM별로 달라야 하는 값: IP, hostname(K8s 노드 이름) / 같아도 되는 값: 사용자, SSH 키

## 5~6. 홈랩 전용 SSH 키
```bash
# 원래 의도: 맥에서 생성 후 공개키만 pve로 복사
ssh-keygen -t ed25519 -f ~/.ssh/homelab
scp ~/.ssh/homelab.pub root@192.168.0.39:/root/homelab.pub
```
- 실제로는 키 쌍이 pve(`/root/.ssh/homelab`)에서 만들어졌다 → Step 11 장애로 이어짐
- `-t ed25519` : 키 알고리즘 / `-f ~/.ssh/homelab` : 파일 이름 지정(기존 키를 덮어쓰지 않게 분리)
- 권한: 개인키 600, 공개키 644
- 공개키만 Proxmox로 복사 → cloud-init 드라이브 → 첫 부팅 때 VM의 `/home/ubuntu/.ssh/authorized_keys`로 들어감

## 7. 사용자·키·네트워크 설정
```bash
qm set 9000 --ciuser ubuntu --sshkeys /root/homelab.pub
qm set 9000 --nameserver 192.168.0.1 --ipconfig0 ip=dhcp
```
- `--ciuser ubuntu` : 기본 사용자 / `--sshkeys` : authorized_keys에 넣을 공개키 파일
- `--nameserver 192.168.0.1` : DNS. 공유기가 게이트웨이와 DNS 중계를 겸함(역할은 다름)
- `--ipconfig0 ip=dhcp` : net0의 IP 방식. 템플릿은 DHCP, 복제 후 노드별 고정 IP로 덮어쓸 예정

## 8. 템플릿으로 변환
```bash
qm template 9000
```
- 결과: 설정에 `template: 1`, 디스크 이름 `vm-9000-disk-0` → `base-9000-disk-0`
- 템플릿은 시작할 수 없고 복제(clone)의 원본으로만 쓴다

## 9. 컨트롤 플레인 노드 복제
```bash
qm clone 9000 101 --name k8s-cp1 --full
qm set 101 --memory 4096 --ipconfig0 ip=192.168.0.201/24,gw=192.168.0.1
qm resize 101 scsi0 20G
```
- `qm clone 9000 101` : 템플릿 9000을 새 VM ID 101로 복제 / `--name` : VM 이름(cloud-init hostname으로도 쓰임)
- `--full` : 원본과 독립된 전체 복사(linked clone은 원본 디스크를 공유)
- `--memory 4096` : 컨트롤 플레인은 4G
- `--ipconfig0 ip=.../24,gw=...` : net0에 고정 IP와 게이트웨이. 템플릿의 dhcp를 덮어씀
- `qm resize 101 scsi0 20G` : 3.5G 디스크를 20G로 확장(첫 부팅 때 cloud-init이 파일시스템도 늘림)

네트워크 개념 정리
- 서브넷: 같은 동네. 같은 서브넷끼리는 스위치(vmbr0)를 통해 직접 통신(ARP로 MAC 찾기)
- CIDR `/24`: 앞 24비트가 네트워크 부분 = 255.255.255.0 → 192.168.0.x가 한 동네
- 게이트웨이: 서브넷 밖으로 나가는 트래픽의 기본 경로(default route)
- NAT: 공유기가 나간 요청의 응답을 돌려줌. 밖에서 먼저 들어오려면 포트포워딩 필요
- DNS 192.168.0.1: 공유기가 DNS 프록시 역할도 함

## 10. 부팅·도달 확인
```bash
qm start 101
ping -c 3 192.168.0.201
```
- pve에서 ping: 0% loss, 약 0.1ms (같은 브리지라 매우 빠름)

## 11. 맥에서 SSH 접속
```bash
ssh -i ~/.ssh/homelab ubuntu@192.168.0.201
```
- `-i` : 사용할 개인키 파일 / `ubuntu@` : cloud-init으로 만든 사용자
- 처음엔 실패(아래 장애 기록) → 복구 후 접속 성공, `hostname` = k8s-cp1, `ip -4 a`의 eth0 = 192.168.0.201/24

## 다음 단계
- 워커 102/103(.202/.203, 메모리 3G)을 메모를 보지 않고 처음부터 다시 복제해 보기(반복 숙달)
- kubeadm으로 클러스터 구성

# 장애 기록: 증상 → 원인 → 해결
## 여러 줄 명령의 줄 이음 깨짐
- 증상: `\`로 나눈 여러 줄 `qm` 명령을 붙여넣자 중간에서 끊기고 다음 줄이 별개 명령으로 실행됨
- 원인: `\` 뒤에 주석(`# ...`)을 붙였다. `\`는 바로 뒤의 줄바꿈을 이스케이프해야 줄 이음이 되는데, 뒤에 다른 문자가 오면 줄 이음이 안 된다
- 해결: 한 줄로 실행
- 재발 방지: 줄 이음 `\` 뒤에는 아무것도(공백·주석 포함) 두지 않는다. 주석은 명령 위 줄에 쓴다

## qm set "too many arguments" (Step 9)
- 증상: `qm set 101 --memory 4096 ip=192.168.0.201/24,gw=192.168.0.1` → `too many arguments`
- 원인: `--ipconfig0` 옵션 이름을 빠뜨려서 `ip=...`가 어느 옵션의 값도 아닌 남는 인자로 해석됨
- 해결: `--ipconfig0 ip=...`로 고쳐 재실행 (사용자가 직접 찾아 수정)
- 재발 방지: `--옵션 값` 쌍을 하나씩 확인. 에러 메시지의 "arguments"는 옵션 없이 떠 있는 값을 의심

## 맥에서 SSH 접속 실패 (Step 11)
- 증상: `ssh -i ~/.ssh/homelab ubuntu@192.168.0.201` → `Identity file ... not accessible` + `Permission denied (publickey)`
- 원인: 키 쌍을 맥이 아니라 pve에서 생성함(`/root/.ssh/homelab`). 맥엔 개인키 파일이 없어서 키를 못 내밀었고, VM은 비밀번호 로그인이 없어 거부
- 해결: pve의 개인키를 맥 `~/.ssh/homelab`으로 scp, `chmod 600`
- 재검증: 접속 성공, hostname k8s-cp1, eth0 192.168.0.201/24
- 정리: pve의 `/root/.ssh/homelab`, `/root/.ssh/homelab.pub` 삭제. 워커 복제용으로 `/root/homelab.pub`(공개키)만 남김
- 재발 방지: 개인키는 그 키를 쓸 기기에서 만들고 옮기지 않는다. 옮겨야 하는 건 공개키뿐

# 결과와 아직 모호한 것
- 결과: 템플릿 9000 완성, 복제한 k8s-cp1(101, .201)에 맥에서 홈랩 키로 SSH 접속 성공 → 완료 기준(템플릿 변환) 충족
- 설명할 수 있게 된 것: 템플릿과 full clone의 관계, 서브넷/CIDR/게이트웨이/NAT, 개인키는 쓰는 기기에서 만든다는 원칙
- 아직 모호한 것: `qm cloudinit dump`로 설정을 미리 확인하는 습관(이번엔 건너뜀), linked clone과의 차이 체감
