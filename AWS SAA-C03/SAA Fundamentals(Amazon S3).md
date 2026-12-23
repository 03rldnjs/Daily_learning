# Amazon S3
- 학습 우선 순위
  1. S3 Storage class, Bucket Policy and IAM Policy, Versioning, Replication, Lifecycle, Encryption
  2. MFA Delete, Multipart Upload, CORS, Server Access Logging
  3. Glacier Select, S3 Object Lambda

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

