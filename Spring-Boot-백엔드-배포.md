# Spring Boot 백엔드 배포 가이드

본 문서는 Spring Boot 백엔드 서비스의 배포 절차를 설명합니다.

## 1. 배포 환경 개요

* **프로덕션 환경**: AWS EC2 인스턴스 (또는 Kubernetes 클러스터)
* **CI/CD 도구**: GitHub Actions
* **컨테이너 이미지**: Docker Hub (또는 AWS ECR)

## 2. GitHub Actions 기반 자동 배포 (권장)

`main` 브랜치에 코드가 병합되면 `backend-cd.yml` 워크플로우가 자동으로 실행되어 다음 단계를 수행합니다.

1.  **JAR 파일 빌드**: Spring Boot 애플리케이션의 실행 가능한 JAR 파일을 생성합니다.
2.  **Docker 이미지 빌드**: 생성된 JAR 파일을 포함하는 Docker 이미지를 빌드합니다.
    * Dockerfile 위치: `backend/Dockerfile`
3.  **Docker Hub 푸시**: 빌드된 Docker 이미지를 Docker Hub (또는 ECR)에 `your_docker_username/your_spring_boot_app:latest` 태그로 푸시합니다.
    * 필요한 Secret: `DOCKER_USERNAME`, `DOCKER_PASSWORD` (GitHub Secrets에 등록)
4.  **EC2 (또는 Kubernetes) 배포**:
    * EC2 인스턴스에 SSH로 접속하여 최신 Docker 이미지를 풀(Pull)하고 기존 컨테이너를 중지 후 새 컨테이너로 교체합니다.
    * **배포 스크립트 (예시)**: `deploy_backend.sh` (EC2 서버에 위치)
        ```bash
        #!/bin/bash
        docker pull your_docker_username/your_spring_boot_app:latest
        docker stop spring-boot-app || true
        docker rm spring-boot-app || true
        docker run -d --name spring-boot-app -p 8080:8080 your_docker_username/your_spring_boot_app:latest
        ```
    * GitHub Actions에서는 `appleboy/ssh-action` 등을 사용하여 이 스크립트를 원격 실행합니다.
        * 필요한 Secret: `EC2_HOST`, `EC2_USERNAME`, `EC2_SSH_KEY`

## 3. 수동 배포 (비상 시)

자동 배포 시스템에 문제가 발생하거나 특별한 상황에서만 수동 배포를 진행합니다.

1.  **로컬 빌드**: `backend` 디렉토리에서 `./gradlew bootJar` 실행.
2.  **Docker 이미지 빌드 및 푸시**:
    ```bash
    docker build -t your_docker_username/your_spring_boot_app:manual-$(date +%Y%m%d%H%M) .
    docker push your_docker_username/your_spring_boot_app:manual-$(date +%Y%m%d%H%M)
    ```
3.  **SSH 접속 및 배포 스크립트 실행**:
    * 대상 EC2 서버에 SSH로 접속하여 자동 배포 스크립트와 유사한 명령어를 수동으로 실행합니다.

---

## 4. 롤백 (Rollback) 절차

배포 후 심각한 문제가 발생할 경우, 이전 버전으로 롤백합니다.

1.  **이전 Docker 이미지 태그 확인**: Docker Hub 또는 ECR에서 이전 버전의 이미지 태그를 확인합니다.
2.  **이전 이미지로 재배포**:
    * 수동 배포와 유사하게 SSH로 서버에 접속하여 이전 버전의 Docker 이미지로 컨테이너를 다시 실행합니다.
    ```bash
    docker stop spring-boot-app
    docker rm spring-boot-app
    docker run -d --name spring-boot-app -p 8080:8080 your_docker_username/your_spring_boot_app:[이전_버전_태그]
    ```