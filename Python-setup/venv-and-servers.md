#  Guía de `venv` y Servidores / 가상환경(`venv`) 및 서버 실행 가이드

### 1. Crear y activar entorno virtual / 가상환경 생성 및 활성화

**Windows (PowerShell):**
```powershell
# Crear entorno / 가상환경 생성
python -m venv venv

# Activar / 활성화
.\venv\Scripts\activate
```
> **Nota / 참고:** Si PowerShell bloquea el comando (`ExecutionPolicy`), ejecuta esto una vez / 실행 권한 오류가 나면 한 번만 입력:
> `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

---

### 2. Instalar librerías / 패키지 설치
```bash
pip install -r requirements.txt
```
*(Si `pip` no responde / `pip` 인식이 안 될 때: `python -m pip install -r requirements.txt`)*

---

### 3. Levantar Backend y Frontend / 백엔드 및 프론트엔드 실행
Abrir **2 terminales** con `(venv)` activo / `(venv)`가 활성화된 **터미널 2개**에서 각각 실행:

* **Terminal 1 — FastAPI (Backend):**
  ```bash
  uvicorn backend.main:app --reload
  ```
* **Terminal 2 — Streamlit (Frontend):**
  ```bash
  streamlit run frontend/app.py
  ```
