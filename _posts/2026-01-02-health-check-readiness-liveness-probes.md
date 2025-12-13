---
title: '쿠버네티스 헬스 체크: Liveness vs Readiness Probe 운영 기준'
date: 2026-01-02 10:00:00 +0900
categories: [DevOps, Kubernetes]
tags: [kubernetes, health-check, liveness, readiness, spring-boot-actuator]
---

## 한 줄 요약
> **Liveness Probe**는 파드가 **"죽었는지 살았는지"**를 판단하여 응답 없으면 **재시작**시키고, **Readiness Probe**는 파드가 **"요청을 받을 준비가 되었는지"**를 판단하여 준비 안됐으면 서비스에서 **제외**시켜 무중단 배포를 가능하게 합니다.

---

## 배경
- **문제**: 쿠버네티스(k8s)에 애플리케이션을 배포했는데, 분명히 파드(Pod)는 `Running` 상태인데도 간헐적으로 `502 Bad Gateway` 에러가 발생합니다. 배포 중에는 에러가 더 심해집니다.
- **분석**: 애플리케이션이 실행(`Running`)되는 것과, 실제 트래픽을 처리할 수 있는 상태가 되는 것 사이에는 시간 차이가 있습니다. DB 커넥션 풀 초기화, 캐시 예열(warm-up) 등이 끝나야 요청을 받을 수 있는데, k8s는 파드가 `Running`이 되자마자 트래픽을 보내기 시작한 것입니다.
- **목표**: Liveness Probe와 Readiness Probe의 역할을 명확히 구분하고, Spring Boot Actuator와 연동하여 안정적인 무중단 배포 및 자동 복구(self-healing) 시스템을 구축하는 운영 기준을 세웁니다.

---

## 결론 먼저
- ✅ **Liveness Probe (생존 탐사)**
    - **목적**: "파드가 응답 불가능한 상태(좀비)에 빠졌는가?"
    - **동작**: Probe 실패 시, k8s는 해당 파드를 **비정상으로 간주하고 재시작**시킵니다.
    - **언제 사용**: 교착 상태(Deadlock), 무한 루프 등으로 인해 애플리케이션이 더 이상 요청을 처리할 수 없는 상태를 감지하고 싶을 때.
    - **주의**: **외부 의존성(DB, 다른 API 등)을 체크하면 안 됩니다!** 외부 시스템의 일시적인 장애로 인해 멀쩡한 파드가 계속 재시작되는 '연쇄 장애'가 발생할 수 있습니다.

- ✅ **Readiness Probe (준비 탐사)**
    - **목적**: "파드가 지금 트래픽을 처리할 준비가 되었는가?"
    - **동작**: Probe 실패 시, k8s는 해당 파드를 서비스(Service)의 엔드포인트 목록에서 **일시적으로 제외**합니다. 트래픽을 보내지 않다가, 나중에 Probe가 성공하면 다시 투입합니다. 파드를 재시작하지는 않습니다.
    - **언제 사용**:
        1.  애플리케이션 시작 시 초기화 작업이 필요할 때.
        2.  많은 자원을 소모하는 특정 작업을 처리하는 동안 잠시 트래픽을 받지 않고 싶을 때.
        3.  **무중단 롤링 업데이트**의 핵심.

- ✅ **Spring Boot Actuator 연동**:
    - `spring-boot-starter-actuator` 의존성을 추가하면 `/actuator/health/liveness`, `/actuator/health/readiness` 엔드포인트가 자동으로 생성됩니다.
    - k8s의 각 Probe 설정에서 이 엔드포인트들을 지정하기만 하면 됩니다.

---

## 본문

쿠버네티스는 파드의 상태를 주기적으로 확인하기 위해 세 가지 메커니즘을 제공합니다: `httpGet`, `tcpSocket`, `exec`. 이 중 `httpGet` 방식이 가장 널리 쓰입니다.

### 1) Liveness Probe: "얘 살아있니? 응답 없으면 재시작!"

Liveness Probe는 컨테이너가 살아있는지를 확인합니다. 만약 애플리케이션이 예상치 못한 문제로 멈춰버렸다면, 아무리 트래픽을 보내도 응답할 수 없습니다. 이때 Liveness Probe가 실패하면, `kubelet`이 해당 컨테이너를 죽이고 재시작하여 자동 복구를 시도합니다.

**Deployment.yaml 설정 예시:**
```yaml
spec:
  containers:
  - name: my-app
    image: my-image
    ports:
    - containerPort: 8080
    livenessProbe:
      httpGet:
        path: /actuator/health/liveness # (1) Actuator의 liveness 엔드포인트
        port: 8080
      initialDelaySeconds: 15 # (2) 파드 시작 후 15초 뒤부터 검사 시작
      periodSeconds: 20       # (3) 20초마다 검사
      failureThreshold: 3     # (4) 3번 연속 실패 시 재시작
```
- **`initialDelaySeconds`**: 애플리케이션이 구동될 시간을 줍니다. 너무 짧으면 앱이 뜨기도 전에 실패로 간주될 수 있습니다.
- **`failureThreshold`**: 일시적인 네트워크 문제 등으로 실패할 수 있으므로, 여러 번 연속으로 실패했을 때만 재시작하도록 설정하는 것이 안전합니다.

**🔥 가장 중요한 원칙: Liveness Probe는 외부 의존성을 가지면 안 된다!**
만약 Liveness Probe가 DB 연결 상태까지 체크한다고 가정해 봅시다. 이때 DB가 잠시 점검에 들어가면, DB에 의존하는 모든 파드의 Liveness Probe가 실패하게 됩니다. 그 결과, 멀쩡히 동작할 수 있는 **모든 애플리케이션 파드들이 동시에 재시작**되는 대규모 장애로 이어집니다. Liveness Probe는 오직 해당 애플리케이션 자체의 상태(e.g., 메모리 부족, 데드락)만 확인해야 합니다.

### 2) Readiness Probe: "너 일할 준비 됐니? 안됐으면 트래픽 안 보낼게."

Readiness Probe는 컨테이너가 트래픽을 받을 준비가 되었는지를 확인합니다. 파드가 시작되었더라도 무거운 초기화 작업(e.g., 대용량 캐시 로딩)이 진행 중이라면, 이 시간 동안 들어오는 요청은 에러를 반환할 것입니다. Readiness Probe는 이 초기화 작업이 끝날 때까지 해당 파드로 트래픽이 전달되는 것을 막아줍니다.

**Deployment.yaml 설정 예시:**
```yaml
spec:
  containers:
  - name: my-app
    # ... livenessProbe와 동일한 구조 ...
    readinessProbe:
      httpGet:
        path: /actuator/health/readiness # (1) Actuator의 readiness 엔드포인트
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 10
```

**무중단 배포(Rolling Update) 시나리오:**
1.  새로운 버전의 파드(v2)가 생성됩니다.
2.  k8s는 v2 파드의 Readiness Probe를 주기적으로 확인합니다.
3.  v2 파드가 초기화를 마치고 Readiness Probe에 성공 응답(`200 OK`)을 보냅니다.
4.  k8s는 이제 v2 파드가 준비되었다고 판단하고, 서비스의 엔드포인트 목록에 v2 파드를 추가하여 **트래픽을 보내기 시작합니다.**
5.  동시에 기존 버전 파드(v1)에게 `TERM` 시그널을 보내고, 서비스 목록에서 v1 파드를 제거합니다.
6.  이 과정 덕분에 사용자는 서비스 중단 없이 새로운 버전으로 자연스럽게 전환됩니다.

**Readiness Probe와 외부 의존성**:
Liveness Probe와 달리, Readiness Probe는 **외부 의존성을 체크해도 좋습니다.** 예를 들어, 우리 서비스가 DB에 강하게 의존한다면, DB 연결이 끊겼을 때 Readiness Probe를 실패시켜 해당 파드를 서비스에서 일시적으로 제외하고, 다른 건강한 파드들만 트래픽을 받도록 하는 것이 더 안정적인 전략일 수 있습니다.

### 3) Spring Boot Actuator와 연동하기

**1. `build.gradle` 의존성 추가:**
```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
}
```

**2. `application.yml` 설정:**
```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,prometheus" # health 엔드포인트 노출
  endpoint:
    health:
      probes:
        enabled: true # liveness, readiness probe 활성화
      show-details: always
      group:
        readiness: # readiness 그룹 설정
          include: "readinessState,db,redis" # DB, Redis 상태를 readiness에 포함
        liveness:  # liveness 그룹 설정
          include: "livenessState"
```
- 위 설정은 Spring Boot 2.3 이상부터 가능합니다.
- `/actuator/health`: 모든 Health Indicator의 종합 상태 (`UP` or `DOWN`)
- `/actuator/health/liveness`: `livenessState`와 `liveness` 그룹에 포함된 컴포넌트의 상태만 보여줍니다. 기본적으로 앱 자체의 상태만 포함됩니다.
- `/actuator/health/readiness`: `readinessState`와 `readiness` 그룹에 포함된 컴포넌트의 상태를 종합하여 보여줍니다. DB나 Redis 연결에 문제가 생기면 `DOWN`을 반환하게 됩니다.

**실전 포인트**:
- **Startup Probe**: k8s 1.18부터 추가된 프로브. 애플리케이션 시작 시간이 매우 긴 경우(e.g., 수 분) 유용합니다. Startup Probe가 성공할 때까지 Liveness/Readiness Probe는 시작되지 않아, 느린 시작으로 인해 파드가 재시작되는 것을 방지합니다.
- **Probe 타임아웃과 주기 설정**: `timeoutSeconds`, `periodSeconds`, `failureThreshold` 등의 값을 적절히 조절하는 것이 중요합니다. 너무 타이트하게 설정하면 일시적인 문제에도 파드가 재시작되거나 서비스에서 제외될 수 있습니다. 일반적으로 `periodSeconds * failureThreshold`가 애플리케이션의 응답 시간보다 충분히 길게 설정하는 것이 좋습니다.
- Liveness와 Readiness Probe를 명확히 구분하고 올바르게 사용하는 것은 쿠버네티스 환경에서 **안정적이고 탄력적인(resilient) 시스템**을 구축하는 첫걸음입니다.
