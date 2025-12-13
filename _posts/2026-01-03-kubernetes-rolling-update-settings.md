---
title: '쿠버네티스 롤링 업데이트 시 장애 줄이는 설정 4가지'
date: 2026-01-03 10:00:00 +0900
categories: [DevOps, Kubernetes]
tags: [kubernetes, rolling-update, zero-downtime, readiness-probe, lifecycle-hook]
---

## 한 줄 요약
> 쿠버네티스에서 안정적인 무중단 롤링 업데이트를 위해서는 **Readiness Probe** 설정 외에도, 애플리케이션의 우아한 종료(Graceful Shutdown)를 보장하는 **Lifecycle Hook**과 **terminationGracePeriodSeconds**, 그리고 업데이트 전략을 제어하는 **maxSurge/maxUnavailable** 설정을 반드시 함께 사용해야 합니다.

---

## 배경
- **문제**: 무중단 배포를 위해 롤링 업데이트 전략을 사용하는데, 배포 시점에 `502 Bad Gateway`나 `Connection Refused` 같은 에러가 간헐적으로 발생합니다.
- **분석**:
    1.  새로운 파드가 트래픽을 받을 준비가 되기 전에 트래픽이 전달되었습니다. (`Readiness Probe` 부재)
    2.  기존 파드가 처리 중이던 요청을 완료하지 못하고 갑자기 종료되었습니다. (우아한 종료 실패)
- **목표**: 쿠버네티스의 롤링 업데이트 과정에서 발생할 수 있는 요청 유실 및 에러를 최소화하고, 안정적인 무중단 배포 환경을 구축하기 위한 핵심 설정들을 알아봅니다.

---

## 결론 먼저
- ✅ **1. Readiness Probe**: **"나 이제 일할 준비 됐어!"**
    - 새로운 파드가 트래픽을 받을 준비가 완료될 때까지 트래픽 유입을 막아줍니다. (이전 글 참고)

- ✅ **2. Lifecycle Hook (`preStop`)**: **"나 이제 퇴근 준비할게!"**
    - 파드가 종료(`TERM` 시그널 수신)되기 직전에 실행되는 훅(hook)입니다.
    - `sleep` 명령어를 통해 몇 초간의 대기 시간을 주면, 로드밸런서(Service)가 해당 파드를 엔드포인트 목록에서 완전히 제거하고 새로운 요청이 들어오지 않도록 보장하는 시간을 벌 수 있습니다.

- ✅ **3. `terminationGracePeriodSeconds`**: **"처리하던 요청은 마저 하고 퇴근할게."**
    - 파드에 `TERM` 시그널을 보낸 후, 프로세스가 완전히 종료될 때까지 기다려주는 유예 시간입니다.
    - `preStop` 훅의 실행 시간과, 현재 처리 중인 요청을 완료하는 데 필요한 시간을 합친 것보다 길게 설정해야 합니다.

- ✅ **4. `maxSurge` & `maxUnavailable`**: **"몇 명씩 교대할까?"**
    - 롤링 업데이트 중 파드의 개수를 어떻게 조절할지 결정하는 전략입니다.
    - `maxSurge`: 업데이트 중 최대로 초과할 수 있는 파드의 수.
    - `maxUnavailable`: 업데이트 중 최대로 사용 불가능할 수 있는 파드의 수.

---

## 본문

안정적인 롤링 업데이트는 **새로운 파드를 안전하게 투입**하고, **기존 파드를 안전하게 제거**하는 두 가지 과정으로 이루어집니다.

### 1. 새로운 파드의 안전한 투입: `Readiness Probe`

(자세한 내용은 이전 "Liveness vs Readiness Probe" 글을 참고)
`Readiness Probe`가 없으면, k8s는 컨테이너가 시작되자마자(Running 상태가 되자마자) 해당 파드로 트래픽을 보내기 시작합니다. 하지만 대부분의 애플리케이션은 DB 커넥션 풀 초기화 등으로 인해 실제 요청을 처리하기까지 약간의 시간이 더 필요합니다.

`Readiness Probe`는 이 초기화 시간이 끝났음을 k8s에게 알려주는 신호이며, 이 신호를 받아야만 k8s는 해당 파드를 서비스에 연결하고 트래픽을 보내기 시작합니다.

### 2. 기존 파드의 안전한 제거: `Lifecycle Hook` + `terminationGracePeriodSeconds`

이 부분이 요청 유실 방지의 핵심입니다. 파드가 종료되는 과정을 자세히 살펴보겠습니다.

1.  롤링 업데이트로 인해 기존 파드(v1)가 종료 대상으로 결정됩니다.
2.  k8s API 서버가 해당 파드에 `TERM`(SIGTERM) 시그널을 보냅니다.
3.  **동시에**, `kube-proxy`는 이 파드를 서비스의 엔드포인트 목록에서 제거하도록 다른 컴포넌트(로드밸런서 등)에 전파합니다.
4.  애플리케이션은 `TERM` 시그널을 받고 종료 절차(Graceful Shutdown)를 시작합니다.

**문제점**: 3번 과정(엔드포인트 제거 전파)이 완료되기까지 약간의 시간이 걸릴 수 있습니다. 만약 이 짧은 시간 동안 새로운 요청이 아직 살아있는 v1 파드로 전달되고, 그 직후 v1 파드의 애플리케이션이 종료되어 버리면 해당 요청은 유실됩니다.

이 문제를 해결하는 것이 바로 `preStop` 훅과 `terminationGracePeriodSeconds`입니다.

**Deployment.yaml 설정 예시:**
```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1 # (4) 최대 1개 파드 초과 허용 (전체 4개까지)
      maxUnavailable: 1 # (4) 최대 1개 파드만 사용 불가 허용 (최소 2개는 유지)
  template:
    spec:
      terminationGracePeriodSeconds: 30 # (3) 최대 30초까지 종료 유예
      containers:
      - name: my-app
        # ...
        lifecycle:
          preStop: # (2) 종료 시그널 받기 직전에 실행
            exec:
              command: ["/bin/sh", "-c", "sleep 10"] # 10초 대기
```

**개선된 종료 흐름:**
1.  기존 파드(v1)가 종료 대상으로 결정됩니다.
2.  k8s는 v1 파드에 `TERM` 시그널을 보내기 **전에**, `preStop` 훅을 먼저 실행합니다.
3.  `preStop`의 `sleep 10` 명령으로 인해 v1 파드는 **10초 동안 아무것도 안하고 대기**합니다.
4.  이 10초 동안, k8s의 다른 컴포넌트들은 v1 파드가 서비스 엔드포인트 목록에서 완전히 제거되었음을 전파받습니다. 이제 **더 이상 새로운 요청이 v1 파드로 들어오지 않습니다.**
5.  10초가 지난 후, k8s는 애플리케이션에 `TERM` 시그널을 보냅니다.
6.  애플리케이션은 `TERM` 시그널을 받고, 이미 들어와 있던 기존 요청들을 마저 처리하기 시작합니다.
7.  `terminationGracePeriodSeconds`(30초)가 지날 때까지 애플리케이션이 종료되지 않으면, k8s는 강제로 `KILL`(SIGKILL) 시그널을 보내 컨테이너를 종료시킵니다.

**결론**: `preStop`의 `sleep` 시간은 엔드포인트 제거에 충분한 시간을 벌어주고, `terminationGracePeriodSeconds`는 기존 요청 처리에 충분한 시간을 벌어줍니다. 이 두 가지 설정으로 요청 유실을 방지할 수 있습니다.

> **Spring Boot와 Graceful Shutdown**
> `application.yml`에 `server.shutdown: graceful` 설정을 추가하면, `TERM` 시그널 수신 시 정해진 시간(`spring.lifecycle.timeout-per-shutdown-phase`) 동안 새로운 요청을 받지 않고 기존 요청을 마저 처리한 후 안전하게 종료됩니다. 이 시간은 `terminationGracePeriodSeconds`보다 짧게 설정해야 합니다.

### 3. 업데이트 속도와 가용성 제어: `maxSurge` & `maxUnavailable`

이 설정들은 롤링 업데이트 중 전체 파드 수를 어떻게 유지할지를 결정하여, 리소스 사용량과 서비스 가용성 사이의 균형을 맞춥니다.

- **`maxUnavailable`**: 업데이트 중 사용할 수 없는 상태가 되는 것을 허용하는 파드의 최대 개수(또는 비율).
    - `replicas: 10`, `maxUnavailable: 2` 라면, 업데이트 중에도 최소 8개의 파드는 항상 떠 있도록 보장합니다.
    - `0`으로 설정하면, 새로운 파드가 완전히 준비될 때까지 기존 파드를 절대 죽이지 않으므로 가장 안전하지만 배포 속도는 느려집니다.
- **`maxSurge`**: 업데이트 중 `replicas` 개수를 초과하여 생성될 수 있는 파드의 최대 개수(또는 비율).
    - `replicas: 10`, `maxSurge: 2` 라면, 업데이트 중 최대 12개의 파드가 동시에 존재할 수 있습니다.
    - 리소스를 추가로 사용하여 배포 속도를 높이는 효과가 있습니다.

**추천 설정 (가용성 우선):**
- `maxSurge: 1` (또는 `25%`)
- `maxUnavailable: 0`
- 이 설정은 새로운 파드가 하나 떠서 준비가 완료된(`Ready`) 후에야 기존 파드를 하나씩 종료하므로, 배포 중 전체 파드의 개수가 줄어들지 않아 가용성을 최대로 유지할 수 있습니다. 단, 일시적으로 더 많은 리소스(CPU, Memory)를 필요로 합니다.

**실전 포인트**:
- 이 네 가지 설정(`Readiness Probe`, `preStop`, `terminationGracePeriodSeconds`, `maxSurge`/`maxUnavailable`)은 서로 유기적으로 동작합니다.
- 각 설정값들은 애플리케이션의 특성(시작 시간, 요청 처리 시간), 인프라 환경, 비즈니스 요구사항(가용성 vs 비용)에 맞춰 신중하게 튜닝해야 합니다.
- 위 설정들을 잘 조합하면, 사용자가 인지하지 못하는 사이 안전하고 점진적인 배포를 수행하는 진정한 의미의 무중단 롤링 업데이트를 실현할 수 있습니다.
