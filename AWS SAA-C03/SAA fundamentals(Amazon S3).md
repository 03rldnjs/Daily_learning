# Amazon S3
- 학습 우선 순위
  1. S3 Storage class, Bucket Policy and IAM Policy, Versioning, Replication, Lifecycle, Encryption
  2. MFA Delete, Multipart Upload, CORS, Server Access Logging, S3 Data consistency model
  3. Glacier Select

# Amazon S3란?
- 스토리지 유형: 객체 스토리지(Object Storage)
- 데이터 저장 단위: 객체 단위(Object)
- 저장 위치: Bucket(객체를 담는 곳)
- 식별 방식: Object Key(Key-value 형식 활용)
- 최대 객체 크기: 5TB
- 내구성: 99.999999999(11 9s)

# S3 Storage Classes
- 문제에서 자주 제시하는 조건
  - 데이터에 얼마나 자주 접근하는가?
  - 즉각적인 접근이 필요한가?
  - 데이터를 얼마나 오래 보관해야 하는가?
  - AZ 장애에도 데이터를 보호해야 하는가?
  - 저장 비용과 검색 비용 중 무엇을 최적화해야 하는가?

- 주요 스토리지 클래스 비교
  - S3 Standard - 자주 접근하는 데이터, 밀리초의 접근 속도, 3개 이상의 AZ에 보관
  - S3 Intelligent-Tiering - 접근 패턴이 불규칙하거나 불확실, 밀리초~(계층별 상이), 3개 이상의 AZ에 보관
  - S3 Standard-IA - 자주 접근하진 않지만 접근시 즉각 접근 가능해야 할 때, 밀리초의 접근 속도, 3개 이상의 AZ에 보관
  - S3 One Zone-IA - 자주 접근하지 않으면서 재생성 가능한 데이터, 밀리초의 접근 속도, 1개의 AZ에 보관(One Zone)
  - S3 Glacier Instant Retrieval - 거의 접근하지 않는 아카이브 데이터지만 즉각 접근이 필요한 데이터, 밀리초의 접근 속도, 3개 이상의 AZ에 보관
  - S3 Glacier Flexible Retrieval - 장기 보관 및 간헐적 검색, 수분~수시간의 접근 속도, 3개 이상의 AZ에 보관
  - S3 Glacier Deep Archive - 매우 장기적인 데이터 보관, 매우 저렴한 비용, 수시간~48시간의 접근 속도, 3개 이상의 AZ에 보관
  - S3 Express One Zone - 매우 낮은 지연 시간과 높은 요청 처리량이 필요한 데이터, 단 하나의 AZ에 보관, 한 자릿수 밀리초, 1개의 AZ에 보관

- 각 클래스의 선택 기준
① S3 Standard
  - 자주 접근하는 데이터
  - 웹사이트 이미지, 동영상, 애플리케이션 데이터
  - 높은 가용성과 빠른 접근이 필요한 경우
② S3 Intelligent-Tiering
  - 데이터 접근 빈도를 예측하기 어려운 경우
  - 접근 패턴에 따라 자동으로 저장 계층을 변경
  - 별도의 Lifecycle 규칙을 일일이 설계하지 않고 비용을 최적화하고 싶은 경우
  중요한 특징:
    - 객체 접근 패턴을 모니터링함
    - 접근이 줄어들면 저렴한 계층으로 이동함
    - 접근 패턴이 다시 증가하면 적절한 접근 계층으로 이동함
    - 모니터링 및 자동화 요금이 발생하지만, Intelligent-Tiering **내부 계층 간 이동에는 별도의 검색 요금이 없음**
③ S3 Standard-IA
  - 접근 빈도는 낮음.
  - 필요할 때 즉시 접근해야 함.
  - 여러 AZ에 데이터가 저장되어 AZ 장애에 대한 복원력을 확보해야 함.
  주의할 점:
    - 최소 보관 기간: 30일
    - 최소 청구 객체 크기: 128KB
    - 데이터 검색 요금 발생
    예시: 과거 백업 데이터, 장기 보관이 필요한 업무 자료.

④ S3 One Zone-IA
  Standard-IA와 유사하지만 데이터를 하나의 AZ에만 저장
  - 저장 비용이 더 저렴함.
  - AZ 장애에 취약함.
  - 재생성할 수 있는 데이터에 적합 -> AZ 장애 발생시 복구가 불가할 수 있으므로 
    예시: 다른 곳에 원본이 존재하는 백업 데이터 또는 재생성 가능한 데이터.

⑤ S3 Glacier Instant Retrieval
  - 장기 보관 데이터
  - 분기별 정도로 접근
  - 접근 시 밀리초 단위로 즉시 조회 가능
    Standard-IA보다 저장 비용을 줄일 수 있지만 데이터 검색 비용이 더 높을 수 있음

⑥ S3 Glacier Flexible Retrieval
  - 자주 접근하지 않는 아카이브 데이터
  - 검색에 수분에서 수시간을 허용할 수 있음
  - 데이터를 조회하기 전에 Restore 작업 필요
  대표적인 검색 옵션:
    - Expedited: 검색 소요시간 1~5분
    - Standard: 검색 소요시간 3~5시간
    - Bulk: 검색 소요시간 5~12시간

⑦ S3 Glacier Deep Archive
  - 매우 장기적인 데이터 보관
  - 거의 접근하지 않는 데이터
  - 검색 시간이 길어도 괜찮은 경우  
  대표적인 검색 시간:
    - Standard: 약 12시간
    - Bulk: 약 48시간
    최소 보관 기간은 180일

    시험에서의 핵심: Glacier Flexible Retrieval과 Deep Archive는 일반적인 S3 객체처럼 즉시 조회할 수 없음 먼저 Restore 작업을 수행해야 함

⑧ S3 Express One Zone
  - 매우 높은 요청 처리량과 낮은 지연 시간이 필요한 경우
  - 단일 AZ에 데이터를 저장
  - 일반적인 S3 Standard와 다른 특수한 성능 중심 클래스
  -> 일반적인 사용 사례(일반적인 백업, 아카이빙 등)에서 선택되는 클래스는 아님

사례형 문제 판단 예시
- 자주 접근하고 빠른 응답이 필요하다 → Standard
- 접근 빈도를 예측하기 어렵다 → Intelligent-Tiering
- 드물게 접근하지만 즉시 조회해야 한다 → Standard-IA
- 드물게 접근하며 단일 AZ 저장도 허용된다 → One Zone-IA
- 분기별 접근하며 즉시 조회해야 한다 → Glacier Instant Retrieval
- 몇 시간 기다려도 되며 장기 보관해야 한다 → Glacier Flexible Retrieval
- 수십 시간 기다려도 되며 가장 저렴한 장기 보관이 중요하다 → Deep Archive

최소 보관 기간 암기 tip
- Standard나 Intelligent Tiering -> 없음
- IA가 붙은 서비스 -> 30일
- Glacier가 붙은 서비스 -> 90일, Deep Archive만 예외적으로 180일

# IAM Policies, Bucket Policies and ACLs
1. IAM Policy
  - 사용자, 그룹, 역할 등의 IAM Identity에 부여하는 정책
예시: IAM Role에 S3 객체를 읽을 권한 부여
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*"
}

2. Bucket Policy
  - S3 Bucket 자체에 연결하는 Resource-based Policy
  - 특정 IAM 사용자나 Role뿐만 아니라 다른 AWS 계정, 특정 서비스 등에 버킷 접근 권한을 부여할 수 있음
예시:다른 AWS 계정의 IAM Role에 버킷 접근 권한을 부여하는 경우

{
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:root"
  },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*"
}
Principal -> 어떤 주체에게 권한을 부여할 것인지 명시

Cross-account Access(교차 계정 접근)
다른 AWS 계정의 IAM 사용자 또는 Role이 S3 Bucket에 접근하도록 허용하려면 양쪽 계정의 권한 설정을 고려해야 함.
- 버킷 소유 계정: Bucket Policy에서 외부 AWS 계정의 Principal에 접근 권한 부여.
- 외부 계정: 접근하는 IAM 사용자 또는 Role에 필요한 IAM Policy 연결.
- Bucket Policy에서 외부 계정의 Root Principal을 지정하면 해당 계정에 권한을 위임하는 의미이며, 계정 내 모든 사용자에게 무조건 접근 권한이 부여되는 것은 아님.

시험 핵심
교차 계정 접근에서는 Resource-based Policy와 Identity-based Policy의 관계를 이해해야 함.

3. ACL(Access Control List)
버킷 또는 개별 객체에 대한 접근 권한을 부여하는 방식
과거에는 다른 AWS 계정에 객체 접근 권한을 부여하는데 자주 사용되었지만, 현재는 Bucket Policy나 IAM Policy를 사용하는 방식이 권장되어 Legacy 서비스로 분류되기도 함
- 관련 최신 정보
  - 신규 S3 버킷은 기본적으로 ACL이 비활성화되어 있음
  - S3 Object Ownership의 Bucket owner enforced 설정을 사용하면 ACL이 비활성화 됨
  - ACL이 비활성화되면 접근 권한은 IAM Policy 및 Bucket Policy 등의 정책으로 관리함

SAA 시험 핵심
1. 다른 AWS 계정에 S3 Bucket 접근 권한을 부여해야 한다 → Bucket Policy 고려.
2. 특정 IAM Role이 S3 객체를 읽도록 해야 한다 → IAM Policy 고려.
3. ACL을 사용하지 않는 최신 S3 환경을 구성한다 → Bucket owner enforced.
4. 명시적 Deny는 Allow보다 우선한다.

# S3 Block Public Access

S3 Bucket 또는 AWS 계정 수준에서 공개 접근을 차단하는 보안 기능

주요 특징
- Public ACL을 통한 공개 접근 차단
- Public Bucket Policy를 통한 공개 접근 차단
- 버킷 수준 및 계정 수준에서 설정 가능
- 계정 수준의 Block Public Access 설정은 해당 계정의 버킷에도 적용됨
- 기존에 설정된 ACL이나 Bucket Policy가 있더라도 Block Public Access 설정에 의해 공개 접근이 제한될 수 있음

주요 설정 항목
- BlockPublicAcls: 새로운 Public ACL 생성 차단
- IgnorePublicAcls: 기존 Public ACL 무시
- BlockPublicPolicy: Public Bucket Policy 설정 차단
- RestrictPublicBuckets: Public Bucket Policy가 적용된 버킷에 대한 공개 접근 제한

시험 핵심
- S3 Bucket이 실수로 공개되는 것을 방지해야 한다 → Block Public Access
- ACL과 Bucket Policy는 접근 권한을 설정하는 기능
- Block Public Access는 공개 접근을 제한하는 추가 보안 계층

# S3 Presigned URL
AWS 자격 증명이 없는 사용자에게도 특정 S3 객체에 제한된 시간 동안 접근할 수 있도록 URL을 생성하는 기능.

주요 특징
- URL을 생성한 IAM 사용자 또는 Role의 권한을 기반으로 접근.
- URL에 만료 시간을 지정할 수 있음.
- GET 요청을 통한 객체 다운로드뿐만 아니라 PUT 요청을 통한 객체 업로드에도 활용 가능.
- URL이 만료되거나 생성자의 권한이 사라지면 사용할 수 없음.
- URL을 전달받은 사용자는 별도의 AWS 계정 없이 해당 작업을 수행할 수 있음.

시험 핵심
- 특정 사용자에게 AWS 계정을 생성하지 않고 객체 다운로드를 허용해야 함 → Presigned URL
- 일정 시간 동안만 객체에 접근하도록 허용해야 함 → 만료 시간이 지정된 Presigned URL
- 특정 사용자에게 제한된 시간 동안 S3 업로드를 허용해야 함 → PUT Presigned URL

# S3 Versioning
Versioning은 동일한 객체의 여러 버전을 보관하는 기능
ex. Versioning 활성화 상태인 경우
1. Version 1
   (최초 업로드)
2. Version 2
   (새로운 파일로 덮어쓰기)
3. Version 3
   (다시 수정된 파일 업로드)
현재 객체 = Version 3
이전 Version 1, 2도 보존되어 필요할 때 복구할 수 있음.

핵심 특징
- 객체를 덮어쓰면 새로운 Version ID가 생성됩니다.
- 이전 버전은 유지됩니다.
- 실수로 객체를 삭제하면 Delete Marker가 생성됩니다.
- Delete Marker를 제거하면 이전 버전이 다시 보일 수 있습니다.
- 특정 버전을 지정하여 복구할 수 있습니다.

반드시 기억할 것
- Versioning은 완전한 백업 또는 재해 복구 수단과 동일하지 않습니다.
- 같은 버킷 안에 여러 버전이 존재하기 때문에 버킷 자체의 손실이나 특정 보안 사고에 대비하려면 Replication, Backup 등 다른 수단도 고려해야 합니다.
- 또한 Versioning은 한 번 활성화한 뒤 완전히 비활성화하는 것이 아니라 Suspended 상태로 변경합니다. 기존 버전은 그대로 남아 있습니다.

# S3 Object Lock
객체를 일정 기간 동안 삭제하거나 덮어쓰지 못하도록 보호하는 기능.
WORM(Write Once Read Many) 방식으로 데이터를 보존하여 규제 준수 및 데이터 변조 방지에 활용함.

주요 보호 방식
① Governance Mode(거버넌스 모드)
- 특별한 권한을 가진 사용자는 보존 설정을 우회할 수 있음.
- 일반적인 사용자나 권한이 없는 사용자는 보호된 객체 버전을 삭제할 수 없음.

② Compliance Mode(규정 준수 모드)
- 보존 기간 동안 누구도 객체 버전을 삭제하거나 보존 기간을 단축할 수 없음.
- Governance Mode보다 강력한 데이터 보호 방식.

③ Legal Hold(법적 보존)
- 지정된 객체 버전을 무기한 보호.
- 보존 기간과 관계없이 Legal Hold가 해제될 때까지 삭제할 수 없음.
- 별도의 만료 날짜가 없음.

중요 특징
- **S3 Versioning이 필요**
- Object Lock은 객체 버전의 삭제 및 덮어쓰기를 방지하는 데 활용됨

시험 핵심
- 규제 준수를 위해 일정 기간 데이터를 삭제할 수 없어야 함 → Object Lock.
- 특별한 권한이 있으면 보호 설정을 우회할 수 있어야 함 → Governance Mode.
- 관리자도 보존 기간 중 삭제할 수 없어야 함 → Compliance Mode.
- 해제될 때까지 무기한 보호해야 함 → Legal Hold.

# S3 Replication and Lifecycle Rules
두 기능 모두 데이터 관리와 비용 최적화에 사용되지만 목적이 다릅니다.

1. Replication
Replication은 한 S3 Bucket의 객체를 다른 S3 Bucket으로 자동 복제하는 기능입니다.

주요 유형:
- CRR (Cross-Region Replication): 서로 다른 Region 간 복제
- SRR (Same-Region Replication): 동일 Region 내 복제

요구사항	선택
다른 Region에 데이터 복제	-> CRR
동일 Region 내 다른 버킷에 복제	-> SRR
재해 복구를 위한 다른 Region 데이터 보관	-> CRR
다른 계정의 S3 Bucket에 데이터 복제	 -> Cross-account Replication

Replication의 필수 조건
1. **Source Bucket에서 Versioning 활성화.**
2. **Destination Bucket에서도 Versioning 활성화.**
3. Replication을 위한 IAM Role 설정.
4. 대상 버킷에 복제 권한 부여.

추가로 중요한 사항:
- 기본적인 Replication 규칙은 설정 이후 새로 생성되는 객체에 적용됩니다.
- 기존 객체까지 복제하려면 S3 Batch Replication을 고려해야 합니다.
- SSE-KMS로 암호화된 객체를 복제할 경우 KMS 권한과 복제 설정이 추가로 필요합니다.
- Delete Marker 복제는 별도 설정이 필요한 경우가 있습니다.

**Replication은 Versioning을 기반으로 작동**합니다. Versioning이 활성화되어 있지 않은 버킷에서는 Replication을 구성할 수 없습니다.

2. Lifecycle Rules
Lifecycle Rules는 객체의 보관 기간이나 상태에 따라 자동으로 이동하거나 삭제하는 기능
- 대표적인 두 가지 작업:
  - Transition: 객체를 다른 Storage Class로 이동.
  - Expiration: 객체를 삭제하거나 만료 처리.

Versioning 활성화 버킷에서의 Lifecycle
- Versioning이 활성화된 버킷에서는 객체의 현재 버전과 이전 버전을 구분하여 관리해야 함.
  - Expiration: 현재 객체 버전에 Delete Marker를 생성함.
  - NoncurrentVersionExpiration: 이전 버전을 삭제하여 저장 비용을 절감함.
  - ExpiredObjectDeleteMarker: 만료된 Delete Marker를 제거함.

시험 핵심
- 현재 버전의 만료와 이전 버전의 영구 삭제는 서로 다른 Lifecycle 작업임.
- Versioning이 활성화된 버킷에서 이전 버전까지 자동으로 삭제하려면 NoncurrentVersionExpiration을 고려해야 함.

Lifecycle Rule 예시
1. 생성 직후 = S3 Standard
2. 30일 경과 = S3 Standard-IA
3. 90일 경과 = S3 Glacier Flexible Retrieval
4. 365일 경과 = Expiration

Lifecycle Transition의 객체 크기 제한
- 기본적으로 128KB 미만 객체는 다른 Storage Class로 전환되지 않음.
- 별도의 객체 크기 필터를 지정하면 작은 객체도 전환할 수 있음.
- 객체 수가 매우 많은 환경에서는 Lifecycle Transition 요청 비용까지 고려해야 함.

**시험 핵심**

작은 객체가 대량으로 저장된 환경에서는 Storage Class 전환에 따른 비용 효율성을 검토해야 함.

시험 판단 기준
- 다른 Region에 데이터 사본을 보유해야 한다 → CRR
- 동일 Region의 다른 버킷에 복제해야 한다 → SRR
- 일정 기간 후 저렴한 스토리지로 자동 이동해야 한다 → Lifecycle Transition
- 일정 기간 후 자동 삭제해야 한다 → Lifecycle Expiration

# S3 MFA Delete
Versioning이 활성화된 버킷에서 객체의 영구 삭제나 Versioning 상태 변경을 보호하기 위한 추가 보안 기능

주요 기능
다음 작업을 수행할 때 MFA 인증이 요구됩니다.
1. 객체의 특정 Version을 영구 삭제하는 작업
2. Versioning 상태를 변경하는 작업
중요한 구분:
- 일반적인 객체 삭제 요청은 Delete Marker를 생성할 수 있습니다.
- MFA Delete는 특정 Version을 영구적으로 삭제하는 행위를 보호합니다.
- MFA Delete는 Versioning이 활성화된 버킷에서 사용합니다.
- AWS Management Console에서는 MFA Delete를 활성화할 수 없으며 CLI 또는 API를 사용해야 합니다.
- Lifecycle Configuration과 함께 사용할 수 없습니다.

# S3 Encryption(암호화)
S3 암호화는 크게 저장 데이터 암호화와 전송 데이터 암호화로 구분합니다.
- Encryption at Rest: 저장된 데이터 암호화
- Encryption in Transit: 네트워크를 통해 전송되는 데이터 암호화

1. Server-side Encryption
① SSE-S3
  - S3가 암호화 키를 관리.
  - AWS가 자동으로 암호화 및 복호화.
  - 별도의 KMS 키 관리 불필요.
  - 현재 S3의 신규 객체는 기본적으로 SSE-S3 방식으로 암호화됩니다.
② SSE-KMS
  - AWS KMS의 Customer Managed Key 또는 AWS Managed Key 사용 가능.
  - 키 접근 권한을 세밀하게 관리할 수 있음.
  - KMS API 호출에 따른 비용 발생 가능.
  - KMS Key Policy와 IAM Policy 권한이 중요함.
③ DSSE-KMS
  - 이중 계층 서버 측 암호화.
  - 두 개의 독립적인 암호화 계층을 사용.
  - 특정 규제 및 보안 요구사항에 적합.
④ SSE-C
  - 고객이 암호화 키를 직접 제공.
  - AWS는 키를 영구 저장하지 않음.
  - 객체를 읽거나 쓸 때 고객이 키를 제공해야 함.

2. Client-Side Encryption
S3에 업로드하기 전에 클라이언트 측에서 데이터를 암호화하는 방식입니다.
  - 고객이 직접 암호화 및 복호화 수행.
  - 암호화된 데이터가 S3에 저장됨.
  - AWS는 원본 데이터를 복호화할 수 없음.

# Multipart Upload
Multipart Upload는 하나의 큰 객체를 여러 부분으로 나누어 업로드하는 기능입니다.

장점
1. 여러 Part를 병렬로 업로드하여 전송 성능 향상.
2. 특정 Part의 업로드 실패 시 해당 Part만 재전송 가능.
3. 대용량 객체 업로드에 적합.
주요 기준:
- 단일 PUT 업로드는 최대 5GB.
- Multipart Upload는 최대 5TB 객체까지 지원.
- Part 크기는 일반적으로 5MB~5GB이며 마지막 Part는 5MB 미만이어도 됩니다.
- 대용량 파일은 Multipart Upload를 사용하는 것이 권장됩니다.

추가 특징
- 최대 Part 개수: 10,000개
- Part 크기: 5MiB~5GiB
- 마지막 Part는 5MiB보다 작아도 업로드 가능.
- Multipart Upload가 완료되지 않고 중단되면 업로드된 Part에 대한 저장 비용이 발생할 수 있음.
- Lifecycle의 AbortIncompleteMultipartUpload를 설정하면 일정 기간이 지난 미완료 Multipart Upload를 자동으로 중단하고 업로드된 Part를 삭제할 수 있음.
시험 핵심

- 대용량 파일을 여러 부분으로 나누어 병렬 업로드 → Multipart Upload
- 중단된 Multipart Upload의 불필요한 저장 비용 제거 → AbortIncompleteMultipartUpload

# Server Access Logging
Server Access Logging은 S3 Bucket에 들어오는 요청에 대한 상세 로그를 기록하는 기능입니다.

예를 들어 다음과 같은 정보를 확인할 수 있습니다.
  - 요청을 보낸 사용자 또는 주체
  - 요청한 작업
  - 요청 시간
  - 요청 IP 주소
  - 접근한 객체 및 응답 상태
주요 사용 목적
  1. 보안 감사(Audit)
  2. 접근 기록 분석
  3. S3 사용량 및 비용 분석
  4. 비정상적인 접근 패턴 조사
주의사항:
- Source Bucket과 Destination Bucket은 분리하는 것이 좋습니다.
- 동일 버킷에 로그를 저장하면 로그 전달 요청이 다시 로그로 기록되는 무한 루프가 발생할 수 있습니다.
- Destination Bucket에 로그 전달을 위한 권한이 필요합니다.

# CORS(Cross-Origin Resource Sharing)
서로 다른 Origin 간의 웹 브라우저 요청을 허용하는 보안 설정
예를 들어 다음 상황을 생각해 보겠습니다.
- 웹사이트: https://example.com
- S3 Bucket: https://my-bucket.s3.amazonaws.com
- 웹 브라우저에서 example.com이 S3 객체에 접근하려고 하면 서로 다른 Origin이기 때문에 브라우저의 동일 출처 정책(Same-Origin Policy)이 적용됩니다.
- 이때 S3 Bucket에 CORS 설정을 추가하면 허용된 Origin의 브라우저 요청을 처리할 수 있습니다.

시험 주의 사항
CORS는 S3 접근 권한을 부여하는 기능이 아닙니다.
따라서 CORS 설정을 허용했다고 해서 익명 사용자나 외부 웹사이트에 객체 접근 권한이 자동으로 생기는 것이 아닙니다.
- IAM Policy 및 Bucket Policy: S3 접근 권한 결정
- CORS: 브라우저의 교차 출처 요청 허용 여부 결정
따라서 S3에 대한 접근 권한이 없으면 CORS 설정만으로 객체를 가져올 수 없습니다.

# S3 데이터 일관성 모델 (Data Consistency Model)

강력한 읽기 후 쓰기 일관성 (Strong Read-After-Write Consistency)
- 2020년 12월부터 Amazon S3에 적용된 데이터 일관성 모델
- 객체를 생성(PUT), 수정(Overwrite), 삭제(DELETE)한 작업이 성공하면 이후 GET 및 LIST 요청에서 변경 사항을 즉시 확인할 수 있음
- 객체의 메타데이터 및 태그 등 관련 작업에도 강한 일관성이 적용됨
- **과거의 최종 일관성(Eventual Consistency) 모델을 대체함**

주의 사항
- 동시 쓰기로 인한 충돌이나 데이터 변경 사항을 자동으로 병합해 주지는 않음
- 여러 클라이언트가 동일한 객체를 동시에 수정하는 상황에서는 조건부 쓰기(Conditional Writes) 등을 통해 동시 수정 제어를 고려해야 함
- 객체 작업의 일관성과 버킷 설정 변경의 일관성은 구분해야 함

동시 쓰기(Concurrent Writes) 관련 특징
- 동일한 객체(Key)에 여러 쓰기 요청이 발생하면 S3는 **Last-Writer-Wins 방식**으로 처리함.
- 즉, 마지막으로 처리된 쓰기 작업의 결과가 최종 객체 상태가 됨.
- S3가 여러 클라이언트의 변경 사항을 자동으로 병합하거나 애플리케이션이 의도한 쓰기 순서를 보장하지는 않음.
- 동시 수정으로 인한 데이터 손실을 방지하려면 Conditional Writes 등을 활용할 수 있음.

Versioning 활성화 시 주의사항
- 버킷에서 Versioning을 처음 활성화한 경우 설정이 완전히 전파되는 데 시간이 필요할 수 있음.
- AWS는 Versioning 활성화 후 약 15분 동안 객체 쓰기 작업을 수행하지 않을 것을 권장함.

시험 핵심 포인트
- S3는 객체 생성·수정·삭제 이후 강한 읽기 후 쓰기 일관성을 제공함
- 업로드 직후 GET 요청을 수행해도 최신 객체를 확인할 수 있음
- LIST 요청에서도 변경된 객체 목록을 확인할 수 있음
- 과거의 S3 최종 일관성 모델을 현재 S3의 기본 동작으로 설명하면 안 됨

# S3 Event Notifications
S3 Bucket에서 객체 생성, 삭제 등의 이벤트가 발생하면 다른 AWS 서비스에 알림을 전달하는 기능(서비스 이름 그대로)

주요 연동 서비스
- Amazon SNS(Simple Notification Service): 이벤트를 여러 구독자에게 전달
- Amazon SQS(Simple Queue Service): 이벤트를 메시지 큐에 저장하여 비동기 처리
- AWS Lambda: 이벤트 발생 시 함수를 자동 실행
- Amazon EventBridge: 이벤트 기반 아키텍처를 구성하고 다양한 AWS 서비스와 연동

대표적인 사용 사례
- S3에 이미지 업로드 → Lambda 실행 → 이미지 크기 변환.
- S3에 파일 업로드 → SQS에 메시지 전달 → 별도의 애플리케이션에서 처리.
- 특정 객체 생성 이벤트 → SNS를 통해 여러 시스템에 알림 전달.

주의사항
- S3 Event Notifications는 일반적으로 최소 한 번(at-least-once) 전달을 보장하므로 중복 이벤트가 발생할 수 있음
- 이벤트 처리 애플리케이션은 중복 이벤트를 고려하여 멱등성(Idempotency)을 확보하는 것이 좋음

시험 핵심
- S3 객체 업로드를 감지하여 Lambda 실행 → S3 Event Notification + Lambda
- S3 이벤트를 큐에 저장하여 비동기 처리 → S3 Event Notification + SQS
- 다양한 AWS 서비스와 유연한 이벤트 라우팅 → EventBridge

# S3 Access Points
하나의 S3 Bucket에 여러 애플리케이션이나 사용자 그룹이 접근하는 경우, 각 접근 경로에 별도의 접근 정책을 적용할 수 있는 기능

주요 특징
- 하나의 S3 Bucket에 여러 Access Point 생성 가능
- 각 Access Point마다 별도의 Access Point Policy 설정 가능
- 애플리케이션 또는 사용자 그룹별로 접근 권한을 분리하여 관리 가능
- VPC Origin을 사용하면 특정 VPC 내부에서만 접근하도록 제한할 수 있음
- Access Point Policy만으로 기존 버킷의 권한 제한을 우회할 수는 없으며, 기본 버킷 권한과 함께 평가됨

시험 핵심
- 하나의 S3 Bucket을 여러 애플리케이션이 공유하고 각 애플리케이션의 접근 권한을 독립적으로 관리해야 함 → S3 Access Points
- 특정 VPC 내부에서만 S3에 접근하도록 제한해야 함 → VPC Origin을 사용하는 S3 Access Point

# S3 Transfer Acceleration

S3에 데이터를 업로드할 때 AWS의 글로벌 엣지 로케이션과 AWS 글로벌 네트워크를 활용하여** 전송 속도를 향상**시키는 기능

주요 특징
- **사용자와 S3 Bucket 사이의 물리적 거리가 먼 경우** 유용함
- **엣지 로케이션**을 통해 데이터를 AWS 네트워크로 전달
- 장거리 파일 업로드 성능 향상에 활용
- 일반적인 S3 업로드보다 **추가 비용**이 발생할 수 있음

시험 핵심
- 전 세계 사용자가 특정 S3 Bucket에 대용량 파일을 업로드하며 업로드 속도를 향상해야 함 → Transfer Acceleration
  
# S3 VPC Gateway Endpoint
VPC 내부의 리소스가 인터넷이나 NAT Gateway를 거치지 않고 S3에 접근할 수 있도록 지원하는 VPC Endpoint.
주요 특징
- Gateway Endpoint는 S3 및 DynamoDB에서 지원.
- Route Table에 Endpoint 경로를 추가하여 트래픽 전달.
- 추가적인 시간당 Endpoint 요금이 없음.
- S3 Bucket Policy에서 특정 VPC Endpoint를 통한 접근만 허용하도록 제한할 수 있음.

시험 핵심
- Private Subnet의 EC2가 인터넷을 거치지 않고 S3에 접근해야 함 → S3 Gateway Endpoint.
- S3 접근을 특정 VPC Endpoint를 통해서만 허용해야 함 → Bucket Policy의 aws:SourceVpce 조건 사용.

# S3 Inventory(중요도 낮음)

S3 Bucket에 저장된 객체의 목록과 메타데이터를 정기적으로 보고서 형태로 제공하는 기능.

주요 특징
- 객체 목록, 크기, Storage Class, 암호화 상태 등의 정보 제공.
- CSV, ORC, Parquet 형식 지원.
- 일일 또는 주간 단위 보고서 생성 가능.
- 대규모 버킷의 객체 관리 및 감사에 활용.

시험 핵심
- 수많은 S3 객체의 목록과 메타데이터를 정기적으로 확인해야 함 → S3 Inventory.


# S3 Storage Lens(중요도 낮음)
S3의 스토리지 사용량과 활동을 분석하고 최적화 기회를 제공하는 기능.

주요 특징
- 계정 및 조직 수준의 S3 사용량 분석.
- Storage Class별 저장 용량 및 객체 수 확인.
- 데이터 보호 및 비용 최적화 관련 지표 제공.
- 대규모 S3 환경의 사용 현황을 파악하는 데 활용.

시험 핵심
- 여러 AWS 계정과 버킷에 걸친 S3 사용량 및 활동을 분석해야 함 → S3 Storage Lens.

# Glacier Select(중요도 낮음)
Glacier Select는 아카이브 데이터 전체를 복원하지 않고 데이터 일부만 검색하는 기능입니다.

예를 들어 매우 큰 CSV 파일이 Glacier에 저장되어 있다고 가정하겠습니다.

일반적인 방식은 다음과 같습니다.
1. Glacier 객체를 Restore.
2. 복원된 객체 전체를 다운로드.
3. 필요한 데이터만 추출.
Glacier Select를 이용하면 특정 SQL 표현식을 사용하여 필요한 데이터만 검색할 수 있습니다.
- 핵심 목적: 전체 데이터를 복원하지 않고 필요한 부분만 조회하여 데이터 검색 비용과 처리 부담을 줄이는 것. 다만 이 기능은 현재의 S3 아카이브 클래스 선택에서 가장 먼저 고려해야 할 기능은 아닙니다. 시험에서는 Glacier의 일반적인 Restore 방식과 검색 시간, 비용 차이를 우선적으로 학습하세요.

+ Amazon S3 Transfer Acceleration (S3TA)
  - 장거리 S3 데이터 전송 속도 향상을 위한 서비스
  - 사용자와 가까운 Edge Location으로 데이터를 전송한 후, Edge Location에서 최적화된 글로벌 네트워크 경로를 통해 S3 버킷으로 데이터가 전달됨
  - 가속화에 대한 비용이 발생하지만, 가속이 적용되지 않은 경우에는 사용을 시도했더라도 비용이 발생하지 않음
  - 주요 사용 사례
    - 해외 지사에서 본사 AWS S3 버킷으로 대용량 파일을 업로드하는 경우
    - 전 세계 사용자가 하나의 S3 버킷에 데이터를 업로드하는 경우
    - 사용자가 S3 버킷 간 물리적 거리가 멀어 데이터 전송이 느린 경우
