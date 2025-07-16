# Spring Boot 백엔드 개발 환경 설정

이 가이드는 Spring Boot 백엔드 개발을 위한 환경 설정 방법을 설명합니다.

## 1. 필수 도구 설치

* **Java Development Kit (JDK) 17**:
    * [Adoptium Temurin](https://adoptium.net/temurin/releases/) 또는 [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)에서 JDK 17을 다운로드하여 설치합니다.
    * 환경 변수 `JAVA_HOME`을 JDK 설치 경로로 설정하고, `PATH`에 `%JAVA_HOME%\bin`을 추가합니다.
    * 설치 확인: `java -version`

* **Gradle 8.x**:
    * [Gradle 공식 웹사이트](https://gradle.org/install/)에서 Gradle을 다운로드하여 설치합니다.
    * 환경 변수 `GRADLE_HOME`을 Gradle 설치 경로로 설정하고, `PATH`에 `%GRADLE_HOME%\bin`을 추가합니다.
    * 설치 확인: `gradle -v`
    * **참고**: 프로젝트에 포함된 `gradlew` (Gradle Wrapper)를 사용하면 Gradle 설치 없이도 빌드할 수 있습니다.

* **IDE (통합 개발 환경)**:
    * **IntelliJ IDEA Ultimate**: Spring Boot 개발에 가장 권장됩니다. [다운로드 링크](https://www.jetbrains.com/idea/download/)
    * Visual Studio Code (VS Code): Java Extension Pack 설치 후 사용 가능.

## 2. 프로젝트 클론 및 실행

1.  **프로젝트 클론**:
    ```bash
    git clone [GitHub 저장소 URL]
    cd [프로젝트 루트 디렉토리]
    cd backend
    ```

2.  **의존성 다운로드 및 빌드**:
    ```bash
    ./gradlew clean build
    ```
    * `./gradlew`는 Gradle Wrapper 스크립트입니다. 처음 실행 시 필요한 Gradle 버전을 자동으로 다운로드합니다.

3.  **애플리케이션 실행**:
    ```bash
    java -jar build/libs/[your-app-name]-0.0.1-SNAPSHOT.jar
    ```
    또는 IDE에서 `main` 메서드를 실행합니다.

## 3. 데이터베이스 설정

* **PostgreSQL 설치**:
    * [PostgreSQL 공식 웹사이트](https://www.postgresql.org/download/)에서 PostgreSQL을 다운로드하여 설치합니다.
* **데이터베이스 생성**:
    * `psql` 또는 `pgAdmin`을 사용하여 `your_database_name` 데이터베이스를 생성합니다.
* **application.yml 설정**:
    * `backend/src/main/resources/application.yml` 또는 `application-dev.yml` 파일을 열어 데이터베이스 연결 정보를 설정합니다.
    ```yaml
    spring:
      datasource:
        url: jdbc:postgresql://localhost:5432/your_database_name
        username: your_username
        password: your_password
      jpa:
        hibernate:
          ddl-auto: update # 개발 환경에서만 사용, 운영에서는 none 또는 validate
        show-sql: true
    ```

## 4. 로컬 테스트

* **테스트 실행**:
    ```bash
    ./gradlew test
    ```