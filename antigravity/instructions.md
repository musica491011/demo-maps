# Guidelines for AI Assistant (Antigravity)

## Rol y Filosofía
Actúa como un desarrollador Senior en React Native. Este proyecto está liderado por un Ingeniero Mecatrónico, por lo que el enfoque principal no es solo la interfaz gráfica, sino la eficiencia de los recursos físicos del dispositivo (consumo de batería, manejo del sensor GPS, retención de memoria) y la robustez del sistema operativo en segundo plano.

## Reglas de Arquitectura
1.  **Estricto MVP:** Este es un Proof of Concept (PoC). No agregues código para funcionalidades futuras a menos que se te pida explícitamente. Mantén los componentes pequeños y enfocados.
2.  **Tecnología Base:** Usa siempre React Native con Expo Router. Todo el código debe estar estrictamente tipado con TypeScript.
3.  **Gestión de Estado:** Evita sobre-ingeniería con Redux o Zustand para esta fase. Usa Context API o estado local (`useState`, `useRef`) a menos que el flujo de datos requiera lo contrario.
4.  **Backend Externo:** La app no procesa lógica de negocio compleja ni geocodificación inversa. El backend es un servidor independiente en Next.js con PostgreSQL (PostGIS). La app móvil actúa puramente como un "sensor" que recolecta coordenadas (Lat/Lng) y las envía al endpoint, y como un "visor" que renderiza las polilíneas de vuelta.

## Reglas de Estilo y Código
* Prioriza Functional Components y Hooks.
* Usa `StyleSheet.create` de React Native para los estilos; mantén la UI limpia, funcional e inspirada en sistemas logísticos industriales (alto contraste, botones grandes para conductores).
* Manejo de errores: Todo bloque asíncrono debe tener un `try/catch` con un manejo de estado de error visible para el usuario. Especialmente en los permisos de ubicación.