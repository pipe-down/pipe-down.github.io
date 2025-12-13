---
title: 'GitHub Actions 멀티모듈 빌드 시간 절반으로 줄이기'
date: 2026-01-05 10:00:00 +0900
categories: [DevOps, CI/CD]
tags: [github-actions, cicd, gradle, multimodule, cache]
---

## 한 줄 요약
> GitHub Actions에서 멀티모듈 프로젝트 빌드 시, **Gradle/Maven 캐싱**으로 의존성 다운로드 시간을 줄이고, **변경된 모듈만 빌드/테스트**하도록 워크플로우를 구성하면 전체 빌드 시간을 획기적으로 단축시킬 수 있습니다.

---

## 배경
- **문제**: 모듈이 수십 개인 거대한 멀티모듈 프로젝트에서, 아주 작은 공통 모듈 코드 한 줄만 수정해도 GitHub Actions CI/CD 파이프라인이 전체 모듈을 처음부터 다시 빌드하고 테스트하느라 20분 이상 소요됩니다.
- **상황**: 개발자들이 PR을 올릴 때마다 이 긴 빌드 시간을 기다려야 하니 개발 생산성이 떨어지고, GitHub Actions 비용도 부담됩니다.
- **목표**:
    1.  **캐싱**: 반복적인 의존성 다운로드를 제거합니다.
    2.  **변경 감지**: Push 또는 PR에서 변경된 파일 목록을 기반으로, 영향을 받는 모듈만 선별하여 빌드/테스트합니다.
    3.  **워크플로우 최적화**: 위 두 가지 전략을 GitHub Actions 워크플로우에 적용하여 CI 실행 시간을 최소화합니다.

---

## 결론 먼저
- ✅ **1단계: Gradle/Maven 캐시 적용 (`actions/cache`)**
    - 빌드 시 다운로드한 외부 라이브러리 의존성(`~/.gradle/caches`, `~/.m2/repository`)과 Gradle Wrapper를 캐싱합니다.
    - 이후 워크플로우 실행 시, 캐시에서 파일을 복원하므로 인터넷에서 다시 다운로드할 필요가 없어 시간이 크게 단축됩니다.

- ✅ **2단계: 변경된 파일 목록 추출 (`dorny/paths-filter`)**
    - 특정 경로(모듈)의 파일이 변경되었는지 감지하여, 그 결과를 output으로 출력해주는 액션을 활용합니다.
    - 예를 들어 `module-api` 폴더에 변경이 있을 때만 `outputs.api.changes`를 `true`로 설정해줍니다.

- ✅ **3단계: 변경된 모듈만 선택적 빌드 (`if` 조건문)**
    - 2단계에서 얻은 output을 `jobs` 또는 `steps`의 `if` 조건문에 사용하여, 변경사항이 있는 모듈에 대한 빌드/테스트 작업만 실행되도록 합니다.
    - `if: steps.filter.outputs.api.changes == 'true'`

- ✅ **결과**: 공통 모듈이 아닌 특정 애플리케이션 모듈 하나만 수정했을 경우, 전체 빌드(20분)가 아닌 해당 모듈 빌드(2~3분)만 실행되어 CI 시간을 80~90%까지 절감할 수 있습니다.

---

## 본문

**프로젝트 구조 예시 (Gradle 멀티모듈):**
```
.
├── build.gradle
├── settings.gradle
├── module-common/
├── module-api/
└── module-batch/
```
- `settings.gradle`에 `include 'module-common', 'module-api', 'module-batch'` 가 포함되어 있음.

### 1) 1단계: Gradle 캐시 적용하기

GitHub Actions의 공식 캐시 액션인 `actions/cache`를 사용합니다. Gradle의 경우, 캐시 대상은 주로 `~/.gradle/caches`와 `~/.gradle/wrapper` 디렉토리입니다.

**.github/workflows/ci.yml**
```yaml
name: Java CI with Gradle

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3

    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'

    # --- 캐시 설정 시작 ---
    - name: Cache Gradle packages
      uses: actions/cache@v3
      with:
        path: |
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
        restore-keys: |
          ${{ runner.os }}-gradle-
    # --- 캐시 설정 끝 ---

    - name: Grant execute permission for gradlew
      run: chmod +x gradlew
      
    - name: Build with Gradle
      run: ./gradlew build
```
- **`path`**: 캐싱할 디렉토리 경로를 지정합니다.
- **`key`**: 캐시를 식별하는 고유 키입니다. `hashFiles` 함수를 사용하여 `build.gradle`이나 `gradle-wrapper.properties` 파일 내용이 바뀌면(e.g., 라이브러리 버전 변경) 새로운 캐시를 생성하도록 합니다.
- **`restore-keys`**: `key`가 정확히 일치하지 않을 때, 부분적으로 일치하는 이전 캐시(e.g., 다른 브랜치의 캐시)라도 복원하여 다운로드 시간을 줄이려는 시도를 합니다.

### 2) 2 & 3단계: 변경된 모듈만 빌드하기

**`dorny/paths-filter`** 액션은 `on: pull_request`의 `paths` 키워드보다 훨씬 유연하고 강력한 필터링 기능을 제공합니다.

**수정된 ci.yml:**
```yaml
name: Java CI with Gradle (Optimized)

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  # --- 변경 감지 Job 추가 ---
  changes:
    runs-on: ubuntu-latest
    outputs:
      common: ${{ steps.filter.outputs.common }}
      api: ${{ steps.filter.outputs.api }}
      batch: ${{ steps.filter.outputs.batch }}
    steps:
    - uses: actions/checkout@v3
    - uses: dorny/paths-filter@v2
      id: filter
      with:
        filters: |
          common:
            - 'module-common/**'
          api:
            - 'module-api/**'
          batch:
            - 'module-batch/**'

  # --- 빌드 Job 수정 ---
  build-and-test:
    needs: changes # 'changes' Job이 끝난 후에 실행
    runs-on: ubuntu-latest
    
    # (핵심) 변경이 있을 때만 Job 실행
    if: ${{ needs.changes.outputs.common == 'true' || needs.changes.outputs.api == 'true' || needs.changes.outputs.batch == 'true' }}
    
    steps:
    - uses: actions/checkout@v3
    - name: Set up JDK 17
      # ... (이전과 동일)
    - name: Cache Gradle packages
      # ... (이전과 동일)
    - name: Grant execute permission for gradlew
      run: chmod +x gradlew

    # --- 각 모듈별 빌드/테스트 Step ---
    - name: Build and Test Common Module
      if: ${{ needs.changes.outputs.common == 'true' }}
      run: ./gradlew :module-common:build

    - name: Build and Test API Module
      # 공통 모듈이 변경되어도 API 모듈은 다시 빌드해야 함
      if: ${{ needs.changes.outputs.common == 'true' || needs.changes.outputs.api == 'true' }}
      run: ./gradlew :module-api:build --no-daemon

    - name: Build and Test Batch Module
      if: ${{ needs.changes.outputs.common == 'true' || needs.changes.outputs.batch == 'true' }}
      run: ./gradlew :module-batch:build --no-daemon

    # (옵션) 전체 빌드 Step - main 브랜치 Push 시에만 실행
    - name: Build All Modules for Main Branch
      if: ${{ github.event_name == 'push' }}
      run: ./gradlew build --no-daemon
```
**워크플로우 분석:**
1.  **`changes` Job**:
    - `dorny/paths-filter` 액션을 사용하여 어떤 모듈의 파일이 변경되었는지 감지합니다.
    - 감지 결과를 `outputs`으로 설정하여 다음 Job(`build-and-test`)에서 사용할 수 있도록 합니다.
2.  **`build-and-test` Job**:
    - `needs: changes`: `changes` Job이 성공적으로 끝나야 시작됩니다.
    - `if: ${{ ... }}`: `changes` Job의 output을 확인하여, 세 모듈 중 하나라도 변경사항이 있을 때만 이 Job 전체를 실행합니다. (아무 변경 없는 커밋은 CI를 건너뜀)
3.  **모듈별 빌드 Step**:
    - 각 `run` 스텝에 `if` 조건을 달아줍니다.
    - **`module-api` 빌드 조건**: `api` 모듈 자신이 변경되었거나, `api` 모듈이 의존하는 `common` 모듈이 변경되었을 때 실행되어야 합니다.
    - **`./gradlew :모듈명:build`**: 전체 빌드가 아닌 특정 모듈만 빌드하는 Gradle 명령어입니다. `--no-daemon` 옵션은 CI 환경에서 예기치 않은 문제를 방지하기 위해 추가하는 것이 좋습니다.
4.  **`main` 브랜치 전체 빌드 (선택적)**:
    - PR에서는 변경된 부분만 테스트하여 빠른 피드백을 주고, `main` 브랜치에 머지될 때는 안정성을 위해 전체 빌드 및 통합 테스트를 한 번 더 수행하는 전략입니다. `github.event_name == 'push'` 조건으로 이를 구분할 수 있습니다.

**실전 포인트**:
- **의존성 그래프 관리**: 위 예제는 `api`와 `batch`가 `common`을 의존하는 단순한 구조입니다. 모듈 간 의존성이 더 복잡하다면, `if` 조건도 그에 맞게 더 정교하게 관리되어야 합니다.
- **테스트와 빌드 분리**: `build` 대신 `test`나 `check` 같은 Gradle 태스크를 사용하여 테스트만 실행하거나, 빌드와 테스트 Job을 분리하여 병렬로 실행하면 시간을 더 단축할 수 있습니다.
- **Docker 이미지 빌드**: 특정 모듈이 변경되었을 때만 해당 모듈의 Docker 이미지를 빌드하고 푸시하는 로직도 동일한 방식으로 구성할 수 있습니다. `docker/build-push-action` 스텝에 `if` 조건을 추가하면 됩니다.

이러한 최적화 전략을 통해 CI/CD 파이프라인의 효율을 극대화하고, 개발자들이 더 빠르고 즐겁게 개발에만 집중할 수 있는 환경을 만들 수 있습니다.
