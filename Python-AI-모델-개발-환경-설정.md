# Python AI 모델 개발 환경 설정

이 가이드는 Python 기반 AI 모델 서비스 개발을 위한 로컬 환경 설정 방법을 설명합니다.

## 1. 필수 도구 설치

### 1.1. Python 3.9 (또는 프로젝트 명시 버전)

* **설명**: 우리 AI 모델 서비스는 특정 Python 버전에 최적화되어 있습니다.
* **설치 방법**:
    1.  **`pyenv` (권장)** 또는 `conda`와 같은 Python 버전 관리 도구를 사용하여 Python 3.9 버전을 설치합니다.
        ```bash
        # pyenv 설치 (macOS 예시)
        brew install pyenv
        pyenv install 3.9.18 # 프로젝트에 맞는 3.9.x 버전
        pyenv global 3.9.18 # 기본 Python 버전 설정 (선택 사항)
        ```
    2.  또는 [Python 공식 웹사이트](https://www.python.org/downloads/)에서 직접 설치합니다.
* **설치 확인**:
    ```bash
    python --version
    ```

### 1.2. 가상 환경 (Virtual Environment) 설정

* **설명**: 프로젝트별 의존성 충돌을 피하기 위해 가상 환경 사용은 필수입니다.
* **설정 방법**:
    1.  AI 모델 프로젝트 루트 디렉토리로 이동합니다 (`cd ai_model`).
    2.  가상 환경을 생성합니다.
        ```bash
        python -m venv .venv
        ```
    3.  가상 환경을 활성화합니다.
        * Windows: `.\.venv\Scripts\activate`
        * macOS/Linux: `source ./.venv/bin/activate`
    * **Tip**: 활성화되면 터미널 프롬프트 앞에 `(.venv)`가 표시됩니다.

### 1.3. IDE (통합 개발 환경)

* **설명**: Python 개발에 최적화된 IDE를 선택합니다.
* **권장 IDE**:
    * **PyCharm Professional**: Python 개발에 가장 강력하고 편리한 기능을 제공합니다. [다운로드 링크](https://www.jetbrains.com/pycharm/download/)
    * **Visual Studio Code (VS Code)**: Python Extension을 설치하면 강력한 개발 환경을 구축할 수 있습니다. [다운로드 링크](https://code.visualstudio.com/download)

---

## 2. 프로젝트 클론 및 의존성 설치

1.  **프로젝트 클론**:
    ```bash
    git clone [우리 GitHub 저장소 URL]
    cd [저장소_이름]
    cd ai_model # Python AI 모델 프로젝트 디렉토리로 이동
    ```
2.  **가상 환경 활성화**:
    * 위의 `1.2` 섹션을 참조하여 가상 환경을 활성화합니다.
3.  **의존성 설치**:
    * `ai_model` 디렉토리 내에 있는 `requirements.txt` 파일에 정의된 모든 라이브러리를 설치합니다.
    ```bash
    pip install -r requirements.txt
    ```

---

## 3. AI 모델 서비스 실행

1.  **FastAPI 애플리케이션 실행**:
    * 가상 환경이 활성화된 상태에서 다음 명령어를 실행합니다.
    ```bash
    uvicorn main:app --reload --port 8000 # main.py 파일에 app 객체가 정의되어 있다고 가정
    ```
    * 서비스가 `http://localhost:8000`에서 실행되며, API 문서는 `http://localhost:8000/docs`에서 확인 가능합니다.

---

## 4. 로컬 테스트

* **테스트 실행 (pytest)**:
    ```bash
    pytest # pytest가 설치되어 있어야 합니다 (requirements.txt에 포함)
    ```