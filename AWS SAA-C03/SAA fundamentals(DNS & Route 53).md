# DNS란?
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

# Amazon Route 53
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
