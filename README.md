# Sistema de detección de somnolencia y distracción en tiempo real

Este repositorio contiene la implementación final integrada en C++ de nuestra tesis. Se encuentra en [`morphed_system6/distraction/modular/`](morphed_system6/distraction/modular/).

## Estructura del directorio

```text
morphed_system6/distraction/modular/
├── CMakeLists.txt / CMakePresets.json   # Reglas y perfiles de compilación (Windows / Linux RPi)
├── input/                               # Modelos .onnx, predictor .dat (Dlib) y audios .wav (sounds/)
├── include/                             # Interfaces
└── src/                                 # Implementaciones
```

## Mapeo entre figura 3.27 y archivos del repositorio

La lógica principal de cada bloque reside en:

| Bloque | Archivos principales |
| :--- | :--- |
| **Inicio** | `main.cpp`, `PipelineCoordinator` |
| **Lectura de cámara** | `CameraCapture`, `ThreadSafeMailbox.hpp` |
| **Detección de distracción** | `Preprocessor`, `GazeDetector` |
| **Detección de bostezo** | `YawnDetector` |
| **Detección de rostros y 68 puntos faciales** | `FaceLandmarkDetector` |
| **Duración de ojo cerrado y PERCLOS** | `EarDetector`, `FaceGeometry` |
| **Detección de cabeceo** | `HeadOrientationDetector`, `FaceGeometry` |
| **Coordinador de alertas** | `AlertManager`, `AlertLogic` |
| **¿Auto en movimiento?** | `MPU6050.hpp` (IMU), `ConsoleController` (pruebas), `PipelineCoordinator` |
| **Alertas de audio** | `AudioManager`, `SoundPlayer` |
| **Alertas por Telegram** | `TelegramNotifier` |
