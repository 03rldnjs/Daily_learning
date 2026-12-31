# Block vs File vs Object Storage(블록 vs 파일 vs 객체)
1. Block Storage
   - 데이터를 일정한 크기의 블록 단위로 나누어 저장하는 방식
   - 각 블록은 개별적으로 관리되며, 운영체제는 이러한 블록을 하나의 디스크처럼 인식할 수 있음
   - 대표적 특징
     - 블록 단위로 데이터 저장 및 접근
     - 운영체제에서 파일 시스템을 생성하여 사용 가능
     - 일반적으로 낮은 지연 시간과 높은 I/O 성능
     - 데이터베이스 및 운영체제 디스크에 적합
   - 대표 AWS 서비스: Amazon EBS(Elastic Block Store)
2. File Storage
   - 데이터를 파일과 디렉터리 구조로 저장하는 방식
   - Windows나 Linux에서 일반적으로 사용하는 파일 시스템과 유사한 구조
   - 대표적 특징
     - 파일 및 디렉터리 단위로 데이터 관리
     - **계층적 디렉터리** 구조
     - **여러 서버가 동일한 파일 시스템에 접근 가능**
     - NFS 또는 SMB 등의 프로토콜 사용
   - 대표 AWS 서비스: Amazon EFS, Amazon FSx
   - 여러 인스턴스가 동일한 파일을 공유해야 하는 상황일 때 적합
3. Object Storage(객체 스토리지)
   - 데이터를 객체(Object) 단위로 저장하는 방식
   - 각 객체의 구성요소
     - Data: 실제 데이터
     - Meta Data: 객체에 관한 정보
     - Unique Identifier: 객체를 식별하는 고유 키
   - 대표적 특징
     - 객체 단위로 데이터 저장
     - 대규모 비정형 데이터 저장에 적합
     - HTTP API 등을 통해 접근
     - 일반적인 파일 시스템처럼 디렉터리 구조를 직접 사용하는 방식은 아님
   - 대표 AWS 서비스: Amazon S3
Bucket: my-storage
Objects:
 ├── images/photo.jpg
 ├── videos/training.mp4
 └── documents/report.pdf
-> images/ 등이 디렉터리처럼 보이지만 실제로는 객체 키에 포함된 Prefix임(계층형 구조가 아니지만 흉내낼 수 있음)
4. 세 가지 스토리지 비교
| 비교 항목 |	Block |	File	| Object |
| 데이터 단위 |	블록	| 파일	| 객체 |
| 접근 방식	| 블록 디바이스 |	파일 시스템	 | API |
| 대표 서비스	| EBS	| EFS, FSx |	S3 |
| 주요 용도	| DB, OS 디스크	| 파일 공유	| 백업, 이미지, 동영상 |
| 공유 방식	| 일반적으로 단일 인스턴스	| 여러 인스턴스 공유	| API를 통한 접근 |

SAA 사례형 문항 판단 기준
- EC2에 연결하는 고성능 디스크 -> EBS
- 여러 EC2가 동일한 파일 공유 -> EFS
- 대규모 이미지 및 동영상 저장 -> S3
- Windows 팡리 공유 및 SMB -> FSx for Windows File Server
- 고성능 HPC 파일 시스템 -> FSx for Lustre
- 온프레미스와 AWS 간 스토리지 연동 -> Storage Gateway

# Amazon EBS
1. Amazon EBS란?
   - EC2 인스턴스에 연결하여 사용하는 Block Storage 서비스
   - 쉽게 말해, EC2에 연결하는 가상 하드디스크
   - 주요 특징
     - Block Storage 방식
     - EC2 인스턴스에 연결하여 사용
     - 영구적인 데이터 저장 가능
     - 다양한 성능 및 용량 옵션 제공
     - Snapshot을 통한 백업 및 복구 가능
     - KMS를 이용한 암호화 지원
   - 필수 특징
     1. AZ 종속성
        - EBS Volume은 특정 AZ에 생성됨
        - 따라서 EC2와 EBS가 서로 다른 AZ에 있다면 직접 연결할 수 없음
        - 다른 AZ에서 사용하고 싶다면 직접 연결은 불가하고 Snapshot을 복사하여 사용하거나 EC2와 동일한 AZ에 새로운 Volume을 생성해야 함
     2. EC2와 독립적인 수명 주기
        - EBS는 EC2 인스턴스와 별도로 관리할 수 있음
        - EC2를 Stop하거나 Terminate 하더라도 EBS Volume을 유지할 수 있음
        - 다만 Root Volume은 기본적으로 EC2를 종료하면 삭제되도록 설정되어있는 경우가 많음 -> DeleteOnTermination 설정을 확인하여 조정
     3. 영구적인 스토리지
        - EBS는 EC2의 Instance Store와 달리 인스턴스가 중지되거나 재시작되어도 데이터가 유지됨
        - 따라서 데이터베이스, 운영체제, 애플리케이션 데이터 등에 적합함
2. EBS Volume Types
   - EBS는 크게 두가지 범주로 구분할 수 있음
     - SSD-backed: IOPS 중심의 워크로드
     - HDD-backed: 대용량 처리량 중심의 워크로드
     1. General Perpose SSD
        - 대표적으로 gp3와 gp2가 있음
        - gp3: 비용 효율적인 범용 SSD, IOPS와 Throughput 독립 설정
        - gp2: 용량에 따라 성능이 증가하는 이전 세대 범용 SSD
        - 대부분의 일반적인 EC2 워크로드에 적합
          - 일반 애플리케이션, 부트 볼륨(boot volume), 개발 및 테스트 환경, 일반적인 데이터베이스
        - gp3의 기본 성능
          - IOPS: 3000
          - Throughput: 125MiB/s
          - 최대 IOPS: 16000
          - 최대 Throughput: 1000MiB/s
          - 기본 성능 보다 높은 IOPS와 Throughput이 필요한 경우 별도 설정 가능
        - gp2
          - Volume 크기에 따라 성능이 증가함
            - 용량이 클수록 기본 IOPS 증가
            - 작은 Volume은 Burst 성능 활용 가능
            - gp3보다 성능 설정의 유연성이 낮음
          - 시험헤서는 일반적으로 gp3를 범용 SSD의 대표 선택지로 기억하면 됨
     2. Provisioned IOPS SSD
        - 높은 IOPS와 일관된 성능이 필요한 워크로드에 적합
          - 대규모 관계형 데이터베이스
          - 고성능 데이터베이스
          - I/O 집약적인 애플리케이션
          - 지연 시간과 성능 일관성이 중요한 워크로드
        - 대표적으로 io1과 io2가 있음
        - io1: Provisioned IOPS 지원
        - io2: 높은 내구성과 향상된 성능 및 안정성(io2 Block Express -> 높은 IOPS와 Throughput을 요구하는 대규모 워크로드에 적합)
        - 시험 중요 표현(about io2)
          - High IOPS
          - I/O intensive database
          - Consistent and predictable performance
          - Mission-critical database
     3. Throughput Optimized HDD (st1)
        - 대용량 데이터를 순차적으로 읽고 쓰는 워크로드에 적합
        - 대표 사례
          - 로그 처리
          - 빅데이터 처리
          - 데이터 웨어하우스
          - 대규모 순차적 데이터 처리
        - 높은 IOPS보다 높은 Throughput에 초점이 맞추어져 있음
     4. Cold HDD (sc1)
        - 접근 빈도가 낮고 대용량 데이터를 저렴하게 저장해야 할 때 사용
        - 대표 사례
          - 접근 빈도가 낮은 데이터
          - 대규모 순차적 데이터 처리
          - 비용을 최소화해야 하는 HDD 기반 워크로드
        - 단, sc1은 SSD보다 성능이 낮으며 부트 볼륨으로 사용할 수 없음
   - 시험 구분 방법
     - 일반적인 워크로드 -> gp3
     - 높은 IOPS -> io2
     - 높은 Throughput 및 순차적 처리 -> st1
     - 낮은 비용과 낮은 접근 빈도 -> sc1
3. EBS Copying, sharing and Encryption
   1. EBS Volume Sharing
      - 기본적으로 하나의 EBS Volume은 한 번에 하나의 EC2 인스턴스에 연결하여 사용함
      - 다만 EBS Multi-Attach라는 예외가 존재
      - io1 또는 io2 Volume은 Multi-Attach 기능을 통해 동일한 AZ에 있는 여러 EC2 인스턴스에 동시에 연결할 수 있음(하나의 EBS를 여러 EC2 인스턴스에 동시 연결)
      - 대표적 특징
        - 여러 EC2 인스턴스에서 하나의 Volume에 접근
        - 동일한 AZ 내에서 사용
        - Multi-Attach가 지원되는 io1/io2 Volume에서 사용(모든 EBS 유형에서 지원되는 것이 아님)
        - 클러스터 인식 파일 시스템 및 애플리케이션 수준의 동시 접근 제어가 필요할 때 사용
      - 단, Multi-Attach가 여러 EC2에서 일반적인 파일 시스템을 안전하게 공유하도록 자동으로 만들어 주는 기능은 아님
      - 일반적인 파일 공유가 목적이라면 EFS가 더 적합
   2. EBS Snapshot
      - EBS Volume의 특정 시점 데이터를 백업하는 기능
      - 핵심 특징
        - EBS Volume의 백업 생성
        - Incremental Backup 방식 (증분식 저장)
        - Snapshot을 통해 다른 AZ에서 새로운 Volume 생성 가능
        - 다른 리전으로 복사 가능
        - 다른 AWS 계정과 공유 가능
      - Incremental Backup(증분식 백업)이란?
        - 첫 번째 Snapshot은 기존 데이터의 백업을 생성함
        - 이후 Snapshot에서는 이전 Snapshot 이후 변경된 블록을 중심으로 저장
        - Day 1: Snapshot A
          └── 초기 데이터 백업
          Day 2: Snapshot B
          └── 변경된 데이터 백업
          Day 3: Snapshot C
          └── 추가 변경 데이터 백업
        - 매번 전체 데이터를 다시 저장하는 것이 아니라 변경된 블록만 저장하는 방식이라 더 효율적임
        - 또한 이전 Snapshot을 삭제하더라도 다른 Snapshot의 복구 가능성에 영향을 미치지 않음(Day 1의 Snapshot A를 삭제해도 Snapshot B와 C는 그대로 복구 가능함)
   3. EBS Encryption
      - EBS는 AWS KMS를 활용하여 암호화할 수 있음
      - 암호화 대상
        - EBS Volume에 저장된 데이터
        - Volume과 EC2 사이의 데이터 전송
        - Snapshot
        - Snapshot에서 생성되는 암호화 Volume
      - EBS 암호화의 주요 특징
        1. KMS Key를 활용한 암호화
        2. 암호화된 Snapshot 생성
        3. 암호화된 Snapshot을 복사할 때 다른 KMS Key 사용 가능
        4. 암호화된 Snapshot에서 새로운 암호화 Volume 생성 가능
      - 기존에 암호화되지 않았던 EBS를 암호화하려면?
        - 만들 때 암호화되지 않았던 EBS에 암호를 설정할 수는 없음
        - 따라서 동일한 데이터를 지닌 EBS가 암호화되기를 원한다면 Snapshot을 암호화한 후 새 EBS를 생성하는 방법밖에 없음(이렇게 만들면 EBS가 암호화된 상태가 됨)
        - 절차
        - Unencrypted EBS Volume
                   ↓
            Create Snapshot
                   ↓
      Copy Snapshot with Encryption
                   ↓
          Encrypted Snapshot
                   ↓
          Create New EBS Volume
                   ↓
         Encrypted EBS Volume
   4. EBS Snapshots and DLM(Data Lifecycle Manager)
      - DLM은 EBS Snapshot 및 AMI의 생성과 보존을 자동화하는 기능
      - 백업 정책을 설정해 둔 후 자동으로 백업을 관리하는 서비스
      - DLM 주요 기능
        - EBS Snapshot 자동 생성
        - Snapshot 보존 기간 관리
        - 오래된 Snapshot 자동 삭제
        - AMI 생성 및 관리 정책 지원
      - 예시
      - Snapshot Policy
        Frequency(생성 빈도): Every 24 hours
        Retention(보관 기간): 7 days
        결과:
        매일 Snapshot 생성
        7일이 지난 Snapshot은 정책에 따라 정리
      - DLM과 AWS Backup의 차이
        - DLM은 EBS Snapshot 및 AMI 수명 주기 관리에 집중하는 반면, AWS Backup은 여러 AWS 서비스의 백업을 중앙에서 관리함
        - 시험 판단 기준
          - EBS Snapshot 자동 생성 및 보존 정책 -> DLM
          - 여러 AWS 서비스의 백업을 중앙에서 통합 관리 -> AWS Backup
   5. EC2 Instance Store Volumes
      - EC2 호스트에 **물리적으로** 연결된 로컬 스토리지
      - 특징
        - EC2 호스트에 **직접 연결된 로컬 스토리지**
        - **매우 높은 I/O 성능** 제공 가능
        - **EC2 인스턴스 유형에 따라 제공 여부 및 용량이 다름**
        - 인스턴스 수명과 하드웨어 장애에 종속됨
        - 장기적인 데이터 보관 용도로 적합하지 않음
        - EC2가 stop되면  Instance Store에 있던 데이터도 손실됨(reboot에서는 데이터 유지)
      - 사용 상황
        - 임시 캐시
        - 버처
        - 임시 데이터 처리
        - 분산 처리 시스템의 임시 작업 공간
        - 재생성할 수 있는 데이터
      - 대규모 데이터 처리 과정에서 임시 파일을 빠르게 읽고 써야 한다면 Instance Store 사용이 유리할 수 있음
   6. Using RAID with EBS(3순위 중요도)
      - 여러 디스크를 하나의 논리적 스토리지처럼 구성하는 기술
      - RAID 0과 RAID 1로 구분됨
        1. RAID 0 - Striping
           - 여러 디스크에 데이터를 분산하여 저장
           - 2개의 EBs Volume을 RAID 0으로 구성하면 데이터를 분산하여 읽고 쓸 수 있음
           - 특징
             - 성능 향상
             - 여러 Volume의 IOPS 및 Throughput을 결합
             - 장애 허용 기능 없음
             - Volume 하나라도 장애가 발생하면 전체 데이터에 문제가 발생할 수 있음
        2. RAID 1 - Mirroring
           - 동일한 데이터를 여러 디스크에 복제하여 저장
           - 특징
             - 데이터 중복성 확보
             - 하나의 Volume 장애에 대비 가능
             - 쓰기 성능은 일반적으로 RAID 0보다 불리한 편
             - 동일한 데이터를 여러 Volume에 저장하므로 저장 공간 효율이 낮음
        - ex. 100GB EBS Volume 2개를 사용한다면 RAID 0은 총 200GB 사용 가능하고 RAID 1은 총 100GB 사용 가능함
        - 성능 향상을 원하면 RAID 0, 데이터 복제와 디스크 장애 대응을 원하면 RAID 1
