# SIM-TJ · Sistema de Semáforos Inteligentes para Tijuana

SIM-TJ es una herramienta que simula y compara el funcionamiento de semáforos de tiempo fijo contra semáforos controlados por inteligencia artificial en corredores de Tijuana, empezando por el Blvd. Agua Caliente. Tiene dos partes: un centro de control web para los técnicos de movilidad del municipio y una app móvil para conductores y pasajeros del transporte público.

Proyecto de la materia Tecnologías Emergentes para el Desarrollo de Soluciones, Ingeniería en Software y Tecnologías Emergentes, UABC.

## Problemática

Buena parte del tráfico en Tijuana se debe a que los semáforos funcionan con tiempos fijos que no cambian aunque cambie la cantidad de autos. A esto se suma un transporte público en el que no se puede confiar, porque los camiones quedan atrapados en el mismo tráfico y nadie sabe cuánto van a tardar. Las autoridades tampoco tienen datos confiables para decidir dónde conviene invertir en semáforos inteligentes.

## Objetivo

Desarrollar un simulador que permita probar el control adaptativo de semáforos con IA antes de invertir en él. El simulador debe mostrar con métricas claras cuánto bajan los tiempos de espera, las filas y las emisiones, y cuánto se beneficia el transporte público cuando se le da prioridad de paso.

## Funcionalidades principales

Indispensables (prioridad alta):

1. Generación y carga de datos de tráfico: simula el flujo por carril y cruce, y permite cargar datos reales o históricos.
2. Simulación de ajuste dinámico de tiempos: cambia la duración de cada luz según el volumen, la velocidad y la congestión prevista, y la compara contra tiempos fijos.
3. Detección y predicción de patrones con machine learning: identifica horas pico y rutas saturadas, y predice la congestión.
4. Simulación de coordinación entre cruces: modela "olas verdes" entre cruces cercanos.
5. Panel de resultados y apoyo a decisiones: muestra tiempo de espera, longitud de filas y flujo, y compara escenarios.

Importantes (prioridad media):

6. Prioridad a emergencias y transporte público (SITT).
7. Análisis de seguridad peatonal y ciclista.
8. Análisis de infracciones y emisiones.

Complementarias (prioridad baja):

9. Simulación de fallas y respaldo energético (apagones, LED, UPS).

## Stack tecnológico

- Simulación de tráfico: SUMO (Simulation of Urban MObility) controlado desde Python con TraCI.
- Modelo de IA y análisis de datos: Python 3.11, pandas y scikit-learn.
- Backend y API: FastAPI con PostgreSQL para guardar escenarios y resultados.
- Centro de control web: React con TypeScript y Vite, con Leaflet para el mapa.
- App ciudadana: React Native con Expo.
- Diseño: Figma. Gestión del proyecto: GitHub Projects.

## Arquitectura del sistema

El sistema está dividido en cuatro capas:

1. Capa de simulación (`src/simulacion`): SUMO corre la red vial del corredor y TraCI lee y cambia el estado de cada semáforo en cada paso de simulación.
2. Capa de inteligencia (`src/modelo_ml`): recibe las mediciones (filas, velocidad, ocupación), predice la congestión y decide cuánto tiempo de verde dar a cada fase. También detecta los camiones SITT para darles prioridad.
3. Capa de servicios (`src/backend`): la API en FastAPI expone los endpoints para iniciar, pausar y configurar simulaciones, consultar métricas en tiempo real y guardar escenarios en PostgreSQL. Las métricas en vivo se envían por WebSocket.
4. Capa de presentación: el centro de control web (`src/web`) para los técnicos y la app móvil (`src/movil`) para los ciudadanos. Ambas consumen la misma API.

El flujo principal es: el técnico ajusta la configuración en el panel web, la API valida los valores y pide confirmación, el simulador aplica el cambio, el modelo recalcula los tiempos y las métricas actualizadas regresan al panel y a la app.

## Estructura del repositorio

```
docs/            Documentación, reportes de los talleres y material de diseño
  diseno/        Guía de nomenclatura y enlaces al prototipo
  reportes/      Reportes de cada taller
src/
  simulacion/    Red vial de SUMO, escenarios y scripts de TraCI
  modelo_ml/     Entrenamiento y predicción del modelo de IA
  backend/       API en FastAPI
  web/           Centro de control (React)
  movil/         App ciudadana (React Native)
recursos/        Imágenes y datos de tráfico
pruebas/         Pruebas de la simulación, el backend y la web
```

## Integrantes

- Luis Mauricio Morales Alcudia, GitHub: [@LuisMorales43](https://github.com/LuisMorales43)
- Annet Perez Anguiano, GitHub: [@annet-perez](https://github.com/annet-perez)
- Selene Jireh Rojas Sanchez, GitHub: [@SeleneRojasSanchez](https://github.com/SeleneRojasSanchez) 
- Luis Angel Torres Mexia, GitHub: [@Slothfulbean49](https://github.com/Slothfulbean49)

Docente: Adrian Eduardo Adame Arroyo.

## Prototipo de alta fidelidad

[Prototipo en Figma: SIM-TJ Prototipo Alta Fidelidad](https://www.figma.com/design/lxIjdvmMxzBzuneFluVk05)

Para recorrerlo, abre el archivo en modo Presentar y elige el flujo "Centro de control" o "App ciudadana".
