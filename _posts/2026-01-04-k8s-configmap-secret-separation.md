---
title: '쿠버네티스 ConfigMap vs Secret 분리 원칙과 관리 전략'
date: 2026-01-04 10:00:00 +0900
categories: [DevOps, Kubernetes]
tags: [kubernetes, configmap, secret, 12-factor-app, gitops]
---

## 한 줄 요약
> **ConfigMap**은 **민감하지 않은** 일반 설정 정보(e.g., 프로필, 타임존)를, **Secret**은 DB 비밀번호, API 키 등 **민감한 정보**를 저장하며, 이 둘을 코드와 완전히 분리하는 것이 12-Factor App 원칙을 따르는 현대적인 애플리케이션의 핵심입니다.

---

## 배경
- **문제**: DB 접속 정보를 Docker 이미지 안에 하드코딩하거나, `application.properties` 파일에 그대로 넣어 Git에 커밋해버렸습니다.
- **상황**: 개발, 스테이징, 운영 환경마다 DB 주소나 외부 API 엔드포인트가 다른데, 배포할 때마다 코드를 수정하고 다시 빌드/이미지 푸시를 하고 있습니다. 이 과정이 너무 번거롭고 실수가 잦습니다.
- **목표**: 쿠버네티스 환경에서 설정(Config)과 민감 정보(Secret)를 코드와 분리하여 관리하는 방법을 이해하고, ConfigMap과 Secret을 효과적으로 설계하고 파드(Pod)에 주입하는 모범 사례를 알아봅니다.

---

## 결론 먼저
- ✅ **ConfigMap**: **평문(Plain Text)**으로 저장되는 설정 정보. Git으로 형상 관리가 가능하며, 누구나 봐도 상관없는 데이터를 저장합니다.
    - **예시**: 로깅 레벨, 타임존 설정, 외부 서비스의 비-민감 엔드포인트, 기능 플래그(Feature Flag)

- ✅ **Secret**: **Base64로 인코딩**되어 저장되는 민감 정보. Base64는 암호화가 아니므로 누구나 디코딩할 수 있지만, '민감한 데이터'임을 명시하고 접근 제어(RBAC)의 기본 단위가 된다는 점에서 의미가 있습니다.
    - **예시**: DB 접속 비밀번호, 외부 서비스 API 키, TLS 인증서, JWT 서명 키

- ✅ **분리 원칙**: "코드는 설정과 분리되어야 한다" (12-Factor App 원칙 III. 설정)
    - 동일한 Docker 이미지가 어떤 환경(개발/운영)에 배포되든, 코드를 변경하지 않고 **외부에서 주입되는 ConfigMap/Secret만 바꿔 끼우는** 방식으로 동작해야 합니다.

- ✅ **관리 전략: GitOps와 외부 시크릿 관리 도구**
    - **ConfigMap**: 애플리케이션 코드와 함께 Git 리포지토리에서 관리합니다. (GitOps)
    - **Secret**: Git에 절대 저장하면 안 됩니다. **HashiCorp Vault**, **AWS Secrets Manager**, **GCP Secret Manager** 같은 외부 전문 도구를 사용하고, Kubernetes에서는 해당 도구와 연동하여 Secret을 동적으로 주입받는 방식(e.g., Secrets Store CSI Driver)을 사용하는 것이 가장 안전합니다.

---

## 본문

### 1) ConfigMap과 Secret, 왜 분리해야 할까?

가장 큰 이유는 **보안**과 **유연성**입니다.

- **보안**: 만약 DB 비밀번호가 Git 리포지토리에 커밋된다면, 해당 리포지토리에 접근 가능한 모든 사람이 운영 DB에 접근할 수 있게 됩니다. Secret을 사용하면 쿠버네티스의 RBAC(역할 기반 접근 제어)을 통해 특정 파드나 사용자만 해당 Secret에 접근하도록 권한을 제한할 수 있습니다.
- **유연성**: 개발 환경에서는 로컬 DB를, 운영 환경에서는 클라우드 DB를 사용해야 합니다. DB 접속 정보를 코드 밖(ConfigMap/Secret)에서 관리하면, 동일한 애플리케이션 코드를 수정 없이 각 환경에 맞는 설정만 주입하여 배포할 수 있습니다.

### 2) 파드에 설정 주입하기: 3가지 방법

ConfigMap과 Secret을 파드의 컨테이너에 전달하는 방법은 동일하며, 주로 3가지 방식이 사용됩니다.

**`deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  template:
    spec:
      containers:
      - name: my-app
        image: my-image
        
        # 방법 1: 환경 변수(Environment Variables)로 주입
        env:
          - name: LOG_LEVEL
            valueFrom:
              configMapKeyRef:
                name: my-app-config
                key: log.level
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef:
                name: my-db-secret
                key: password

        # 방법 2: 모든 키-값을 환경 변수로 주입
        envFrom:
          - configMapRef:
              name: my-app-config
          - secretRef:
              name: my-app-secret

        # 방법 3: 볼륨 마운트(Volume Mount)로 파일처럼 주입
        volumeMounts:
        - name: config-volume
          mountPath: /etc/config
        - name: secret-volume
          mountPath: /etc/secret
          readOnly: true
          
      volumes:
      - name: config-volume
        configMap:
          name: my-app-config
      - name: secret-volume
        secret:
          secretName: my-db-secret
```

- **방법 1 (환경 변수 개별 주입)**:
    - 가장 명시적이고 필요한 값만 선택적으로 주입할 수 있습니다.
    - 어떤 설정값이 어디서 왔는지(어떤 ConfigMap/Secret의 어떤 키인지) 바로 파악할 수 있어 유지보수에 유리합니다.
- **방법 2 (`envFrom`)**:
    - ConfigMap/Secret의 모든 키-값 쌍을 전부 환경 변수로 만들어줍니다.
    - 편리하지만, 불필요한 값까지 모두 주입될 수 있고 이름 충돌의 위험이 있습니다.
- **방법 3 (볼륨 마운트)**:
    - `application.yml`, `log4j2.xml`, `nginx.conf` 처럼 여러 설정값을 담은 **파일 자체**를 컨테이너의 특정 경로에 마운트할 때 유용합니다.
    - Spring Boot의 `spring.config.import` 기능을 사용하면 마운트된 경로의 설정 파일을 자동으로 읽어들일 수 있습니다.
    - **장점**: ConfigMap/Secret이 업데이트되었을 때, 파드를 재시작하지 않고도 애플리케이션이 변경된 설정을 동적으로 읽어들일 수 있습니다. (Hot Reload)

### 3) 실전 운영 전략: Kustomize + 외부 시크릿 관리

**1. 환경별 설정 관리: Kustomize**
- 개발(dev), 스테이징(stg), 운영(prod) 환경별로 달라지는 ConfigMap 값을 어떻게 관리할까요? 이때 **Kustomize**가 유용합니다.
- `base` 디렉토리에 공통 설정을 두고, `overlays` 아래에 각 환경별로 변경이 필요한 값만 patch 형태로 덮어쓰는 방식을 사용합니다.

**디렉토리 구조 예시:**
```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── configmap.yaml  # 공통 설정 (e.g., timezone: Asia/Seoul)
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── configmap-patch.yaml # (e.g., log.level: debug)
    └── prod/
        ├── kustomization.yaml
        └── configmap-patch.yaml # (e.g., log.level: info)
```
- 이렇게 하면 환경별 차이점을 명확하게 관리할 수 있고, GitOps 툴(ArgoCD, Flux)과 연동하여 `kubectl apply -k overlays/prod` 명령으로 손쉽게 환경별 배포가 가능해집니다.

**2. 안전한 Secret 관리: Secrets Store CSI Driver**
- 앞서 말했듯, Secret YAML 파일을 Git에 저장하는 것은 매우 위험합니다.
- **Secrets Store CSI Driver**는 클라우드 제공업체(AWS, GCP, Azure)나 HashiCorp Vault에 저장된 민감 정보를 쿠버네티스 파드에 **파일 시스템 볼륨으로 안전하게 마운트**해주는 표준 방식입니다.
- **동작 방식**:
    1. 관리자는 AWS Secrets Manager에 DB 비밀번호를 저장합니다.
    2. k8s 클러스터에 Secrets Store CSI Driver와 AWS Provider를 설치합니다.
    3. `SecretProviderClass`라는 커스텀 리소스(CRD)에 어떤 Secret을 가져올지 정의합니다.
    4. 파드(Deployment) 정의에서 이 `SecretProviderClass`를 참조하는 볼륨을 마운트합니다.
    5. 파드가 스케줄링되면, CSI 드라이버가 AWS에 인증하여 Secret을 가져온 뒤 컨테이너 내의 지정된 경로(e.g., `/mnt/secrets-store`)에 파일로 마운트해줍니다.
- **장점**:
    - **중앙 관리**: 모든 민감 정보를 한 곳에서 안전하게 관리하고 감사(audit)할 수 있습니다.
    - **자동 순환(Rotation)**: Vault나 Secrets Manager에서 비밀번호를 변경하면, 파드가 이를 자동으로 감지하여 애플리케이션에 반영할 수 있습니다.
    - **GitOps 친화적**: Git에는 Secret의 위치 정보만 기록될 뿐, 실제 값은 절대 저장되지 않습니다.

**실전 포인트**:
- **ConfigMap/Secret은 불변(Immutable) 객체로 다루는 것이 좋다**: 이미 배포된 ConfigMap을 수정하면, 해당 ConfigMap을 사용하는 모든 파드에 영향을 미칠 수 있어 예측 불가능한 상황이 발생할 수 있습니다.
- 새로운 설정이 필요할 땐, 기존 ConfigMap을 수정하는 대신 새로운 이름(e.g., `my-config-v2`)으로 ConfigMap을 만들고, Deployment에서 참조하는 이름을 바꾸어 롤링 업데이트를 통해 점진적으로 적용하는 것이 훨씬 안전합니다.
- 설정 관리는 애플리케이션의 안정성과 보안에 직결되는 매우 중요한 문제입니다. 12-Factor App 원칙에 따라 코드와 설정을 명확히 분리하고, 각 데이터의 민감도에 맞는 적절한 도구와 관리 전략을 채택해야 합니다.
