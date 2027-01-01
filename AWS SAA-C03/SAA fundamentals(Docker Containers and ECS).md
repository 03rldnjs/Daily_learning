# 학습 우선순위
1순위 — 반드시 숙지
- Docker Image와 Container의 차이
- ECS의 Cluster, Task Definition, Task, Service
- ECS EC2 Launch Type과 Fargate Launch Type
- Task Role과 Task Execution Role의 차이
- ECS Service Auto Scaling
- ECS + ALB 구성 및 Fargate의 네트워크 구조

2순위 — 사례형 대비
- ECS Task Placement와 Capacity
- Target Tracking Scaling
- ALB Target Group과 Health Check
- EKS의 구성 요소와 ECS와의 차이
- ECR의 역할, 이미지 저장 및 관리

3순위 — 기본 개념 이해
- Docker와 Microservices의 관계
- Kubernetes의 Pod, Node, Cluster
- ECR Lifecycle Policy와 Image Scanning
- EKS IAM 및 Kubernetes 접근 제어

# Docker Container and Microservices
1. Docker란 무엇인가?
   - 애플리케이션과 실행에 필요한 환경을 **하나의 패키지로 묶어** 배포하고 실행할 수 있도록 해주는 컨테이너 기술
   - 기존 애플리케이션 배포의 문제점
     1. 개발 환경과 운영 환경이 서로 다름
     2. 운영체제 및 라이브러리 버전 차이 존재
     3. 서버마다 실행 환경을 별도로 구성해야 함
     4. 특정 서버에만 애플리케이션이 정상적으로 실행됨
   - Docker는 애플리케이션과 실행에 필요한 라이브러리, 설정 등을 모두 컨테이너 이미지로 패키징하여 기존에 존재하던 문제를 해결함

2. Docker Image와 Container
   - Docker Image: 컨테이너를 생성하기 위한 실행 패키지 -> 프로그램 설치 파일
   - Docker Container: Image를 기반으로 실제 실행되는 인스턴스 -> 설치 파일을 이용해 실행한 프로그램
   - Dockerfile: Docker Image를 생성하기 위한 명령어 및 설정 파일 -> 설치 파일을 만드는 설계도
   - Docker Registry: Docker Image를 저장하고 배포하는 저장소 -> 설치 파일을 보관하는 저장소

3. Microservices Architecture
   - 하나의 거대한 애플리케이션을 여러 개의 독립적인 서비스로 분리하여 개발하고 운영하는 아키텍처
   - Monolithic과 달리 장애 발생 시 서비스별 격리가 가능하고, 필요한 서비스만 골라서 확장할 수 있으며, 서비스별 개별 배포가 가능함
   - 다만 운영 복잡성 측면에서는 Monolithic에 비해 조금 더 복잡할 수 있음
   - Docker와 Microservice의 관계
     - Microservice를 구현할 때 Docker가 자주 활용됨
     - 다만 Docker는 애플리케이션 실행 및 패키징 기술이고, Microservices는 애플리케이션 설계 아키텍쳐의 일종임(서로 동일한 개념 아님)
   - SAA 출제 포인트
     - 독립적인 서비스 배포
     - 서비스별 개별 확장
     - 특정 서비스의 장애 격리
     - 애플리케이션을 여러 컨테이너로 분리
       -> 위와 같은 조건 등장시 Microservices Architecture 선택

# Amazon ECS(Elastic Container Service)
1. Amazon ECS란?
   - **Docker 컨테이너를 배포하고 관리**하기 위한 AWS의 완전관리형 컨테이너 오케스트레이션 서비스
   - 컨테이너 오케스트레이션: 여러 컨테이너의 실행, 배치, 상태 관리, 확장 등을 자동으로 관리하는 것
   - ECS의 관리 항목
     - 컨테이너 실행
     - 컨테이너가 실행될 서버 선택
     - 장애 발생 시 컨테이너 재실행
     - 트래픽 증가 시 컨테이너 추가
     - 여러 컨테이너에 트래픽 분산
     - IAM 및 네트워크 접근 제어
2. ECS의 핵심 구성 요소
   1. Cluster
      - ECS 리소스를 구성하는 논리적 **그룹**
      - 하나의 Cluster 안에 여러 개의 Service와 Task가 존재할 수 있음
      - ex.ECS Cluster
           |
           |-- User Service
           |      |-- Task 1
           |      |-- Task 2
           |
           |-- Order Service
           |      |-- Task 3
           |      |-- Task 4
           |
           |-- Payment Service
                  |-- Task 5
      - Cluster는 EC2 인스턴스와 동일한 개념이 아님
      - ECS Cluster는 Fargate 또는 EC2 기반 컴퓨팅 환경에서 Task를 실행하도록 관리함
   2. Task Definition
      - Task를 실행하기 위한 설계도
      - 정의 내용
        - 어떤 Docker Image를 사용할 것인가?
        - 컨테이너에 얼마만큼의 CPU와 Memory를 할당할 것인가?
        - 어떤 포트를 사용할 것인가?
        - 어떤 IAM Role을 사용할 것인가?
        - 어떤 환경 변수를 사용할 것인가?
        - 로그를 어디로 전송할 것인가?
      - ex. Task Definition
            |
            |-- Container Image: nginx
            |-- CPU: 0.5 vCPU
            |-- Memory: 1 GB
            |-- Port: 80
            |-- Task Role: WebAppRole
            |-- Execution Role: ECSExecutionRole
      - Task Definition은 실제 실행 중인 컨테이너가 아닌 실행을 위한 설정임.
      - 설정 변경 시 새로운 Revision을 만들어 사용할 수 있음
   3. Task
      - Task Definition을 기반으로 실행되는 **실제 작업 단위**
      - 하나의 Task에는 하나 이상의 컨테이너가 포함될 수 있음
   4. Service
      - 지정한 수의 Task가 계속 실행되도록 관리하는 구성 요소
      - ex. Desired Count를 3으로 설정했다고 가정
      - ECS Service
        Desired Count = 3
           Task 1   Running
           Task 2   Running
           Task 3   Running
      - 이 상황에서 Task 2가 비정상적으로 종료된다면? -> Service Scheduler가 새로운 Task를 실행하여 지정된 수를 유지함
      -   New Task Launch
                |
                v
           Task 1   Running
           Task 3   Running
           **Task 4   Running**
      - Task와 Service 구분
        - 컨테이너를 한 번 실행하고 종료 -> Standalone Task
        - 정해진 수의 컨테이너를 계속 실행 -> ECS Service
        - Task 장애 발생 시 자동 대체 -> ECS Service
        - 반복적인 배치 작업 -> Standalone Task 또는 Scheduled Task
        - 매일 자정에 데이터 정리 작업을 한 번 실행한다면 Standalone Task를 사용해도 괜찮지만, 웹 서버처럼 항상 실행되어야 하는 애플리케이션은 ECS Service가 적합함
3. ECS Launch Type - EC2 vs Fargate
   1. ECS EC2 Launch Type
      - 사용자가 직접 EC2 인스턴스를 준비하고 관리하는 방식
      - EC2는 IaaS인 만큼 사용자의 관리부담이 커지지만, 인프라를 직접 세밀하게 제어할 수 있다는 장점이 있음
      - 특정 인스턴스 유형이나 GPU 인스턴스를 선택해야하는 상황에서 유리할 수 있음
   2. ECS Fargate Launch Type
      - Fargate는 컨테이너를 실행하기 위한 서버 인프라를 AWS가 관리하는 Serverless 컴퓨팅 엔진
      - EC2 인스턴스를 직접 생성하거나 관리할 필요가 없다는 장점이 있음
      - 다만 인프라에 대한 제어 권한이 사용자에게 없음 -> 제한적으로 제어 가능
      - 서버 관리에 대한 부담을 최소화하고 싶은 경우에 적합
   3. Fargate의 네트워크 특징(2순위 중요도)
      - Fargate Task는 awsvpc 네트워크 모드를 사용함
      - 각 Task가 VPC 내에서 ENI를 할당받아 독립적인 네트워크 구성을 가짐
      - VPC
       |-- Private Subnet A
       |      |-- Fargate Task 1
       |             |-- ENI 1
       |
       |-- Private Subnet B
              |-- Fargate Task 2
                     |-- ENI 2
      - 시험 키워드
        - No server management → Fargate
        - No EC2 instance management → Fargate
        - Full control over EC2 instances → ECS on EC2
        - GPU or specialized host configuration → ECS on EC2 고려
        - Each task has its own ENI → Fargate / awsvpc

# Amazon ECS and IAM Roles
ECS는 여러 IAM Role을 사용하는데 SAA에서 가장 중요하게 구분해야 할 두 가지는 Task Role과 Task Execution Role임
1. Task Role
   - 컨테이너 내부에서 실행되는 애플리케이션이 AWS 서비스를 이용할 때 필요한 권한
   - ex. 웹 애플리케이션을 실행하는 ECS Task가 S3에 파일을 접근해야 함 -> Task Role에 S3 접근 권한 부여 필요
2. Task Execution Role
   - ECS Agent 또는 Fargate Agent가 Task를 시작하고 운영하는 과정에서 필요한 AWS 권한
   - 대표 사용 사례
     - Amazon ECR에서 Docker Image 다운로드
     - CloudWatch Logs로 로그 전송
     - Secrets Manager의 Secret 조회
     - Systems Manager Parameter Store에서 설정값 조회

3. 두 Role의 차이
   - Task Role
     - 권한 사용 주체: 컨테이너 내부 애플리케이션
     - 주요 목적: 애플리케이션 실행 중 AWS 서비스 접근
     - ECR Image Pull: 일반적으로 해당 없음
     - CloudWatch Logs 전송: 일반적으로 해당 없음
     - S3 데이터 읽기/쓰기: 사용
     - Secrets Manager에서 애플리케이션이 직접 조회: 사용
     - Task Definition에 설정: taskRoleArn
   - Task Execution Role
     - 권한 사용 주체: ECS/Fargate Agent
     - 주요 목적: Task 시작 및 운영 지원
     - ECR Image Pull: 사용
     - CloudWatch Logs 전송: 사용
     - S3 데이터 읽기/쓰기: 일반적으로 해당 없음
     - Secrets Manager에서 애플리케이션이 직접 조회: 해당 없음
     - Task Definition에 설정: executionRoleArn
   - 시험 출제 스타일
     1유형. ECS Task에서 실행되는 애플리케이션이 S3에 데이터를 업로드해야 한다. 최소 권한 원칙을 적용하려면 무엇을 구성해야 하는가?
        - Task Role에 S3 쓰기 권한 부여
     2유형. Fargate Task가 시작될 때 ECR에서 이미지를 다운로드하고 CloudWatch Logs에 로그를 전송해야 한다. 어떤 IAM Role이 필요한가?
        - Task Execution Role
     3유형. ECS Task가 Secrets Manager에 저장된 Secret을 시작 시점에 참조한다
        - 일반적으로 Task Execution Role에 해당 Secret 조회 권한 부여
        - 단, 컨테이너가 실행된 이후 애플리케이션 코드가 직접 Secrets Manager API를 호출하는 경우에는 Task Role을 사용함

