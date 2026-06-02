# Project Instructions: MVP Rastreo Vehicular Logístico

## Objetivo del Proyecto (Fase 1 - Prueba de Concepto)
Crear una aplicación móvil transaccional que permita a un conductor registrar su ubicación y enviarla a un servidor central. El objetivo crítico de esta fase es evaluar la viabilidad de la recolección de puntos GPS y visualizar la ruta en un mapa, preparando el terreno para futuras pruebas de estrés de batería.

## Limitaciones Actuales (Contexto para la IA)
* **Entorno actual:** Estamos desarrollando usando `Expo Go` (SDK 54).
* **Restricción de Hardware:** En esta fase *no* estamos implementando el rastreo en segundo plano puro (Background Fetch con la pantalla apagada), ya que Expo Go lo bloquea. Nos enfocamos en la interfaz, permisos en primer plano y renderizado visual.
* **Mapa:** Renderizado gratuito usando `react-native-maps`.

## Hitos de Desarrollo (Checklist)

### Hito 1: Estructura y UI Básica
- [ ] Configurar Expo Router con una pantalla principal (`index.tsx`).
- [ ] Crear interfaz industrial mínima: Un botón de "Iniciar Turno" (verde) y "Terminar Turno" (rojo).
- [ ] Mostrar un indicador visual del estado de la conexión y precisión del GPS.

### Hito 2: Integración del Mapa
- [ ] Instalar e integrar `react-native-maps`.
- [ ] Renderizar el mapa a pantalla completa, centrado inicialmente en la ubicación actual del dispositivo.
- [ ] Simular un renderizado de ruta: Usar el componente `<Polyline>` para conectar un arreglo de coordenadas (mock data temporal) simulando el comportamiento de sistemas como PAJgps.

### Hito 3: Lógica de Ubicación (Primer Plano)
- [ ] Integrar `expo-location`.
- [ ] Crear un Hook personalizado (`useTracking`) que solicite permisos de ubicación al usuario al presionar "Iniciar Turno".
- [ ] Capturar las coordenadas de forma continua mientras el turno esté activo (usando `watchPositionAsync`) y guardarlas en un array de estado local para dibujar la ruta en tiempo real.

### Hito 4: Conexión con el Backend Next.js
- [ ] Crear un servicio HTTP que tome el array de coordenadas almacenado localmente y lo envíe mediante un POST request estructurado al endpoint del servidor al finalizar el turno.