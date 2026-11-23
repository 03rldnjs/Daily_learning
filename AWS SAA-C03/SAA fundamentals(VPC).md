# Amazon Virtual Private Cloud(VPC)
# AWS Global Infrastructure
- 전 세계에 분산된 AWS 인프라를 통해 고가용성, 낮은 지연 시간, 재해 복구 및 글로벌 서비스 제공을 가능하게 하는 기반
1. Region과 AZ(SAA를 위한 추가 지식)
  1. Region 선택 고려 사항
    1. 데이터 주권 및 규정 준수
    2. 사용자와의 지리적 거리 및 지연 시간
    3. 서비스 및 기능의 제공 여부
    4. 비용
    5. 재해 복구 및 가용성 요구사항
    -> 특정 AWS 서비스가 특정 Region에서 제공되지 않는 상황이라면, 다른 Region을 선택하거나 해당 리전에서 지원하는 대체 아키텍처를 고려해야 함
  2. AZ ID와 AZ Name의 차이
    - AZ Name: ap-northeast-2a처럼 표시되는 AZ 이름
    - AZ ID: apne2-az1처럼 표시되는 AZ의 고유 식별자
    - AZ Name은 AWS 계정마다 동일한 AZ를 다른 Name으로 표기될 수 있지만, AZ ID는 계정 간에도 동일한 물리적 AZ를 식별함
    - 즉, 두 계정에서 ap-northeast-2a라는 이름(AZ Name)이 같더라도 실제 물리적 AZ는 각각 apne2-az1, apne-az2로 다를 수 있음
    - AZ Name을 계정마다 달리 표현하여 특정 AZ에 트래픽이 몰리지 않도록 하고, 보안성을 향상시킴
  3. Multi-AZ와 Multi-Region은 해결하는 장애 범위가 다름
    - Multi-AZ는 하나의 리전 내에서 AZ 규모로 발생하는 장애에 대한 대응을 함(Region 내 사설 네트워크를 통해 AZ간 연결)
    - Multi-Region은 서로 다른 Region에 리소스나 서비스를 배치하여 Region 전체 규모의 장애에 대한 대응을 함(Region간 연결)

2. AWS Outposts
   - AWS의 인프라와 서비스를 고객의 온프레미스 환경으로 확장하는 서비스
   - AWS가 제공하는 하드웨어를 고객의 데이터센터나 사내 서버실에 설치하고, 그곳에서 AWS 서비스를 실행할 수 있도록 하는 것
   - 즉, AWS 클라우드의 운영 방식과 API를 유지하면서도 물리적인 실행 장소를 고객의 온프레미스 환경에 두는 서비스
   - Outposts를 사용하는 이유
     1. Low Latency(낮은 지연 시간)
        - 일반 AWS Region에 애플리케이션을 배치하면 온프레미스 시스템에서 AWS Region까지 네트워크를 통해 통신해야 함
        - 하지만 Outposts를 사용하면 애플리케이션을 온프레미스 시스템과 가까운 곳에서 실행할 수 있으므로 네트워크 지연 시간이 감소됨
     2. 데이터 로컬 처리
        - 기업의 데이터가 외부 AWS 데이터센터로 이동하기 전에 로컬 데이터센터 내부에서 처리되어야 하는 경우, 해당 데이터를 현장의 로컬에서 처리한 후, 이외의 데이터만 AWS Region으로 전달하여 처리할 수 있음
     3. 온프레미스 의존성 애플리케이션 Manage 가능
        - 기존 기업 시스템 중에서는 물리적 서버, 네트워크 장비, 데이터베이스 등 온프레미스 인프라에 강하게 의존하는 애플리케이션이 있음
        - 이 시스템들을 완전히 클라우드로 이전하기 어려운 경우 Outposts를 활용할 수 있음
    - Outposts의 구조
      - Outposts(On-premise)와 AWS Region이 연결되어있는 구조
      - 주요 개념 두가지
        1. Service Link(Home Region <-> Outposts)
           - **Outposts와 해당 Outposts의 Home Region을 연결**하는 암호화된 VPN(Virtual Private Network) 연결
           - 용도
             - Outposts의 관리 및 모니터링
             - 펌웨어 및 소프트웨어 업데이트
             - Region과 Outposts 간 VPC 트래픽 전달
             - Region의 AWS 서비스와 연동
           - 즉, Outposts는 고객 데이터 센터에 설치되어 있지만, AWS Region과 지속적으로 연결되어 운영되는 구조
           - 시험 point
             - Outposts는 Region과의 연결이 중요한 서비스
             - Service Link가 끊어지면 관리 및 Region 의존 작업에 영향을 미칠 수 있으므로 연결의 가용성을 고려해야 함.
        2. Local Gateway(On-premise <-> Outposts)
           - **Outposts와 고객의 온프레미스 네트워크를 연결**하는 네트워크 구성 요소
           - 사내 네트워크와 데이터 통신을 주 목적으로 함
           - Local Gateway는 Outposts Rack의 네트워크 구성 요소이며, Outposts Server에서는 Local Network Interface 등 다른 연결 방식을 사용함
      - Outposts는 Region과 AZ 중 어디에 속할까?
        - Outposts는 또다른 하나의 독립적 Region이 아님
        - 각 Outposts는 특정 리전의 특정 AZ에 연결되며, 해당 AZ의 확장으로 동작함(데이터센터가 해당 AZ에 존재하는 것은 아니지만, 해당 AZ에 존재하는 것처럼 동작)
        - VPC는 리전에 생성하지만, Outposts에 리소스를 배치하려면 해당 VPC에 Outpost Subnet을 생성해야 함
        - 이 Subnet에 EC2 인스턴스를 배치하면 실제 컴퓨팅은 고객 데이터센터에 설치된 Outposts 하드웨어서 처리 및 실행됨
      - Outposts의 하드웨어 관리
        - AWS가 하드웨어를 설치하고 관리하는 Fully Managed Service
        - 다만 고객의 시설에 설치되는 것이므로 고객도 전력, 공간, 냉각, 네트워크 연결 등 설치 환경을 준비해야 함
        - 모든 AWS 서비스가 Outposts에서 지원된다고 단정할 수 없음. Outposts의 형태와 Home Region에 따라 차이가 있으므로 사전에 확인하여야 함

3. AWS Local Zones
   - AWS Region의 인프라를 주요 대도시와 같은 특정 지역으로 확장하여, 최종 사용자와 가까운 곳에서 AWS 리소스를 실행할 수 있도록 하는 서비스
   - AWS Region의 데이터센터가 사용자와 멀리 떨어져 있어 지연 시간이 발생하는 경우, 사용자와 가까운 지역에 일부 AWS 인프라를 제공
     - ex. 미국의 주요 도시에서 사용자가 실시간 영상 편집 서비스를 제공한다고 가정
        - 사용자가 AWS Region까지 멀리 이동하지 않고 도시 인근의 Local Zone에서 실행되는 EC2 인스턴스에 접근하도록 구성하면 지연 시간을 단축시킬 수 있음
    - 핵심 특징
      1. 사용자와 가까운 곳에서 컴퓨팅 및 스토리지 제공
         - Local Zones는 지연 시간에 민감한 작업에 적합
           - 실시간 게임
           - 미디어 콘텐츠 제작 및 렌더링
           - 가상 데스트톰
           - 실시간 영상 처리
           - 지연 시간에 민감한 애플리케이션
      2. Parent Region과 연결
         - Local Zone 역시 독립적인 Region이 아님
         - 특정 AWS Region에 연결된 확장 인프라
         - 연결된 특정 리전을 Parent Region이라고 부름
      3. 역시 모든 AWS 서비스를 제공하는 것은 아님
         - AZ와 비교할 때 중요한 포인트
         - AZ는 리전의 핵심 인프라로서 폭넓은 AWS 서비스를 제공하지만, Local Zone은 지연 시간에 민감한 워크로드에 필요한 일부 서비스 중심으로 구성됨
         - 따라서 경우에 따라 사용할 수 없는 AWS 서비스가 존재할 수 있음 -> 지원 서비스 확인 필요
         - Local Zone에서 컴퓨팅을 실행하면서 다른 서비스는 Parent Region에서 이용하는 형태로 설계할 수 있음
         - 즉, 별도의 독립적인 VPC를 새로 만드는 것이 아니라 기존 VPC를 Local Zone까지 확장하는 방식
      
4. AWS Wavelength Zones
   - AWS Wavelength
     - 통신 사업자의 5G 네트워크 내부에 AWS 컴퓨팅 및 스토리지 인프라를 배치하여, 5G 모바일 기기와 사용자에게 초저지연 서비스를 제공
     - Local Zones와 마찬가지로 사용자와 가까운 곳에서 AWS 리소스를 실행한다는 공통점이 있음
     - 하지만 Wavelength는 특히 통신 사업자의 5G 네트워크와 연결된다는 점이 핵심적 차이
   - Wavelength를 사용하는 이유
     - 일반적인 5G 모바일 서비스의 통신 구조
       - 스마트폰에서 실시간 게임을 실행하고 있다고 가정할 때, 기존의 구조에서는 스마트폰의 요청이 통신 사업자의 네트워크를 거쳐 AWS Region까지 이동해야 할 수 있음
       - 이 과정에서 물리적인 거리오아 네트워크 경로로 인한 지연시간이 발생함
       - Wavelength를 사용하면 통신 사업자의 5G 네트워크 내부에 AWS 인프라를 배치할 수 있음
       - 대표적 활용 사례
         - 5G 기반 클라우드 게임
         - 자율주행 차량 및 커넥티드 카
         - 실시간 영상 스트리밍 및 처리
         - IoT 및 산업용 모바일 장치
         - AR/VR 서비스
    - Wavelength의 구조
      - AWS Parent Region <-> Wavelength Zone(통신 사업자 데이터 센터 내부 <-> 5G 스마트폰 및 모바일 기기)
      - 중요 구성 요소 2가지
        1. Wavelength Zone
           - 통신 사업자(SKT, KT, U+ 등)의 데이터센터에 배치된 AWS 인프라
           - 일반적인 AWS Region과 달리 통신 사업자의 5G 네트워크에 직접 연결되는 위치에 배치
           - Wavelength Zone은 Parent Region의 논리적 확장. 따라서 VPC를 Parent Region에서 생성한 후 Wavelength Zone에 Subnet을 생성하여 EC2 등의 리소스를 배치해야 함
        2. **Carrier Gateway**
           - 주요 역할
             - 특정 위치의 통신 사업자 네트워크에서 들어오는 트래픽 허용
             - 통신 사업자 네트워크로 나가는 트래픽 전달
             - 인터넷으로 나가는 아웃바운드 트래픽 전달
           - Wavelength와 통신 사업자 간 네트워크 연결이 가장 큰 역할임

5. Amazon CloudFront
   - CloudFront는 CDN(Content Delivery Network) 서비스로, 전 세계에 분산된 Edge Location을 이용해 사용자에게 콘텐츠를 빠르고 효율적으로 전달함
   - ex. 학국, 미국, 독일에 사용자가 있는 글로벌 쇼핑몰을 운영한다고 가정
     - 쇼핑몰의 이미지와 동영상이 미국의 AWS Region에 있는 S3 버킷에 저장되어 있다면, 한국 사용자가 이미지를 요청할 때 미국까지 데이터를 요청해 가져오느라 지연 시간이 발생하게 됨
     - 이때 CloudFront를 사용하면 사용자가 **자주 요청하는 콘텐츠**를 가까운 Edge Location에 미리 캐싱하여 빠르게 전달할 수 있음
   - CloudFront의 핵심 구성 요소
     1. Origin
        - CloudFront가 사용자에게 전달할 원본 콘텐츠를 가져오는 서버 또는 저장소
        - 대표적 Origin
          - Amazon S3 Bucket
          - Amazon EC2에서 실행되는 웹 서버
          - ALB
          - MediaPackage
          - 외부 HTTP 서버
     2. Distribution
        - CloudFront의 콘텐츠 배포 설정 단위
        - CloudFront를 통해 어떤 콘텐츠를 어디서 가져와 어떻게 사용자에게 전달할 것인지 정의하는 설정
        - Distribution 생성 시 설정 사항
          - Origin 서버
          - Cache Behavior
          - Viewer Protocol Policy
          - Cache Policy
          - HTTPS 인증서
          - 접근 제어 설정
        - CloudFront의 Distribution은 글로벌 서비스로, 특정 리전에 종속되는 일반적 리소스와 다름
     3. Edge Location
        - CloudFront가 사용자에게 콘텐츠를 전달하기 위해 사용하는 전 세계의 분산된 네트워크 거점
        - 사용자가 CloudFront Distribution에 접속하면 DNS가 해당 요청을 적절한 Edge Location으로 연결
        - 무조건 물리적 거리가 가까운 Edge Location으로 연결되는 것은 아니며, 일반적으로 지연 시간 등을 고려해 적절한 Edge Location이 선택됨
     4. Regional Edge Cache
        - Edge Location과 Origin 사이에 위치하는 중간 캐시 계층
        - ex. 특정 이미지가 한국의 Edge Location에서 한동안 요청되지 않아 캐시에서 제거됨
          - 다시 같은 이미지가 요청된 경우, Regional Edge Cache에 해당 콘텐츠가 남아 있다면 Origin까지 가지 않고 Regional Edge Cache에서 콘텐츠를 가져올 수 있음
        - Regional Edge Cache는 일반적인 Edge Location보다 더 큰 캐시 용량을 가지며, 인기 콘텐츠가 아닌 콘텐츠도 매번 Origin에 접근하지 않고 제공될 수 있도록 도움

   - CloudFront의 콘텐츠 전달 과정
     - ex. 상황 가정
       - Origin: 미국 리전의 S3 Bucket
       - 사용자: 대한민국
       - Edge Location: 한국의 CloudFront 거점
       - 동작 순서
         1. 사용자가 콘텐츠 요청
         2. DNS가 적절한 CloudFront Edge Location으로 요청 연결
         3. Edge Location이 캐시에 요청한 콘텐츠가 있는지 확인
         4. 콘텐츠가 있다면(Cache Hit) 바로 사용자에게 전달
         5. 콘텐츠가 없다면(Cache Miss) Regional Edge Cache를 확인하고, 거기에도 없다면 Origin에 요청
         6. **가져온 콘텐츠를 캐시에 저장**하고 사용자에게 전달
       - Regional Edge Cache는 모든 콘텐츠 요청에 반드시 거쳐야 하는 것은 아님, 캐시 계층의 실제 동작은 콘텐츠와 배포 설정에 따라 달라짐

   - TTL과 Cache Policy
     - TTL(Time To Live): 콘텐츠를 캐시에 보관할 시간
       - 웹사이트의 로고 이미지가 자주 변동되지 않는다면 오랜 시간 캐싱해도 됨
       - 반면 실시간 가격 정보처럼 자주 변경되는 데이터는 짧은 시간만 캐싱하거나 캐싱하지 않는 것이 적절
     - CloudFront Cache Policy
       - 세가지 TTL 설정
         1. Minimum TTL: 캐시할 최소 시간
         2. Default TTL: Origin이 별도의 캐시 지시자를 제공하지 않을 때 적용되는 기본 시간
         3. Maximum TTL: 캐시할 수 있는 최대 시간
       - 중요 주의 사항
         - Origin이 Cache-Control: no-cache 또는 no-store를 보내더라도 Min TTL이 0보다 크다면 CloudFront는 TTL 동안 캐싱할 수 있음
         - 즉, 캐싱을 완전히 방지하려면 Cache Policy의 Min TTL을 0으로 설정해야 함
         - 콘텐츠를 변경했는데, 기존 캐시가 계속 전달되는 상황에서는 Invalidation을 사용할 수 있음
         - 그러면 CloudFront가 해당 객체를 기존 캐시에서 무효화하여 다음 요청에서 최신 콘텐츠를 가져오도록 할 수 있음
   - CloudFront의 보안 기능
     - CloudFront는 콘텐츠에 대한 접근 제어 및 보안 기능도 제공함
       1. HTTPS
          - CloudFront는 Viewer와 CloudFront 간 HTTPS 통신을 지원함
          - 또한 Origin과 CloudFront 사이의 통신도 HTTPS로 설정할 수 있음
          - 사용자와 CloudFront 간 연결, CloudFront와 Origin 간 연결은 별개의 통신 구간임
       2.Origin Access Control(OAC)
          - 사용자가 CloudFront를 거치지 않고 S3의 직접 URL로 접근할 수 있다면 CloudFront에서 설정한 접근 제어를 우회할 수 있는 위험이 존재
          - 이를 방지하지 위해 OAC를 사용할 수 있음
          - OAC를 설정하면 지정된 CloudFront Distribution이 S3 객체를 읽도록 권한을 구성할 수 있음
          - 즉, 사용자가 CloudFront를 통해서만 콘텐츠에 접근할 수 있도록 할 수 있음
          - 기존 OAI보다 OAC가 더 권장되며, OAC는 SSE-KMS 암호화와 PUT/DELETE 요청 등의 기능도 지원함
       3. Signed URL과 Signed Cookie
          - 특정 사용자에게만 콘텐츠를 제공해야 한다면 Signed URL 또는 Signed Cookie를 사용할 수 있음
          - ex. 유료 동영상 서비스를 운영한다고 가정
            - Signed URL: **특정 파일 하나**에 대한 접근 권한을 제한할 때 적합(ex. 특정 유료 파일 하나를 다운로드하도록 허용해야하는 경우)
            - Signed Cookie: **여러 파일**에 대한 접근 권한을 한 번에 제공할 때 적합(ex. 동영상 강의의 여러 영상 파일을 재생해야 하는 경우)
   - CloudFront와 Global Accelerator의 차이
     - CloudFront
       - 핵심 목적: 콘텐츠 전송 가속
       - 주요 방식: 콘텐츠 **캐싱**
       - 캐싱: O
       - 프로토콜: 주로 HTTP/HTTPS(Layer 7, 애플리케이션 레이어)
       - 주요 기능: Edge Location, CDN
       - 대표 사례: 이미지, 동영상, 웹 콘텐츠
     - Global Accerlerator
       - 핵심 목적: 애플리케이션 네트워크 연결 최적화
       - 주요 방식: AWS 글로벌 네트워크를 통한 트래픽 라우팅(Edge Location 활용)
       - 캐싱: X
       - 프로토콜: TCP/UDP (Layer 3/4, 네트워크/전송 레이어)
       - 주요 기능: 고정 Anycast IP, Endpoint 장애 조치
       - 대표 사례: 게임 서버, API, 글로벌 애플리케이션
    - 구분 방법
      - 전 세계 사용자에게 이미지와 동영상을 빠르게 제공하고 싶다 -> CloudFront
      - 전 세계 사용자의 TCP/UDP 트래픽을 가장 적절한 AWS 엔드포인트로 전달하고 싶다 -> Global Accelerator
    - 특히, CloudFront는 콘텐츠를 캐싱하지만, Global Accelerator는 콘텐츠를 캐싱하지 않는다는 차이를 기억해야 함

+ Home Region과 Parent Region
  - Parent Region과 Home Region이 서로 다른 개념은 아님, 그러나 AWS 서비스별로 공식 용어가 다른 것은 사실임
  - Outposts -> Home Region(Parent Region으로 표현해도 큰 문제 없음)
  - Local Zones -> Parent Region
  - Wavelength -> Parent Region


# IP Addressing
1. IPv4의 구조
  - IPv4란? 
   - 네트워크에서 장치를 식별하고 통신 경로를 지정하기 위해 사용하는 주소 체계
   - 총 32비트(32 bits)로 구성됨
   - 일반적으로 다음과 같은 10진수 형식으로 표현됨
     - 192.168.1.10(.을 기준으로 각각 8bits -> 8 + 8 + 8 + 8 = 32bits)
     - 각 숫자는 8비트로 구성된 Octet(옥텟)
     - 8비트로 표현할 수 있는 값음 0~255이믜로 IPv4 주소의 각 숫자는 항상 0~255 범위에 존재함
     - ex. 192.168.1.10의 2진수 표현
       - 192 = 11000000
       - 168 = 10101000
       - 1 = 00000001
       - 10 = 00001010
     - 32비트로 표현할 수 있는 전체 주소의 개수 = 2의 32승 = 4,294,967,296(약 43억 개)
  - IPv4주소의 Network와 Host
    - IPv4주소는 크게 두 부분으로 구분됨
      - Network Portion: 해당 IP 주소가 속한 네트워크를 식별
      - Host Portion: 해당 네트워크 내부의 개별 장치를 식별
        - ex. 192.168.1.10/24 -> 앞의 24비트가 Network Portion이라는 의미
        - 즉, 192.168.1은 네트워크 식별을 위한 정보, 10은 호스트 식별의 위한 정보임
        - 따라서 192.168.1.10/24의 의미
          - Network Address: 192.168.1.0
          - Host Address: 2192.168.1.10
          - Broadcast Address: 192.168.1.255
        - 즉, 192.168.1.0/24라는 네트워크 안에 여러 장치가 존재할 수 있으며, 각가의 장치는 서로 다른 Host Address를 할당 받음

2. CIDR과 Subnet Mask
   - CIDR이란?
     - IP 주소에서 Network Portion이 몇 비트인지 나타내는 표기법(ex. 192.168.1.10/24에서 /24부분)
     - 예시에서 설명한 바와 같이, CIDR 숫자가 커질수록 Network Portion이 커지고, Host Portion은 작아짐
   - Subnet Mask란?
     - Network Portion과 Host Portion을 구분하기 위한 **32비트 값**
     - ex. /24의 Subnet Mask는 11111111.11111111.11111111.00000000
     - CIDR과 Subnet Mask는 서로 다른 개념이 아니라 동일한 네트워크 경계를 서로 다른 형식으로 표현한 것.
     - 이해를 위한 추가 예시
       - ex. /25 = 255.255.255.128 -> 총 25비트가 Network Portion이므로 마지막 자리를 2진수로 표현하면 .10000000임. 이를 다시 10진수로 변환하면 128이므로 위와 같은 Subnet Mask가 나타나게 됨.
       - /27도 동일한 방식으로 계산하여 마지막 자리는 128 + 64 + 32 = 224이므로 255.255.255.224가 Subnet Mask가 됨
   - IP 주소 개수 계산
     - IPv4 네트워크의 전체 주소 개수는 다음 공식으로 계산됨
     - 2^(32-CIDR Prefix)
     - ex. /24라면 Host Portion이 8이므로 해당 네트워크의 주소 개수는 2의 8승인 256개임
     - 주의사항 -> 일반적인 IPv4 서브넷에서는 네트워크 주소와 브로드캐스트 주소를 호스트에 할당하지 않으므로, 사용 가능한 주소는 전체 개수에서 2개를 제외함.
     - ex. 일반적인 /24 네트워크는 256개 중 254개를 호스트에서 사용할 수 있음
     - AWS VPC Subnet은 다름. 추후 설명 예정

3. Private IP Address Ranges
   - Public IP와 Private IP
     1. Public IP
        - 사용 범위: 인터넷에서 라우팅 가능
        - 인터넷에서 직접 접근: 가능(보안/라우팅 조건 충족 시)
        - 주소 중복: 전 세계적으로 고유해야 함
        - 주요 사용처: 인터넷 서비스 서버
     2. Private IP
        - 사용 범위: 사설 네트워크 내부
        - 인터넷에서 직접 접근: 불가
        - 주소 중복: 서로 다른 사설 네트워크인 경우 중복 가능
        - 주요 사용처: 내부 서버, DB, 사내 네트워크
   - RFC 1918: Private IPv4 Address Ranges
     - Private IP 주소는 RFC 1918이라는 표준에 정의되어 있음(Class A,B,C는 과거의 Classful Addressing 체계에 따른 범위의 별칭임. 현재 CIDR 기반 네트워크 설계에서는 클래스 자체보다 CIDR Prefix를 기준으로 판단함
       1. Class A: 10.0.0.0/8 (16,777,216개 주소 / 2의 24승)
       2. Class B: 172.16.0.0/12 (1,048,576개 주소 / 2의 20승)
       3. Class C: 192.168.0.0/16 (65,536개 주소 / 2의 16승)
     - 특히, 172번 대역이 자주 등장함
       - 172.16.0.0 ~ 172.31.255.255 -> Private IP
       - 172.15.0.1 -> Private IP 아님
       - 172.32.0.1 -> Private IP 아님
       - 따라서 시험에서는 172.16/12라는 범위를 정확하게 기억하는 것이 중요
   - Private IP의 특징
     - Private IP는 인터넷에 직접 라우팅되지 않음
     - ex. 두 개의 서로 다른 네트워크에서 다음과 같은 주소를 사용한다고 가정
       - 회사 A: 192.168.1.10
       - 회사 B: 192.168.1.10
       - 두 네트워크는 서로 독립된 네트워크이므로 동일한 Private IP를 사용해도 무방함
       - 하지만 두 네트워크를 VPN이나 Direct Connect로 연결하려는 경우에는 IP 주소 범위가 겹치면서 라우팅이 모호해져 문제가 발생할 수 있음
       - 따라서 VPC와 온프레미스 네트워크를 VPN 또는 Direct Connect로 연결하는 시나리오에서는 CIDR Block이 서로 겹치지 않도록 설계해야 함

4. AWS VPC에서의 IP Addressing
   - VPC CIDR Block
     - VPC를 생성할 때 해당 VPC가 사용할 IPv4 CIDR Block을 지정해야 함
     - ex. VPC CIDR: 10.0.0.0/16
     - 이는 VPC에서 총 65,536(2의 (32 - 16)승)개의 IPv4 주소 범위를 확보한다는 의미임
     - AWS VPC의 IPv4 CIDR 크기는 기본적으로 /16부터 /28까지 지정할 수 있음
   - VPC를 Subnet으로 분할하기
     - 하나의 VPC는 여러 Subnet으로 나눌 수 있음
     - ex. 10.0.0.0/16 VPC를 다음과 같이 분할 가능
       - Public Subnet(AZ-A): 10.0.1.0/24
       - Private Subnet(AZ-A): 10.0.2.0/24
       - Private Subnet(AZ-B): 10.0.3.0/24
     - 중요 규칙
       1. Subnet의 CIDR은 VPC의 CIDR 범위 안에 포함되어야 함(10.0.0.0/16이므로 Subnet의 IP는 10.0까지는 동일해야 함)
       2. 동일 VPC 내 Subnet들의 CIDR은 서로 겹치면 안됨
       3. 각 Subnet은 하나의 AZ에 속함
       4. 하나의 VPC는 여러 AZ에 걸쳐 Subnet을 생성할 수 있음
       5. 동일한 VPC 안에 IP 주소가 겹치는 경우가 없어야 함
          - ex. 다음 두 Subnet은 사용할 수 없음
            - Subnet A: 10.0.1.0/24
            - Subnet B: 10.0.1.128/25
          - 두 주소의 범위가 Subnet A의 마지막 8비트 숫자가 128을 넘어가는 순간부터 128개가 겹치므로 불가
   - AWS가 예약하는 5개의 IP 주소
     - 일반적인 네트워크에서는 Network Address와 Broadcast Address를 제외한 주소를 호스트에 사용할 수 있음
     - 그런데 AWS VPC의 IPv4 Subnet에서는 총 5개의 IP 주소를 AWS가 예약함
     - ex. 10.0.1.0/24 Subnet을 생성했다고 가정
       - 10.0.1.0 -> Network Address
       - 10.0.1.1 -> VPC Router
       - 10.0.1.2 -> Amazon 제공 DNS Server
       - 10.0.1.3 -> 향후 사용을 위해 예약
       - 10.0.1.255 -> Broadcast Address
     - 따라서 전체 256개의 주소 중 5개를 제외한 251개만 사용할 수 있음
     - 특히 AWS에서는 Subnet의 /28이 주소 개수의 하한선임. 즉, /27, /24 등은 가능하지만, /31, /30 등은 불가능함. 참고로 /28은 사용 가능한 주소가 11개뿐임(2의 (32-28)승 - 5)

5. Public Subnet과 Private Subnet의 관계
   - AWS에서는 Subnet의 Public/Private 구분이 IP 주소만으로 결정되지 않음
   - Public Subnet
     - 일반적으로 Route Table에 다음 경로가 설정된 Subnet임
     - Internet Gateway를 통해 인터넷과 통신할 수 있도록 라우팅이 설정된 것
     - 단, EC2가 실제로 인터넷과 직접 통신하려면 Public IPv4주소 또는 Elastic IP 등도 필요하며, Security Group과 NACL 등의 조건도 충족해야 함
   - Private Subnet
     - 일반적으로 Internet Gateway로 향하는 직접적인 기본 경로가 없는 Subnet
     - 대신 NAT Gateway를 통해 인터넷으로 나가는 경로를 구성할 수 있음(NAT instance도 가능)
     - NAT Gateway를 활용하면 Private Subnet에 있는 EC2 instance가 인터넷으로 요청을 보낼 수 있지만, 일반적인 NAT Gateway 구성에서는 외부 인터넷이 인스턴스로 접근할 수는 없음


# Amazon VPC
1. Amazon VPC란?
  - VPC의 개념
    - AWS 클라우드 내에 논리적으로 격리된 가상 네트워크를 생성할 수 있도록 해주는 서비스
    - AWS 안에 자신만의 네트워크 공간을 만드는 것
    - VPC를 생성하면 다음과 같은 네트워크 환경을 구성할 수 있음
      - IP Address Range(CIDR Block) 지정
      - Subnet 생성
      - Route Table을 통한 네트워크 경로 설정
      - Internet Gateway를 통한 인터넷 연결
      - NAT Gateway를 통한 아웃바운드 인터넷 연결
      - Security Group 및 Network ACL을 통한 트래픽 제어
  - VPC의 주요 특징
    - Logical Isolation: 다른 VPC와 논리적으로 격리되어있음
    - Regional Resource: 하나의 AWS Region에 생성
    - Multi-AZ: 여러 AZ에 걸쳐 Subnet 구성 가능
    - CIDR Block: VPC가 사용할 IP 주소 범위 지정
    - Custom Network: Route Table, Gateway, Security Group 등으로 네트워크 구성
  - VPC는 Region 단위의 리소스이며, Subnet은 AZ 단위의 리소스임
    - ex. 서울 리전에 VPC를 하나 생성한 다음 서로 다른 AZ에 Subnet을 각각 배치할 수 있음
2. VPC CIDR Blocks
  - VPC CIDR Block이란?
    - 해당 VPC에서 사용할 수 있는 IPv4 주소의 범위를 의미함
    - ex. 10.0.0.0/16으로 CIDR Block을 설정했다고 가정
      - Network Portion: 16bits
      - Host Portion: 16bits
      - 전체 IPv4 주소 개수 = 2의 16승개 = 65,536개
      - 주소 범위: 10.0.0.0 ~ 10.0.255.255
    - AWS VPC의 기본 IPv4 CIDR Block은 /16부터 /28까지 지정할 수 있음
    - AWS에서 VPC CIDR을 설정할 때 고려사항
      - RFC 1918 Private IP 범위를 주로 사용함
      - VPC의 CIDR은 기존 네트워크와 겹치지 않도록 설계해야 함
      - VPC에 여러 IPv4 CIDR Block을 연결할 수도 있음
      - 추가 CIDR Block을 연결하면 VPC에서 사용할 수 있는 IP 주소 범위를 확장할 수 있음
      - 존재하는 CIDR을 수정할 수 없음 -> 따라서 처음 설정할 때 신중해야 함
    - Primary CIDR과 Secondary CIDR
      - Primary IPv4 CIDR: VPC 생성 시 지정하는 기본 CIDR(기본 IP 주소 범위)
      - Secondary IPv4 CIDR: 이후 VPC에 추가로 연결하는 CIDR(추가로 확보한 IP 주소 범위)
    - VPC CIDR과 Subnet CIDR의 관계
      - VPC CIDR은 전체 네트워크의 주소 범위이고, Subnet CIDR은 그 범위를 더 작은 네트워크로 나눈 것
      - ex. 다음과 같은 설계 가능
        - VPC CIDR: 10.0.0.0/16 -> 65,536개
        - Public Subnet A: 10.0.1.0/24 -> 256개
        - Public Subnet B: 10.0.2.0/24 -> 256개
        - Private Subnet A: 10.0.3.0/24 -> 256개
        - Private Subnet B: 10.0.4.0/24 -> 256개
      - 모든 Subnet CIDR은 반드시 VPC CIDR 안에 포함되어야 하고, Subnet CIDR끼리 겹치는 부분이 존재하면 안 됨.
     
3. Subnet
   - VPC 공간을 더 작은 네트워크로 분할한 것
   - Subnet의 기본 개념
     - VPC CIDR Block의 일부 주소 범위를 할당받아 생성
     - ex. VPC CIDR이 10.0.0.0/16이라면 다음과 같이 Subnet을 구성할 수 있음
       - 10.0.1.0/24
       - 10.0.2.0/24 등
     - 하나의 Subnet은 반드시 하나의 AZ에 속함
     - 따라서 고가용성을 확보하려면 여러 AZ에 Subnet을 분산 배치해야 함
   - Public Subnet과 Private Subnet
     1. Public Subnet
       - Public Subnet은 연결된 Route Table에 Internet Gateway로 향하는 경로가 있는 Subnet임
       - ex. 경로
         - 10.0.0.0/16    타겟: local
         - 0.0.0.0/0      타겟: Internet Gateway
         - 0.0.0.0/0은 모든 IPv4 주소를 의미하는 기본경로(/0이므로 마스킹된 부분도 없음)
         - 따라서 외부 인터넷과 통신할 수 있는 네트워크 경로가 만들어짐
       - 단, Public Subnet에 EC2를 배치했다고 자동으로 인터넷에 접근할 수 있는 것은 아님
       - EC2에 Public IP가 있어야 하고, Security Group과 NACL 등의 조건도 충족해야 함
     2. Private Subnet
       - Internet Gateway로 직접 연결되는 경로가 없는 Subnet
         - 일반적으로 다음과 같이 구성
           - ex.
           - 10.0.0.0/16     타겟: local
           - 0.0.0.0/0       타겟: NAT Gateway
         - 이와 같이 구성하면 Private Subnet에서 NAT Gateway를 통해 인터넷으로 요청을 보낼 수 있음.
         - 하지만 외부 인터넷에서 Private Subnet의 EC2로 직접 새로운 연결을 시작할 수는 없음
   - Public과 Private Subnet 비교
     - Public Subnet
       - Internet Gateway 직접 경로: 있음
       - 인터넷으로 Outbound 통신: 가능
       - 인터넷에서 직접 접근: 조건 충족 시 가능
     - Private Subnet
       - Internet Gateway 직접 경로: 없음
       - 인터넷으로 Outbound 통신: NAT Gateway를 통해 가능
       - 인터넷에서 직접 접근: 일반적으로 불가능
     + Isolated Subnet: 외부 네트워크로 향하는 경로가 아예 없는 Subnet. VPC 내부 통신만 허용하는 형태로 사용 가능
     + VPN-only Subnet: 인터넷 게이트웨이 대신 VPN을 통해 온프레미스 네트워크와 통신하도록 구성 가능
    
4. AWS Public and Private Services
  - Public Service Endpoint: AWS 서비스의 공개된 엔드포인트를 통해 접근
    - ex. Amazon S3, Amazon DynamoDB, Amazon SQS, AWS Systems Manager
  - Private Connectivity: VPC 내부에서 사설 네트워크 경로를 통해 AWS 서비스에 접근 
    - VPC Endpoint
      1. Gateway Endpoint
         - Amazon S3와 Amazon DynamoDB에서 사용가능
         - 특징
           - Route Table에 Endpoint를 대상으로 하는 경로 추가
           - 별도의 ENI를 생성하지 않음
           - NAT Gateway나 Internet Gateway를 거치지 않고 서비스에 사설 경로로 접근 가능(즉, 인터넷을 거치지 않고 리소스에 접근 가능)
           - Gateway Endpoint 자체에는 별도의 시간당 사용 요금이 없음
      2. Interface Endpoint
         - 대부분의 AWS 서비스와 AWS Private Link를 활용하는 서비스에서 사용 가능
           - ex. AWS Systems Manager, Amazon CloudWatch, AWS Secrets Manager, AWS Key Management Service, Amazon SNS
         - 특징
           - Subnet에 ENI를 생성
           - 해당 ENI에 Private IP 할당
           - Private IP를 통해 AWS 서비스에 접근
           - 일반적으로 시간당 요금과 데이터 처리 요금이 발생함
    - Gateway Endpoint vs Interface Endpoint
      - Gateway Endpoint
        - 기반 기술: VPC Endpoint
        - 연결 방식: Route Table
        - ENI 생성: 없음
        - 지원 서비스: S3, DynamoDB
        - 요금: Endpoint 시간당 요금 없음      
        - NAT Gateway: 불필요
        - Internet Gateway: 불필요
      - Interface Endpoint
        - 기반 기술: AWS Private Link
        - 연결 방식: ENI 및 Private IP
        - ENI 생성: 있음
        - 지원서비스: 다양한 AWS 리소스 및 일부 외부 서비스
        - 요금: 시간당 및 데이터 처리 요금 발생
        - NAT Gateway: 불필요
        - Internet Gateway: 불필요   
  - 시험에서의 구분방법
    - S3 또는 DynamoDB에 인터넷 없이 사설 연결 -> Gateway Endpoint
    - Systems Manager, CloudWatch 등 다양한 AWS 서비스에 사설 연결 -> Interface Endpoint
    - 다른 AWS 계정의 서비스나 지원되는 SaaS 서비스에 사설 연결 -> AWS Private Link
    + S3와 DynomoDB도 Interface Endpoint를 지원하는 구성이 있으므로, 두 서비스는 Gateway Endpoint만 사용할 수 있다고 외우면 안됨. 다만 일반적인 비용 효율적인 VPC 접근 문제에서는 Gateway Endpoint를 사용하는 것이 적절함

5. 최종 용어 정리
   - VPC: 리전 단위의 논리적으로 격리된 네트워크
   - VPC CIDR: VPC의 전체 IP 주소 범위
   - Primary CIDR: VPC 생성 시 지정하는 기본 CIDR
   - Secondary CIDR: 기존 VPC에 추가하는 주소 범위
   - Subnet: 하나의 AZ에 속하는 VPC의 IP 주소 범위(하나의 AZ에 여러 Subnet이 있을 수는 있지만, 하나의 Subnet이 여러 AZ에 걸쳐있을 수는 없다는 의미)
   - Public Subnet: Internet Gateway로 향하는 직접 경로가 있는 Subnet
   - Private Subnet: Internet Gateway로 향하는 직접 경로가 없는 Subnet
   - NAT Gateway: Private 리소스의 아웃바운드 인터넷 통신
   - Gateway Endpoint: S3, DynamoDB에 대한 사설 연결(VPC Endpoint의 하위 범주)
   - Interface Endpoint: PrivateLink 기반의 사설 연결(VPC Endpoint의 하위 범주)
   - 기억해야할 것들
     1. Public Subnet과 Private Subnet의 차이는 Route Table의 설정입니다.(Internet Gateway로의 연결)
     2. Private Subnet이라고 해서 인터넷 아웃바운드 통신이 불가능한 것은 아님 -> NAT Gateway를 통해 아웃바운드 통신 가능(인터넷에서 선제적으로 Private Subnet으로 접근하는 것은 일반적으로 불가능)
     3. AWS Public Endpoint를 사용하는 것과 인터넷을 통해 접근하는 것은 반드시 같은 의미가 아님. 즉, Public Endpoint를 사용한다는 사실만으로, 반드시 인터넷을 통해 통신한다는 의미는 아님
  
# Security Groups and Network ACLs
- Security Groups: Stateful
- Network ACL: Stateless
  1. Stateful Firewall과 Stateless Firewall
     1. Stateful Firewall
        - 통신 연결의 상태를 **추적하는** 방화벽
        - 내가 먼저 요청한 통신에 대한 응답은 별도의 규칙을 추가하지 않아도 허용하는 방식
        - ex. EC2 인스턴스가 외부 서버에 HTTPS 요청을 보낸다고 가정
          - Stateful Firewall에서, EC2가 먼저 요청을 보냈으므로 방화벽은 해당 연결을 기억했다가 이후 외부 서버가 응답을 보내면 별도의 Inbound 규칙이 없어도 응답 트래픽을 허용함
          - 단, 기존에 허용된 연결에 대한 응답만 자동으로 허용한다는 의미(모든 외부 Inbound 트래픽을 허용하는 것이 아님)
     2. Stateless Firewall
        - 통신 연결 상태를 **추적하지 않는** 방화벽
        - 따라서 Inbound와 Outbound 트래픽을 각각 독립적으로 검사함
        - Stateful과 달리, 외부 서버에 HTTP 요청을 보내도록 허용했더라도, 돌아오는 응답 트래픽은 별도의 Inbound 규칙으로 혀용해야 함
        - 즉, 요청과 응답을 하나의 연결로 묶어서 판단하지 않음
    3. 두 방식 비교
       - Stateful
         - 연결 상태 추적: O
         - Inbound 검사: 수행
         - Outbound 검사: 미수행
         - 응답 트래픽: 자동 허용
         - 대표적 AWS 기능: Security Group
       - Stateless
         - 연결 상태 추적: X
         - Inbound 검사: 수행
         - Outbound 검사: 수행
         - 응답 트래픽: 별도 규칙에 따름
         - 대표적 AWS 기능: Network ACL(NACL)
  2. Security Group(SG)
     - EC2와 같은 AWS 리소스의 네트워크 인터페이스에 연결하여 트래픽을 제어하는 Stateful 가상 방화벽
     - 특정 EC2에 누가 접근할 수 있는지, EC2가 어디로 통신할 수 있는지를 설정하는 보안 장치
     1. 주요 특징
        - 적용 범위: 리소스의 네트워크 인터페이스(ENI) 수준(인스턴스 정도/ 개별 리소스에 대한 보호)
        - 방식: Stateful
        - 규칙: Allow만 지원, Deny는 지원하지 않음
        - 규칙 평가: 적용 가능한 모든 규칙을 종합하여 판단
        - 기본 동작: 명시적으로 허용되지 않은 트래픽은 자동 차단(Allow만 지원 -> Whitelist 방식)
        + Security Group은 EC2 인스턴스에 연결할 수 있으며, 하나의 EC2에 여러개의 Security Group을 연결하는 것도 가능함
     2. Inbound Rules와 Outbound Rules
        - Inbound Rules: 외부에서 해당 리소스로 들어오는 트래픽을 제어
        - Outbound Rules: 해당 리소스에서 외부로 나가는 트래픽을 제어
        - 새로 생성한 Security Group은 기본적으로 Inbound 규칙이 없고, Outbound는 모든 트래픽을 허용함. 다만 Default Security Group은 별도의 기본 규칙을 가짐
  3. 여러 Security Group을 연결하면?
     - ex. EC2에 다음 두 Security Group을 연결했다고 가정
       - SG-A: HTTP 80 허용
       - SG-B: HTTPS 443 허용
       - 이 경우 해당 EC2는 HTTP와 HTTPS 모두 접근을 허용함
     - 여러 Security Group의 Allow 규칙은 합산되어 적용됨. 하나의 Security Group에서 허용하지 않은 포트라고 해서 다른 Security Group의 허용 규칙까지 무효화되는 것은 아님
     + Security Group의 참조
       - Security Group은 다른 Security Group을 Source 또는 Destination으로 참조할 수 있음
       - ex. 3-Tier 아키텍처
       - Internet User -> Web Server(Inbound: HTTP/HTTPS from Internet) -> Application Server(SG-App)(Inbound: SG-Web에서 오는 요청만 허용) -> Database Server(SG-DB)(Inbound: SG-App에서 오는 요청만 허용)
       - 이렇게 구성하면 Application Server는 Web Server를 통해서만 접근할 수 있고, Database Server는 Application Server를 통해서만 접근할 수 있음

3. Network ACL(NACL)
   - Subnet에 적용하는 Stateless 네트워크 방화벽
   - Security Group이 **개별 리소스를 보호**한다면, NACL은 **Subnet의 경계에서 들어오고 나가는 트래픽을 제어**함
   1. 주요 특징
      - 적용 범위: Subnet 수준
      - 방식: Stateless
      - 규칙: Allow와 Deny 모두 지원
      - 규칙 평가: 낮은 번호부터 순차적으로 평가
      - 기본 동작: 일치하는 규칙이 없으면 일단 차단
      + 추가 특징
        - 하나의 Subnet에는 한 번에 하나의 NACL만 연결할 수 있음
        - 하나의 NACL을 여러 Subnet에 연결할 수 있음
        - 모든 Subnet은 반드시 하나의 NACL과 연결되어야 함. 별도로 지정하지 않으면 Default NACL이 연결됨
        - 같은 Subnet 안에 있는 인스턴스 간의 통신은 NACL이 필터링하지 않음(NACL은 서브넷 단위 방화벽이므로 Subnet 내부에서 일어나는 통신에 대한 필터링은 하지 않음)
   2. Inbound Rules와 Outbound Rules
      - Rule Number가 존재함. 낮은 번호부터 순서대로 규칙을 검사하며, 트래픽이 처음으로 일치하는 규칙을 적용함
      - ex.
      - 100번 규칙: 203.0.1113.10/32 DENY
      - 110번 규칙: 0.0.0.0/0 ALLOW
      - 203.0.113.10에서 들어오는 트래픽은 100번 규칙에서 미리 ALLOW됨
      - NACL은 규칙의 순서가 매우 중요함. 마지막까지 일치하는 규칙이 없으면 기본적으로 차단됨
   3. Stateless이므로 Ephemeral Port(임시포트)가 중요하다
      - Stateless Firewall은 요청과 응답을 별도로 검사해야 함.
      - AWS에서는 이 때문에 Ephemeral Port를 허용해야하는 상황이 발생함
      - ex. 예시 통신 과정
        1. Client가 임시 포트 55000을 사용해 EC2의 443번 포트로 요청
        2. NACL Inbound에서 목적지 포트 443을 허용해야 함
        3. EC2가 응답을 보냄
        4. 응답 패킷의 목적지 포트는 Client가 사용했던 55000번 포트
        5. NACL Outbound에서 해당 임시 포트로 향하는 트래픽을 허용해야 응답이 전달됨
      - 즉, NACL은 연결 상태를 기억하지 않기 때문에 응답 트래픽도 독립적으로 허용해야 함
      - 반대로 EC2가 먼저 외부 HTTPS 서버에 요청하는 경우
        - Outbound: 목적지 포트 443 허용
        - Inbound: EC2의 임시 포트 범위로 들어오는 응답 허용
      - AWS 문서에서도 NACL을 제한적으로 설정할 때 임시 포트 범위를 고려하도록 안내함
      - SAA 문제에서는 일반적으로 1024-65535 범위임
4. Security Group과 NACL 종합 비교
   - Security Group
     - 적용 범위: 리소스/ENI 수준
     - 방식: Stateful
     - 허용 규칙: Allow만
     - 규칙 평가: 모든 규칙 종합 평가
     - 응답 트래픽: 자동 허용
     - 적용 대상: 연결된 리소스
     - 기본 Inbound: 허용 규칙 없음
     - 기본 Outbound: 모두 허용
    - Network ACL
      - 적용 범위: Subnet 수준
      - 방식: Stateless
      - 허용 규칙: Allow & Deny
      - 규칙 평가: Rule Number 기반(낮은 번호부터 순차 평가)
      - 응답 트래픽: 별도의 규칙의 적용을 받음
      - 적용 대상: 연결된 Subnet 전체
      - 기본 Inbound: Default NACL은 모두 허용
      - 기본 Outbound: Default NACL은 모두 허용
     
5. 시험 대비 핵심 포인트
   - 특정 EC2에만 접근을 허용하고 싶다 -> Security Group
   - 특정 IP 대역을 명시적으로 차단하고 싶다 -> NACL
   - 응답 트래픽에 대한 별도 규칙 없이 통신하고 싶다 -> Security Group(Stateful)
   - 요청과 응답의 규칙을 각각 설정해야 한다 -> NACL(Stateless)
   - 특정 Subnet 전체에 보안 규칙을 적용하고 싶다 -> NACL
   - 다른 Security Group을 Source로 지정하고 싶다 -> Security Group

- 꼭 기억해야할 핵심
  1. Security Group =  Stateful + Allow only + 리소스 수준
  2. NACL = Stateless + Allow & Deny + Subnet 수준
  3. NACL은 낮은 Rule Number부터 평가, SG는 종합 평가

6. 왜 SG는 Stateful이고, NACL은 Stateless일까?
  1. Security Group이 Stateful인 이유
     - 일반적인 웹 서버는 수많은 사용자와 양방향으로 통신함. 매번 요청과 응답에 대한 규칙을 별도로 관리해야 한다면 설정이 복잡해질 것
     - 따라서 SG은 연결 상태를 추적하고, 이미 허용된 연결에 대한 응답을 자동으로 허용하는 Stateful방식을 사용함
     - SG의 Stateful 특성은 개별 서버의 통신을 세밀하게 제어하면서도 관리 편의성을 높이는데 유리함
  2. Network ACL이 Stateless인 이유
     - NACL은 개별 EC2가 아니라 Subnet 전체의 트래픽을 제어함
     - NACL은 특정 연결의 상태를 기억하기보다는, 해당 Subnet으로 들어오거나 나가는 패킷을 독리비적으로 통제하는 역할에 집중함
     - 해당 구조의 장점
       - 특정 IP 대역을 명시적으로 차단할 수 있음
       - Inbound와 Outbound에 서로 다른 보안 정책을 적용할 수 있음
       - Subnet 전체에 공통적인 접근 제어 정책을 적용할 수 있음
       - 연결 상태를 유지하지 않고 규칙에 따라 패킷을 독립적으로 평가함
     - 특히 NACL은 Allow뿐 아니라 Deny도 지원함
     - 따라서 특정 IP 대역을 차단하고 나머지 IP는 허용하는 정책을 만들 수 있음
     - 이처럼 NACL은 Subnet 경계에서 독립적인 접근 제어 정책을 적용하는데 적합하게 설계됨
 - NACL이 Stateless이고 SG가 Stateful이라고 반드시 보안 수준의 차이가 나는 것은 아님. 두 장치는 서로 다른 위치와 목적에서 보안 정책을 적용할 뿐
 - NACL과 SG 상태 암기 팁
   - 대기업 건물의 출입에 비유할 수 있음
     - NACL: 건물 입구 검문소(Stateless)
       - 출입할 때마다 정해진 규칙에 따라 검사
       - 특정 사람이나 집단을 명시적으로 차단
       - 건물 전체의 출입 정책 관리
       - 들어올 때 출입증이 있었다고 나갈 때 출입증 없이 나갈 수 없음
     - SG: 사무실 출입문(Stateful)
       - 허가받은 사람이 들어오면 해당 방문의 퇴실도 자연스럽게 가능
       - 개별 사무실에 대한 보호
       - 허용된 출입 중심

# VPC Peering
- 서로 다른 두 VPC를 연결하여, 두 VPC에 있는 리소스들이 Private IP 주소를 통해 서로 통신할 수 있도록 해주는 기능
- 서로 독립적으로 존재하던 두 개의 VPC 사이에 사설 네트워크 연결 통로를 만드는 것
- ex. 상황 가정
- VPC A: 10.0.0.0/16
- VPC B: 172.16.0.0/16
- 두 VPC에 각각 EC2 인스턴스가 존재
- VPC Peering을 설정하면 VPC A의 EC2 인스턴스가 VPC B의 인스턴스에 Private IP를 사용해 직접 통신할 수 있음
- 이때 인터넷이나 Internet Gateway를 거칠 필요가 없음
1. VPC Peering을 설정하는 방법
   - 1. Peering Connection 요청 생성
        - VPC A의 소유자가 VPC B를 대상으로 Peering Connection을 요청
   - 2. 요청 수락
        - VPC B의 소유자가 요청을 수락해야 연결이 활성화됨
        - 다른 AWS 계정의 VPC와 연결하는 경우에도 상대방의 수락이 필요함
   - 3. 양쪽 Route Table 수정
        - 각 VPC의 Route Table에 상대방 VPC의 CIDR을 목적지로 하는 경로를 추가함
   - 4. 보안 규칙 확인
        - Security Group과 NACL이 해당 통신을 허용하도록 설정
2. 가장 중요한 설정: Route Table
   - 서로 연결되는 양쪽 VPC의 Route Table에 Peering Connection을 설정해야 함
   - 요청 경로와 응답 경로 모두 필요하기 때문에 양쪽 Route Table을 설정해야 함
   - ex. EC2-A가 EC2-B에 요청을 보내면 VPC A의 Route Table이 목적지를 확인하고 Peering Connection으로 전달함
   - EC2-B가 응답을 보내면 VPC B의 Route Table이 목적지를 확인하고 Peering Connection으로 전달
3. VPC Peering의 주요 특징과 제한 사항
   - 1. 서로 다른 AWS 계정 및 Region 연결 가능
        - 동일 계정 + 동일 리전
        - 동일 게정 + 서로 다른 리전
        - 서로 다른 계정 + 동일 리전
        - 서로 다른 계정 + 서로 다른 리전
        - 위의 연결을 모두 지원함
        - ex. 계정 A 소유인 서울 리전의 VPC와 계정 B 서유인 버지니아 리전의 VPC도 연결할 수 있음(서로 다른 계정 + 서로 다른 리전)
   - 2. CIDR Block이 겹치면 연결 불가
        - ex.
        - VPC A - CIDR: 10.0.0.0/16 (10.0.0.0 ~ 10.0.255.255)
        - VPC B - CIDR: 10.0.1.0/24 (10.0.1.0 ~ 10.0.1.255)
        - 위처럼 CIDR이 구성되면 VPC A의 CIDR이 VPC B의 CIDR을 포함하므로(겹치는 부분이 생김) 연결할 수 없음
   - 3. **Transitive Peering을 지원하지 않음**
        - VPC Peering은 직접 연결된 VPC 사이에서만 통신할 수 있음
        - ex.
        - VPC A <-> VPC B / VPC A <-> VPC C
        - VPC B와 VPC C가 모두 VPC A에 연결되어 있지만, VPC B와 VPC C가 통신할 수 있는 것은 아님
        - VPC B와 VPC C가 통신하려면 별도의 Peering Connection을 만들어야 함
        - Non-transitive Peering이라고도 부름
   - 4. 별도의 보안 설정 필요
        - VPC Peering은 두 VPC 간의 네트워크 경로를 제공할 뿐, 모든 통신을 무조건 허용하는 기능은 아님
   - 앞서 배웠던 Security Group(SG)와 Network ACL(NACL)이 여전히 적용됨
   - 따라서 Peering Connection과 Route Table을 올바르게 설정해도 SG에서 통신을 차단하면 연결이 불가능함
4. VPC Peering vs Transit Gateway
   - VPC Peering의 가장 큰 한계는 여러 VPC를 연결할 때 연결의 수가 급격히 증가한다는 것
   - ex. VPC가 3개인 경우 3개의 연결, 4개라면 총 6개, 5개라면 총 10개의 연결이 필요함 -> VPC의 개수가 늘어나면 연결의 수가 급격히 많아짐
   - 이를 해결한 대표적 AWS 서비스가 바로 AWS Transit Gateway임
   - Transit Gateway
     - 연결 방식: 중앙 허브를 통한 연결
     - 구조: Hub-and-Spoke
     - Transitive Routing: 지원
     - 다수 VPC 연결: 연결 수 부담 없이 관리하기 용이
     - 주요 용도: 다수 VPC의 중앙 집중식 연결
     - 따라서 여러 VPC가 서로 통신해야 하는 대규모 환경이라면 Transit Gateway가 더 적합함
5. 비용 및 핵심 정리
   - 비용
     - VPC Peering Connection을 생성하는 것 자체에는 별도 요금이 없음
     - Peering Connection을 통해 전송되는 데이터에는 데이터 전송 요금이 발생할 수 있음
     - Internet Gateway는 필요하지 않음
     - 서로 다른 Region간 Peering도 지원함
   - SAA 시험 핵심 5가지
     - VPC Peering은 두 VPC 간 Private IP 기반 직접 통신을 지원함
     - 서로 다른 계정과 리전의 VPC도 연결할 수 있음
     - 연결할 VPC들의 CIDR Block은 겹치면 안됨
     - 양쪽 VPC의 Route Table에 상대방 VPC로 향하는 경로를 추가해야 함
     - Transitive Peering을 지원하지 않음

+ VPC Peering의 장점
  1. 단일 장애 지점이 발생하지 않음
     - VPC Peering은 별도의 물리적 라우터나 VPN 장비를 설치해서 연결하는 방식이 아님
     - 기존 VPC 네트워크 인프라를 활용하여 연결을 구성하기 때문에 통신을 고객 전용 장비 하나에 의존하지 않음
     - 따라서 특정 물리적 장비 하나의 장애가 전체 Peering 통신을 중단시키지 않음 -> 높은 가용성 제공
     - 주의점: 단일 장애 지점이 없다는 것이 모든 장애가 발생하지 않는다는 의미가 아님. 장애의 발생 가능성은 여전히 있지만, 한 지점의 장애로 인해 더 넓은 범주의 통신에 지장이 생기지 않는다는 의미임
  2. Peering Connection으로 인한 대역폭 병목 현상 유발 X
     - 대역폭 병목 현상이란?
       - 네트워크 통신 경로에 존재하는 특정 장비나 연결 구간의 처리 용량이 부족하여 전체 통신 속도가 느려지는 현상(자동차 병목 현상과 동일)
       - ex. 처리 용량이 1Gbps인 중앙 네트워크 장비를 사용하는 경우
       - VPC A와 VPC B를 연결할 때 해당 중앙 네트워크 장비를 사용
       - 만약 두 VPC에 있는 각 인스턴스가 1Gbps보다 더 빠른 네트워크 성능을 지원하더라도 중앙 네트워크 장비의 최대 대역폭에 의해 속도 제한이 발생함
     - VPC Peering은 별도의 중앙 네트워크 장비를 거치지 않고 AWS의 네트워크 인프라를 활용함
     - 따라서 VPC Peering Connection으로 이해 대역폭 병목 현상이 유발되지 않음
  3. AWS 계정과 리전을 넘나들며 업무 수행 가능
     - VPC Peering은 동일한 AWS 계정과 리전에 있는 VPC 뿐만 아니라, 서로 다른 계정이나 리전에 있는 VPC도 연결할 수 있음
     - 서로 다른 두 계정의 리소스가 Private IP 주소를 이용하여 통신할 수 있음
     - 따라서 다음과 같은 업무가 가능해짐
     - 1. 서로 다른 부서의 AWS 계정 간 데이터 공유
          - 개발팀은 계정 A에서 애플리케이션을 운영
          - 데이터팀은 계정 B에서 데이터베이스를 운영
          - VPC Peering으로 애플리케이션과 데이터베이스 간 사설 통신 구성
     - 2. 서로 다른 리전 간 서비스 연동
          - 서울 리전에서 운영하는 애플리케이션
          - 버지니아 리전에서 운영하는 데이터베이스
          - 두 서비스를 VPC Peering을 통해 Private IP로 통신 가능
          - 다른 리전 간 통신은 일반 인터넷을 통과하지 않고 AWS 글로벌 네트워크 백본을 통해 이루어짐. 또한 Inter-Region VPC Peering 트래픽은 AWS 시설을 벗어나기 이전에 암호화됨(보안적 안정성 up)
          - 단, 계정이 다른 경우 상대 계정의 VPC 소유자가 Peering 요청을 수락해야 하며, IAM 권한과 네트워크 보안 설정도 적절해야 함
  4. IP 주소에 대한 높은 제어권
     - VPC의 기본적인 특징과 연결됨(IPv4 CIDR Block)
     - VPC를 생성할 때 사용자는 직접 IPv4 CIDR Block을 지정할 수 있음
     - 또한 각 VPC 내부에서 Subnet을 나누고 EC2 인스턴스에 Private IP를 할당할 수 있음
     - VPC Peering는 이처럼 **사용자가 직접 설계한 IP 주소 체계를 유지하면서** 두 VPC를 연결함
     - ex.
     - VPC A의 EC2: 10.0.1.10
     - VPC B의 EC2: 172.16.1.10
     - EC2 A는 172.16.1.10을 목적지로 하여 통신하고, EC2 B는 10.0.1.10을 목적지로 하여 응답할 수 있음
     - 즉, 별도의 NAT 장비를 거쳐 IP를 변환할 필요 없이 부여되었던 Private IP를 그대로 사용하여 통신할 수 있음(-> IP 주소에 대한 제어권이 높다는 말의 의미)
     - 중요 제한 사항
       - VPC Peering을 연결하는 두 VPC의 IPv4 CIDR Block이 겹치면 연결이 불가능함
       - ex. 다음과 같은 경우는 연결 불가
       -  VPC A: 10.0.0.0/16 (10.0.0.0 ~ 10.0.255.255)
       -  VPC B: 10.0.1.0/24 (10.0.1.0 ~ 10.0.1.255)
       -  이처럼 구성된 경우 VPC B의 범위가 VPC A의 범위에 포함되므로 연결 불가
  5. 다양한 리소스 간 연결 가능
     - VPC Peering은 특정 애플리케이션이나 특정 AWS 서비스 간의 연결이 아니라, IP 네트워크 계층에서 동작하는 연결 방식
     - 따라서 일반적인 IP 통신을 사용하는 리소스라면 다양한 프로토콜을 이용해 통신할 수 있음
     - 즉, 특정 애플리케이션이나 특정 IP 프로토콜에 종속되지 않고, VPC 간 IP 기반 통신을 폭넓게 지원함

+ VPC Peering vs VPC Endpoint
  - 두 서비스 모두 인터넷을 거치지 않고 사설 네트워크를 통해 통신할 수 있다는 공통점이 있음
  - 1. 연결하려는 대상이 서로 다름
      1. VPC Peering: 두 VPC의 네트워크 연결(VPC <-> VPC)
         - 두 VPC가 각각의 IP 주소 체계를 유지하면서 서로 통신함
         - VPC Peering은 **특정 AWS 서비스 하나에 접근하는 것이 아니라** 상대 VPC의 네트워크에 접근할 수 있는 경로는 만든다는 것이 핵심
      2. VPC Endpoint: **VPC에서 특정 서비스로 접근**
         - ex. EC2가 S3에 접근할 때 일반적으로는 서비스의 Public Endpoint를 사용할 수 있음. 이 경우 Private Subnet의 EC2는 NAT Gateway 등을 통해 인터넷 경로를 확보해야 할 수 있음
         - 하지만 VPC Endpoint를 사용하면 S3에 접근하는 트래픽을 AWS의 사설 네트워크 경로로 전달할 수 있음
         - 따라서 EC2에 Public IP를 부여하거나 인터넷 연결을 구성하지 않아도 S3에 접근할 수 있음
      + Gateway Endpoint와 Interface Endpoint의 작동 방식 차이
        - VPC Endpoint는 Gateway Endpoint와 Interface Endpoint로 나뉨
           1. Gateway Endpoint
              - Amazon S3와 DynamoDB에 사용
              - Route Table에 Endpoint를 대상으로 하는 경로를 추가
              - 별도의 ENI를 생성하지 않음
              - Endpoint 자체에 대한 요금 발생 X
           2. Interface Endpoint
              - AWS Private Link 기반
              - Subnet에 ENI 생성
              - ENI에 Private IP가 할당됨
              - Security Group을 연결할 수 있음
              - 시간 및 데이터 처리 요금 발생
              - AWS 서비스 뿐만 아니라 다른 계정에서 제공하는 지원 서비스에도 연결 가능
  - 3. 굳이 VPC Peering과 VPC Endpoint로 나눈 이유?
       - 상황 A: 두 VPC간의 리소스에 자유롭게 접근 및 통신하고 싶음
         - 개발자 VPC: 애플리케이션 서버
         - 데이터팀 VPC: 데이터베이스 서버
         - 개발팀의 애플리케이션 서버가 데이터팀의 데이터베이스 서버에 접근해야 함
         - 이 경우 두 VPC에 VPC Peering을 해두면 필요한 라우팅과 보안 규칙을 설정하여 서로의 VPC에 있는 EC2, RDS 등의 리소스에 통신할 수 있음
       - 상황 B: 다른 VPC에 있는 특정 서비스만 사용하게 하고 싶음
       - 회사가 여러 고객에게 서비스를 제공하는 상황
       - 서비스 제공자 VPC: 회사가 운영하는 결제 API
       - 소비자 VPC: 고객 회사가 운영하는 애플리케이션
       - 고객은 결제 API만 사용하고 싶음
       - 이 경우 고객에게 서비스 제공자 VPC 전체에 접근할 수 있는 네트워크 연결을 제공할 필요가 없음
       - 따라서 VPC Endpoint를 활용한 AWS PrivateLink를 사용하면 고객은 제공자가 공개하도록 허용한 특정 서비스에만 사설 방식으로 접근할 수 있음
       - 즉, 서비스 제공자는 서비스 자체만 노출하고, 소비자는 그 서비스만 이용할 수 있음
       - VPC 전체를 서로 연결할 필요 없이 필요한 서비스만 안전하게 공유할 수 있도록 하는 것

# AWS Client VPN
- **사용자의 PC와 AWS VPC 사이에 안전한 VPN 연결을 제공**하는 관리형 서비스
- **회사 외부에 있는 직원이 자신의 노트북으로 회사 내부 네트워크에 접속해야 할 때 사용**하는 서비스
  - ex. 회사 직원이 집에서 근무하면서 AWS VPC 내부의 EC2 인스턴스에 SSH로 접속하거나, 사설 데이터베이스에 접근해야 하는 상황
- Client VPN을 사용하면 사용자의 컴퓨터에 VPN 클라이언트를 설치하고 VPN 연결을 수립한 뒤, 허가된 AWS 네트워크 리소스에 접근할 수 있음
- AWS가 VPN 엔트포인트를 관리하므로 사용자가 직접 VPN 서버를 구축학고 운영할 필요가 없다는 장점도 있음
1. Client VPN Deployment
   - 관리자가 AWS에 Client VPN 환경을 구축하는 과정
   - 사용자가 접속한 VPN Endpoint를 만들고, 해당 Endpoint가 접근할 네트워크를 연결하고, 통신 경로와 접근 권한을 설정해야 함
   - Deployment의 주요 단계
     1. Client VPN Endpoint 생성
        - AWS VPC Console에서 Client VPN Endpoint를 생성함
        - 이때 다음 사항을 설정함
          - Client CIDR Block
          - 인증 방식
          - Server Certificate
          - VPN 프로토콜 및 포트 등
     2. Target Network 연결
        - Client VPN Endpoint에 접근 대상 VPC의 Subent 연결(해당 과정을 Target Network Association이라고 함)
        - 하나 이상의 Subnet을 연결할 수 있으며, 여러 AZ에 연결하면 가용성을 높일 수 있음
     3. Route 설정
        - VPN 사용자가 접근할 목적지 네트워크로 향하는 경로를 설정
        - ex. VPC CIDR 이 10.0.0.0/16이라면 해당 네트워크로 향하는 경로 설정 필요
     4. Authorization Rule 설정
        - 어떤 사용자가 어떤 네트워크에 접근할 수 있는지 지정
     5. Security Group 확인
        - VPN  Endpoint의 Target Network Association에 적용된 Security Group과 실제 EC2의 Security Group이 통신을 허용하도록 설정
   - Client CIDR
     - VPN에 접속한 사용자에게 할당할 IP 주소의 범위
     - ex.
     - VPC CIDR: 10.0.0.0/16
     - Client CIDR: 172.20.0.0/22 (172.20.0.0 ~ 172.20.3.255)
     - VPN 사용자가 접속하면 Client CIDR에서 IP 주소를 할당 받음
       - 사용자 A: 172.20.0.10
       - 사용자 B: 172.20.0.11
       - 사용자 C: 172.20.0.12
     - 이 주소를 통해 AWS는 VPN에 연결된 사용자들의 네트워크 트래픽을 구분할 수 있음
     - 주의할 점: Client CIDR은 VPC CIDR이나 연결할 다른 네트워크의 CIDR과 겹치면 안됨
     - 또한 IPv4 Client CIDR은 /12에서 /22 사이의 범위여야 하며, /22가 AWS 권장 크기임
2. Client Configuration(클라이언트 설정)
   - 실제 사용자의 컴퓨터에서 VPN에 접속할 수 있도록 설정하는 과정
   - 관리자가 VPN 서버를 구축한 뒤, **직원들이 자신의 컴퓨터에서 그 VPN에 접속할 수 있도록 준비**하는 것
   - Client Configuration 과정
     1. 관리자가 AWS Client VPN Endpoint의 Configuration File 다운로드
     2. 사용자에게 해당 파일 전달
     3. 사용자는 AWS 제공 Client VPN 소프트웨어 또는 호환되는 OpenVPN 기반 클라이언트 설치
     4. Configuration File을 클라이언트 프로그램에 가져옴
     5. 사용자가 VPN Endpoint에 접속하고 인증을 수행함
     6. 인증이 성공하면 VPN 세션이 수립됨
   - Configuration File의 역할
     - 일반적으로 .ovpn 확장자를 사용하는 파일
     - 다음과 같은 연결 정보가 포함됨
       - VPN Endpoint의 DNS 주소
       - 연결에 사용할 포트 및 프로토콜
       - 서버 인증서 관련 정보
       - 인증 방식에 필요한 설정
     - 사용자의 컴퓨터에 VPN 서버 주소와 연결 방법을 **일일이 입력하지 않아도 되도록** 제공하는 설정 파일
     - 즉, Deployment는 AWS 관리자가 VPN 인프라를 구축하기 위해 하는 설정이고, Client Configuration은 VPN 사용자가 사용자의 컴퓨터의 접속을 준비하기 위해 하는 설정인 것
3. Authentication(인증)
   - VPN에 접속하려는 사용자가 실제로 허가된 사용자인지 확인하는 과정(단어 뜻 그대로)
   - ex. 회사 직원이 집에서 회사의 AWS 네트워크에 접속하려고 하는 경우 -> AWS는 먼저 해당 사용자가 회사 직원인지 확인해야 함(Authentication)
   - AWS Client VPN의 3가지 인증 방식
     1. Mutual Authentication(상호 인증, 인증서 기반)
        - 인증서를 통해 클라이언트와 VPN Endpoint가 서로의 신원을 확인하는 방식
        - 일반적으로 다음 두가지 인증서가 사용됨
          - Server Certificate: 클라이언트가 접속하려는 VPN 서버가 신뢰할 수 있는 서버인지 확인
          - Client Certificate: VPN에 접속하려는 클라이언트가 유효한 인증서를 가지고 있는지 확인
          - 동작 과정
            1. 클라이언트가 VPN Endpoint에 접속 요청
            2. VPN Endpoint가 자신의 Server Certificate 제시
            3. 클라이언트가 서버 인증서의 유효성 확인
            4. VPN Endpoint가 클라이언트 인증서 요청
            5. 클라이언트가 Client Certificate 제출
            6. VPN Endpoint가 인증서의 유효성 확인
            7. 인증에 성공하면 VPN 연결이 수립됨
     2. Active Directory Authentication(사용자 기반 인증)
        - 회사의 Active Directory를 이용해 사용자 계정과 비밀번호를 확인하는 방식
        - ex. 회사 직원에게 다음과 같은 계정이 있다고 가정
          - ID: employee01
          - Password: 개인 비밀번호
        - 직원이 VPN에 접속하면 Active Directory를 통해 계정의 유효성을 확인함
        - 회사에서 이미 직원 계정을 관리하고 있다면 기존 계정 체계를 활용할 수 있다는 장점이 있음
     3. Federated Authentication(연합 인증, SAML 기반)
        - 외부 Identity Provider(IdP)를 이용하여 사용자를 인증하는 방식
        - ex. 회사가 다음과 같은 서비스를 사용한다고 가정
          - Microsoft Entra ID
          - Okta
          - 기타 SAML 2.0을 지원하는 **Identity Provider**(= 외부 IdP)
        - 사용자가 VPN 접속을 시도하면 외부 IdP의 로그인 화면으로 이동하여 인증을 수행하고, 인증 결과를 AWS Client VPN에 전달
        - 회사가 이미 사용하는 통합 로그인(SSO) 체계를 VPN에도 활용할 수 있다는 장점이 있음
        - ex. 회사 직원이 사내 계정으로 여러 업무 시스템에 로그인하고 있다면 VPN 인증에도 동일한 IdP를 사용할 수 있음
     + 인증 방식 비교
       - Mutual Authenticiation(인증서 기반 상호 인증)
         - 인증 수단: Client Certificate
         - 주요 특징: 인증서로 클라이언트 확인
       - Active Directory(사용자 기반 인증)
         - 인증 수단: ID / Password
         - 주요 특징: 회사 계정 체계 활용
       - Federated Authentication(연합 인증)
         - 인증 수단: SAML 2.0
         - 주요 특징: 외부 IdP 및 SSO 활용
     + 추가 사항
       - Client VPN Endpoint를 생성할 때는 인증 방식과 관계없이 Server Certificate를 AWS Certificate Manager(ACM)에 준비해야 함
       - Mutual Authentication은 사용자 기반 인증(AD 또는 SAML)과 함께 사용할 수도 있음
       - 인증에 두 방식을 함께 사용할 경우 두 가지 인증을 모두 통과해야 함
4. Authorization(인가)
   - Authentication이 사용자의 신원을 확인하는 과정이었다면, Authorization은 인증된 사용자가 어떤 네트워크와 리소스에 접근할 수 있는지 결정하는 과정
   - ex. 회사에 다음과 같은 직원들이 있다고 가정
     - 직원 A
       - 부서: 개발팀
       - 접근해야 하는 리소스: 개발 서버
     - 직원 B
       - 부서: 인사팀
       - 접근해야 하는 리소스: 인사 관리 서버
     - 직원 C
       - 부서: 관리자
       - 접근해야 하는 리소스: 개발 서버 + 인사 서버
   - 세 직원 모두 회사 직원이므로 Authentication은 통과할 수 있음
   - 하지만 세 사람에게 동일한 네트워크 접근 권한을 부여해서는 안됨 -> Authorization을 통해 접근 범위 제한 및 구분
   - Authorization Rule
     - 사용자가 접근할 수 있는 목적지 네트워크를 Rule을 통해 지정
     - ex. 목적지 네트워크
       - 10.0.1.0/24 : 개발 서버 -> 접근 허용 그룹: 개발팀
       - 10.0.2.0/24 : 인사 서버 -> 접근 허용 그룹: 인사팀
       - 10.0.3.0/24 : 전체 VPN -> 접근 허용 그룹: 관리팀
     - 위의 예시처럼 Rule을 설정하면 각 부서에 필요에 필요한 접근 권한만 부여할 수 있음
     - 단, 그룹 기반 접근 제어를 활용하려면 Active Directory 또는 SAML 기반 인증이 필요함
     - Mutual Authentication만 사용하는 경우에는 Authorization Rule에서 특정 사용자 그룹을 지정할 수 없고, 해당 규칙은 모든 인증된 클라이언트에 적용됨
5. 실제 통신 과정
   - ex. 회사의 개발자가 집에서 개발 서버에 접속하려고 함
   - VPN 사용자: 개발자 A
   - VPN Endpoint: AWS Client VPN
   - 개발 서버: EC2
   - 개발 서버 Private IP: 10.0.1.10
   1. Client Configuration
      - 개발자는 컴퓨터에 AWS VPN Client를 설치하고 관리자가 제공한 .ovpn 파일을 가져옴
   2. Authentication
      - 개발자가 VPN에 접속
      - AWS는 인증서 또는 회사 계정 등을 이용해 개발자의 신원을 확인함
   3. VPN 연결 수립
      - 인증에 성공하면 VPN Endpoint와 개발자의 컴퓨터 사이에 암호화된 VPN 세션이 만들어짐
      - 이때 CIDR에서 IP 주소가 할당됨
   4. Authorization
      - 개발자가 개발팀 그룹에 속해 있는지 확인하고, 개발 서버 네트워크에 대한 접근이 허용되는지확인함
   5. Routing 및 Security Group 확인
      - 목적지 10.0.1.10으로 향하는 경로가 존재하는지 확인하고, 개발 서버의 Security Group이 Client VPN에서 오는 트래픽을 허용하는지 확인
   6. 개발 서버 접근
      - 모든 조건이 충족되면 개발자는 자신의 컴퓨터에서 개발 서버에 SSH로 접속할 수 있음

+ Authentication과 Authorization의 구분
  - 영어 스펠링도 비슷하여 혼동할 수 있음
  1. Authentication = Who are you?
     - 당신은 누구인가요? -> 인증서, 계정, SAML 등을 이용해 신원 확인
  2. Authorization = What can you access?
     - 무엇에 접근할 수 있나요? -> Authorization Rule과 SG를 통해 접근 제어

# AWS Site-to-Site VPN
- 회사의 사내 네트워크와 AWS VPC를 안전하게 연결하는 관리형 VPN 서비스
- Client VPN과 비교하면 가장 중요한 차이는 바로 연결 대상
  - Client VPN: 개인 사용자의 컴퓨터 <-> AWS VPC
  - Site-to-Site VPN: 회사의 전체 네트워크 <-> AWS VPC
- ex. 회사가 자체 데이터센터의 서버를 운영하면서 AWS로 일부 서비스를 이전했다고 가정
  - 회사 직원들은 여전히 사내 데이터센터의 서버를 사용하고 있고, AWS에는 새로운 애플리케이션 서버가 배포되어 있음
  - 이때 사내 네트워크와 AWS VPC를 Site-to-Site VPN으로 연결하면 두 네트워크 리소스가 서로 통신할 수 있음
  - 해당 연결은 IPsec VPN Tunnel을 이용함(IPsec = Internet Protocol Security)
    + IPsec: 네트워크 계층(Layer 3)에서 데이터 패킷을 암호화하고 인증하여 안전한 통신을 제공하는 프로토콜 모음. 인터넷처럼 신뢰할 수 없는 공중망을 통해 두 지점 간에 안전한 터널(VPN)을 만들 때 핵심적으로 사용됨
1. Site-to-Site VPN의 기본 구조
   1. Customer Gateway Device(고객 측 VPN 장비)
      - 회사의 데이터센터나 사내 네트워크에 설치된 VPN 장비
      - ex.
        - Cisco 라우터
        - Fortinet 방화벽
        - Palo Alto 방화벽
        - VPN 기능을 지원하는 소프트웨어 장비
      - 이 장비가 AWS 측 VPN Endpoint와 IPsec Tunnel을 형성함
   2. Customer Gateway(CGW)
      - AWS에서 생성하는 리소스로, 고객 측 VPN 장비의 정보를 AWS에 등록하는 역할
      - Customer Gateway Device: 실제 회사 측 VPN 장비
      - Customer Gateway: 해당 장비의 정보를 AWS에 등록한 논리적 리소스
      - 두 리소스는 이름이 비슷하지만 서로 다른 리소스임(실제 장비 vs 논리적 리소스)
   3. Virtual Private Gateway(VGW)
      - AWS 측에서 VPN 연결을 종료하는 가상 게이트웨이
      - VGW는 특정 VPC에 연결할 수 있으며, 해당 VPC와 회사의 사내 네트워크 사이의 VPN 통신을 처리
      - 간단히 말하면, AWS VPC측의 VPN 관문
   4. Transit Gateway(TGW)
      - Transit Gateway 역시 AWS 측에서 VPN 연결을 종료할 수 있는 네트워크 게이트웨이
      - 다만, VGW와 달리 여러 VPC와 온프레미스 네트워크를 중앙에서 연결하는 허브 역할 수행
   + Virtual Private Gateway(VGW) vs Transit Gateway
     - VGW
       - 주요 역할: 특정 VPC의 VPN 연결(1 on 1)
       - 연결 구조: VPC 중심
       - 적합한 환경: 단일 VPC 또는 단순 연결
     - Transit Gateway
       - 주요 역할: 여러 VPC와 네트워크의 중앙 연결(1 on N)
       - 연결 구조: Hub-and-Spoke
       - 적합한 환경: 다수 VPC 및 복잡한 네트워크
2. Site-to-Site VPN의 작동 과정
   - ex. 사내 서버가 AWS의 EC2에 접근한다고 가정
     1. 사내 서버가 목적지 10.0.1.10으로 패킷 전송
     2. 사내 네트워크의 라우터가 해당 목적지가 AWS VPC의 네트워크임을 확인
     3. Customer Gateway Device가 패킷을 IPsec Tunnel에 넣어 암호화
     4. 암호화된 패킷이 인터넷을 통해 AWS VPN Endpoint로 전달
     5. AWS 측에서 패킷을 복호화하고 VPC로 전달
     6. EC2가 요청을 처리하고 응답 전송
     7. 응답은 반대 방향의 VPN Tunnel을 통해 사내 네트워크로 전달
   - Site-to-Site VPN은 인터넷을 통과하지 않는 서비스가 아님. 인터넷을 통과하지만, 실제 데이터는 IPsec Tunnel을 통해 암호화된 상태로 전송됨. 즉, 인터넷을 전송 경로로 활용하면서 데이터의 기밀성과 무결성을 유지함
3. Site-to-Site VPN의 주요 특징
   1. IPsec을 이용한 암호화 통신
      - ex. 사내 서버가 AWS EC2에 데이터를 전송한다면, 데이터가 인터넷을 통과하더라도 VPN Tunnel 내부에서는 암호화된 상태로 전달됨(through IPsec Tunnel)
      - 주요 보안 관련 특징
        - 데이터 암호화: 외부에서 데이터를 쉽게 읽을 수 없도록 보호
        - 무결성 검증: 전송 중 데이터가 변조되었는지 확인
        - 상대방 인증: VPN 연결 상대가 신로히할 수 있는 장비인지 확인
        - IKEv2 지원: VPN Tunnel을 구성하고 보안 연결을 협상하는 프로토콜 지원
      - 따라서 회사 내부 네트워크와 AWS 사이에 안전한 연결을 구성할 수 있음
   **2. VPN Connection 하나당 두개의 Tunnel 제공**
      - AWS Site-to-Site VPN의 대표적인 특징
      - 하나의 VPN Connection에서는 기본적으로 두 개의 IPsec Tunnel이 제공됨
      - 왜 두 개를 제공할까?
        - 첫 번째 Tunnel에 장애가 발생하더라도 두 번째 Tunnel을 통해 통신을 지속할 수 있도록 하기 위해서임 -> 가용성 향상
        - ex. Tunnel 1: 정상적인 통신에 사용, Tunnel 2: 장애 발생 시 대체 경로로 사용
      - 설정에 따라 양쪽 Tunnel을 활용하는 방식으로 운영도 가능
      - 주의할 점: 두 개의 Tunnel이 있다고 해서 자동으로 대역폭이 두 배가 되는 것은 아님
     3. Static Routing과 Dynamic Routing 지원
        - Site-to-Site VPN은 두 가지 라우팅 방식을 지원함
          1. Static Routing(정적 라우팅)
             - 관리자가 목적지 네트워크 경로를 직접 입력하는 방식
             - ex. 회사 네트워크가 192.168.0.0/16이고, AWS PC가 10.0.0.0/16이라면, 양쪽에 상대방 네트워크로 향하는 경로를 직접 입력하여 설정함
               - 특징
                 - 구성과 이해가 간단함
                 - 네트워크 변경 시 관리자가 직접 경로를 수정해야 함
                 - 소규모 네트워크에 적합
          2. Dynamic Routing (BGP / 동적 라우팅)
             - BGP(Border Gateway Protocol)을 이용해 네트워크 경로를 동적으로 교환하는 방식
             - ex. 회사 측 라우터가 192.168.0.0/16을 광고하면 AWS 측 게이트웨이가 해당 네트워크에 도달할 수 있는 경로를 학습함
             - 반대로 AWS 측에서도 VPC 네트워크 경로를 광고할 수 있음
             - 특징
               - 네트워크 경로를 자동으로 교환
               - 네트워크 변경에 유연하게 대응
               - 여러 경로를 활용하는 고급 라우팅 구성에 적합
             - 특히 Transit Gateway에 연결된 VPN에 동적 라우팅을 사용하면 ECMP(Equal-Cost Multi-Path)를 통해 여러 VPN 경로에 트래픽을 분산할 수 있음
      4. 다양한 VPN 장치와 호환 가능
         - IKEv1이나 IKEv2를 사용하는 서드파티 VPN 라우터와의 호환을 지원함
      5. AWS Transit Gateway와 연결 가능
         - Site-to-Site VPN은 VGW뿐만 아니라 Transit Gateway에도 연결할 수 있음
         - ex. 회사의 데이터센터 하나가 AWS의 VPC 여러 개와 통신해야 한다고 가정
           - VPC A: 개발 환경
           - VPC B: 운영 환경
           - VPC C: 데이터베이스 환경
         - 각 VPC에 개별 VPN 연결을 만들기보다는 Transit Gateway를 중앙 허브로 두고 Site-to-Site VPN을 연결할 수 있음
         - 이렇게 구성하면 Transit Gateway의 허브 역할을 통해 On-premise 네트워크와 여러 VPC 사이의 연결을 중앙에서 관리할 수 있음
      6. Accelerated Site-to-Site VPN
         - 일반적인 Site-to-Site VPN은 인터넷을 통해 AWS VPN Endpoint 사이의 인터넷 경로가 길거나 불안정할 수 있음
         - 이를 개선하기 위해 AWS는 Accelerated Site-to-Site VPN을 제공함
           - AWS Global Accelerator를 활용
           - 가까운 AWS 네트워크 Edge Location으로 트래픽 전달
           - AWS 글로벌 네트워크를 활용하여 성능과 안정성 개선
4. Site-to-Site VPN의 제한 사항
   1. 인터넷 환경에 영향을 받음
      - Site-to-Site VPN은 일반적으로 인터넷을 통해 Tunnel을 구성함
      - 따라서 다음과 같은 문제가 발생할 수 있음
        - 인터넷 회선의 품질 저하
        - 네트워크 지연시간 증가
        - 패킷 손실
        - 인터넷 구간의 혼잡
      - 회사에서 대량의 데이터를 AWS로 전송해야 하는데 인터넷 회선이 불안정하다면 전송 성능이 떨어질 수 있음
      - 또한 두 개의 Tunnel을 제공하더라도 회사 측 인터넷 회선 자체에 문제가 생기면 두 Tunnel 모두 통신 불가 상태가 될 수 있음
   2. 대역폭에 제한이 있음
      - 일반적인 Site-to-Site VPN의 표준 Tunnel 하나는 최대 1.25Gbps의 대역폭을 지원함
      - Large Bandwidth Tunnel을 활용하여 최대 5Gbps까지 대역폭을 늘릴 수 있지만, 한계가 정해져 있음
      - 따라서 대규모 데이터 전송이나 매우 높은 네트워크 처리량이 필요한 환경에서는 한계가 분명히 존재함
   3. 암호화 및 캠슐화에 따른 오버헤드
      - VPN은 데이터를 암호화하고 IPsec 패킷으로 캡슐화함
      - 이 과정에서 추가적인 헤더가 붙으므로 실제 애플리케이션 데이터에 사용할 수 있는 패킷 공간이 줄어듦
      - ex. 일반적인 Ethernet 네트워크에서 사용하는 MTU는 1500Byte인 경우가 많지만, Site-to-Site VPN의 MTU 제한은 1446Byte임
   4. 단일 TCP 세션 한계
      - Site-to-Site VPN은 기본적으로 VPN 연결 하나에 두 개의 IPsec 터널을 제공함. 일반적인 표준 터널의 최대 대역폭은 각각 1.25Gbps임
      - 2개의 터널이지만, 두 터널을 동시에 사용한다고 데이터 전송도 최대 2.5Gbps를 사용할 수 있는 것은 아님(일반적으로는 하나의 TCP 세션은 두 터널의 대역폭을 합산에서 사용할 수 없음)

# AWS VPN CloudHub
- 여러 On-premise 지사를 AWS의 하나의 VGW(Virtual Private Gateway)에 Site-to-Site VPN으로 연결하는 구조(Transit Gate와 역할을 다르지만, 구조는 똑같이 Hub-and-Spoke 구조임)
- 지사 간 통신을 AWS 네트워크를 경유해 수행할 수 있음
- 별도의 전용 네트워크 장비나 복잡한 지사 간 VPN 연결을 구축하지 않아도 됨
- 일반적으로 각 지사는 서로 다른 BGP ASN을 사용하고 동적 라우팅을 활용함
- 시험 단서: 여러 지사 네트워크를 AWS를 경유해 서로 연결하려는 경우 -> VPN CloudHub

# AWS Direct Connect
- On-premise 데이터센터와 AWS를 전용 네트워크로 연결하는 서비스
- **공용 인터넷을 경유하지 않으므로** 일반적인 VPN보다 **일관성 있는 네트워크 성능**을 기대할 수 있음
- 대역폭 보장과 짧은 지연 시간이 중요한 워크로드에 적합
- **기본적으로 데이터가 암호화되지 않음**. 암호화가 필요한 경우 VPN을 함께 구성할 수 있음
- 연결 자체의 구축에는 시간이 걸릴 수 있음(물리 광통신을 통해 On-premise와 AWS VPC를 연결하는 것이기 때문)
- 시험 단서: 높은 대역폭, 일관된 성능, 전용 연결 -> Direct Connect

# Direct Connect Gateway(DX Gateway)
- 하나의 Direct Connect 연결을 여러 리전의 VPC와 연결할 수 있도록 해주는 글로벌 네트워크 구성 요소
- VGW(Virtual Private Gateway) 또는 TGW(Transit Gateway)와 연결해 온프레미스 네트워크에서 여러 VPC에 접근하도록 구성할 수 있음
- 시험 단서: 하나의 DX(Direct Connect) 연결을 여러 리전의 VPC에 연결 -> Direct Connect Gateway

# AWS Transit Gateway
- 앞서 VPC Peering과 비교하여 설명한 적이 있음
- 여러 VPC, Site-to-Site VPN, DX Gateway 등을 중앙에서 연결하는 네트워크 허브
- VPC 간 통신 및 온프레미스와 여러 VPC 간 통신을 중앙에서 관리할 수 있음
- VPC Peering의 복잡한하고 비효율적인 연결 방식을 대체할 수 있음
- 시험 단서: 수많은 VPC와 온프레미스 네트워크를 중앙에서 연결 -> Transit Gateway

# 한 눈에 비교하기
- VPN CloudHUb
  - 핵심 역할: 여러 온프레미스 지사 연결
  - 대표적 사용 사례: 지사 간 통신
- Direct Connect(DX)
  - 핵심 역할: AWS 전용 네트워크 연결
  - 대표적 사용 사례: 고성능, 일관된 연결이 필요한 경우
- Direct Connect Gateway
  - 핵심 역할: DX와 여러 AWS 네트워크 연결
  - 대표적 사용 사례: 여러 리전의 VPC 접근
- Transit Gateway
  - 핵심 역할: 네트워크 중앙 허브
  - 대표적 사용 사례: 다수의 VPC,VPN 연결
- 시험에서 주의할 점
  - VPN CloudHub와 Transit Gateway의 차이
    - VPN CloudHub: 여러 온프레미스 지사 간 연결
    - Transit Gateway: 여러 VPC와 온프레미스 네트워크 중앙 연결(허브식)
  - Direct Connect는 암호화가 기본값이 아님
    - 암호화가 필요하다면 DX 위에 Site-to-Site VPN(IPsec Tunnel)을 구성하는 방식으로 설계 필요(빈출)
  - Direct Connect Gateway와 Transit Gateway는 대체 관계가 아님
    - DX Gateway는 Direct Connect를 여러 VPC 네트워크에 연결하도록 도움
    - TGW는 여러 네트워크 사이의 라우팅을 중앙에서 관리함
    - DX를 TGW에 연결하는 일반적인 구조는 Direct Connect -> DX Gateway -> Transit Gateway임
  - DX Gateway는 VPC 간 통신을 중계하는 허브가 아님
    - VPC 간 통신을 중앙에서 관리하려면 Transit Gateway를 사용해야 함
  
