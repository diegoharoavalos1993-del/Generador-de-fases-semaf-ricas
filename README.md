# Simulación 3D de Intersección Semaforizada

Simulación interactiva y visual en 3D de una intersección semaforizada en cruz con calles de un solo sentido, desarrollada bajo la metodología del **Highway Capacity Manual (HCM 2010)**.

---

## 📁 Archivos del Proyecto

- **`diseno-semaforico.html`** (**SemaforiLab Pro**): Programa integral de diseño y programación semafórica óptima (generación automática de fases, cálculo de ciclo óptimo de Webster / HCM 2010 / Cal y Mayor, entreverdes ITE, verificación peatonal, niveles de servicio, colas, memoria de cálculo paso a paso y diagnóstico cuantitativo de alternativas de infraestructura vial).
- **`index.html`** / **`simulacion-semaforo-responsive.html`**: Versión principal responsive, optimizada tanto para computadoras de escritorio como para tablets y dispositivos móviles (con controles táctiles de rotación y zoom).
- **`simulacion-semaforo.html`**: Versión estándar de la simulación.

---

## 🚀 Cómo Ejecutar

1. Simplemente haz doble clic en **`index.html`** o **`simulacion-semaforo-responsive.html`** para abrirlo en cualquier navegador web moderno (Google Chrome, Edge, Safari, Firefox).
2. No requiere servidores externos ni instalación de dependencias adicionales.

---

## 🛠️ Modificación de Infraestructura en Tiempo Real

El simulador cuenta con botones dedicados para alterar la sección geométrica e infraestructura vial de los accesos:

### 1. 🅿️ Estacionamiento en Vía (Lado Derecho)
- **Visualización 3D**: Añade bahías demarcadas en el pavimento con líneas blancas y vehículos 3D estacionados a lo largo del bordillo exterior.
- **Impacto Metodológico HCM 2010**: Incorpora el factor de ajuste por estacionamiento en vía ($f_p = 0.88$, penalización del $-12\%$ en la capacidad), reflejando las maniobras de parqueo y fricción lateral.

### 2. 🚲 Ciclovía Segregada (Lado Derecho)
- **Visualización 3D**: Incorpora una calzada verde esmeralda con demarcación y ciclistas 3D animados que pedalean en tiempo real a lo largo del carril bici, respetando las fases de los semáforos.
- **Impacto Metodológico HCM 2010**: Incorpora el factor de fricción por tráfico ciclista y giros ($f_{bike} = 0.92$, penalización del $-8\%$ en el flujo de saturación vehicular).

### 3. Impacto Combinado en Capacidad y Demora
- El flujo de saturación ajustado se recalcula instantáneamente:
  $$s = s_0 \cdot N \cdot f_p \cdot f_{bike}$$
- Al activarse ambos elementos, la capacidad vehicular se ajusta al $81\%$ ($f_p \cdot f_{bike} = 0.88 \cdot 0.92 \approx 0.8096$), elevando el grado de saturación ($v/c$) y provocando mayor acumulación de colas y degradación de los Niveles de Servicio (NDS).

---

## 🎮 Controles y Navegación 3D

- **Rotación 360°**: 
  - *En PC*: Haz clic izquierdo sobre el canvas y arrastra el ratón.
  - *En Móvil*: Desliza con 1 dedo sobre la calzada 3D.
- **Zoom In / Out**: 
  - *En PC*: Rueda del ratón (*scroll*).
  - *En Móvil*: Gesto de pellizco con 2 dedos (*pinch-to-zoom*).
- **Presets de Cámara Rápida**:
  - `📐 Isométrica`: Vista angular oblicua por defecto.
  - `👁️ Cenital`: Vista en planta superior.
  - `🚗 Calle N-S` y `🚗 Calle E-O`: Perspectivas a nivel de calzada.
- **Pestañas para Móviles**: En pantallas pequeñas, alterna fácilmente entre `🎮 Vista 3D y Resultados` y `⚙️ Parámetros y Ajustes`.

---

## ⚙️ Parámetros y Funcionalidades

### ⏱️ Tiempos del Semáforo
- **Ciclo Total ($C$)**: Se calcula automáticamente sumando los verdes, ámbares y despejes todo rojo:
  $$C = V_{NS} + V_{EO} + 2 \times \text{Ámbar} + 2 \times \text{Todo Rojo}$$
- Tiempos de verde independientes para Norte-Sur ($V_{NS}$) y Este-Oeste ($V_{EO}$).
- Intervalos de ámbar y todo rojo ajustables.
- Velocidad de simulación ajustable ($1\times$ a $15\times$).

### 🚗 Volúmenes y Capacidad
- Volúmenes independientes por acceso ($50$ a $2200\text{ veh/h}$): Norte $\to$ Sur, Sur $\to$ Norte, Este $\to$ Oeste, Oeste $\to$ Este.
- Flujo de saturación base por carril ($1200$ a $2000\text{ veh/h/carril}$).
- **Carriles por Acceso (1 a 3)**: Al aumentar el número de carriles, la calzada 3D se ensancha dinámicamente y los vehículos forman filas paralelas, incrementando la capacidad y descargando simultáneamente.

### 📊 Metodología de Nivel de Servicio (HCM 2010)
- Cálculo en tiempo real de la demora media por vehículo ($d = d_1 + d_2$):
  - **$d_1$ (Demora Uniforme)**: Modelo simplificado de Webster considerando la relación verde/ciclo ($g/C$) y el grado de saturación ($X = v/c$).
  - **$d_2$ (Demora Incremental)**: Ecuación HCM 2010 para colas aleatorias y sobre-saturación.
- Asignación de Nivel de Servicio (**NDS A a F**):
  - **A**: $d \le 10\text{ s/veh}$
  - **B**: $10 < d \le 20\text{ s/veh}$
  - **C**: $20 < d \le 35\text{ s/veh}$
  - **D**: $35 < d \le 55\text{ s/veh}$
  - **E**: $55 < d \le 80\text{ s/veh}$
  - **F**: $d > 80\text{ s/veh}$ o $v/c > 1.0$ (animación de alerta en rojo).

---

## 📈 Telemetría en Tiempo Real

1. **Semáforo Activo**: Bombilla iluminada (🟢/🟡/🔴), nombre de fase y segundero regresivo.
2. **Ciclo Semafórico**: Tiempo transcurrido ($t / C$) con barra de progreso porcentual.
3. **NDS General**: Demora promedio ponderada ($\bar{d}$) y relación $v/c$ promedio de la intersección.
4. **4 Tarjetas de Acceso**: Estado semafórico por calle, demora por acceso ($d$), grado de saturación ($v/c$), NDS y vehículos acumulados en cola.
