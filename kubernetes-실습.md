## * centOS 7 Master & Worker 기본 설정
 1. yum -update -y  // yum package 최신화
 2. /etc/selinux/config SELINUX=enforcing ->disabled -> // selinux disable (sestatus로 disable 여부 확인) 
 3. nmtui & hostnamectl set-hostname <<host명>> // host명 설정
 4. systemctl status firewalld / systemctl stop firewalld / systemctl status firewalld  // 방화벽 설정 차단 및 상태확인
 5. vi /etc/hosts                   
>                                        ex)
>         <<master ip>> <<domain명>>     192.168.19.140 master
>         <<node ip>> <<domain명>>       192.168.19.141 node1   ...  // hosts 파일에 master, node ip 및 domain 명 설정
 6. vi /etc/yum.repos.d/kubernetes.repo // kubernetes repository 추가
>  [kubernetes]
>  name=Kubernetes  //이름 설정
>  baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64  //repository 기본 저장소 URL설정
>  enabled=1   //1:저장소 사용, 2:저장소 사용 X
>  gpgcheck=1  //신뢰성 검사 0:검사 X
>  repo_gpgcheck=1
>  gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
>  https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg  //공개키 경로 설정, 일반적으로 저장소를 제공하는 측에서 키도 함께 배포


