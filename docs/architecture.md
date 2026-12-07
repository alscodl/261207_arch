# 참조 아키텍처 도식 (Kubernetes 적용)

## 구성 개요

- **DNS 및 정적 콘텐츠**: Route 53이 서비스 도메인의 DNS를 관리한다. 정적 콘텐츠는 사용자가 CloudFront를 통해 S3 버킷에서 제공받는다.
- **애플리케이션 실행 환경**: Amazon EKS 기반 Kubernetes 클러스터를 사용한다. EKS 관리형 컨트롤 플레인은 AWS가 운영하며, 워커 노드와 애플리케이션 Pod는 VPC의 프라이빗 애플리케이션 서브넷에 배치한다.
- **외부 트래픽 진입**: 퍼블릭 서브넷의 Application Load Balancer(ALB)가 HTTPS 요청을 수신한다.
- **인그레스 및 서비스 관리**: AWS Load Balancer Controller가 Kubernetes Ingress와 Service 리소스를 감시해 ALB 및 대상 그룹을 구성한다. 아래 다이어그램은 ALB의 데이터 트래픽이 IP 대상 모드에서 Pod로 전달되는 구성을 나타낸다. Ingress와 Service는 실제 네트워크 홉이 아니라 라우팅 및 백엔드 대상을 정의하는 Kubernetes 리소스다.
- **내부 서비스 통신**: Kubernetes Service(ClusterIP)는 클러스터 내부 통신을 위한 안정적인 서비스 엔드포인트를 제공하고, Deployment가 애플리케이션 Pod 복제본을 관리한다.
- **데이터베이스**: RDS는 Kubernetes 클러스터 외부의 프라이빗 DB 서브넷에 배치한다. 애플리케이션 Pod는 RDS 주 DB에 읽기·쓰기를 수행하고, 주 DB는 Multi-AZ 대기 DB에 동기 복제한다.

## 아키텍처 다이어그램

```mermaid
flowchart LR
    User[사용자]
    Route53[Amazon Route 53]
    CloudFront[Amazon CloudFront]
    S3[(Amazon S3 버킷)]

    User -->|DNS 조회| Route53
    User -->|정적 콘텐츠 HTTPS 요청| CloudFront
    CloudFront -->|정적 파일 원본 조회 및 제공| S3

    subgraph AWS[AWS 클라우드]
        direction LR

        EKSControl[EKS 관리형 컨트롤 플레인]

        subgraph VPC[VPC]
            direction LR

            subgraph PublicSubnet[퍼블릭 서브넷]
                ALB[Application Load Balancer]
            end

            subgraph PrivateAppSubnet[프라이빗 애플리케이션 서브넷]
                subgraph EKS[EKS Kubernetes 클러스터]
                    direction TB
                    LBC[AWS Load Balancer Controller]
                    Ingress[Kubernetes Ingress]
                    Service[Kubernetes Service<br/>ClusterIP]
                    subgraph Deployment[Deployment]
                        direction LR
                        PodA[애플리케이션 Pod A]
                        PodB[애플리케이션 Pod B]
                        PodC[애플리케이션 Pod C]
                    end
                end
            end

            subgraph PrivateDBSubnet[프라이빗 DB 서브넷]
                RDSPrimary[(Amazon RDS 주 DB)]
                RDSStandby[(Amazon RDS Multi-AZ 대기 DB)]
            end
        end
    end

    User -->|애플리케이션 HTTPS 요청| ALB
    ALB -->|대상 그룹을 통해 Pod IP로 전달| PodA
    ALB -->|대상 그룹을 통해 Pod IP로 전달| PodB
    ALB -->|대상 그룹을 통해 Pod IP로 전달| PodC

    LBC -.->|Ingress 및 Service 감시| Ingress
    LBC -.->|ALB 및 대상 그룹 구성·갱신| ALB
    Ingress -.->|경로·호스트 기반 라우팅 규칙 정의| Service
    Service -.->|라벨 셀렉터로 Pod 선택| PodA
    Service -.->|라벨 셀렉터로 Pod 선택| PodB
    Service -.->|라벨 셀렉터로 Pod 선택| PodC

    EKSControl <-->|Kubernetes API 및 클러스터 상태 관리| EKS
    PodA -->|애플리케이션 데이터 읽기·쓰기| RDSPrimary
    PodB -->|애플리케이션 데이터 읽기·쓰기| RDSPrimary
    PodC -->|애플리케이션 데이터 읽기·쓰기| RDSPrimary
    RDSPrimary -.->|"동기 복제 - Multi-AZ"| RDSStandby
```

## 주요 설계 고려사항

- ALB는 퍼블릭 서브넷, EKS 워커 노드와 애플리케이션 Pod는 프라이빗 애플리케이션 서브넷에 배치한다.
- AWS Load Balancer Controller는 Ingress 및 관련 Service 설정을 바탕으로 ALB 리스너와 대상 그룹을 관리한다.
- 이 다이어그램은 AWS Load Balancer Controller의 **IP 대상 모드**를 가정한다. 따라서 ALB 대상 그룹이 워커 노드의 NodePort가 아닌 Pod IP를 대상으로 트래픽을 전달한다.
- Ingress와 Service는 Kubernetes API에 등록되는 선언적 리소스다. 실제 사용자 요청이 Ingress 객체나 Service 객체를 네트워크 홉으로 통과하는 것으로 해석하면 안 된다.
- Deployment의 replicas를 3으로 설정한 개념 예시이며, 실제 Pod 수는 부하와 가용성 요구사항에 따라 조정한다. 여러 가용 영역의 프라이빗 서브넷에 워커 노드를 분산하는 구성을 권장한다.
- EKS 컨트롤 플레인은 AWS 관리 영역에 있고, 워커 노드 및 Pod는 사용자 VPC의 프라이빗 서브넷에서 실행한다.
- RDS는 Kubernetes 클러스터 외부의 프라이빗 DB 서브넷에 둔다. Multi-AZ 대기 DB는 장애 조치를 위한 동기 복제 대상이며 일반적인 읽기 트래픽 대상이 아니다.
- Route 53은 CloudFront 정적 콘텐츠 경로와 ALB 애플리케이션 경로에 대해 별도의 DNS 레코드 또는 도메인/경로 구성을 사용할 수 있다.
