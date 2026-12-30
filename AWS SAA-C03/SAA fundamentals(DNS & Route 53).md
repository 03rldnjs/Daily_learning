# DNS란?(필수 / 1순위)
사람이 이해하기 쉬운 도메인 이름을 컴퓨터가 통신에 사용하는 IP 주소로 변환하는 시스템
- ex. https://www.example.com
- 컴퓨터는 www.example.com이라는 도메인 이름만으로 서버에 연결할 수 없음. DNS를 통해 햐당 도메인에 대응하는 IP 주소를 확인해야 함
- 일반적인 DNS 조회 과정
  1. 사용자가 브라우저에 도메인 이름을 입력
  2. 브라우저와 운영체제의 DNS 캐시를 확인
  3. 캐시에 정보가 없다면 DNS Resolver에 질의
  4. Resolver는 필요한 경우 Root DNS Server에 질의
  5. Root DNS Server가 해당 도메인의 TLD DNS Server 정보 전달
  6. TLD DNS Server는 해당 도메인의 Authoritative DNS Server 정보 전달
  7. Authoritative DNS Server가 해당 도메인의 DNS Record를 반환
  8. Resolver가 IP 주소를 사용자에게 전달
  9. 사용자는 해당 IP 주소를 통해 서버에 연결

주요 구성 요소 및 역할
- DNS Resolver: 사용자를 대신해 DNS 조회를 수행
- Root DNS Server: 최상위 DNS 계층으로 연결
- TLD DNS Server: .com, .org, .kr 등의 도메인 정보 관리
- Authoritative DNS Server: 특정 도메인의 실제 DNS Record를 보유하고 응답
+ AWS의 Route 53은 Authoritative DNS 서비스의 일종. 사용자가 관리하는 도메인의 DNS Record를 저장하고 DNS Query에 응답

DNS Record 유형
- DNS Record는 도메인 이름과 연결할 정보가 무엇인지 지정
 - A:	도메인 → IPv4 주소	ex. 192.0.2.1
 - AAAA:	도메인 → IPv6 주소	2001:db8::1
 - CNAME:	도메인 → 다른 도메인 이름	www.example.com → example.net
 - NS:	도메인의 Name Server 지정	Route 53 Name Server
 - MX:	이메일을 처리할 메일 서버 지정	Mail Server
 - TXT:	텍스트 정보 저장
 - CAA:	인증서를 발급할 수 있는 CA 
 - SOA:	도메인 영역의 기본 관리 정보
- 시험 대비 주요 record
  - A: IPv4 주소
  - AAAA: IPv6 주소
  - CNAME: 다른 도메인 이름
  - NS: Name Server  

CNAME의 중요한 제한 사항
- CNAME은 하나의 도메인을 다른 도메인 이름으로 연결함
- EX. www.example.com -> example.net
- 단, Zone Apex(도메인의 최상위 이름)에는 CNAME을 생성할 수 없음(도메인의 최상위 이름은 CNAME으로 다른 도메인 이름과 연결할 수 없다는 의미)
- EX.
example.com          ← Zone Apex (최상위 도메인 이름)
│
├── www.example.com  ← Subdomain
├── blog.example.com ← Subdomain
└── api.example.com  ← Subdomain
- www.example.com(subdomain)을 example.net으로 연결하고 싶다면 CNAME 사용 가능
- 그러나 example.com(Zone Apex)를 example.net으로 연결할 수는 없음
  - 그 이유는 DNS 표준상 CNAME Record가 존재하는 이름에는 다른 Record를 함께 설정할 수 없기 때문인데, Zone Apex의 경우 일반적으로 SOA Record와 NS Record등의 Record가 함께 존재하므로 다른 Record가 항상 존재하게 됨 -> CNAME을 Zone Apex에 설정하면 다른 필수 Record와 충돌하게 됨
- Zone Apex를 타 도메인과 연결하고 싶다면(ex. CloudFront Distribution) Route 53이 제공하는 Alias Record를 사용하면 됨
- AWS 리소스를 대상으로 사용 가능

SAA-C03 시험 핵심 정리
- CNAME: 다른 도메인 이름을 가리킴. Zone Apex에는 사용 불가
- Alias: AWS 리소스 등을 대상으로 지정 가능. Zone Apex에서도 사용 가능
- example.com을 ALB 또는 CloudFront에 연결해야 한다면 → Route 53 Alias Record를 우선 고려
  - Route 53 + CloudFront + S3 정적 웹사이트 호스팅 조합에서 자주 사용(내 포트폴리오에서 도메인 연결을 원하면 Alias Record를 사용할 수 있을 듯)
 
TTL(Time To Live) -> CloudFront의 Caching 관련 내용에서도 나왔던 개념
- DNS Record가 DNS Resolver의 캐시에 저장될 수 있는 시간
- EX.
www.example.com
A Record
192.0.2.10
TTL: **300 seconds**
- DNS Resolver가 위의 Record를 조회하면 **300초** 동안 결과를 **캐싱**할 수 있음
- TTL이 만료되면 다시 DNS 조회를 수행하여 최신 Record를 확인
- TTL과 DNS 변경의 관계
  - 짧은 TTL -> 변경된 DNS 정보과 상대적으로 빨리 반영될 수 있음
  - 긴 TTL -> DNS Query 감소, 캐시 활용 증가
  - 매우 짧은 TTL -> DNS Query 증가 및 관련 비용 증가 가능
- 만약 서버를 교체할 예정이라면 TTL을 미리 낮춰두는 것이 유용할 수 있음
- 단, TTL을 낮춘다고 모든 DNS 변경이 즉시 전 세계에 반영되는 것은 아님. 기존 캐시의 만료 시점과 Resolver 동작에 영향을 받음

SAA 출제 포인트
- DNS Query 비용을 줄이고 싶다 → TTL 증가 고려
- DNS 변경을 빠르게 반영하고 싶다 → TTL 감소 고려
- DNS 변경 후에도 일부 사용자가 기존 서버로 접속한다 → DNS 캐시 및 TTL 확인

# Amazon Route 53(필수 / 1순위)
AWS에서 제공하는 고가용성,확장성을 갖춘 관리형 DNS 서비스(Route 53의 숫자 53은 DNS가 전통적으로 사용하는 포트 번호 53에서 유래)
- Route 53이 제공하는 기능
  - DNS Management: 도메인에 대한 DNS Record 관리
  - Domain Registration: 도메인 등록
  - Health Checking: 연결된 리소스의 상태 확인
  - Traffic Routing: DNS Query에 대한 응답을 특정 리소스로 유도

Hosted Zone
- 특정 도메인에 대한 DNS Record를 저장하고 관리하는 컨테이너
- EX.
Hosted Zone: example.com
A       example.com          → 192.0.2.10
A       www.example.com      → 192.0.2.20
MX      example.com          → mail.example.com
CNAME   blog.example.com     → example.net

- Hosted Zone은 두 가지 유형으로 구분
1. Public Hosted Zone
  - 인터넷을 통해 공개적으로 DNS Query에 응답하는 Hosted Zone
    - 주 사용 상황
      - 일반 웹사이트의 도메인 관리
      - 외부 사용자가 접근하는 애플리케이션
      - CloudFront 및 ALB에 연결되는 도메인 관리
- 작동 방식
Internet User
      |
      v
Route 53
(Public Hosted Zone)
      |
      v
CloudFront / ALB
      |
      v
Application

2. Private Hosted Zone
  - 특정 VPC 내에서만 조회할 수 있는 Hosted Zone
- EX.
database.internal
api.internal
backend.internal
외부 인터넷 사용자는 해당 DNS Record를 조회할 수 없지만, 연결된 VPC의 리소스는 이를 조회할 수 있음
VPC
 |
 |-- EC2 Application
 |
 |-- Route 53
       Private Hosted Zone
          |
          |-- database.internal
          |-- api.internal
          |-- backend.internal
- 추가로, Private Hosted Zone을 사용하려면 VPC의 다음 DNS 설정이 활성화되어 있어야 함
- enableDnssupport
- enableDnsHostnames

Public vs Private Hosted Zone
- DNS 조회 범위:	인터넷 vs	연결된 VPC
- 주요 목적:	외부 서비스 제공 vs	내부 서비스 통신
- 예시: 	www.example.com vs	database.internal
- VPC 연결:	필수 아님 vs	필요

Domain Registrar와 DNS Hosting의 차이(중요 / 2순위)
- 이 두 개념은 서로 다른 역할을 수행함
- Domain Registrar -> 도메인 이름을 등록하고 관리
- DNS Hosting -> 도메인의 DNS Record를 관리하고 DNS Query에 응답
사용자가 외부 등록 기관에서 특정 도메임(ex. daumnaver.com)을 구매했더라도 Route 53을 DNS 서비스로 사용할 수 있음
이런 경우 다음 절차를 거침
1. Route 53에서 Public Hosted Zone 생성
2. Route 53이 제공하는 NS(Name Server) Record 확인
3. 기존 Domain Registrar에서 도메인의 Name Server를 Route 53의 Name Server로 변경
4. DNS 조회가 Route 53으로 전달되도록 설정
따라서, 도메인 등록 기관과 DNS 서비스를 반드시 동일한 업체에서 이용할 필요는 없음
시험에서는 도메인 등록과 DNS 관리가 별개라는 것만 인지하면 충분함

# Route 53 Routing Policies(최중요 / 1순위)
- Routing Policy는 Route 53이 DNS Query를 받았을 때 어떤 Record를 반환할 것인지 결정하는 방식
- Route 53은 DNS Query에 대한 응답을 제어하는 역할이고, 직접 애플리케이션 트래픽을 전달하지는 않음
- Route 53의 주요 Routing Policy
1. Simple Routing
2. Weighted Routing
3. Latency-based Routing
4. Failover Routing
5. Geolocation Routing
6. Geoproximity Routing
7. IP-based Routing
8. Multivalue Answer Routing

1. Simple Routing
   - 가장 기본적인 Routing Policy
   - 하나의 도메인에 대해 일반적으로 하나의 리소스로 트래픽을 유도할 때 사용
   - 시험 예시
     - 기업이 웹사이트를 하나의 ALB로 연결하려고 합니다. 복잡한 트래픽 분산이나 지역별 라우팅이 필요하지 않습니다. -> Simple Routing
    
2. Weighted Routing
   - 각 리소스에 가중치를 부여하여 트래픽 비율을 조정하는 방식
   - www.example.com
       |
       v
    Route 53
       |
       |----------------|
       |                |
    Weight 80       Weight 20
       |                |
       v                v
   ALB - A           ALB - B
  - 주요 활용 사례
    - Blue/Green Deployment(동일한 환경의 서버들을 구축한 다음 한 번에 트래픽을 옮겨 배포하는 방식(Blue -> Green)
    - 신규 애플리케이션 버전 테스트
    - 여러 리전으로 트래픽 분배
  - 시험 예시
    - 기존 애플리케이션과 신규 애플리케이션을 동시에 운영하면서 신규 버전에 10%의 트래픽만 유도하고 싶습니다. -> Weighted Routing

3. Latency-based Routing
   - 지연 시간이 가장 낮을 것으로 예상되는 AWS 리전의 리소스를 선택하는 방식
   - 사용자의 위치에 따라 Routing 53이 가장 낮은 지연 시간이 예상되는 리전의 리소스를 반환함
   - ex. 한국 사용자가 일본 리전의 리소스에 더 낮은 지연 시간을 경험한다면 일본 리전의 리소스를 반환
   - 단, 단순히 지리적으로 가장 가까운 리전을 선택하는 것은 아님. 실제 네트워크 지연 시간을 기준으로 함
   - 시험 예시
     - 전 세계 사용자를 대상으로 애플리케이션을 운영하고 있습니다. 여러 AWS 리전에 동일한 애플리케이션을 배포했으며, 사용자가 가장 낮은 네트워크 지연시간을 경험하도록 하고 싶습니다. -> Latency-based Routing

4. Failover Routing
   - Primary와 Secondary 리소스를 지정하여 장애 발생 시 대체 리소스로 전환하는 방식
   - 동작 방식
     - Route 53이 Primary 리소스의 상태 확인
     - Primary가 정상이라면 Primary Record를 반환
     - Primary가 비정상이라면 Secondary Record를 반환
   - 주요 활용 사례
     - 재해 복구(DR/Disaster Recovery)
     - Active-Passive 아키텍처
     - 리전 장애에 대비한 대체 환경 구성
   - 시험 예시
     - 한 기업은 미국 리전에서 애플리케이션을 운영하고 있습니다. 미국 리전에 장애가 발생하면 다른 리전에 구축된 DR 환경으로 사용자를 자동 전환해야 합니다. -> Failover Routing + Health Check(단순히 Primary와 Secondary Record를 생성하는 것만으로는 장애 상태 판단이 불가하므로 Health Check와 병용해야 함)
    
5. Geolocation Routing
- 사용자의 지리적 위치를 기준으로 DNS 응답을 결정
-                 Route 53
                    |
          ---------------------
          |         |         |
          v         v         v
        Korea      Japan     United States
          |         |         |
          v         v         v
       Korea ALB  Japan ALB  US ALB
  - 주요 활용 사례
    - 국가별 콘텐츠 제공
    - 지역별 법률 및 규제 준수
    - 국가별 서비스 제공
    - 특정 국가 사용자에게 특정 리소스 연결
  - Latency-based와 Geolocation의 차이
    - Latency-based는 네트워크 지연시간, Geolocation은 사용자의 지리적 위치를 기준으로 Routing
    - Latency-based는 성능 최적화를 위한 라우팅 방식이지만, Geolocation은 주로 지역별 정책 및 콘텐츠 제공을 이유로 사용됨
    - 한국 사용자는 반드시 한국 리전으로 연결해야 한다는 정책이 있다면 Geolocation이 적합
    - 반면 한국 사용자에게 가장 낮은 지연 시간을 제공하는 리전을 선택하고 싶다면 Latency-based가 적합

6. Geoproximity Routing(2순위)
  - 사용자와 리소스의 지리적 위치를 기준으로 트래픽 라우팅
  - Geolocation과 비슷해보이지만 차이 존재
  - Geoproximity는 **Bias(편향값)**를 이용하여 특정 리소스가 담당하는 지리적 영역을 확대하거나 축소할 수 있음
  -     Users
          |
        Route 53
          |
   ----------------
   |              |
Region A       Region B
  - 특정 리전의 편향값을 증가시키면 해당 리전이 담당하는 지리적 범위가 넓어짐
  - 반대로 편향값을 감소시키면 담당 범위가 좁아짐
  - Geolocation은 사용자의 위치에 따라, Geoproximity는 사용자와 리소스의 위치를 기준으로 연결 영역을 결정함

7. IP-based Routing
  - DNS Query를 보낸 사용자의 IP 주소를 기준으로 라우팅하는 방식
  - IP Range A → Application A
  - IP Range B → Application B
  - IP Range C → Application C
  - 주요 활용 사례
    - 특정 IP 대역의 사용자 분리
    - ISP별 사용자 라우팅
    - 특정 네트워크를 사용하는 고객에게 별도 서비스 제공
  - Geolocation이 국가나 지역을 기준으로 한다면 IP-based Routing은 사전에 정의한 IP 대역을 기준으로 리우팅함

8. Multivalue Answer Routing
   - 하나의 DNS Query에 대해 여러 개의 **정상적인** 리소스 주소를 반환하는 방식
   - 최대 8개의 정상적인 Record를 반환할 수 있음
   - Health Check를 통해 비정상 리소스는 응답에서 제외될 수 있음
   - Multivalue Answer와 Simple Routing의 차이
     - Simple: 단일 Record에 여러 값을 지정할 수 있지만, Health Check를 통한 비정상 값 제외 기능은 제공하지 않음
     - Multivalue: 여러 Record 중 정상 상태인 최대 8개의 값을 반환할 수 있음
   - 단, Multivalue Answer Routing은 ELB와 같은 완전한 로드 밸런서를 대체하지는 않음
   - 클라이언트가 반환한 주소 중 하나를 선택하는 방식이기 때문

시험에서 자주 등장하는 요구사항별 판단 기준
- 트래픽 10%만 신규 버전으로(특정 가중치나 비율 언급) → Weighted
- 가장 낮은 네트워크 **지연 시간** → Latency
- **특정 국가** 사용자는 특정 리전으로 → Geolocation
- **장애** 시 백업 리전으로 → Failover
- **특정 IP 대역**에 따라 분리 → IP-based
- 지역별 담당 범위를 **Bias로 조정** → Geoproximity
- **정상적인 여러 IP 주소** 반환 → Multivalue

# Alias Record와 CNAME
1. Alias Record란?
   - Route 53에서 제공하는 AWS 전용 DNS Record 기능
   - AWS 리소스를 도메인 이름과 직접 연결할 수 있음
   - 일반적으로 CNAME은 다른 도메인 이름을 가리키지만, Alias Record는 AWS 리소스를 대상으로 지정할 수 있음
     - 대표적 예시: ELB, CloudFront Distribution, S3 Static Web Endpoint, API Gateway 등
2. Alias Record와 CNAME 비교(Zone Apex는 도메인의 최상위 이름을 의미)
   - Alias Record
     - AWS 리소스 연결 -> 가능
     - Zone Apex 사용 -> 가능
     - TTL -> 사용자가 직접 지정하지 않음
     - 대상 -> 지원되는 AWS 리소스 및 일부 Route 53 Record
     - 추가 비용 -> Alias Query는 지원되는 AWS 리소스 대상에서 무료인 경우 존재(케바케)
   - CNAME
     - AWS 리소스 연결 -> 도메인 이름을 통해 간접 연결
     - Zone Apex 사용 -> 불가능
     - TTL -> 지정 가능
     - 대상 -> 도메인 이름
     - 추가 비용 -> 일반 DNS Query 요금 적용
   - 시험 예시
     - 한 기업은 example.com(Zone Apex)이라는 도메인을 CloudFront Distribution에 연결하려고 합니다. 도메인의 최상위 이름을 사용해야 하며 CNAME의 제약을 피해야 합니다. -> Route 53 Alias Record
    
3. Alias Record의 추가 특징
   - Alias Record는 일반적인 DNS Record와 달리 TTL을 직접 설정하지 않음
   - Route 53이 대상 리소스에 맞는 TTL을 적용함
   - 주로 Record를 A(for IPv4) 또는 AAAA(for IPv6) 유형으로 생성하는 방식이 일반적
   - **Evaluate Target Health**
     - Alias가 가리키는 AWS 리소스의 상태를 평가하여 DNS 응답에 반영하도록 하는 기능
     - Route 53이 대상의 상태를 평가하고, Routing Policy에 따라 정상적인 대상으로 DNS 응답을 유도할 수 있음
     - Failover, Weighted 등 여러 Record 중 정상적인 대상을 선택해야 할 때 중요한 역할을 함

# Route 53 Health Check와 DNS Failover
1. Health Check란?
   - 특정 엔드포인트의 상태를 확인하는 기능
   - 비정상 상태를 감지하면 Failover Routing과 결합하여 타 리소스 연결 가능
   - 주요 확인 대상
     - Public IP 주소
     - Public Domain Name
     - 다른 Route 53 Health Check
     - CloudWatch Alarm 상태
   - 작동 방식(일반적인 사용 사례)
   - Route 53 Health Check
        |
        v
  Endpoint Monitoring
        |
    -----------
    |         |
 Healthy   Unhealthy


2. Health Check의 세 가지 유형
   1. Endpoint Health Check
      - 실제 엔드포인트의 상태 확인
      - Route 53이 지정된 엔트포인트에 요청을 보내 정상 응답을 받는지 확인할 수 있음
      - HTTP, HTTPS, TCP 등의 방식으로 상태 확인 가능
   2. Calculated Health Check
      - Health Check를 조합하여 하나의 Health Check를 생성
      - Health Check A
        Health Check B
        Health Check C
               |
               v
     Calculated Health Check
               |
               v
     2개 이상 정상이라면 Healthy
      - 여러 엔드포인트 중 일정 개수 이상이 정상인지 판단할 때 사용 가능
  3. CloudWatch Alarm Health Check
     - CloudWatch Alarm의 상태를 기반으로 Health Check 수행
     - ex. 애플리케이션의 CPU 사용률이 지나치게 높아지는 상황을 CloudWatch Alarm으로 감지하고, 해당 상태를 Route 53의 Health Check와 연동할 수 있음

3. Health Check와 Failover(Policy)의 관계
   - 예시 상황
   - 한 기업이 미국 동부 리전에서 Primary 애플리케이션을 운영하고, 미국 서부 리전에 Secondary 애플리케이션을 운영함
   - 요구사항
     - 평상시에는 미국 동부 리전 사용
     - 미국 동부 리전에 장애가 발생하면 미국 서부 리전으로 전환
     - 장애가 복구되면 다시 Primary 사용
     -         Route 53
                   |
              Health Check
                   |
          -------------------
          |                 |
       Primary           Secondary
       US-East            US-West
          |                 |
          v                 v
         ALB               ALB
     - 작동 방식
       - Primary 정상 -> Primary Record 응답
       - Primary 비정상 -> Secondary Record 응답
       - Primary 복구 -> 다시 Primary Record 응답 가능
       - 단, DNS 캐싱 때문에 모든 사용자의 전환이 즉시 이루어지는 것은 아님
4. Health Check와 Evaluate Target Health의 차이
   - Health Check
     - 방식: 지정한 엔드포인트 등을 직접 모니터링
     - 설정: Health Check 생성 후 Record에 연결
     - 활용: 일반 엔드포인트 상태 확인
     - 대표 사례: EC2 웹 서버, 사용자 정의 엔드포인트
   - Evaluate Target Health
     - 방식: Alias 대상 AWS 리소스의 상태 평가
     - 설정: Alias Record에서 설정
     - 활용: AWS 리소스 상태에 따른 라우팅
     - 대표 사례: ALB Alias
   - 시험 판단 방법
     - EC2 웹 서버의 특정 URL이 정상인지 확인 -> Health Check
     - ALB Alias의 대상 상태를 반영 -> Evaluate Target Health
     - Primary 장애 시 Secondary로 전환 -> Failover Routing + 적절한 Health Check 설정

# Route 53 Resolver(추가 기능 / 중요도 비교적 낮음)
  - VPC 내부에서 DNS Query를 처리하고, AWS 네트워크과 온프레미스 네트워크 사이의 DNS 조회를 연결하는 기능(Hybrid Cloud 환경에서 중요)
  - Inbound Endpoint
     - 온프레미스 네트워크에서 AWS VPC 내부의 DNS Resolver로 DNS Query를 전달할 때 사용
     - 온프레미스 -> VPC 내부(VPC로 들어가므로 Inbound)
  - Outbound Endpoint
     - AWS VPC에서 온프레미스 네트워크의 DNS Server로 DNS Query를 전달할 때 사용
     - VPC -> 온프레미스 네트워크(VPC에서 나가므로 Outbound)
  - Resolver Rules
     - 특정 도메인에 대한 DNS Query를 어디로 전달할 것인지 규칙을 지정
     - internal.company.com
                |
                v
          Resolver Rule
                |
                v
      On-premises DNS Server
  - 시험 판단 기준
    - 온프레미스 -> AWS DNS 조회: Inbound Endpoint
    - AWS VPC -> 온프레미스: Outbound Endpoint
    - 특정 도메인에 대한 DNS Query 전달 규칙: Resolver Rule
