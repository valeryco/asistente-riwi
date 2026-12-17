# Asistente RIWI · Maqueta navegable y flujo de interacción

Evidencia de la **Semana 1 de IA del Trayecto 2** (*Taller de experiencia de usuario para una aplicación con IA*).  
Prototipo interactivo en **HTML, CSS y JavaScript** sin dependencias externas que simula un asistente de preguntas frecuentes para aspirantes y estudiantes de RIWI.

https://valeryco.github.io/asistente-riwi/

---

## 1. Qué incluye la maqueta (`index.html`)

- **Conversación de ejemplo visible:** al abrir el prototipo sin historial previo (o desde el botón *"Ver conversación de ejemplo"*), se muestra un flujo completo con:
  1. Pregunta del usuario (*¿La formación en RIWI tiene algún costo o beca?*).
  2. Respuesta del asistente con **fuente oficial enlazada** (`riwi.io`).
  3. Pregunta fuera de alcance (*¿Cuándo abre exactamente la próxima convocatoria en enero de 2027?*).
  4. **Error honesto**, donde el asistente admite no tener información confirmada sin inventar datos.
- **Aviso de límites legible:** ubicado justo debajo de la cabecera, con detalle desplegable sobre qué temas sí cubre el asistente, cuáles no cubre y dónde confirmar datos oficiales.
- **Salida clara para hablar con una persona:** botón persistente **«Hablar con un coach»** con contexto de cuándo escalar a un humano (casos personales, inscripciones, permisos o fechas).
- **Accesibilidad y tema:** soporte para modo claro/oscuro, navegación por teclado (`Enter` para enviar, `Shift + Enter` para salto de línea, `Esc` para cerrar historial en móvil) y atributos `aria-*`.

---

## 2. Flujo de interacción y los 4 estados

| Estado | Cómo ocurre en la maqueta | Qué ve la persona |
| :--- | :--- | :--- |
| **1. Vacío** | Al pulsar **Nuevo chat** o cuando no hay historial guardado. | Mensaje de bienvenida del asistente y botones con preguntas sugeridas para evitar la pantalla en blanco. |
| **2. Cargando** | Justo después de enviar una pregunta (simulación de latencia de `700–1300 ms`). | Se deshabilita el botón **Enviar** y aparece una burbuja con tres puntos animados (`aria-live="polite"`). |
| **3. Respuesta con fuente** | Cuando la pregunta coincide con una categoría de la base de conocimiento (`RiwiFAQ`). | Burbuja del asistente con respuesta clara y enlace directo a la fuente oficial (`https://riwi.io`). |
| **4. Error honesto** | Cuando la consulta no coincide con ninguna categoría conocida (o ocurre una excepción). | Burbuja diferenciada visualmente (estilo de error) donde el asistente reconoce que no tiene información suficiente y redirige a los canales oficiales o al coach. |

---

## 3. Cómo probarlo rápido

1. Abre `index.html` en cualquier navegador (no requiere servidor ni instalación).
2. Revisa la conversación de ejemplo cargada al inicio.
3. Pulsa **Nuevo chat** para comprobar el **estado vacío**.
4. Haz clic en una sugerencia (por ejemplo, *"¿Qué es RIWI?"*) para ver los estados **cargando** y **respuesta con fuente**.
5. Escribe una pregunta fuera de alcance (por ejemplo, *"¿Cuál es el menú del almuerzo hoy?"*) para comprobar el **error honesto**.
6. Haz clic en **«Hablar con un coach»** para ver la salida hacia atención humana.

---

## 4. Correcciones después de probar la maqueta con otro equipo

| Observación del otro equipo | Cambio aplicado |
| :--- | :--- |
| Al abrir el prototipo sin historial no se veía de inmediato una respuesta con fuente ni un error honesto. | Se cargó por defecto una **conversación de ejemplo** y se añadió el botón *"Ver conversación de ejemplo"* en la barra lateral. |
| El aviso superior advertía sobre errores de la IA, pero no explicaba el alcance real del asistente. | Se amplió el **aviso de límites** con un desplegable legible que indica qué sí cubre, qué no cubre y dónde verificar datos. |
| La salida para hablar con una persona pasaba desapercibida en pantallas grandes. | Se añadió texto de contexto junto al botón **Hablar con un coach** y se amplió la descripción de cuándo escalar a un humano. |
| En el diseño inicial la interfaz podía confundirse con un documento si se incluía la explicación de estados y pruebas dentro del chat. | Se mantuvo `index.html` limpio (enfocado en la experiencia de usuario) y se trasladó la documentación de estados y cambios a este `README.md`. |

---

## 5. Estructura de entrega

```text
/
├── index.html   # Maqueta navegable completa (HTML, CSS y JS)
└── README.md    # Flujo de interacción, estados y correcciones tras prueba
```