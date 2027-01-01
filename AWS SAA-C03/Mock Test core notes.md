1. 
문제 포인트
1. UDP 프로토콜 지원(Layer 4)
2. AWS 리전 간 빠른 장애 조치(Failover)
3. 기존에 사용하던 자체 DNS 서비스 유지

정답: AWS Global Accelerator
1. UDP와 TCP 모두 지원
   - 온라인 게임, 실시간 음성 통신, 스트리밍 등에서 활용됨
   - UDP는 TCP와 달리 연결 설정 과정이 없고 전송 속도가 빠르다는 특징이 있음
2. 빠른 Region 간 Failover
   - Global Accelerator는 여러 리전에 위치한 애플리케이션 Endpoint를 하나의 Accelerator에 연결할 수 있음
   - DNS 레코드 변경이나 DNS 전파를 기다리는 방식이 아니라, 고정된 Anycast IP를 유지하면서 트래픽 전달 경로를 변경함
   - 따라서 DNS 기반 장애 조치보다 빠른 글로벌 Failover를 구현하는데 유리함
3. 자체 DNS 서비스 유지 가능
   - Global Accelerator는 고정된 static Anycast IP 주소를 제공함
   - 따라서 기업은 기존에 사용하던 자체 DNS 서비스에서 해당 IP 주소를 가리키도록 설정할 수 있음
   - 따라서 DNS 서비스를 새로 도입하지 않아도 Global Accelerator를 사용할 수 있음

Route 53이 정답이 될 수 없는 이유
- Route 53도 UDP를 지원할 수 있고, 글로벌 장애 조치도 가능함
- 다만 문제의 세 번째 포인트였던 기존 자체 DNS 서비스를 계속 사용하고 싶다던 요구 조건에 적합하지 않음. DNS 기반 Failover라면 Route 53이 가능하지만, DNS 변경 없는 빠른 Failover가 요구된다면 Global Accelerator가 적합함
- 또한 DNS 기반 Failover는 DNS 캐싱과 TTL의 영향을 받으므로 일정 시간동안 장애 조치가 지연될 수 있음

ELB가 정답이 될 수 없는 이유
- ELB 중 NLB는 UDP/TCP를 모두 지원함
- 다만 NLB는 하나의 리전 내에서 동작하므로 여러 리전을 아우르는 글로벌 장애 조치를 제공하지는 않음
- 장애 조치가 불가한 것은 아니지만, 원래 주 목적은 리전 내부의 트래픽 분산임
