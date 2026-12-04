# Errores comunes y soluciones / 자주 겪는 에러 해결법

### Error: `ImportError: libGL.so.1: cannot open shared object file`
- **Cuándo pasa / 발생 상황:** Al usar `ultralytics` (YOLO) o `cv2` (OpenCV) en GitHub Codespaces o servidores Linux sin interfaz gráfica.
- **Solución / 해결 방법:** Instalar las librerías del sistema faltantes / 누락된 리눅스 그래픽 라이브러리 설치:
  ```bash
  sudo apt-get update && sudo apt-get install -y libgl1 libglib2.0-0
  ```
