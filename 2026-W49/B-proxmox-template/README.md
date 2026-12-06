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
# 맥에서
ssh-keygen -t ed25519 -f ~/.ssh/homelab
scp ~/.ssh/homelab.pub root@192.168.0.39:/root/homelab.pub
```
- `-t ed25519` : 키 알고리즘 / `-f ~/.ssh/homelab` : 파일 이름 지정(기존 키를 덮어쓰지 않게 분리)
- 권한: 개인키 600, 공개키 644
- 공개키만 Proxmox로 복사 → cloud-init 드라이브 → 첫 부팅 때 VM의 `/home/ubuntu/.ssh/authorized_keys`로 들어감

## 7. 사용자·키·네트워크 설정 (실행 결과 확인 전)
```bash
qm set 9000 --ciuser ubuntu --sshkeys /root/homelab.pub
qm set 9000 --nameserver 192.168.0.1 --ipconfig0 ip=dhcp
```
- `--ciuser ubuntu` : 기본 사용자 / `--sshkeys` : authorized_keys에 넣을 공개키 파일
- `--nameserver 192.168.0.1` : DNS. 공유기가 게이트웨이와 DNS 중계를 겸함(역할은 다름)
- `--ipconfig0 ip=dhcp` : net0의 IP 방식. 템플릿은 DHCP, 복제 후 노드별 고정 IP로 덮어쓸 예정

## 남은 단계
- `qm cloudinit dump 9000 user` / `network`로 설정 확인
- `qm template 9000`
- 복제 3대(cp1 .201, w1 .202, w2 .203) → kubeadm

# 장애 기록: 증상 → 원인 → 해결
## 여러 줄 명령의 줄 이음 깨짐
- 증상: `\`로 나눈 여러 줄 `qm` 명령을 붙여넣자 중간에서 끊기고 다음 줄이 별개 명령으로 실행됨
- 원인: `\` 뒤에 주석(`# ...`)을 붙였다. `\`는 바로 뒤의 줄바꿈을 이스케이프해야 줄 이음이 되는데, 뒤에 다른 문자가 오면 줄 이음이 안 된다
- 해결: 한 줄로 실행
- 재발 방지: 줄 이음 `\` 뒤에는 아무것도(공백·주석 포함) 두지 않는다. 주석은 명령 위 줄에 쓴다

# 결과와 아직 모호한 것
- 결과: 템플릿 VM 9000에 디스크, 부팅 순서, cloud-init 드라이브, 사용자/SSH 키, DNS/DHCP 설정까지 완료
- 아직 확인 전: Step 7 실행 결과, cloud-init dump 내용
