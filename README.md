# Random Draw Blue-Green Deploy

Flask 기반의 간단한 제비뽑기 웹 애플리케이션에 **Nginx reverse proxy**, **Jenkins 기반 CI/CD**, **Blue-Green 배포 전략**을 적용해 본 배포 자동화 실습 프로젝트입니다.  
이 저장소의 핵심은 서비스 기능 자체보다, **무중단에 가까운 배포 흐름을 직접 구성하고 운영 관점에서 정리한 경험**을 보여주는 데 있습니다.

---

## 1. 프로젝트 소개

이 프로젝트는 사용자가 이름을 등록하고 제비를 뽑는 간단한 Flask 웹 애플리케이션입니다.  
기능 자체는 단순하지만, 아래와 같은 배포 및 운영 구성을 함께 다룹니다.

- Flask 애플리케이션을 컨테이너로 실행
- Nginx를 reverse proxy로 두고 트래픽 라우팅 제어
- Blue/Green 두 개의 앱 컨테이너를 번갈아 배포
- Jenkins가 원격 서버에서 배포 스크립트를 실행하도록 구성
- 배포 성공/실패를 외부 협업 도구로 알림 전송

즉, 이 프로젝트는 단순 웹앱 구현보다 **"어떻게 배포하고 운영할 것인가"** 에 초점을 둔 예제입니다.

---

## 2. 왜 이 프로젝트를 만들었는가

토이 프로젝트를 여러 개 만드는 것보다, 작은 서비스라도 **배포 자동화 경험을 구조적으로 보여주는 프로젝트**가 필요하다고 판단했습니다.

이 프로젝트를 만든 목적은 다음과 같습니다.

1. Flask 애플리케이션을 직접 컨테이너화하고 운영 가능한 형태로 구성하기
2. Nginx reverse proxy를 통해 서비스 엔드포인트를 고정하고, 실제 앱 인스턴스는 교체 가능하게 만들기
3. Jenkins + Webhook 기반으로 수동 개입을 줄인 배포 흐름 만들기
4. Blue-Green 배포 방식으로 신규 버전 검증 후 트래픽 전환하는 흐름을 경험하기
5. 개발뿐 아니라 배포와 운영까지 함께 고려한 프로젝트 구조를 정리하기

---

## 3. 주요 기능

### 애플리케이션 기능
- 참여자 이름 등록
- 중복 이름 등록 방지
- 완전순열 방식 제비뽑기 수행
- 개인 결과 조회
- 전체 결과 조회
- 초기화 기능
- `/health` 엔드포인트 제공

### 배포/운영 기능
- Blue/Green 앱 컨테이너 번갈아 기동
- 신규 컨테이너 헬스체크 수행
- Nginx `proxy_pass` 대상 변경을 통한 트래픽 전환
- 기존 컨테이너 종료를 통한 배포 마무리
- Jenkins 파이프라인에서 원격 서버 배포 자동화
- Mattermost Webhook 알림 연동

---

## 4. 배포 구조 설명

이 프로젝트는 아래 구조를 기준으로 동작합니다.

- `draw_blue`: 현재 또는 다음 배포 대상이 될 Flask 앱 컨테이너
- `draw_green`: 현재 또는 다음 배포 대상이 될 Flask 앱 컨테이너
- `web_server`: 외부 요청을 받는 Nginx 컨테이너
- `deploy.sh`: 현재 활성 색상을 판단하고 반대 색상으로 신규 배포를 수행하는 스크립트
- `Jenkinsfile`: 원격 서버에 접속해 최신 코드를 가져오고 `deploy.sh`를 실행하는 파이프라인 정의

외부 사용자는 항상 Nginx로 접속하고, Nginx는 내부 Docker 네트워크에서 `draw_blue` 또는 `draw_green` 중 하나로 요청을 전달합니다.  
덕분에 사용자 입장에서는 접속 주소가 고정되고, 내부에서는 서비스 컨테이너를 교체할 수 있습니다.

---

## 5. Blue-Green 배포 흐름

1. GitHub에 코드가 푸시됨
2. Webhook이 Jenkins Job을 트리거함
3. Jenkins가 배포 서버에 SSH 접속
4. 서버에서 최신 코드를 `git pull`
5. `deploy.sh`가 현재 활성 컨테이너를 확인
6. 반대 색상(Blue 또는 Green) 컨테이너를 새로 실행
7. 신규 컨테이너 헬스체크 수행
8. Nginx `proxy_pass` 대상을 신규 컨테이너로 변경
9. Nginx를 재시작하여 트래픽 전환
10. 이전 버전 컨테이너 종료
11. Jenkins가 배포 결과를 Mattermost로 알림

이 흐름의 핵심은 **사용자 진입점은 유지하고, 내부 서비스 컨테이너만 교체한다**는 점입니다.

---

## 6. 사용 기술

### Application
- Python 3.9
- Flask
- HTML / CSS / JavaScript

### Infrastructure / Deployment
- Docker
- Docker Compose
- Nginx
- Jenkins
- GitHub Webhook
- SSH Agent
- Mattermost Webhook

### Deployment Strategy
- Blue-Green Deployment
- Reverse Proxy 기반 트래픽 전환
- Health Check 기반 배포 검증

---

## 7. 디렉토리 구조

```text
random-draw-bluegreen-deploy/
├── Jenkinsfile                # Jenkins 배포 파이프라인
├── deploy.sh                  # Blue-Green 배포 스크립트
├── blue.yml                   # Blue 앱 컨테이너 구성
├── green.yml                  # Green 앱 컨테이너 구성
├── nginx.yml                  # Nginx 컨테이너 구성
├── nginx.conf/
│   ├── nginx.conf             # Nginx 메인 설정
│   └── conf.d/
│       ├── default.conf       # 현재 reverse proxy 대상 설정
│       └── default.conf.old   # 이전 설정 백업 성격 파일
├── draw/
│   ├── app.py                 # Flask 애플리케이션
│   ├── requirements.txt       # Python 의존성
│   ├── static/
│   │   └── css/
│   │       └── style.css
│   └── templates/
│       ├── index.html
│       ├── result_all.html
│       └── result_user.html
└── docker-compose.yml.old     # 이전 compose 실험 파일
```

---

## 8. 실행 방법

### 8-1. 로컬에서 애플리케이션만 빠르게 실행

```bash
cd draw
pip install -r requirements.txt
python app.py
```

기본 실행 주소:

- `http://localhost:5179`

### 8-2. Docker 기반으로 실행

초기 구동은 현재 reverse proxy 대상과 맞는 앱 컨테이너를 먼저 띄운 뒤, Nginx를 실행하는 방식이 안전합니다.

```bash
docker network create draw_network
docker compose -f green.yml up -d --build
docker compose -f nginx.yml up -d
```

이후 배포 테스트는 아래처럼 진행할 수 있습니다.

```bash
sh deploy.sh
```

---

## 9. 배포 과정 요약

### Jenkins 파이프라인
- 배포 대상 서버 정보와 프로젝트 경로를 환경 변수로 관리
- SSH Agent Credential을 이용해 원격 서버 접속
- 원격 서버에서 `git pull origin main`
- `deploy.sh` 실행
- 결과에 따라 Mattermost 알림 전송

### 배포 스크립트
- 현재 활성 컨테이너(`draw_blue` / `draw_green`) 식별
- 반대 색상 컨테이너 실행
- 헬스체크 통과 여부 확인
- `default.conf` 내 `proxy_pass` 대상 변경
- Nginx 재시작
- 이전 컨테이너 종료

---

## 10. 이 프로젝트의 핵심 포인트

이 프로젝트는 Flask 기능 자체보다 아래와 같은 배포 및 운영 요소를 중심으로 볼 수 있습니다.

- **Nginx reverse proxy 구성 경험**
- **컨테이너 기반 서비스 분리 경험**
- **Jenkins를 통한 원격 배포 자동화 경험**
- **Webhook 기반 CI/CD 트리거 경험**
- **Blue-Green 배포 전략 직접 구현 경험**
- **헬스체크 후 트래픽 전환 흐름 설계 경험**
- **배포 성공/실패 알림 연동**

즉, 이 저장소는 단순한 제비뽑기 기능 구현을 넘어서, **작은 Flask 서비스를 대상으로 배포 자동화와 운영 흐름을 구성한 예제**로 볼 수 있습니다.

---

## 11. 개선 포인트

현재 구조는 배포 전략 학습용으로 의미가 있지만, 더 안정적이고 운영 친화적인 형태로 발전시키려면 아래 보완이 필요합니다.

### 1) 애플리케이션 상태 관리
- 현재 참여자 목록과 결과가 메모리에 저장되어 컨테이너 재시작 시 데이터가 사라집니다.
- DB 또는 Redis를 도입하면 무중단 배포와 데이터 지속성을 함께 설명할 수 있습니다.

### 2) 이미지 빌드 최적화
- 현재는 컨테이너 실행 시 `pip install`을 수행합니다.
- Dockerfile 기반 이미지 빌드 후 버전 태깅, 레지스트리 푸시 구조로 개선하면 배포 파이프라인 완성도가 높아집니다.

### 3) 환경 분리
- 개발/운영 환경 설정 분리가 부족합니다.
- `.env`, `compose.override.yml`, Jenkins 환경 변수, Secret 관리 체계를 추가하면 운영 관점이 더 분명해집니다.

### 4) 헬스체크 정교화
- 단순 HTTP 200 확인을 넘어서 대상 컨테이너별 포트와 응답 내용을 검증하도록 개선할 수 있습니다.

### 5) 롤백 전략 고도화
- 현재는 신규 배포 실패 시 중단은 가능하지만, 명시적인 롤백 로직은 약합니다.
- 실패 시 이전 Nginx 설정 복구, 이전 컨테이너 유지, 배포 이력 기록 등을 추가하면 더 좋습니다.

### 6) Jenkins 품질 게이트 추가
- 테스트, 린트, 이미지 빌드 검증, 보안 스캔 단계를 넣으면 단순 배포를 넘어 CI/CD 파이프라인으로 발전시킬 수 있습니다.

---

## 12. 한 줄 정리

이 프로젝트는 Flask 웹앱 자체보다,  
**Nginx reverse proxy + Jenkins + Docker + Blue-Green 배포 흐름을 직접 구성한 DevOps 실습 프로젝트**로 정리할 수 있습니다.
