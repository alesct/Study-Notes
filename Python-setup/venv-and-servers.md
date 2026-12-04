# Guía de Python y `venv` / 파이썬 및 가상환경(`venv`) 가이드

---

### 1. Método Visual en VS Code (Si falla la terminal) / VS Code 단축키로 가상환경 만들기
Si `.\venv\Scripts\activate` da error o no funciona, usa la paleta de comandos de VS Code:  
터미널에서 가상환경 활성화가 안 될 때는 VS Code의 명령 팔레트를 사용하면 훨씬 간편합니다:

1. Presiona **`Ctrl + Shift + P`** (en Mac: `Cmd + Shift + P`).
2. Escribe y selecciona: **`Python: Create Environment...`**
3. Elige **`Venv`**.
4. Selecciona la versión de Python instalada (ej. `Python 3.11` o `3.12`).
5. Si tienes un archivo `requirements.txt`, márcalo en la casilla para que VS Code instale todo automáticamente.
6. **Verificar:** Abre una nueva terminal (`Ctrl + Shift + ñ` o `Ctrl + ` `) y verás `(venv)` en verde al inicio de la línea.

---

### 2. Seleccionar el Intérprete Correcto / 파이썬 인터프리터(Interpreter) 선택하기
> **¡Muy importante! / 매우 중요!**  
> A veces instalas librerías con `pip install`, pero VS Code sigue marcando errores con líneas amarillas porque está usando el Python global en vez de tu `venv`.  
> 패키지를 설치했는데도 코드에 노란 밑줄(경고)이 뜬다면 VS Code가 가상환경이 아닌 기본 파이썬을 바라보고 있기 때문입니다.

* **Solución / 해결 방법:**
  1. Presiona **`Ctrl + Shift + P`**.
  2. Escribe y selecciona: **`Python: Select Interpreter`**.
  3. Elige el que dice **`Recommended`** o cuya ruta termine en `\venv\Scripts\python.exe`.

---

### 3. Método por Terminal (Clásico) / 터미널 명령어로 직접 실행하기

**Windows (PowerShell):**
```powershell
# Crear entorno / 가상환경 생성
python -m venv venv

# Activar / 활성화
.\venv\Scripts\activate
```
*(Si PowerShell bloquea el script / 실행 권한 오류가 날 때: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`)*

**Linux / Mac / Codespaces:**
```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 4. Guardar y compartir tus librerías (`requirements.txt`) / 패키지 목록 저장 및 설치
Para no olvidar qué librerías instalaste o para que tu proyecto funcione en otra PC/Codespaces:  
설치한 라이브러리 목록을 파일로 저장해 두면 다른 컴퓨터나 Codespaces에서도 똑같이 환경을 세팅할 수 있습니다:

* **Guardar tus librerías actuales en el archivo / 현재 설치된 패키지 목록 저장하기:**
  ```bash
  pip freeze > requirements.txt
  ```
* **Instalar todo desde el archivo / 저장된 목록 한 번에 설치하기:**
  ```bash
  pip install -r requirements.txt
  ```
* **Desactivar el entorno cuando termines / 가상환경 종료하기:**
  ```bash
  deactivate
  ```

  ---

### 5. No subir `venv` a GitHub (`.gitignore`) / 가상환경 폴더 깃허브 업로드 방지
> **¡Regla de oro! / 필수 규칙!**  
> Nunca subas la carpeta `venv/` a GitHub (pesa demasiado y tiene miles de archivos innecesarios). Para eso sirve `requirements.txt`.  
> `venv/` 폴더는 용량이 크고 불필요한 파일이 많으므로 절대 깃허브에 올리지 마세요. 대신 `requirements.txt`만 올립니다.

Crea un archivo llamado **`.gitignore`** en la raíz de tu proyecto y escribe adentro:
```text
venv/
.venv/
__pycache__/
.env
```
---

### 6. Usar Jupyter Notebooks (`.ipynb`) con tu `venv` / 주피터 노트북 커널 연결
Si usas archivos `.ipynb` en VS Code para análisis de datos o gráficos, necesitas instalar `ipykernel` dentro de tu entorno para poder ejecutar las celdas:  
데이터 분석 실습을 위해 `.ipynb` 파일을 실행하려면 가상환경에 `ipykernel`을 설치해야 합니다:

```bash
pip install ipykernel
```
Luego, arriba a la derecha del notebook haz clic en **Select Kernel** → **Python Environments** → elige tu **`venv`**.

---

### 7. Trucos rápidos de emergencia / 비상용 빠른 팁
* **Ver qué tienes instalado / 설치된 패키지 목록 확인:**
  ```bash
  pip list
  ```
* **¿Qué versión de Python elegir? / 어떤 파이썬 버전을 선택할까?**

Python 3.11: Recomendado para proyectos con IA, OpenCV, PyTorch o Audio/Voice Cloning (máxima compatibilidad) / AI·비전·음성 모델 프로젝트에 가장 안전함.

Python 3.12: Recomendado para Web y Datos (FastAPI, Streamlit, Pandas, ML clásico) / 웹 개발 및 일반 데이터 분석에 적합.

Evitar versiones recién salidas (3.13+): Pueden dar errores de instalación con librerías de ciencia de datos / 최신 버전은 데이터·AI 라이브러리 호환성 오류가 날 수 있음.

* **Reiniciar un `venv` dañado / 가상환경이 꼬였을 때 초기화:**  
  No intentes arreglarlo; simplemente borra la carpeta `venv` y créala de nuevo con `Ctrl + Shift + P` → `Python: Create Environment...`.
* **Detener un servidor bloqueado en la terminal / 실행 중인 서버 강제 종료:**  
  Presiona **`Ctrl + C`** en la terminal (a veces hay que presionarlo dos veces).
