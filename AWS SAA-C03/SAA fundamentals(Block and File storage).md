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
     5. 
