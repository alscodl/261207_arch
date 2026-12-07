# 참조 아키텍처 도식 (Kubernetes 적용)

## 구성 개요

- **정적 콘텐츠**는 사용자가 CloudFront를 통해 S3 버킷에서 제공받는다.
- **애플리케이션**은 Amazon EKS 기반 Kubernetes 클러스터에서 실행한다. 관리형 EKS 컨트롤 플레인은 AWS가 운영하고, 워커 노드와 애플리케이션 Pod는 VPC의 프라이빗 서브넷에 배치한다.
- **외부 트래픽**은 퍼블릭 서브넷의 ALB가 수신한다. AWS Load Balancer Controller가 Kubernetes Ingress 리소스를 바탕으로 ALB 구성을 관리하고, ALB는 애플리케이션 Pod로 트래픽을 전달한다.
- **서비스 디스커버리와 내부 분산**은 Kubernetes Service가 담당하며, Deployment의 복제본 Pod로 요청을 분산한다.
- **데이터베이스**는 클러스터 외부의 프라이빗 DB 서브넷에 RDS로 배치한다. 애플리케이션 Pod는 RDS 주 DB에 읽기·쓰기를 수행하고, 주 DB는 대기 DB에 동기 복제한다.

## 아키텍처 다이어그램

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[S3 버킷]

    User -->|DNS 조회| Route53
    User -->|정적 콘텐츠 요청| CloudFront
    CloudFront -->|정적 파일 제공| S3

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
                RDSStandby[(Amazon RDS 대기 DB)]
            end
        end
    end

    User -->|HTTPS 애플리케이션 요청| ALB
    ALB -->|Ingress 규칙에 따라 전달| Ingress
    Ingress -->|백엔드 서비스 연결| Service
    Service -->|요청 분산| PodA
    Service -->|요청 분산| PodB
    Service -->|요청 분산| PodC
    LBC -->|Ingress 감시 및 ALB 구성 관리| ALB
    EKSControl -->|클러스터 제어 및 상태 관리| EKS
    PodA -->|읽기·쓰기| RDSPrimary
    PodB -->|읽기·쓰기| RDSPrimary
    PodC -->|읽기·쓰기| RDSPrimary
    RDSPrimary -.->|동기 복제 (Multi-AZ)| RDSStandby
```

## 주요 설계 고려사항

- ALB는 퍼블릭 서브넷에 두고, EKS 워커 노드 및 애플리케이션 Pod는 프라이빗 서브넷에서 실행한다.
- AWS Load Balancer Controller는 Ingress 리소스를 감시해 ALB와 대상 그룹을 구성한다. 실제 트래픽은 ALB에서 Kubernetes Service가 지정한 Pod 대상으로 전달되도록 구성한다.
- Deployment의 replicas를 3으로 설정한 예시이며, 실제 복제본 수는 부하와 가용성 요구사항에 따라 조정한다.
- RDS는 Kubernetes 클러스터 안에 포함하지 않고 별도의 프라이빗 DB 서브넷에서 관리한다.
- 동기 복제는 RDS Multi-AZ 구성의 대기 인스턴스 복제를 개념적으로 표현한 것이다. 대기 DB는 일반적인 읽기 트래픽 대상이 아니다.
- Route 53은 서비스 도메인의 DNS를 관리하며, CloudFront 정적 콘텐츠 경로와 ALB 애플리케이션 경로는 도메인 또는 경로 기반으로 분리할 수 있다.
