## NFS

* NFS v4 (2003년) <br>
NFS Version4는 rpcbind 서비스가 필요없고 ACL을 지원하며 Statuful 방식 운영이 가능.<brdx><br>
RHEL/CentOS 6 이상에서는 모두 지원하며, 기본 mounting 될 때 NFS v4가 기본으로 구성됨.<brdx><br>
TCP를 사용하기 때문에 신뢰성을 보장 받을 수 있음.<br>
TCP Port 2049 지원<br>
현재 NFS V4.2가 최신


* NFS RPC 프로세스 및 주요 서비스 <br>
. rcp.statd : NFS 클라이언트와 서버간의 모니터링 프로토콜<br>
. rcp.mountd : NFS v3 클라이언트의 마운트 요청을 서버 측에서 구현하는 NFS mount 데몬<br>
. rpc.idmapd : NFS v4 이름과 로컬 UID 및 GID 매핑<br>
. rpc.rquotad : 원격 사용자에 대한 사용자 할당량 정보 제공 <br>
. rpcbind : RPC 프로그램 번호를 범용 주소로 변환 <br>
. nfs-lock / rpc-statd : NFS 파일 Lock

* NFS 주요 구성 파일 <br>
. /etc/exports : 기본 구성파일이며, 원격 호스트로 내보낼 파일 시스템을 제어하고 옵션을 지정 <br>
. /etc/fstab : 시스템이 부팅될 때 NFS 디렉토리를 포함하여, 어떤 파일 시스템이 마운트 되는지 제어하는 데 사용.<br>
. /etc/sysconfig/nfs : 필요한 RPC 서비스가 실행되는 포트를 제어하는 데 사용<br>
. /etc/hosts.allow, /etc/hosts.deny : TCP Wrapper 기반으로 NFS 서버 접근 제어로 사용



## 1. Pakcage 설치

```bash
$ dnf install nfs-utils rpcbind
```

## 2. NFS server 실행

```bash
$ systemctl start rpcbind
$ systemctl start nfs-server
$ systemctl start rpc-statd
$ systemctl enable rpcbind
$ systemctl enable nfs-server
```
## 3. NFS Server 파일 공유 설정

* 클라이언트와 공유할 디렉토리 생성 <br>
NFS 파일 공유 설정파일 : /etc/exports

```bash
$ mkdir /nfs
$ chmod 777 /nfs
```
* /etc/exports 파일 설정 (예제)
```bash
/nfs 192.168.10.0/24(rw, sync, root_squash,no_all_squash)  
/nfs 192.168.10.0/24(rw,sync,no_root_squash)
/nfs 192.168.12.123/25(rw,sync,no_root_squash, no_all_squash)
/nfs hostname(rw,sync,no_root_squash) hostname2(ro,sync,no_root_squash)

```
> 사용법 : [경로] [IP] ( [권한], [권한])
1. 경로 : 파일을 공유할 경로를 지정. <br>
2. IP : IP, IP대역, *(와일드카드)를 사용하여 IP를 지정
3. 권한 : 옵션을 통한 권한
- ro : 읽기만 허용
- rw : 일기/쓰기 허용
- root_squash : 클라이언트가 uid/gid 0(root계정)으로 접속해도 서버에서는 이를 anonymous uid/gid로 취급한다.
- no_root_squash : 클라이언트에서 접근하는 root 인정.<br>
보안을 고려한다면 root_squash 로 설정을 권장하는데, 이 경우 클라이언트의 사용자 root 서버에서 nfsnobody로 매핑되어 인식하게 된다
- no_all_squash : 각 사용자의 권한을 공유 디렉토리에서도 허용함을 의미한다.
- all_squash : root를 포함하여 모든 사용자의 권한을 nobody로 매핑
- no_subtree_check : 하위 디렉토리를 검사하지 못하도록 설정
- noaccess : 
디렉토리를 접근하지 못하게 한다. 공유된 디렉토리의 특정 하위 디렉토리만 접근하지 못하도록 제한할때 사용하는 옵션입니다.
- secure : 포트 번호가 1024이하의 요청에만 허가
- sync : 해당 파일시스템에 모든 변경내용이 즉시 디스크로 플러시 시킴. 각각의 기록 동작들이 대기
- async : 서버는 데이터가 저장소에 안전히 저장됐는지를 확인 하지 않는다. 클라이언트의 데이터 쓰기 요청이 들어오면 바로 응답을 보낸다 데이터 curruption이 발생할 수 있지만 성능 향상을 기대할 수 있다 
- anounuid : 접근하는 사용자 권한을 지정한 uid로 매핑
- anongid : 접근하는 그룹권한을 지정한 gid로 매핑


```bash
$ exportfs -ra
```
/etc/exports 항목을 /var/lib/nfs/etab과 동기화 한다.
> -v : 현재의 공유목록을 확인한다.<br>
> -r : /etc/exports와 /var/lib/nfs/etab 동기화 <br>
> -a : /etc/exports 항목은 내보내지만 동기화 하지 않는다.

## 4. NFS 보안 설정

NFS 서버가 NFS 서비스를 제공하기 위해 NFS 서버의 보안정책을 허가해 준다.
```bash
$ firewall-cmd --permanent --zone=public --add-service mountd
$ firewall-cmd --permanent --zone=public --add-service rpc-bind
$ firewall-cmd --permanent --zone=public --add-service nfs
$ firewall-cmd --reload
```

## 5. NFS Client 설정 확인

NFS Client가 NFS Server와 정상적으로 연결할 수 있도록 Client Side에서 NFS Package를 설치.<br>
설치 후 정상적으로 export list가 보이는 지 확인.
```bash
$ dnf install nfs-utils libnfsidmap
$ systemctl enable rpcbind
$ systemctl start rpcbind
$ showmount -e 192.168.10.100
Export list for 192.168.10.100:
/nfs (everyone)
```
정상적으로 export가 확인되면 mount 할 디렉토리를 생성하고, NFS 서버에 Mount 한다.
```bash
$ mkdir /mnt/nfs
$ mount 192.168.10.100:/nfs /mnt/nfs
```

* Booting 시 자동 Mount 설정
```bash
$ vi /etc/fstab
192.168.10.100:/nfs /mnt/nfs nfs default 0 0
192.168.10.100:/nfs/ /mnt/nfs nfs rw,sync,retrans,intr 0 0
```
* mount 옵션
> default : rw, nouser,auto,exe, suid 속성을 모두 설정 <br>
> noauto : 부팅시 자동마운도하지 않은 (auto) <br>
> exec : 실행파일이 실행되는것을 허용 (noexec) <br>
> suid : setUID, setGID 사용을 허용 (nosuid) <br>
> user : 일반사용자 마운트 가능 (nouser) <br>
> quota : Quota 설정이 가능 (noquota) <br>
> timeo : 타임아웃 발생 시 재전송 요구를 보내는 시간으로 1/10초 단위 <br>
> retrans : 타임아웃 발생 시 재전송 요구 횟수 <br>
> soft : 위 retrans 설정 횟수만큼 재요청을 시도한다.<br>
> hard : retrans와 무관하게 무한정 재시도 한다. 즉 retrans는 soft옵션일때만 사용되는 옵션이다. retrans와 soft를 명시하지 않으면 기본적으로 hard옵션이다.<br>
> resize : 한번에 읽어들이는 버퍼 바이트값<br>
> wsize : 한번에 쓰는 버퍼 바이트값 <br>
> fg : Foreground 형태로 마운트를 실행하고, 실패하면 중단한다.<br>
> bg : 마운트에 실패하면 Background로 마운트를 다시 시도한다. <br>

----
# SAMBA Configure


