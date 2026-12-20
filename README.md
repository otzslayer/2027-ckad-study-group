# 2027년 CKAD 학습조직


| 항목      | 내용                                                                                                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 기간      | **세부 일정 수립 예정**  (2027년 1월부터 4월까지로 예정)                                                                                                                        |
| 일정      | 격주 **요일 확정 예정**, 회당 2시간 (1월~4월인 경우 총 9회)                                                                                                                     |
| 인원      | **미정**                                                                                                                                                                                |
| 목표      | **CKAD(Certified Kubernetes Application Developer) 취득**                                                                                                                       |
| 강의      | [Udemy "Kubernetes Certified Application Developer (CKAD) with Tests" (Mumshad Mannambeth, KodeKloud)](https://lg.udemy.com/course/certified-kubernetes-application-developer/) |
| 실습 환경 | Killercoda (브라우저), 강의 랩은 KodeKloud                                                                                                                                      |
 
## CKAD 시험
 
CKAD는 **이미 구성된 쿠버네티스 클러스터[^cluster]에 애플리케이션을 배포하고 설정하는 능력과 애플리케이션에 생긴 문제를 찾아 고치는 능력을 보는 실기 시험**입니다. 객관식 문제는 없고 응시자가 원격 감독을 받으며 명령줄에서 과제를 직접 수행합니다.
 
### 시험 방식
 
아래 표는 Linux Foundation의 CKAD 페이지와 FAQ에서 2026년 12월에 확인한 내용입니다.
 
| 항목            | 내용                                                                    |
| --------------- | ----------------------------------------------------------------------- |
| 형식            | PSI의 Bridge 플랫폼에서 PSI Secure Browser로 치르는 원격 감독 실기 시험 |
| 시간            | 2시간                                                                   |
| 합격선          | 66% 이상                                                                |
| 결과 통보       | 시험이 끝나고 24시간 안에 메일로 받음                                   |
| 쿠버네티스 버전 | v1.37                                                                   |
| 비용            | 시험만 구매하면 $445                                                    |
| 응시 기회       | 첫 응시와 재응시 1회                                                    |
| 모의시험        | killer.sh 시뮬레이터 2회, 1회당 활성화 시점부터 36시간 사용             |
| 응시 기한       | 구매 후 12개월 안에 일정을 잡고 응시                                    |
| 자격 유효기간   | 2년                                                                     |
 
**시험 중에는 시험용 가상 머신 안의 브라우저로 쿠버네티스 공식 문서(kubernetes.io/docs), 쿠버네티스 블로그, Helm[^helm] 문서를 볼 수 있습니다.** 문서 사이트 안의 검색 기능은 써도 되지만 검색 결과에 나온 외부 사이트를 열면 안 됩니다. 번역된 쿠버네티스 문서도 허용되는데 Linux Foundation은 가장 최신인 영문판을 권합니다.
 
### 출제 범위
 
Linux Foundation은 공식 커리큘럼에서 출제 범위를 다섯 개 도메인으로 나누고 도메인마다 비중을 정해 두었습니다. 세부 항목은 아래와 같습니다.
 
1. **애플리케이션 설계와 빌드 (Application Design and Build, 20%)**
   - 컨테이너 이미지[^image] 정의, 빌드, 수정
   - 알맞은 워크로드 리소스[^workload](Deployment[^deployment], DaemonSet[^daemonset], CronJob[^cronjob] 등) 고르기와 사용
   - 멀티 컨테이너 Pod[^pod] 설계 패턴(사이드카[^sidecar], init 컨테이너[^init] 등) 이해
   - 영구 볼륨[^pvol]과 임시 볼륨[^evol] 사용
2. **애플리케이션 배포 (Application Deployment, 20%)**
   - 쿠버네티스 기본 리소스로 blue/green[^bluegreen], canary[^canary] 같은 배포 전략 구현
   - Deployment 이해와 롤링 업데이트[^rolling]
   - Helm으로 기존 패키지 배포
   - Kustomize[^kustomize]
3. **애플리케이션 관측과 유지보수 (Application Observability and Maintenance, 15%)**
   - API deprecation[^deprecation] 이해
   - probe[^probe]와 헬스 체크[^health] 구현
   - 기본 CLI[^cli] 도구로 애플리케이션 모니터링
   - 컨테이너 로그 활용
   - 쿠버네티스에서 디버깅
4. **애플리케이션 환경, 설정, 보안 (Application Environment, Configuration and Security, 25%)**
   - 쿠버네티스를 확장하는 리소스(CRD[^crd], Operator[^operator]) 찾기와 사용
   - 인증[^authn], 인가[^authz], admission control[^admission] 이해
   - requests[^requests], limits[^limits], quota[^quota] 이해
   - ConfigMap[^configmap] 이해
   - 리소스 요구량 정의
   - Secret[^secret] 만들기와 사용
   - ServiceAccount[^sa] 이해
   - 애플리케이션 보안(SecurityContext[^secctx], Capabilities[^caps] 등) 이해
5. **서비스와 네트워킹 (Services and Networking, 20%)**
   - NetworkPolicy[^netpol] 기본 이해
   - Service[^service]로 애플리케이션 접근 경로 제공과 문제 해결
   - Ingress[^ingress] 규칙으로 애플리케이션 노출

> [!NOTE]
> **CKA와의 차이**
>  
> CKA(Certified Kubernetes Administrator)는 클러스터를 설치하고 운영하는 관리자의 능력을 보고, CKAD는 클러스터 위에서 애플리케이션을 만들고 배포하는 개발자의 능력을 봅니다. **AI Engineer의 일은 클러스터 운영보다 Agent와 백엔드를 개발하고 배포하는 쪽에 가깝기 때문에 CKAD를 준비합니다.**
>  
> CKA는 관리자의 능력을 보는 시험이라서 CKAD 출제 범위에 없는 아래 항목을 다룹니다. 비중이 가장 큰 도메인도 장애 대응(Troubleshooting, 30%)입니다.
>  
> - kubeadm[^kubeadm]으로 클러스터를 만들고 생명주기 관리하기
> - 고가용성[^ha] 컨트롤 플레인[^controlplane] 구성
> - 확장 인터페이스(CNI, CSI, CRI[^cxi]) 이해
> - Gateway API[^gateway]로 인그레스 트래픽 관리
> - CoreDNS[^coredns] 이해와 사용
> - StorageClass[^storageclass]와 동적 볼륨 프로비저닝[^dynprov]
>
> 반면 RBAC[^rbac], ConfigMap과 Secret, NetworkPolicy, Helm과 Kustomize, CRD는 두 시험에서 모두 다룹니다.
 
## 일정
 
| 회차 | 날짜 | 시청 범위                                                  | 영상  | 해설 제외 | 랩  | 담당자 |
| ---- | ---- | ---------------------------------------------------------- | ----- | --------- | --- | ------ |
| 1    |      | Introduction → Recap - ReplicaSets                         | 112분 | 86분      | 2   |        |
| 2    |      | Recap - Deployments → Commands and Arguments in Kubernetes | 110분 | 55분      | 6   |        |
| 3    |      | Environment Variables → Taints and Tolerations             | 123분 | 78분      | 6   |        |
| 4    |      | Node Selectors → Rolling Updates & Rollbacks               | 104분 | 55분      | 8   |        |
| 5    |      | Deployment Strategy - Blue Green → Ingress Networking      | 117분 | 58분      | 5   |        |
| 6    |      | Introduction to Docker Storage → Authorization             | 113분 | 86분      | 3   |        |
| 7    |      | Role Based Access Controls → Operator Framework            | 114분 | 67분      | 6   |        |
| 8    |      | Helm Introduction → Certification Tips                     | 118분 | 111분     | 7   |        |
| 9    |      | Lightning Labs, Mock Exams                                 | 84분  | 10분      | 4   |        |
 
### 1회차: 쿠버네티스 구조와 Pod
 
- 쿠버네티스 아키텍처: 컨트롤 플레인과 워커 노드[^node]의 구성 요소
- 컨테이너 런타임[^runtime] Docker[^docker]와 containerd[^containerd]의 차이
- YAML[^yaml] 기본 문법과 Pod 매니페스트[^manifest] 작성
- Pod 생성, 조회, 수정
- ReplicaSet[^replicaset]: 레이블 셀렉터[^label]로 Pod 개수를 유지하는 방식
- 강의 실습 환경 접속 방법
- (랩: Pods, ReplicaSets)

### 2회차: Deployment, Service, 명령형 kubectl, 이미지 빌드
 
- Deployment: ReplicaSet으로 배포 버전을 관리하는 방식
- Namespace[^namespace]: 리소스를 나누는 단위
- Service와 ClusterIP[^clusterip]: 여러 Pod에 고정된 접근 주소를 주는 방법
- 명령형 명령[^imperative]: YAML 파일 없이 `kubectl`[^kubectl]로 리소스 만들기
- `kubectl` 출력 형식 지정과 `kubectl explain`으로 필드 찾기
- 컨테이너 이미지 정의, 빌드, 수정
- Docker의 명령과 인자를 쿠버네티스의 `command`, `args`로 지정하는 방법
- (랩: Deployments, Namespaces, Kubernetes Services, Imperative Commands, Docker Images, Commands and Arguments)

### 3회차: 설정 주입과 Pod 보안 설정
 
- Pod에 환경 변수 넣기
- ConfigMap 만들기와 Pod에 주입하기
- Secret 만들기와 Pod에 주입하기
- 저장된 Secret 데이터를 암호화하는 데모
- Docker의 컨테이너 보안 기초
- SecurityContext: 실행 사용자와 Linux capability를 Pod와 컨테이너 수준에서 설정
- requests와 limits로 리소스 요구량 정하기
- ServiceAccount: Pod가 API 서버[^apiserver]에 접근할 때 쓰는 계정
- Taint와 Toleration[^taint]: 특정 노드에 Pod가 배치되지 않게 막는 방법
- (랩: ConfigMaps, Secrets, Security Contexts, Resource Requirements, Service Account, Taints and Tolerations)

### 4회차: 스케줄링, 멀티 컨테이너, 관측
 
- nodeSelector[^nodeselector]와 Node Affinity[^affinity]로 Pod를 특정 노드에 배치하기
- Taint, Toleration과 Node Affinity의 차이
- 멀티 컨테이너 Pod와 설계 패턴
- Init 컨테이너: 앱 컨테이너보다 먼저 실행되는 컨테이너
- Readiness Probe와 Liveness Probe[^readiness]
- 컨테이너 로그 보기
- 애플리케이션 모니터링과 디버깅
- 레이블, 셀렉터, 어노테이션[^annotation]
- Deployment의 롤링 업데이트와 롤백
- (랩: Node Affinity, Multi-Container Pods, Init Containers, Readiness Probes, Logging, Monitoring, Labels and Selectors, Rolling Updates & Rollbacks)

### 5회차: 배포 전략, Job, 네트워크
 
- Blue/Green 배포와 Canary 배포
- Job[^job]: 한 번 실행하고 끝나는 작업
- CronJob: 일정에 맞춰 Job 실행하기
- NetworkPolicy: Pod 사이 트래픽을 허용하고 막는 규칙 작성
- Ingress: 외부 요청을 경로와 호스트에 따라 Service로 보내는 규칙, `rewrite-target` 옵션
- (랩: Deployment strategies, Jobs & CronJobs, Network Policies, Ingress Networking 1, Ingress Networking 2)

### 6회차: 스토리지와 인증
 
- Docker의 스토리지 구조와 볼륨 드라이버 플러그인
- 쿠버네티스 볼륨, PersistentVolume, PersistentVolumeClaim[^pvc]
- Pod에서 PersistentVolumeClaim 사용하기
- StorageClass
- StatefulSet[^statefulset]과 Headless Service[^headless], StatefulSet의 스토리지
- 쿠버네티스 보안 기본 요소와 인증
- kubeconfig[^kubeconfig]: 클러스터, 사용자, 컨텍스트 설정
- API 그룹[^apigroup]
- 인가 방식
- (랩: Persistent Volumes, Storage Class, KubeConfig)

### 7회차: 권한, Admission, API 확장
 
- Role과 RoleBinding[^role]: Namespace 안의 권한 부여
- ClusterRole과 ClusterRoleBinding[^clusterrole]: 클러스터 전체 범위의 권한 부여
- Admission Controller: API 요청을 저장하기 전에 검사하거나 바꾸는 단계
- Validating, Mutating Admission Controller[^webhook]
- API 버전과 API deprecation
- CustomResourceDefinition으로 새 리소스 종류 정의하기
- Custom Controller[^controller]와 Operator Framework
- (랩: Role Based Access Controls, Cluster Roles, Admission Controllers, Validating and Mutating Admission Controllers, API Versions/Deprecations, Custom Resource Definition)

### 8회차: Helm, Kustomize, 시험 요령
 
- Helm 소개와 설치
- Helm의 차트, values 파일, 릴리스[^chart] 개념
- Kustomize가 해결하려는 문제, Kustomize와 Helm의 차이
- kustomization.yaml[^kustomization] 작성과 출력 확인
- 여러 디렉터리 관리하기
- 공통 Transformer[^transformer]와 이미지 Transformer
- Patch[^patch]: 딕셔너리 방식과 리스트 방식
- Overlay[^overlay]: 환경마다 설정 바꾸기
- Component[^component]: 여러 Overlay에서 재사용하는 설정 묶음
- 시험 시간 관리
- (랩: Install Helm, Helm Concepts, Managing Directories, Transformers, Patches, Overlay, Components)

### 9회차: 실전 연습
 
- Lightning Lab 1, 2: 여러 주제를 섞은 실전형 문제
- Mock Exam 1, 2: 시간을 재고 푸는 모의시험
- 학습조직에서는 각자 틀린 문제를 주제별로 모아 약한 영역을 정리합니다

## 학습조직 진행 방식

학습조직 전에는 각자 시청 범위의 강의를 듣고 KodeKloud 랩까지 풉니다. 공부한 내용은 정리해서 학습조직 GitHub 저장소의 자기 폴더에 올립니다.

학습조직에서는 먼저 그 회차 담당자가 시청 범위를 발표합니다. 발표가 끝나면 아래 "회차별 연습 문제"의 Killercoda 시나리오를 그 자리에서 풀고, 어떻게 풀었는지 서로 공유합니다. GitHub 저장소 dgkanatsios와 theplatformlab의 연습 문제는 학습조직에서 다루지 않고 각자 풉니다. 담당자는 회차마다 한 명씩 정해서 일정 표의 담당자 칸에 적습니다.

### 2시간 진행 순서

| 시간      | 내용                                       | 진행   |
| --------- | ------------------------------------------ | ------ |
| 0~10분    | 진도 확인, 강의와 랩에서 막힌 곳 공유      | 전원   |
| 10~40분   | 시청 범위 발표                             | 담당자 |
| 40~100분  | Killercoda 시나리오 풀기 (문제당 10분)     | 각자   |
| 100~120분 | 푼 내용 공유, 다음 회차 범위와 담당자 확인 | 전원   |

### 회차별 연습 문제

- Killercoda 시나리오는 학습조직 시간에 풉니다.
	- 시나리오마다 전용 클러스터가 따로 열립니다.
	- 한 문제를 10분까지 풀고, 다 풀지 못해도 다음 문제로 넘어갑니다.
- dgkanatsios와 theplatformlab 문제는 파일 하나에 문제가 많아서 학습조직 시간 외에 각자 풉니다.
	- 빈 클러스터가 열리는 [Killercoda Playground](https://killercoda.com/chadmcrowell/course/ckad/playground)에서 풀면 됩니다.

| 회차 | Killercoda 시나리오 | dgkanatsios | theplatformlab |
| --- | --- | --- | --- |
| 1 | • [Create a simple nginx pod](https://killercoda.com/chadmcrowell/course/ckad/nginx-pod)<br>• [Run busybox with sleep](https://killercoda.com/chadmcrowell/course/ckad/busybox-sleep)<br>• [Label a pod](https://killercoda.com/chadmcrowell/course/ckad/label-pod)<br>• [Explore pod spec with explain](https://killercoda.com/chadmcrowell/course/ckad/explain-spec-containers) | • [a.core_concepts.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/a.core_concepts.md) | • [01-pod-basics](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/01-pod-basics) |
| 2 | • [Create a deployment for nginx](https://killercoda.com/chadmcrowell/course/ckad/nginx-deployment)<br>• [Scale a deployment](https://killercoda.com/chadmcrowell/course/ckad/scale-deployment)<br>• [Deploy a pod to a new namespace](https://killercoda.com/chadmcrowell/course/ckad/namespace-pod)<br>• [Create a ClusterIP service](https://killercoda.com/chadmcrowell/course/ckad/clusterip-service)<br>• [Create Dockerfile with Args and Run](https://killercoda.com/chadmcrowell/course/ckad/dockerfile)<br>• [Create a custom nginx container image](https://killercoda.com/chadmcrowell/course/ckad/nginx-custom) | • [a.core_concepts.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/a.core_concepts.md)<br>• [f.services.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/f.services.md)<br>• [j.podman.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/j.podman.md) | • [12-daemonset](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/12-daemonset) |
| 3 | • [Use ConfigMap as env vars](https://killercoda.com/chadmcrowell/course/ckad/configmap-envvars)<br>• [Mount ConfigMap as volume](https://killercoda.com/chadmcrowell/course/ckad/configmap-file-volume)<br>• [Use Secret as env vars](https://killercoda.com/chadmcrowell/course/ckad/secret-envvars)<br>• [Mount Secret into pod](https://killercoda.com/chadmcrowell/course/ckad/secret-volume)<br>• [Drop Linux Capabilities](https://killercoda.com/chadmcrowell/course/ckad/drop-capabilities)<br>• [Read-Only Root Filesystem](https://killercoda.com/chadmcrowell/course/ckad/readonly-rootfs)<br>• [Set CPU and memory limits](https://killercoda.com/chadmcrowell/course/ckad/cpu-mem-limits)<br>• [LimitRange for Namespace](https://killercoda.com/chadmcrowell/course/ckad/limitrange-namespace)<br>• [Create ServiceAccount](https://killercoda.com/chadmcrowell/course/ckad/create-serviceaccount) | • [d.configuration.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/d.configuration.md) | • [03-configmap-secret](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/03-configmap-secret)<br>• [14-in-place-scaling](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/14-in-place-scaling) |
| 4 | • [Apply node affinity to a pod](https://killercoda.com/chadmcrowell/course/ckad/node-affinity)<br>• [HTTP Readiness Probe](https://killercoda.com/chadmcrowell/course/ckad/readinessprobe-http)<br>• [Liveness Probe Restart](https://killercoda.com/chadmcrowell/course/ckad/livenessprobe-restart)<br>• [Startup Probe](https://killercoda.com/chadmcrowell/course/ckad/startup-probe)<br>• [Logs from Sidecar](https://killercoda.com/chadmcrowell/course/ckad/kubectl-logs-sidecar)<br>• [Logging in Kubernetes](https://killercoda.com/chadmcrowell/course/ckad/logging)<br>• [Monitoring Kubernetes with Metrics Server](https://killercoda.com/chadmcrowell/course/ckad/metrics-server)<br>• [Update deployment image](https://killercoda.com/chadmcrowell/course/ckad/update-image) | • [b.multi_container_pods.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/b.multi_container_pods.md)<br>• [e.observability.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.observability.md)<br>• [c.pod_design.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/c.pod_design.md) | • [02-multi-container-pod](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/02-multi-container-pod)<br>• [13-init-containers](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/13-init-containers)<br>• [08-probes](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/08-probes)<br>• [06-rolling-update](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/06-rolling-update) |
| 5 | • [Blue Green Deployments in Kubernetes](https://killercoda.com/chadmcrowell/course/ckad/blue-green)<br>• [Canary Ingress Deployment](https://killercoda.com/chadmcrowell/course/ckad/canary-ingress)<br>• [Create a job and cronJob in Kubernetes](https://killercoda.com/chadmcrowell/course/ckad/jobs)<br>• [Deny All Ingress](https://killercoda.com/chadmcrowell/course/ckad/default-deny-networkpolicy)<br>• [Allow Label-Based Traffic](https://killercoda.com/chadmcrowell/course/ckad/allow-label-traffic)<br>• [Ingress Host-Based Routing](https://killercoda.com/chadmcrowell/course/ckad/ingress-host-routing)<br>• [Ingress Path Rewriting](https://killercoda.com/chadmcrowell/course/ckad/ingress-path-rewrite) | • [c.pod_design.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/c.pod_design.md)<br>• [f.services.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/f.services.md) | • [05-networkpolicy](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/05-networkpolicy)<br>• [09-ingress-gateway](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/09-ingress-gateway) |
| 6 | • [Create a Pod with emptyDir volume](https://killercoda.com/chadmcrowell/course/ckad/volumes)<br>• [NFS Volumes in Kubernetes Pods](https://killercoda.com/chadmcrowell/course/ckad/nfs-vol)<br>• [Create a Headless Service](https://killercoda.com/chadmcrowell/course/ckad/headless-service)<br>• [Create New User](https://killercoda.com/chadmcrowell/course/cka/kubernetes-create-user) | • [g.state.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/g.state.md) | • [10-security-pvc](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/10-security-pvc)<br>• [11-statefulset](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/11-statefulset) |
| 7 | • [Role and RoleBinding](https://killercoda.com/chadmcrowell/course/ckad/role-rolebinding)<br>• [Restrict Pod Deletes with RBAC](https://killercoda.com/chadmcrowell/course/ckad/restrict-rbac)<br>• [PodSecurity Restricted Namespace](https://killercoda.com/chadmcrowell/course/ckad/podsecurity-restricted)<br>• [Day 17: Admission Webhooks](https://killercoda.com/chadmcrowell/course/kubeskills-daily/day-017)<br>• [Day 59: Webhook Timeouts](https://killercoda.com/chadmcrowell/course/kubeskills-daily/day-059) | • [i.crd.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/i.crd.md) | • [04-rbac](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/04-rbac) |
| 8 | • [Patch Deployment Image with Kustomize](https://killercoda.com/chadmcrowell/course/ckad/kustomize-patch-image)<br>• [Kustomize Overlays for Environments](https://killercoda.com/chadmcrowell/course/ckad/kustomize-env-overlay)<br>• [Generate ConfigMap and Secret with Kustomize](https://killercoda.com/chadmcrowell/course/ckad/kustomize-configmap-secret)<br>• [Apply Common Labels](https://killercoda.com/chadmcrowell/course/ckad/kustomize-common-labels)<br>• [Apply Resources with Kustomize](https://killercoda.com/chadmcrowell/course/ckad/kustomize-apply) | • [h.helm.md](https://github.com/dgkanatsios/CKAD-exercises/blob/main/h.helm.md) | • [07-helm](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/tree/main/exercises/07-helm) |
| 9 | 없음 | 없음 | • [MOCK-EXAM-01](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/blob/main/mock-exams/MOCK-EXAM-01.md)<br>• [MOCK-EXAM-02](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/blob/main/mock-exams/MOCK-EXAM-02.md)<br>• [timed-exercises](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer/blob/main/exercises/timed-exercises.md) |

> [!NOTE]
> **다른 코스에서 가져온 시나리오**
>
> 7회차의 Day 17과 Day 59는 Chad M. Crowell의 KubeSkills Daily 코스에 있는 시나리오입니다. 혼자 문제를 푸는 시험형 과제와 달리 단계마다 주어지는 명령을 따라 하는 형식이라서 문제당 10분 제한에 맞지 않을 수 있습니다. 학습조직에서 시간이 모자라면 각자 따라 하면서 Validating, Mutating Admission webhook의 동작을 익히면 됩니다.
>
> 6회차의 Create New User는 같은 작성자의 CKA 코스에 있는 시나리오입니다. 사용자 인증서를 만든 다음 `kubectl config set-credentials`, `set-context`, `use-context`로 kubeconfig에 사용자와 컨텍스트를 추가합니다.

## 실습 환경

강의 랩은 KodeKloud에서 풀고, 나머지 연습 문제는 모두 Killercoda에서 풉니다. Killercoda는 브라우저에서 실제 Linux나 쿠버네티스 환경에 바로 접속할 수 있는 서비스라서 Windows나 macOS 노트북에 Docker나 쿠버네티스를 설치하지 않아도 됩니다.

### 사용 환경

- **Killercoda Playground** ([killercoda.com/chadmcrowell/course/ckad/playground](https://killercoda.com/chadmcrowell/course/ckad/playground)): 노드 2개로 이루어진 빈 쿠버네티스 클러스터가 열리는 환경입니다. dgkanatsios와 theplatformlab 문제를 여기서 풉니다.
- **Killercoda CKAD 시나리오** ([killercoda.com/chadmcrowell/course/ckad](https://killercoda.com/chadmcrowell/course/ckad)): CNCF Ambassador인 Chad M. Crowell이 만든 커뮤니티 시나리오 모음입니다. 시나리오를 열면 과제와 함께 전용 클러스터가 열립니다.

무료 계정으로는 시나리오 세션 하나를 1시간까지 쓸 수 있습니다. 1시간이 지나면 환경이 삭제되지만 브라우저 탭을 새로고침하면 새 환경이 열립니다. 하루나 한 달 단위의 사용 제한은 없습니다.

## 학습 자료
 
학습조직에서는 아래 다섯 가지 자료를 씁니다.
 
- **Udemy 강의**: "Kubernetes Certified Application Developer (CKAD) with Tests". 강의는 15개 섹션, 213개 강의 항목(영상, 랩, 퀴즈 포함)으로 이루어져 있고 전체 길이는 16시간 34분입니다. 강의 앞부분의 "Course setup - accessing the labs" 영상을 따라 KodeKloud 실습 환경에 등록하면 각 섹션의 랩을 풀 수 있습니다.
- **dgkanatsios/CKAD-exercises**: CKAD 연습 문제를 커리큘럼 도메인별 파일로 나눠 둔 GitHub 저장소입니다(MIT 라이선스). 저장소 작성자가 CKAD를 준비할 때 도움을 받은 문제들입니다. 각 연습의 첫머리에 관련 kubernetes.io 문서 링크가 있고, README에서는 연습 전에 공식 문서를 읽도록 권합니다.
- **theplatformlab/CKAD-Certified-Kubernetes-Application-Developer**: CKAD 학습 가이드와 연습 문제를 모아 둔 GitHub 저장소입니다(MIT 라이선스). 연습 문제 14개는 문제 설명(README.md), 정답(solution.yaml), 결과 확인 스크립트(verify.sh)로 이루어져 있고, 2시간짜리 모의시험 2세트(15문항, 16문항)와 시간을 재고 푸는 연습 문제(timed-exercises.md)도 들어 있습니다.
- **Killercoda**: 위의 "실습 환경"에서 설명한 Playground와 CKAD 시나리오입니다.
- **쿠버네티스 공식 문서** (kubernetes.io/docs)와 **Helm 문서** (helm.sh/docs): 시험 중에 볼 수 있는 문서이므로 연습할 때부터 YAML 예제를 이 문서에서 찾아 씁니다.


## 참고 자료
 
- Linux Foundation, CKAD: https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/
- Linux Foundation, CKA: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- Linux Foundation, CKA, CKAD, CKS FAQ: https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks
- Linux Foundation, 시험 중 사용 가능한 자료: https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed
- Udemy, Kubernetes Certified Application Developer (CKAD) with Tests: https://www.udemy.com/course/certified-kubernetes-application-developer/
- dgkanatsios/CKAD-exercises: https://github.com/dgkanatsios/CKAD-exercises
- theplatformlab/CKAD-Certified-Kubernetes-Application-Developer: https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer
- Killercoda, CKAD 시나리오 목록: https://killercoda.com/ckad
- Killercoda, Chad M. Crowell의 CKAD 시나리오: https://killercoda.com/chadmcrowell/course/ckad

[^cluster]: 클러스터는 컨테이너를 실행하는 여러 서버(노드)를 쿠버네티스가 하나로 묶어 관리하는 단위입니다.
[^helm]: Helm은 여러 쿠버네티스 매니페스트를 차트라는 패키지로 묶어 설치, 업그레이드, 롤백하는 패키지 관리 도구입니다.
[^image]: 컨테이너 이미지는 애플리케이션 코드와 실행에 필요한 라이브러리, 설정을 한 묶음으로 만든 파일이며, 컨테이너는 이 이미지를 실행해서 만듭니다.
[^workload]: 워크로드 리소스는 Pod를 대신 만들고 관리하는 리소스로, 앱을 계속 실행할지, 노드마다 하나씩 실행할지, 정해진 시각에 실행할지를 정합니다.
[^deployment]: Deployment는 같은 Pod를 정해진 개수만큼 유지하면서 새 버전으로 교체하는 일을 맡는 리소스로, 웹 서버나 API 서버처럼 계속 실행되는 앱에 씁니다.
[^daemonset]: DaemonSet은 클러스터의 모든 노드나 고른 노드마다 Pod를 하나씩 실행하는 리소스로, 로그 수집기나 모니터링 에이전트에 씁니다.
[^cronjob]: CronJob은 cron 형식으로 적은 일정에 맞춰 Job을 주기적으로 만드는 리소스입니다.
[^pod]: Pod는 쿠버네티스가 배포하고 관리하는 가장 작은 단위로, 네트워크와 저장 공간을 공유하는 컨테이너 하나 이상을 묶습니다.
[^sidecar]: 사이드카는 앱 컨테이너와 같은 Pod에서 함께 실행되면서 로그 수집이나 프록시처럼 앱을 돕는 일을 맡는 보조 컨테이너입니다.
[^init]: init 컨테이너는 Pod의 앱 컨테이너가 시작되기 전에 먼저 실행되어 끝까지 완료되어야 하는 준비용 컨테이너입니다.
[^pvol]: 영구 볼륨은 Pod가 삭제되거나 다시 만들어져도 데이터가 남는 저장 공간입니다.
[^evol]: 임시 볼륨은 Pod와 수명이 같아서 Pod가 삭제되면 함께 사라지는 저장 공간입니다.
[^bluegreen]: blue/green 배포는 기존 버전(blue)과 새 버전(green)을 동시에 실행해 두고 트래픽을 한 번에 새 버전으로 바꾸는 배포 방식입니다.
[^canary]: canary 배포는 새 버전을 일부 요청에만 먼저 보내 문제가 없는지 확인한 뒤 비율을 늘려 가는 배포 방식입니다.
[^rolling]: 롤링 업데이트는 Pod를 한꺼번에 바꾸지 않고 몇 개씩 차례로 새 버전으로 교체해서 서비스를 멈추지 않고 배포하는 방식입니다.
[^kustomize]: Kustomize는 원본 YAML을 고치지 않고 환경마다 달라지는 부분만 따로 적어서 최종 매니페스트를 만드는 도구로, `kubectl`에 들어 있어서 `kubectl apply -k`로도 쓸 수 있습니다.
[^deprecation]: API deprecation은 쿠버네티스가 오래된 API 버전을 이후 버전에서 제거하겠다고 예고하는 것으로, 해당 매니페스트의 `apiVersion`을 새 버전으로 바꿔야 합니다.
[^probe]: probe는 쿠버네티스가 컨테이너 상태를 주기적으로 검사하는 설정으로, HTTP 요청, TCP 연결, 명령 실행 결과 등으로 정상 여부를 판단합니다.
[^health]: 헬스 체크는 애플리케이션이 요청을 정상적으로 처리할 수 있는 상태인지 확인하는 검사이며, 쿠버네티스에서는 probe로 설정합니다.
[^cli]: CLI(Command Line Interface)는 터미널에 명령어를 입력해 프로그램을 다루는 방식입니다.
[^crd]: CRD(CustomResourceDefinition)는 쿠버네티스에 기본으로 없는 리소스 종류를 사용자가 새로 정의할 때 쓰는 리소스입니다.
[^operator]: Operator는 CRD와 그 CRD를 처리하는 컨트롤러를 묶어서 데이터베이스처럼 운영 절차가 복잡한 앱의 설치, 백업, 업그레이드를 자동으로 처리하는 프로그램입니다.
[^authn]: 인증은 API 서버에 요청을 보낸 사용자나 프로그램이 누구인지 확인하는 단계입니다.
[^authz]: 인가는 인증을 통과한 사용자가 요청한 작업을 할 권한이 있는지 판단하는 단계입니다.
[^admission]: admission control은 인증과 인가를 통과한 요청을 저장하기 전에 정책에 맞는지 검사하거나 내용을 고치는 단계입니다.
[^requests]: requests는 컨테이너에 최소한으로 확보해 줄 CPU와 메모리 양이며, 쿠버네티스는 이 값을 보고 Pod를 실행할 노드를 고릅니다.
[^limits]: limits는 컨테이너가 쓸 수 있는 CPU와 메모리의 상한이며, 메모리 사용량이 이 값을 넘으면 컨테이너가 강제 종료됩니다.
[^quota]: quota(ResourceQuota)는 Namespace 하나가 쓸 수 있는 CPU, 메모리, 리소스 개수의 총량을 제한하는 설정입니다.
[^configmap]: ConfigMap은 설정 값을 이미지와 분리해 저장해 두고 환경 변수나 파일 형태로 Pod에 넣어 주는 리소스입니다.
[^secret]: Secret은 비밀번호나 토큰 같은 민감한 값을 저장하는 리소스로, 기본 설정에서는 값을 암호화하지 않고 base64로 인코딩만 합니다.
[^sa]: ServiceAccount는 사람 대신 Pod 안의 프로그램이 API 서버에 접근할 때 쓰는 계정입니다.
[^secctx]: SecurityContext는 컨테이너를 실행할 사용자 ID나 권한 상승 허용 여부 같은 보안 설정을 Pod나 컨테이너 단위로 지정하는 필드입니다.
[^caps]: Capabilities는 root 권한을 기능별로 나눈 Linux의 권한 단위로, 컨테이너에 필요한 권한만 골라서 주거나 뺄 때 씁니다.
[^netpol]: NetworkPolicy는 어떤 Pod가 어떤 Pod나 주소와 통신할 수 있는지 허용 규칙을 정하는 리소스입니다.
[^service]: Service는 수시로 생기고 사라지는 여러 Pod에 고정된 이름과 주소 하나를 주고, 그 주소로 들어온 요청을 Pod들에 나눠 보내는 리소스입니다.
[^ingress]: Ingress는 클러스터 밖에서 들어오는 HTTP, HTTPS 요청을 호스트 이름과 경로에 따라 알맞은 Service로 보내는 규칙입니다.
[^kubeadm]: kubeadm은 쿠버네티스 클러스터를 설치하고 노드를 추가하고 업그레이드하는 공식 명령줄 도구입니다.
[^ha]: 고가용성은 구성 요소 일부가 고장 나도 서비스가 계속 동작하도록 같은 구성 요소를 여러 벌 두는 구성입니다.
[^controlplane]: 컨트롤 플레인은 API 서버, 스케줄러, etcd처럼 클러스터 전체 상태를 저장하고 어느 노드에서 무엇을 실행할지 결정하는 구성 요소의 묶음입니다.
[^cxi]: CNI는 네트워크, CSI는 스토리지, CRI는 컨테이너 런타임을 쿠버네티스에 연결하는 표준 인터페이스이며, 이 규격을 따르는 제품이면 어느 것이든 골라 쓸 수 있습니다.
[^gateway]: Gateway API는 Ingress보다 세밀하게 외부 트래픽의 경로를 설정할 수 있도록 Ingress의 후속으로 만든 쿠버네티스 API입니다.
[^coredns]: CoreDNS는 클러스터 안에서 Service 이름을 IP 주소로 바꿔 주는 DNS 서버입니다.
[^storageclass]: StorageClass는 저장 공간 요청이 들어왔을 때 어떤 종류의 저장소를 어떤 설정으로 만들지 정의해 둔 리소스입니다.
[^dynprov]: 동적 볼륨 프로비저닝은 관리자가 저장 공간을 미리 만들어 두지 않아도 요청이 들어오면 StorageClass에 따라 자동으로 만들어 주는 방식입니다.
[^rbac]: RBAC(Role-Based Access Control)는 권한을 역할(Role)로 묶고 그 역할을 사용자나 ServiceAccount에 연결해서 권한을 관리하는 방식입니다.
[^node]: 노드는 클러스터를 이루는 서버(물리 서버나 가상 머신) 한 대이며, 그중 워커 노드는 Pod가 실제로 실행되는 노드입니다.
[^runtime]: 컨테이너 런타임은 노드에서 컨테이너를 실제로 만들고 실행하는 프로그램입니다.
[^docker]: Docker는 컨테이너 이미지를 만들고 컨테이너를 실행하는 도구입니다.
[^containerd]: containerd는 Docker 안에서 컨테이너 실행을 맡던 부분을 떼어 낸 컨테이너 런타임으로, 쿠버네티스가 CRI로 직접 연결해 씁니다.
[^yaml]: YAML은 들여쓰기로 구조를 표현하는 설정 파일 형식이며, 쿠버네티스 리소스는 보통 YAML로 작성합니다.
[^manifest]: 매니페스트는 만들 리소스의 종류와 원하는 상태를 적은 파일로, 보통 YAML로 씁니다.
[^replicaset]: ReplicaSet은 같은 Pod를 지정한 개수만큼 항상 실행해 두는 리소스이며, 보통 Deployment가 만들고 관리합니다.
[^label]: 레이블은 리소스에 붙이는 `key=value` 형태의 표시이고, 셀렉터는 이 레이블로 리소스를 골라내는 조건입니다.
[^namespace]: Namespace는 한 클러스터 안의 리소스를 팀이나 환경별로 나눠 관리하는 구역입니다.
[^clusterip]: ClusterIP는 클러스터 안에서만 접근할 수 있는 주소를 주는 Service 유형이며, Service를 만들 때 유형을 정하지 않으면 이 유형이 됩니다.
[^imperative]: 명령형 명령은 YAML 파일을 쓰지 않고 `kubectl run`, `kubectl create`처럼 명령어 한 줄로 리소스를 바로 만드는 방식입니다.
[^kubectl]: kubectl은 쿠버네티스 API 서버에 요청을 보내 리소스를 만들고 조회하는 공식 CLI 도구입니다.
[^apiserver]: API 서버는 컨트롤 플레인의 중심 구성 요소로, `kubectl`과 다른 구성 요소가 보내는 모든 요청을 받아 처리합니다.
[^taint]: Taint는 노드에 붙여서 조건이 맞지 않는 Pod가 그 노드에 배치되지 못하게 하는 표시이고, Toleration은 Pod가 특정 Taint가 있는 노드에도 배치될 수 있다고 선언하는 설정입니다.
[^nodeselector]: nodeSelector는 노드 레이블을 지정해서 그 레이블이 있는 노드에만 Pod를 배치하는 설정입니다.
[^affinity]: Node Affinity는 nodeSelector보다 다양한 조건으로 Pod를 배치할 노드를 정하는 설정으로, 레이블 값 여러 개 가운데 하나와 맞는 노드를 고르거나 반드시 지킬 조건과 가능하면 지킬 조건을 나눠 정할 수 있습니다.
[^readiness]: Readiness Probe가 실패하면 쿠버네티스는 그 Pod를 Service의 트래픽 대상에서 빼고, Liveness Probe가 실패하면 컨테이너를 재시작합니다.
[^annotation]: 어노테이션은 리소스에 붙이는 `key=value` 형태의 부가 정보로, 레이블과 달리 리소스를 고르는 조건으로는 쓰지 않습니다.
[^job]: Job은 Pod를 실행해 작업이 성공할 때까지 관리하고, 작업이 끝나면 Pod를 다시 실행하지 않는 리소스입니다.
[^pvc]: PersistentVolume(PV)은 클러스터에 준비된 저장 공간이고, PersistentVolumeClaim(PVC)은 Pod에 필요한 용량과 접근 방식을 적어 PV를 요청하는 리소스입니다.
[^statefulset]: StatefulSet은 Pod마다 고정된 이름과 전용 저장 공간을 주고 Pod를 정해진 순서로 만들고 지우는 리소스로, 데이터베이스처럼 상태를 저장하는 앱에 씁니다.
[^headless]: Headless Service는 대표 IP 주소 없이 DNS로 각 Pod의 주소를 직접 알려 주는 Service로, StatefulSet의 Pod를 하나씩 지정해서 접근할 때 씁니다.
[^kubeconfig]: kubeconfig는 `kubectl`이 접속할 클러스터 주소, 사용자 인증 정보, 둘을 묶은 컨텍스트를 적어 두는 설정 파일입니다.
[^apigroup]: API 그룹은 쿠버네티스 API를 기능별로 나눈 묶음으로, 매니페스트의 `apiVersion`(예: `apps/v1`)에서 `/` 앞부분이 그룹 이름입니다.
[^role]: Role은 한 Namespace 안에서 어떤 리소스에 어떤 동작(조회, 생성, 삭제 등)을 허용할지 정한 권한 묶음이고, RoleBinding은 이 Role을 사용자나 ServiceAccount에 연결하는 리소스입니다.
[^clusterrole]: ClusterRole과 ClusterRoleBinding은 Role, RoleBinding과 같은 일을 하지만 Namespace 하나가 아니라 클러스터 전체에 적용됩니다.
[^webhook]: Validating Admission Controller는 요청을 검사해서 허용하거나 거부하고, Mutating Admission Controller는 요청 내용을 고친 뒤 통과시킵니다.
[^controller]: 컨트롤러는 리소스의 실제 상태를 계속 확인하면서 매니페스트에 적힌 상태와 같아지도록 맞추는 프로그램이고, Custom Controller는 사용자가 CRD를 처리하려고 직접 만든 컨트롤러입니다.
[^chart]: Helm에서 차트는 패키지 하나, values 파일은 차트에 넣을 설정 값을 모은 파일, 릴리스는 차트를 클러스터에 한 번 설치한 결과를 가리킵니다.
[^kustomization]: kustomization.yaml은 Kustomize가 어떤 YAML 파일을 읽고 어떤 변경을 적용할지 적어 두는 설정 파일입니다.
[^transformer]: Transformer는 레이블, 이름 접두사, 이미지 태그처럼 여러 리소스에 공통으로 적용할 변경을 Kustomize에 지시하는 설정입니다.
[^patch]: Patch는 원본 YAML에서 특정 필드만 골라 값을 바꾸는 Kustomize 설정입니다.
[^overlay]: Overlay는 공통 설정(base)은 그대로 두고 dev, prod 같은 환경별로 달라지는 부분만 따로 적어 두는 Kustomize 디렉터리 구성입니다.
[^component]: Component는 여러 Overlay가 필요할 때 골라 쓸 수 있도록 선택 기능의 설정을 묶어 둔 Kustomize 단위입니다.
 