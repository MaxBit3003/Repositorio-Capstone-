## Bitácora — Semana del 30 de noviembre al 3 de diciembre de 2026

### Resumen del avance
Durante esta semana se concretó la fabricación física, integración electromecánica, calibración, validación con usuarios y presentación final del prototipo **HydroTech Maipo** en la **Feria Capstone Intermedio 2026** (jueves 3 de diciembre) en la Universidad Mayor[cite: 26, 34, 35, 36].

---

### 1. Retiro y ajuste mecánico de piezas 3D (Lunes 30 de noviembre)
* **Retiro de componentes**: Se retiraron las piezas impresas en 3D desde el campus **El Claustro**, verificando que la carcasa principal es completamente impermeable al agua[cite: 31, 38, 39].
* **Ajuste y pulido de tolerancias**:
  * Al detectar interferencias iniciales de encaje, se pulieron manualmente las roscas para lograr el acople fluido entre los **tornillos macho M20** de los esquineros y las **estacas hembra M20**[cite: 38, 39].
  * Se pulió el orificio central del **embudo invertido / deflector** para permitir el paso libre del vástago (**varilla M8**) y unirlo directamente al plato porta-recipiente donde se apoya la botella colectora, evitando fricciones o cargas parásitas sobre la tapa[cite: 30, 31].
* **Configuración de apoyo según escenario**: Se definieron las **estacas en cruz** para anclaje en terreno (tierra) y se acoplaron los **platos niveladores planos** (junto con nivel de burbuja) para asegurar estabilidad y horizontalidad sobre mesa durante las pruebas de validación y la feria[cite: 30, 36, 37, 39].

![Ajuste de tornillo M20 y piezas 3D](./assets/Tuerca+Estaca.jpg)
![Prototipo ensamblado con nivelación y visor](./assets/Prototipo_con_ventana.jpeg.jpg)

---

### 2. Integración electrónica, calibración y ensamblaje del prototipo
* **Montaje estructural de la celda de carga (5 kg + HX711)**:
  * Se instaló la celda de carga sobre una base elevada dentro de la carcasa para trabajar en voladizo como **"brazo" de medición** del agua acumulada en el recipiente superior[cite: 30, 34].
  * Se realizó la **calibración de masa** (tara y factor de escala) para compensar y anular el peso muerto de la plataforma y la botella vacía, alcanzando un **error de pesaje de ~2 %** en pruebas con volúmenes conocidos (50–200 mL)[cite: 31].
* **Circuito de semáforo local y procesamiento**:
  * Se cablearon los **LEDs verde, amarillo y rojo** con sus respectivas resistencias limitadoras conectadas en los ánodos[cite: 30, 31, 34, 35].
  * Se integró el microcontrolador **ESP32** como unidad central ("cerebro") encargada de leer el conversor **HX711**, procesar los datos de masa e intensidad, controlar el encendido de los LEDs según los umbrales de alerta y transmitir la telemetría en tiempo real hacia el computador y la plataforma web (`hydrotech-monitoreo.netlify.app`)[cite: 30, 31, 32, 34, 35].

![Cableado interno, celda de carga elevada, resistencias y ESP32](./assets/IMG-20261203-WA0024.jpg)
![Prototipo conectado con semáforo LED activo y monitoreo](./assets/IMG-20261203-WA0021.jpg)

---

### 3. Validación con usuarios y pruebas funcionales
* **Prueba de usabilidad e interpretación**: El mismo lunes 30 de noviembre se validó el prototipo funcional junto a **4 participantes de entre 17 y 51 años**, evaluando la comprensión visual del semáforo de estados, el montaje físico y la lectura de datos en la interfaz web en vivo[cite: 31, 32].
* **Verificación de respuesta**: Se comprobó el cambio de estado correcto del semáforo y la estabilidad mecánica del deflector sin interferir en el pesaje[cite: 31, 32].

![Estructura 3D y colector durante pruebas](./assets/IMG-20261201-WA0022.jpg)

---

### 4. Material gráfico, difusión y Feria Capstone (3 de diciembre)
* **Entregables de comunicación**: Durante la semana se diseñó y finalizó el **Póster oficial en formato A0** (*HydroTech Maipo*) y la **presentación (PPT) del Pitch**, incorporando diagramas de arquitectura, mapa de peligro de flujos de SERNAGEOMIN (Estero San Alfonso, San José de Maipo) y evidencias reales de laboratorio[cite: 26, 27, 29, 30, 31, 33].
* **Presentación en stand**: El jueves 3 de diciembre se presentó el prototipo operativo en la Feria Capstone Intermedio, acompañado de códigos QR para acceso directo a la plataforma web de monitoreo en vivo y al formulario de evaluación y retroalimentación de jurados y asistentes[cite: 26, 36].

![Stand de HydroTech Maipo en la Feria Capstone Intermedio 2026](./assets/IMG_20261203_142519.jpg)
