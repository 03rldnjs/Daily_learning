# Amazon CloudFront
1. CloudFront란?
   - AWS에서 제공하는 글로벌 CDN(Content Delivery Network) 서비스
   - 전 세계에 분산된 Edge Location을 활용하여 사용자에게 콘텐츠를 빠르게 전달
   - Origin에서 가져온 콘텐츠를 Edge Location에 캐싱 -> 동일한 콘텐츠를 요청하는 사용자는 Origin까지 이동하지 않고 가까운 Edge Location에서 콘텐츠를 전달받을 수 있음
   - CloudFront의 주요 장점
     1. Latency Reduction: 사용자와 가까운 위치에서 콘텐츠 전달
     2. Caching: Origin 서버의 부하 감소 및 빠르게 컨텐츠 전달
     3. Global Distribution: 전 세계 사용자에게 콘텐츠 제공
     4. Security: HTTPS, Signed URL, AWS WAF, DDoS 방어 기능과 연계
     5. Scalability: 대규모 콘텐츠 요청 처리

2. Edge Location과 Regional Edge Location
   - Edge Location: 사용자에게 가까운 위치에서 콘텐츠를 전달하고 캐싱
   - Regional Edge Cache: Edge Location보다 큰 중간 캐시 계층으로 Origin 접근 감소
   - 요청 흐름도
   -      User
           |
           v
      Edge Location
           |
      Cache Miss
           |
           v
   Regional Edge Cache
           |
      Cache Miss
           |
           v
         Origin
   - 단, Cache Miss가 아니라 Cache Hit이면 그 위치에서 바로 콘텐츠를 전달 받음. 위의 그림은 Edge Location과 Regional Edge Cache 모두에서 Cache Miss가 발생한 최악의 상황을 가정한 것
   - 또한 모든 요청이 위 그림과 동일한 계층을 거치는 것은 아니고, 구성에 따라 차이가 있을 수 있음
   - 시험 핵심: Edge Location은 사용자와 가까운 캐싱 지점이며 Regional Edge Cache는 Origin에 대한 반복 요청을 줄이는 중간 캐시 계층

# CloudFront Origins and Distribution
1. Origin이란?
   - Origin은 CloudFront가 콘텐츠를 가져오는 원본 서버 또는 리소스를 의미
   - 대표적 Origin: S3, ALB, EC2, API Gateway, Custom HTTP Origin
2. S3 Origin과 Custom Origin의 차이
   1. S3 Origin
      - S3 Bucket을 Origin으로 사용하는 방식
      - 주요 활용 사례
        - 정적 웹사이트 호스팅
        - 이미지 및 동영상 배포
        - HTML, CSS, JavaScript 제공
        - 정적 파일 다운로드
      - 특히 S3 Bucket을 CloudFront와 연결하면 S3를 퍼블릭에 공개하지 않고도 콘텐츠를 제공할 수 있음(OAC/OAI 활용)
   2. Custom Origin
      - S3 이외의 HTTP 서버를 Origin으로 사용하는 방식
      - ex. EC2, ALB, API Gateway, 외부 HTTP 서버
      - CloudFront는 정적 콘텐츠 뿐만 아니라 동적 웹 애플리케이션의 요청도 처리할 수 있음
      - 주의: S3 Website Endpoint
        - S3의 정적 웹사이트 호스팅 Endpoint를 CloudFront Origin으로 사용하는 경우 일반적인 S3 REST API Origin과 다르게 취금함
        - S3 REST API Endpoint: S3 Origin으로 구성 가능, OAC/OAI 사용 가능
        - S3 Website Endpoint: Custom Origin으로 구성, OAC/OAI 사용 불가
        - 따라서 S3 Website Endpoint를 사용하는 구성에서는 OAC를 통해 S3 Origin을 보호할 수 없음 -> S3 정적 웹사이트를 CloudFront로 보호하려는 문제에서는 REST API Endpoint와 OAC 조합을 우선 고려해야 함
        
3. Distribution이란?
   - CloudFront의 배포 설정 단위
   - CloudFront를 통해 콘텐츠를 제공하기 위해 생성하는 설정 객체
   - Distribution에 포함되는 설정
     - Origin
     - Cache Bahavior
     - HTTPS 설정
     - Alternate Domain Name(CNAME)
     - SSL/TLS Certificate
     - Geographic Restriction
     - Logging
   - Distribution의 구분 유형
      1. Web Distribution: HTTP/HTTPS 콘텐츠 전달 / 웹사이트 API, 정적 파일 전달에 주로 사용
      2. RTMP Distribution: 과거 RTMP 기반 미디어 배포. 레거시 기능이므로 시험 대비 우선 순위가 낮음

# Caching and Cache Behaviors
1. Cache Hit와 Cache Miss
   - Cache Hit
     - 사용자가 요청한 콘텐츠가 Edge Location(or Regional Edge Cache)에 캐싱되어 있고 유효한 상태라면 CloudFront는 Origin에 접근하지 않고 캐시에서 콘텐츠를 반환함
     - 장점
       - 응답 속도 향상
       - Origin 부하 감소
       - Origin 데이터 전송량 감소
       - 반복적인 요청에 대한 효율성 증가
   - Cache Miss
     - 사용자가 요청한 콘텐츠가 캐시에 없거나 만료된 경우 -> Origin에 컨텐츠를 요청
     - Origin에서 가져온 콘텐츠는 캐싱 정책에 따라 캐시에 저장됨
     - Cache Hit 비율이 높을수록 일반적은로 Origin 요청이 줄어들고 응답 성능이 개선됨
2. Cache TTL
   - TTL(Time To Live)는 CloudFront가 콘텐츠를 캐시에 유지하는 시간
   - Cache Policy에서는 세 가지 TTL을 설정함
     - Min TTL: 캐시 유지 최소 시간
     - Max TTL: 캐시 유지 최대 시간
     - Default TTL: Origin에서 캐시 지시 헤더를 보내지 않을 때 사용하는 기본 시간
     - 예시
       - Minimum TTL: 0
       - Default TTL: 3600
       - Maximum TTL: 86400
     - 주의 사항
       - Min TTL이 0보다 크면 Origin이 Cache-Control: no-cache, no-store, private를 지정하더라도 CloudFront는 Min TTL만큼 캐싱할 수 있음 -> 따라서 동적 콘텐츠가 민감한 콘텐츠를 제공하는 경우 TTL 설정을 신중하게 해야 함
      
3. Cache Policy와 Cache Key
   - Cache Policy는 어떤 요청 정보를 기준으로 캐시를 구분할 것인지 결정
   - Cache Key를 사용하여 요청한 콘텐츠가 기존 캐시에 존재하는지 판단
   - 대표적인 Cache Key 구성 요소
     - HTTP Headers, Cookies, Query Strings
   - 중요 Cache Key 선정 판단 기준
     - 요청에 따라 콘텐츠가 달라진다 -> 해당 정보를 Cache Key에 포함
     - 요청에 따라 콘텐츠가 달라지지 않는다 -> 불필요한 정보를 Cache Key에 포함할 필요 없으므로 포함X
     - Cache Key에 불필요한 정보를 많이 포함하면 캐시 객체가 지나치게 분산되어 Cache Hit Ratio가 낮아질 수 있음
     - ex. Query String에 따라 이미지 파일의 크기가 달라짐 -> Query String을 Cache Key에 포함
     - 단순한 추적용 Query String인 경우 캐시 키에 포함하지 않는 것이 효율적

4. Cache Policy와 Origin Request Policy의 차이(2순위 중요도)
   - Cache Policy
     - 주요 목적: Cache Key 제어
     - HTTP Headers: 캐시 구분에 사용 가능
     - Cookies: 캐시 구분에 사용 가능
     - Query Strings: 캐시 구분에 사용 가능
     - Cache Hit Ratio: 직접적인 영향
   - Origin Request Policy
     - 주요 목적: Origin에 전달할 요청 정보 제어
     - HTTP Headers: Origin에 전달 가능
     - Cookies: Origin에 전달 가능
     - Query Strings: Origin에 전달 가능
     - Cache Hit Ratio: 직접적인 캐시 키 변경은 없음

5. Cache Behavior
   - 요청 URL의 경로에 따라 어떤 Origin과 캐싱 정책을 사용할지 결정
   -  CloudFront Distribution
                |
         ------------------
         |                |
     /images/*         /api/*
         |                |
         v                v
      S3 Bucket          ALB
         |                |
    Static Files     Dynamic API
   - Path Pattern 예시
     - /images/*: S3, 이미지 제공 목적
     - /static/*: S3, CSS/JS 등 전송 목적
     - /api/*: ALB, API 요청 목적
   - 시험 예시: 한 기업이 CloudFront를 통해 정적 파일은 S3에서, 동적 API 요청은 ALB에서 제공하려 합니다. → 하나의 Distribution에 S3와 ALB를 각각 Origin으로 등록하고, /api/*와 Default Cache Behavior를 분리합니다.

6. Cache Invailidation
   - 캐싱된 콘텐츠의 TTL이 아직 만료되지 않았더라도 강제로 무효화하고 싶을 때 사용하는 기능
   - Cache Invailidation을 통해 특정 객체를 캐시에서 제거할 수 있음
   - Invailidatoin은 TTL과 달리 사용자가 명시적으로 캐시를 무효화하는 것이며, 즉각적인 캐시 갱신이 가능함. 따라서 긴급하게 콘텐츠를 업데이트해야할 때 활용하면 좋음


# Signed URLs, Signed Cookies, OAI/OAC
1. Signed URL
   - 특정 콘텐츠에 대한 접근 권한을 URL에 서명 형태로 부여하는 기능
   - 예시: 기업이 유료 동영상 서비스를 운영 중, 모든 사용자가 동영상에 접근할 수 있으면 안되고, 인증된 사용자에게만 일정 시간 동안 다운로드를 허용하고 싶음 -> Signed URL을 활용할 수 있음
   - Signed URL이 포함하는 정보
     - 접근할 콘텐츠 URL
     - 만료 시간
     - 서명(Signature)
     - Key 정보
   - 요청을 받으면 서명을 검증하고 접근 가능 여부를 판단함
   - Signed URL의 주요 특징
     - 특정 파일에 대한 접근 제한 가능
     - 만료 시간 설정 가능
     - Custom Policy를 이용하면 IP 주소 범위 등의 추가 조건 설정 가능
     - 사용자가 URL을 통해 AWS 자격 증명 없이 콘텐츠 접근 가능
   - 시험 예시
     - 한 기업이 비공개 파일을 특정 고객에게 10분 동안 다운로드할 수 있도록 제공하려 함 -> Signed URL
    
2. Signed Cookies
   - 여러 개의 비공개 콘텐츠에 대한 접근 권한을 쿠키로 제공하는 방식
   - /video/segment1.ts
     /video/segment2.ts
     /video/segment3.ts
     /video/segment4.ts
   - 이처럼 여러 파일이 제공되는 경우 각 파일마다 Signed URL을 생성하는 것 보다 Signed Cookies를 사용하여 여러 파일에 대한 접근 권한을 한 번에 제공하는 것이 효율적일 수 있음
   - Signed URL vs Signed Cookies
     - Signed URL
       - 접근 대상: 개별 파일
       - URL 변경: 서명 정보 포함
       - 주요 활용: 개별 파일 다운로드
     - Signed Cookies
       - 접근 대상: 여러 파일
       - URL: 기존 URL 유지 가능
       - 주요 활용: 동영상 스트리밍, 회원 전용 콘텐츠
     - 시험 판단 기준
       - 특정 파일 하나에 대한 제한적 다운로드 권한 부여 -> Signed URL
       - 여러 파일에 대한 접근 권한 부여 -> Signed Cookies

3. OAC(Origin Access Control)
   - 레거시 서비스인 OAI를 발전시긴 방식으로, OAI Identity 기반 요청 인증인 OAI와 달리, OAC는 SigV4서병을 통해 요청을 인증함
   - OAC를 통해 CloudFront가 비공개로 설정된 S3 Bucket에 접근할 수 있도록 할 수 있음
   - 주요 장점
     - 모든 AWS Region의 S3 Bucket 지원
     - SSE-KMS 암호화 객체 지원(OAI는 불가)
     - PUT, DELETE 등의 동적 요청 지원
     - CloudFront 요청에 대한 SigV4 기반 인증

4. OAC와 Signed URL의 차이
   - OAC
     - 보호 대상: Origin(S3)
     - 주요 목적: CloudFront만 S3에 접근할 수 있도록 제한
     - 적용 위치: CloudFront <-> S3
     - 주요 기능: Origin 접근 통제
   - Signed URL
     - 보호 대상: CloudFront를 이용하는 Viewer
     - 주요 목적: 인증된 사용자만 콘텐츠 접근
     - 적용 위치: 사용자 <-> CloudFront
     - 주요 기능: 사용자 접근 통제(지정된 사용자만 접근 허용)

# SSL/TLS와 SNI
1. CloudFront의 HTTPS
   - CloudFront는 사용자와 CloudFront 사이의 통신에 HTTPS를 적용할 수 있음
   - 또한 CloudFront와 Origin 사이의 통신에도 HTTPS를 사용할 수 있음
   - 두 구간의 HTTPS 설정은 별개임
   - 즉, CloudFront <-> 사용자: HTTPS / CloudFront <-> Origin: HTTP 구성도 가능함
   - 민감한 데이터가 전달되는 경우 보안성 강화를 위해 Origin과의 통신까지 HTTPS를 사용하는 것이 권장됨

2. SSL/TLS Certificate
   - 사용자가 사용자 정의 도메인으로 CloudFront에 접속하려면 해당 도메인에 대한 SSL/TLS 인증서가 필요함
   - AWS에서는 ACM을 활용할 수 있음
   - 단, CloudFront Distribution에 연결하는 사용자 정의 도메인의 ACM 인증서는 반드시 미국 동부(us-east-1/N.Virginia) 리전에 있어야 함
   - 즉, 애플리케이션의 Origin이 서울 리전에 있더라도, CloudFront의 Viewer HTTPS용 ACM 인증서는 us-east-1에 생성해야 함

3. SNI(Server Name Indication)
   - SNI는 TLS Handshake 과정에서 클라이언트가 접속하려는 도메인 이름을 서버에 전달하는 기능
   - CloudFront는 TLS Handshake에서 전달되는 SNI 정보를 통해 어떤 도메인에 해당하는 인증서를 반환해야 하는지 판단
   - SNI 특징
     - 하나의 IP 주소에서 여러 도메인의 HTTPS 연결 처리 가능
     - 대부분의 최신 브라우저와 클라이언트가 지원
     - CloudFront에서 권장하는 HTTPS 방식

# AWS Global Accelerator
AWS 글로벌 네트워크를 이용해 애플리케이션의 가용성과 네트워크 성능을 개선하는 서비스
1. Global Accelerator란?
   - 전 세계 사용자로부터 전달되는 트래픽을 AWS의 글로벌 네트워크로 유입시킨 뒤 적절한 AWS 리전의 Endpoint로 전달
   - ex. 한국 사용자와 미국 사용자 모두 미국 동부 리전의 EC2에 접속한다고 가정
   - Global Accelerator를 사용하면 사용자가 가까운 AWS Edge Location으로 접속한 후 AWS 글로벌 네트워크를 통해 Endpoint로 전달
   - 주요 장점
     - 네트워크 지연 시간 감소
     - 고정된 Static IP 제공
     - 장애 발생 시 정상 Endpoint로 신속한 연결 전환
     - AWS 글로벌 네트워크를 통한 트래픽 전달
     - TCP 및 UDP 기반 애플리케이션 지원
   - 중요 point: Global Accelerator는 콘텐츠를 캐싱하는 CDN이 아님. 캐싱 없이 네트워크 경로를 최적화하는 서비스임

2. Static Anycast IP
   - Global Accelerator는 기본적으로 두 개의 고정 IPv4 주소를 제공함
   - 이 주소들은 Anycast 방식으로 여러 AWS Edge Location에서 광고됨
   - 즉, 사용자가 동일한 IP 주소로 접속하더라도 네트워크 라우팅 관점에서 가장 적절한 진입점인 AWS Edge Location으로 연결됨(동일 주소라도 서로 다른 Edge Location과 연결될 수 있다는 의미)
   - 시험 예시
     - 한 기업은 전 세계 고객에게 서비스를 제공함. 고객의 방화벽에 등록할 수 있도록 변경되지 않는 고정 IP 주소가 필요하며, 네트워크 성능도 개선하고 싶음 -> Global Accelerator
    
3. Global Accelerator 구성 요소(2순위 중요도)
   - Accelerator: 전체 트래픽 가속 및 라우팅
   - Static IP: 클라이언트가 접속하는 고정 IP
   - Listener: 허용할 프로토콜과 포트 지정
   - Endpoint Group: 특정 AWS Region에 속하는 Endpoint 집합
   - Endpoint: 실제 트래픽이 전달되는 리소스

4. Standard Accelerator와 Custom Routing Accelerator(2순위 중요도)
   1. Standard Accelerator
      - 일반적인 글로벌 애플리케이션의 가용성과 성능을 개선하기 위한 유형
      - ALB, NLB, EC2, Elastic IP 등을 Endpoint로 함
      - 특징
        - Static Anycast IP 제공
        - 여러 리전의 Endpoint로 트래픽 전달
        - Endpoint Health Check
        - 장애 발생 시 정상 Endpoint로 전환
        - Endpoint Weight와 Traffic Dial 지원
   2. Custom Routing Acclerator
      - 특정 사용자에게 특정 EC2 인스턴스 또는 VPC 내 목적지를 직접 연결해야 하는 특수한 환경에 사용
      - VPC Subnet을 Endpoint로 함
      - ex. 게임 서버에서 사용자별로 특정 게임 세션을 제공해야 하는 경우에 활용
      - 특징
        - 특정 목적지로 트래픽을 결정적으로 전달
        - VPC Subnet을 Endpoint로 사용
        - 목적지 인스턴스 및 포트 매칭
        - Standard Accelerator와 달리 일반적인 Health Check 기반 Failover를 제공하지 않음

5. Endpoint Health Check와 Failover
   - Standard Accelerator는 Endpoint의 상태를 지속적으로 확인
   -          Global Accelerator
                      |
             -------------------
             |                 |
          US-East           AP-Northeast
             |                 |
             v                 v
            ALB               ALB
          Healthy           Unhealthy
   - AP-Northeast 리전의 Endpoint가 비정상이라면 Global Accelerator는 정상적인 Endpoint로 새로운 연결을 전달함
   - Global Accelerator의 장애 전환은 DNS TTL에 의존하지 않음
   - 따라서 신속한 장애 전환이 필요한 애플리케이션에 사용하면 유리함
   - 다만 Standard Accelerator에 정상 Endpoint가 단 하나도 없으면 Global Accelerator는 해당 Endpoint Group의 모든 Endpoint로 트래픽을 라우팅함. 따라서 모든 장애 상황에서 트래픽이 반드시 차단되는 것은 아님

# CloudFront vs Global Accelerator
1. CloudFront
   - 주요 목적: 콘텐츠 전달 및 캐싱
   - 주요 계층: HTTP/HTTPS 콘텐츠 전달
   - 캐싱: O
   - Static Anycast IP: 일반적인 고정 IP 제공 기능 아님
   - Edge Location: 콘텐츠 캐싱 및 전달 용도로 활용
   - Origin: S3, ALB, EC2, API 등
   - 장애 전환: Origin Group 등으로 지원
   - 주요 활용: 이미지, 동영상, 웹사이트, API 전송
2. Global Accelerator
   - 주요 목적: 네트워크 성능 및 가용성 개선
   - TCP/UDP 트래픽 전달
   - 캐싱: X
   - Static Anycast IP: 지원
   - Edge Location: 트래픽 진입점으로 활용
   - Endpoint: ALB, NLB, EC2, EIP 등
   - 장애 전환: Health Check 기반 Endpoint 전환
   - 주요 활용: 글로벌 애플리케이션, 게임, TCP/UDP 서비스
- 서비스 선택 기준
CloudFront를 선택하는 상황
- 정적 콘텐츠를 빠르게 제공해야 함
- 이미지와 동영상 캐싱이 필요함
- S3에 저장된 파일을 글로벌 사용자에게 배포해야 함
- Origin 서버의 부하를 줄여야 함
- Signed URL로 콘텐츠 접근을 제어해야 함
핵심: CDN + Caching

Global Accelerator를 선택하는 상황
- 고정된 Anycast IP가 필요함
- 글로벌 TCP/UDP 애플리케이션을 운영함
- 빠른 Endpoint 장애 전환이 필요함
- AWS 글로벌 네트워크를 통한 경로 최적화가 필요함
- IP Allowlist 환경에서 안정적인 진입 IP가 필요함
핵심: Static IP + Network Optimization

- CloudFront와 Global Accelerator를 함께 사용할 수 있을까?
  - 가능 -> 웹사이트는 CloudFront로 제공되고, 별도의 실시간 게임 서버는 Global Accelerator를 통해 제공할 수 있음
   - 서비스의 목적이 서로 다르므로 각각의 목적에 맞게 사용하면 됨
