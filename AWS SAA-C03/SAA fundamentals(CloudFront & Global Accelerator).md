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
        
