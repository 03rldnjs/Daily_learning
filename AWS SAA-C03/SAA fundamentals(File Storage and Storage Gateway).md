# Amazon EFS(Elastic File System)
1. EFS란?
   - AWS에서 제공하는 완전관리형 공유 파일 시스템
   - 여러 EC2 인스턴스가 동일한 파일 시스템에 동시 접근할 수 있다는 것이 핵심
   - 주요 특징
     - 스토리지 유형: File Storage
     - 연결 대상: EC2, ECS, EKS, Lambda 등
     - 동시 접근 가능(여러 컴퓨팅 리소스에서 공유 가능)
     - 확장성: 사용량에 따라 자동 확장
     - AWS 완전관리형
     - 주요 용도: 공유 파일, 웹 콘텐츠, 사용자 홈 디렉터리
   - EFS는 NFS(Network File System) 프로토콜을 사용함. 따라서 Linux 기반 환경에서 여러 서버가 공유 파일 시스템을 사용하는 경우에 적합함
2. EFS Regional vs One Zone
   - EFS는 데이터를 저장하는 방식에 따라 Regional과 One Zone으로 구분됨
   - Regional
     - 여러 AZ에 걸쳐 데이터를 중복 저장
     - 하나의 AZ에 장애가 발생해도 다른 AZ를 통해 접근 가능
     - 높은 가용성과 내구성이 필요한 환경에 적합
     - 일반적으로 권장되는 구성
   - One Zone
     - 하나의 AZ에 데이터 저장
     - Regional보다 비용 효율적인 선택지
     - AZ 장애에 대한 복원력이 낮음(Regional에 비해)
     - 단일 AZ 환경이나 비용을 우선하는 워크로드에 적합
   - 시험 판단 기준
     - Multi-AZ, High Availability, AZ 장애 대응 -> Regional
     - Single AZ, 비용 절감, 낮은 가용성 요구 -> One Zone
   + EFS는 Regional Service지만, inter-region VPC peering connection을 통해 타 리전에서도 접근 가능하게 만들 수 있음
3. EFS Performance Modes
   1. General Purpose
      - 작업당 지연 시간이 낮음
      - 일반적인 애플리케이션에 적합
      - 웹 서버, CMS, 사용자 홈 디렉터리 등
      - 대부분의 일반적인 워크로드에 권장됨
   2. Max I/O
      - 대규모 병렬 처리 워크로드를 위한 기존 성능 모드
      - General Purpose보다 작업당 지연 시간이 길 수 있음
      - 대규모 데이터 처리에 활용되던 방식
      - AWS에서는 현재 General Purpose를 권장하고 있으며, Max I/O는 이전 세대의 성능 모드임. One Zone과 Elastic Throughput 구성에서는 Max I/O가 지원되지 않음
4. EFS Throughput Modes
   - Performance modes와 서로 다른 설정임
   - Performance mode는 파일 시스템의 작업 성능 특성을 정하는 것이고, Throughput은 파일 시스템이 제공할 수 있는 처리량을 설정하는 것임
   1. Bursting Throughput
      - 파일 시스템에 저장된 데이터 양에 따라 기본 처리량이 결정되고, 사용하지 않은 처리량 크레딧을 축적하여 일시적으로 높은 처리량을 사용할 수 있는 방식
      - 평소에는 기본 성능으로 작동하다가 모아두었던 크레딧을 필요할 때 사용하여 더 높은 처리량을 확보하는 방식
      - 특징
        - 저장 데이터 크기에 따라 기본 처리량 결정
        - 크레딧을 사용하여 일시적인 성능 증가 가능
        - 데이터가 많을수록 기본 처리량도 증가함
   2. Provisioned Throughput
      - 저장 데이터 크기와 관계없이 필요한 처리량을 직접 지정하는 방식
      - 파일 시스템의 저장 용량은 작아도 괜찮지만 지속적으로 높은 처리량이 필요한 경우에 적합
      - 특징
        - 필요한 Throughput을 직접 설정
        - 저장 용량이 작아도 높은 처리량 확보 가능
        - 지정한 처리량에 대한 추가 비용 발생 가능
   3. Elastic Throughput
      - 워크로드의 실제 사용량에 맞춰 처리량을 **자동으로 확장하거나 축소**하는 방식
      - 특징
        - 사용량에 따라 **자동 조정**
        - 트래픽 변동이 큰 워크로드에 적합
        - 처리량을 **직접 예측하고 설정하는 부담 감소**
   - 시험 판단 기준
     - 저장 용량이 작지만 높은 Throughput이 지속적으로 필요 -> Provisioned
     - 예측하기 어려운 트래픽 변동 -> Elastic
     - 일반적인 용량 기반 처리량 및 크레딧 활용 -> Bursting
   - 현재 AWS는 대부분의 워크로드에서 General Purpose(Performance mode)와 Elastic Throughput(Throughput mode) 조합을 권장함
  
5. EFS Storage Classes
   - 저장 데이터의 접근 빈도에 따라 Storage Class를 구분할 수 있음(S3의 Storage Class 체계와 유사)
     1. EFS Standard
        - 낮은 지연 시간
        - 빈번하게 접근하는 활성 데이터
        - 기본 저장 클래스
     2. EFS IA(Infrequent Access)
        - 저장 비용 절감
        - 접근 시 별도 접근 비용 발생
        - 접근 지연 시간은 Standard보다 긺
     3. EFS Archive(Elastic Throughput 구성에서만 지원 가능)
        - 장기 보관 데이터
        - 낮은 저장 비용
        - IA보다 접근 빈도가 낮은 데이터에 적합
     - Lifecycle Management
       - Lifecycle Management를 통해 데이터의 접근 빈도에 따라 Storage Class를 자동으로 변경할 수 있음
       
6. EFS Mount Target(2~3순위 중요도)
   - EFS를 EC2에서 사용하려면 Mount Target을 통해 파일 시스템에 접근해야 함
   - 즉, Mount Target은 EFS에 접근하기 위한 네트워크 Endpoint임
   - 주요 특징
     - VPC 내부에 생성
     - NFS 접근을 위한 IP 주소 제공
     - Regional EFS는 각 AZ에 Mount Target 생성 가능
     - EC2는 일반적으로 같은 AZ의 Mount Target을 통해 접근
     - Security Group을 통해 접근 제어
   - EC2와 Mount Target의 연결을 위해서는 추가적인 설정도 필요함
     - EC2의 SG: 아웃바운드 NFS TCP 2049 허용
     - EFS Mount Target SG: 인바운드 NFS TCP 2049를 EC2 SG에서 허용
     - 시험에서 EFS 연결이 되지 않는 문제를 제시한다면 TCP 2049와 SG 설정을 떠올리면 됨

7. EFS 접근 제어 체계
   - 네트워크 접근 제어 → Security Group / Network ACL
   - AWS 리소스 접근 제어 → IAM
   - 파일 및 디렉터리 접근 제어 → POSIX Permissions(User and Group-level Permissions)
   - 애플리케이션별 접근 경로 및 사용자 강제 지정 → EFS Access Point

# Amazon FSx
1. Amazon FSx란?
   - AWS에서 제공하는 완전관리형 파일 시스템 서비스
   - EFS와 마찬가지로 File Storage이지만, 다양한 파일 시스템 기술을 AWS에서 관리형 서비스로 제공한다는 점이 특징
   - FSx는 네 가지 주요 유형으로 구분됨
     1. **FSx for Windows File Server**
     2. **FSx for Lustre**
     3. FSx for NetApp ONTAP(중요도 낮음)
     4. FSx for OpenZFS(중요도 낮음)
2. FSx for Windows File Server
   - Windows 기반 애플리케이션에서 공유 파일 시스템이 필요할 때 사용하는 서비스
   - 핵심 특징
     - Windows 네이티브 파일 시스템
     - SMB 프로토콜 지원
     - Microsoft Active Directory 통합
     - Windows 기반 애플리케이션과 호한
     - 여러 Windows 서버에서 파일 공유 가능
   - 대표적 사용 사례
     - **Windows 파일 서버 마이그레이션**
     - 기업 내 부서별 파일 공유
     - Windows 기반 애플리케이션
     - 사용자 홈 디렉터리
     - Windows 기반 VDI 환경
   - 시험 판단 기준
     - **Windows-based** application
     - SMB protocol
     - Microsoft **Active Directory**
     - **Windows** File Server migration
     - Shared **Windows** file system
     - NTFS(Microsoft Windows에서 사용하는 대표적인 파일 시스템)
     - DFS(Windows 환경에서 사용하는 분산 파일 시스템 기술) 기반 파일 공유
3. FSx for Lustre
   - 고성능 병렬 파일 시스템
   - 대규모 데이터를 매우 빠르게 처리해야 하는 환경에서 사용
   - 대표 특징
     - 고성능 파일 시스템
     - Linux 기반 워크로드
     - 대규모 병렬 처리
     - HPC(High Performance Computing)에 적합
     - S3와 데이터 저장소 통합 기능
   - 대표 사용 사례
     - 머신 러닝(ML)
     - 과학 및 공학 시뮬레이션
     - 영상 처리
     - 금융 모델링
     - 고성능 컴퓨팅
   - FSx for Lustre와 S3의 연동
     - FSx for Lustre는 S3를 데이터 저장소로 활용할 수 있음(S3의 대규모 데이터 저장 능력과 Lustre의 고성능 파일 처리 능력을 결합한 것)
     - 시험 판단 기준
       - HPC
       - ML
       - High-performance parallel file system
       - Large-scale data processing
       - Linux-based high-performance storage
4. FSx 4가지 유형 비교
   - Windows File Server -> Windows 기반, SMB 포로토콜 활용
   - Lustre -> Lustre 기반, Linux 환경 기반, 고성능/대규모 병렬 처리 전문(HPC, ML에 적합)
   - NetApp ONTAP -> ONTAP 기반, NetApp 마이그레이션에 적합
   - OpenZFS -> ZFS 마이그레이션에 적합
5. EFS vs FSx
   - EFS는 범용 공유 파일 시스템인 반면 FSx는 특정 파일 시스템에 맞는 기능 제공
   - 여러 EC2의 파일 공유가 필요할 때에는 EFS, Windows 파일서버나 HPC등 특정 목적에 맞는 파일 스토리지가 필요한 경우에는 FSx가 적합
   - 시험 판단 기준
     - Linux 서버 간 일반적인 파일 공유 → EFS
     - Windows와 SMB → FSx for Windows
     - 대규모 HPC 및 병렬 처리 → FSx for Lustre
     - 기존 NetApp 환경 이전 → FSx for NetApp ONTAP
     - 기존 ZFS 환경 이전 → FSx for OpenZFS

# AWS Storage Gateway
1. AWS Storage Gateway란?
   - 온프레미스 환경과 AWS 클라우드 스토리지를 연결하는 하이브리드(온프레미스와 클라우드를 함께 사용하는 환경) 스토리지 서비스
  
2. Storage Gateway의 세 가지 핵심 유형
   1. File Gateway(파일 인터페이스)
      - NFS/SMB
      - 파일을 S3 객체로 저장
      - 온프레미스 파일 서버와 S3 연동
   2. Volume Gateway(블록 인터페이스)
      - iSCSI
      - 온프레미스 애플리케이션에 블록 스토리지 제공
      - Cached / Stored 방식
   3. Tape Gateway(가상 테이프 방식)
      - 기존 백업 소프트웨어와 연동
      - Virtual Tape Library
      - 장기 백업 및 아카이빙

3. File Storage(파일 인터페이스)
   - 온프레미스 애플리케이션이 NFS 또는 SMB를 통해 파일을 읽고 쓸 수 있도록 하면서 데이터를 AWS 스토리지에 저장하는 방식
   - 대표 특징
     - NFS 및 SMB 지원
     - S3와 파일 인터페이스 연결
     - 로컬 캐싱 지원
     - 기존 파일 기반 애플리케이션을 AWS와 연동
   - 기존 애플리케이션을 수정하지 않고 데이터를 S3에 저장하고 싶다면 S3 File Gateway를 고려할 수 있음

4. Volume Gateway(블록 인터페이스)
   - 온프레미스 애플리케이션에 iSCSI 기반 블록 스토리지를 제공
   1. Cached Volumes
      - 주요 데이터는 AWS S3에 저장하고, 자주 사용하는 데이터만 온프레미스에 캐싱하는 방식
      - 특징
        - S3가 주요 데이터 저장소
        - 자주 사용하는 데이터는 로컬 캐시에 유지
        - 온프레미스 저장 공간 요구량이 감소함 -> 공간적 여유가 생김
        - 자주 접근하는 데이터에 낮은 지연 시간 제공(by Caching)
   2. Stored Volumes
      - 주요 데이터는 온프레미스에 저장하고, AWS S3에 비동기적으로 백업하는 방식
      - 특징
        - 온프레미스가 주요 데이터 저장소
        - 로컬에서 낮은 지연 시간으로 전체 데이터에 접근 가능
        - S3에 EBS Snapshot 형태로 비동기 백업
        - 재해 복구에 활용 가능

5. Tape Gateway(2~3순위 중요도)
   - 기존 물리적 테이프 백업 시스템을 AWS 클라우드로 확장하는 서비스
   - 기업에서 장기간 테이프를 이용해 백업 데이터를 보관해왔지만, 물리적 테이프의 문제(관리, 물리적 저장 공간 필요, 장기 보관 및 관리 비용, 백업 인프라 운영 부담 등) 존재
   - 이 경우 Tape Gateway를 활용할 수 있음
   - 특징
     - Virtual Tape Library
     - 기존 백업 소프트웨어와 호환
     - S3 및 Glacier 계열 스토리지와 연동
     - 장기 백업 및 아카이빙
  - 시험 판단 기준
    - Existing tape backup infrastructure
    - Virtual Tape Library
    - Long-term backup
    - Replace physical tapes
    - Archive backup data

+ 파일 시스템 및 스토리지 기술 용어 모음
  - NTFS(New Technology File System): Windows 기본 파일 시스템 -> FSx for Windows 관련
  - NFS(Network File System): Linux/Unix 환경의 네트워크 파일 공유 -> EFS
  - Lustre: 대규모 데이터 처리, HPC -> FSx for Lustre
  - ONTAP: 기업용 파일 스토리지, 데이터 관리: FSx for NetApp ONTAP
  - ZFS(Zettabyte File System): 데이터 무결성, Snapshot 등 -> FSx for OpenZFS
  - POSIX(Portable Operating System Interface): Unix/Linux 계열 표준 인터페이스 및 권한 체계 -> EFS

+ 네트워크 파일 공유 프로토콜
  - SMB(Server Message Block): Windows 파일 공유 -> FSx for Windows
  - NFS(Network File System): Linux/Unix 파일 공유 -> EFS
  - iSCSI(Internet Small Computer Systems Interface): 네트워크 기반 Block Storage -> Volume Gateway
  - Lustre Protocol: HPC, 병렬 파일 처리 -> FSx for Lustre

+ Storage Gateway 관련 용어
  - iSCSI: IP 네트워크를 통한 블록 스토리지 접근 프로토콜 -> Volume Gateway
  - VTL(Virtual Tape Library): 가상 테이프 라이브러리 -> Tape Gateway
  - Cached Volume: 주요 데이터는 S3, 자주 쓰는 데이터는 로컬 캐시
  - Stored Volume: 주요 데이터는 온프레미스, AWS에 백업
  - NFS / SMB: 네트워크 파일 공유 프로토콜 -> File Gateway
