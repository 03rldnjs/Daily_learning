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
