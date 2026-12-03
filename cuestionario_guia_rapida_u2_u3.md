# Guía Relámpago y Cuestionario Maestro — Sistemas II (Unidades II y III)

> [!TIP]
> **Estrategia de Estudio Rápido (90 minutos para dominar todo):**
> 1. **Minutos 0–20 (Unidad II — Teoría fácil):** Lee los 4 bloques de Unidad II abajo. Memoriza las diferencias clave (*Límites vs. Restricciones*, *4 "P"*, *Democrática Centralizada vs. Jerárquica*, *Hito = 0 días vs. Tarea = atómica*).
> 2. **Minutos 20–55 (Unidad III — Fórmulas y Cálculos):** Estudia el **Formulario Maestro** y practica 10 conversiones `LOC ↔ KLOC` y cálculos de `LOC/PM`, `Costo/KLOC`, `Errores/KLOC` y `FP → PM`.
> 3. **Minutos 55–90 (Simulacro real):** Resuelve el cuestionario de 5 formatos aquí abajo o usa el [Simulador Interactivo HTML](file:///C:/Users/rgerj/.gemini/antigravity/brain/5c9b401c-95c4-45f1-80f7-2c6bafcb4d77/simulador_examen_u2_u3.html) (con *Drag & Drop*, *Matching*, *V/F*, *Selección Múltiple* y *Simulacro de 20 preguntas*).

---

## 1. Mapa Express de Unidad II: Planificación de Proyecto del Software (4 Clases)

| Clase | Tema Central | Conceptos Clave a Memorizar | Trampa Típica de Examen |
| :--- | :--- | :--- | :--- |
| **Clase 1** (03/11) | **Planificación y Alcance** | • **Planificación:** Definir alcance, recursos y tiempo para dar un marco de estimaciones razonables y medibles (recursos, costos, agenda).<br>• **Límites (Boundaries):** Qué **SÍ hará** y qué **NO hará** el sistema (previene *Scope Creep*).<br>• **Restricciones (Constraints):** Factores externos limitantes (presupuesto, tiempo tope, leyes como *Ley Contra Delitos Informáticos* / SENIAT, infraestructura legada). | Confundir **Límites** (fronteras funcionales del producto) con **Restricciones** (imposiciones externas del entorno, ley o presupuesto). |
| **Clase 2** (05/11) | **Gestión de Recursos (Las 4 "P")** | • **Personal:** Recurso más valioso y complejo; se mide por **habilidades, competencias y roles**, no solo cantidad.<br>• **Producto:** Entregable final tangible.<br>• **Proceso:** Marco metodológico del ciclo de vida (Scrum, Cascada, Espiral, Híbrido, RUP).<br>• **Plataforma:** Hardware, servidores/nube, estaciones, IDEs, herramientas **CASE** y licencias. *(Nota: en lectura clásica la 4ta P aparece como "Proyecto")*. | Pensar que la **P** más valiosa es el tiempo o la plataforma: es el **Personal**. |
| **Clase 3** (10/11) | **Estructuras de Equipos y Organización** | • Primero se define el **modelo organizacional**, luego se distribuyen los roles.<br>• **3 Equipos:** **Representantes Funcionales** (expertos del negocio: contador, médico), **Equipo Técnico** (analistas, arquitectos, devs), **Soporte/QA** (redes, pruebas, mantenimiento **preventivo > reactivo**).<br>• **Democrática Centralizada:** Todos opinan + **líder técnico decide** (proyectos creativos/innovación).<br>• **Jerárquica:** Mando vertical rígido (misión crítica: banca, medicina, aeroespacial). | Creer que al delegar una tarea se transfiere la responsabilidad (**la responsabilidad es intransferible**), o que en la democrática centralizada no hay líder. |
| **Clase 4** (12/11) | **Agendas: Hitos vs. Tareas** | • Responde: **¿Qué se entrega?** y **¿Cuándo se entrega?**<br>• **Hitos (Milestones):** Checkpoints estratégicos; **duración = 0 días** (no consumen tiempo ni h-h), asociados a **entregable tangible verificable**.<br>• **Tareas (Tasks):** Unidades **atómicas** (responsable único, inicio/fin, **sí consumen tiempo y h-h**).<br>• **Herramientas (lecturas):** **PERT** (red de tareas y ruta crítica) y **Gantt** (barras horizontales). | Decir que un Hito dura varios días o consume horas-hombre (**falso, dura 0 días**). |

---

## 2. Mapa Express de Unidad III: Estimación de Costo de Software (4 Clases + Lecturas)

### A. Núcleo Teórico por Clase
- **Clase 1 (Factores del Costo):** El costo del software radica en el **esfuerzo intelectual y la ingeniería aplicada** (no en materia prima). Tecnología = inversión.
  - **5 Factores Clave:** (1) Capacidad/experiencia del equipo, (2) Complejidad del producto (Aplicación < Apoyo < Sistemas/Tiempo Real), (3) Tiempo disponible (comprimir cronogramas dispara exponencialmente costo y bugs — **Ley de Brooks**), (4) Confiabilidad requerida (**SLA** y **Regla de los 5 Nueves = 99.999%** $\approx 5.26\text{ min/año}$), (5) Entorno tecnológico (**CASE**: *Computer-Aided Software Engineering*).
- **Clase 2 (Métricas de Tamaño LOC / KLOC):** *"Nadie puede administrar ni presupuestar bien lo que no sabe medir"*. Sirven para **estimar, controlar y evaluar productividad/calidad**.
  - **LOC:** Líneas de código fuente entregadas (**excluye líneas en blanco y comentarios**).
  - **KLOC:** Miles de líneas ($\text{LOC} \div 1{,}000$).
  - **3 Limitaciones:** (1) **Dependencia del lenguaje** (C/Ensamblador generan más líneas que Python/4GL), (2) **Sesgo contra la reutilización** (usar librerías da menos líneas y aparenta "menor producción"), (3) **Difícil estimar en etapas tempranas**.
- **Clase 3 (Puntos de Función - FP y Productividad):** Medida indirecta de lo que el sistema hace para el usuario, **independiente del lenguaje** y **aplicable desde análisis y diseño**.
  - **5 Componentes:** **EE/EI** (Entradas externas), **SE/EO** (Salidas/reportes), **CE/EQ** (Consultas simples), **ALI/ILF** (Tablas maestras internas), **AIE/EIF** (Interfaces/datos de sistemas externos).
  - **5 Frentes de Productividad:** Entorno de trabajo (ergonomía), Calidad de herramientas (CASE/IDE), Complejidad del dominio, Estabilidad de requerimientos (sin Scope Creep) y Motivación del equipo.
- **Clase 4 (Descomposición EDT/WBS y Esfuerzo):**
  - **EDT / WBS** (*Work Breakdown Structure*): Desglose jerárquico por entregables (Nivel 1 Proyecto → Nivel 2 Módulos → Nivel 3 Paquetes de trabajo).
  - **Top-Down** (Todo $\to$ Partes, rápido por analogía pero riesgoso) vs. **Bottom-Up** (Partes $\to$ Todo sobre la EDT, más preciso y defendible; no olvidar tareas transversales como QA y red).
  - **Curva de Esfuerzo:** Crece en diseño, alcanza su pico en **Construcción y Pruebas/QA**, y baja en entrega.
- **Lecturas Complementarias (U-III):**
  - **Técnica DELFI:** Consenso anónimo de expertos por rondas escritas (evita presión de autoridad).
  - **COCOMO:** Orgánico ($\le 50\text{ KDSI}$, estable), Semilibre ($\le 300\text{ KDSI}$, mixto), Rígido (restricciones estrictas HW/SW/normativas). Modelos Básico, Intermedio (15 conductores de costo) y Detallado.
  - **Ecuación de Jones:** $\text{TDEV} = (\#\text{PF})^n$. **PCU (Puntos de Casos de Uso):** $\text{PCU} = (\text{PASA} + \text{PTSA}) \times \text{FCT} \times \text{FA}$. **SLIM:** Curva de Rayleigh.

### B. Formulario Maestro (Unidad III)

| Indicador / Conversión | Fórmula Exacta | Regla Rápida / Ejemplo |
| :--- | :--- | :--- |
| **LOC a KLOC** | $\text{KLOC} = \dfrac{\text{LOC}}{1{,}000}$ | $25{,}000\text{ LOC} \div 1{,}000 = 25\text{ KLOC}$ ($450\text{ LOC} = 0.45\text{ KLOC}$) |
| **KLOC a LOC** | $\text{LOC} = \text{KLOC} \times 1{,}000$ | $3.4\text{ KLOC} \times 1{,}000 = 3{,}400\text{ LOC}$ |
| **Productividad (LOC)** | $\text{Prod} = \dfrac{\text{LOC}}{\text{PM}}$ | $12{,}000\text{ LOC} \div 4\text{ PM} = 3{,}000\text{ LOC/PM}$ |
| **Costo por LOC / KLOC** | $\text{Costo/LOC} = \dfrac{\text{Costo}}{\text{LOC}}$ · $\text{Costo/KLOC} = \dfrac{\text{Costo}}{\text{KLOC}}$ | $\$24{,}000 \div 12\text{ KLOC} = \$2{,}000/\text{KLOC} = \$2/\text{LOC}$ |
| **Densidad de Defectos** | $\text{Errores/KLOC} = \dfrac{\text{Errores}}{\text{KLOC}}$ | $36\text{ errores} \div 12\text{ KLOC} = 3\text{ err/KLOC}$ |
| **Esfuerzo desde FP** | $\text{Esfuerzo (PM)} = \dfrac{\text{FP}}{\text{Productividad (FP/PM)}}$ | $150\text{ FP} \div 5\text{ FP/PM} = 30\text{ PM}$ |
| **Duración Calendario** | $\text{Meses} = \dfrac{\text{Esfuerzo (PM)}}{\text{N° Personas}}$ | $30\text{ PM} \div 6\text{ personas} = 5\text{ meses calendario}$ |
| **Conversión PM ↔ h-h** | $1\text{ PM} \approx 160\text{ h-h}$ · $\text{Costo} = \text{h-h} \times \text{Tarifa}$ | $100\text{ h-h} \times \$48/\text{h-h} = \$4{,}800\text{ USD}$ |
| **Canales (Ley de Brooks)** | $C = \dfrac{n(n - 1)}{2}$ | $n = 6 \implies \dfrac{6 \times 5}{2} = 15\text{ canales}$ |
| **Disponibilidad (SLA)** | $A = \dfrac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}$ | $\text{MTTF}=720\text{h}, \text{MTTR}=15\text{m}=0.25\text{h} \implies 99.96\%$ |
| **Puntos de Función (FP)** | $\text{PFNA} = \sum (\text{Cant} \times \text{Peso})$, $\text{VAF}=0.65+0.01\sum F_i$, $\text{PFA}=\text{PFNA}\times\text{VAF}$ | Pesos B/M/A: EE(3/4/6), SE(4/5/7), CE(3/4/6), ALI(7/10/15), AIE(5/7/10) |
| **COCOMO Básico** | $\text{PM} = a \cdot (\text{KDSI})^b$, $\text{TDEV} = 2.5 \cdot (\text{PM})^d$ | Orgánico ($2.4, 1.05; 0.38$), Semilibre ($3.0, 1.12; 0.35$), Rígido ($3.6, 1.20; 0.32$) |

---

## 3. Cuestionario Completo (39 Ítems en los 5 Formatos de Examen)

### Parte A: Selección Múltiple (Única y Múltiple Respuesta)

1. **Al redactar la Declaración de Alcance de un sistema, el ingeniero incluye explícitamente "Lo que NO hará el sistema". ¿Qué propósito técnico cumple esto?**
   - A) Aumentar el presupuesto con módulos futuros.
   - B) Prevenir el fenómeno de expansión descontrolada del alcance (*Scope Creep*).
   - C) Reemplazar las pruebas de calidad.
   - D) Reducir las líneas de código compiladas.

2. *(Selecciona TODAS las que apliquen)* **¿Cuáles elementos corresponden a RESTRICCIONES (*Constraints*) externas del proyecto?**
   - A) Cumplir obligatoriamente con la Ley Contra Delitos Informáticos y normativa SENIAT.
   - B) Operar sobre los servidores legados existentes del cliente.
   - C) El presupuesto tope aprobado y la fecha límite contractual.
   - D) Excluir explícitamente el módulo de contabilidad internacional en la v1.0.

3. **En el modelo de las 4 "P" de Clase 2, ¿cuál es el recurso más valioso y complejo de gestionar, medido por habilidades y roles?**
   - A) Plataforma · B) Proceso · C) Personal · D) Producto

4. *(Selecciona TODAS las que apliquen)* **Respecto a las estructuras de equipos y mantenimiento en Unidad II:**
   - A) Los Representantes Funcionales son expertos del dominio real (contadores, médicos) que validan reglas de negocio.
   - B) Primero se define el modelo organizacional (democrático o jerárquico) y luego se distribuyen los roles.
   - C) Al delegar una tarea operativa a un analista, también se transfiere completamente la responsabilidad gerencial.
   - D) Soporte y QA deben migrar de un modelo reactivo ("apagafuegos") a mantenimiento preventivo programado.

5. **Un banco moderniza su Core Bancario de alta criticidad y riesgo regulatorio. ¿Qué modelo de organización humana exige?**
   - A) Democrática Centralizada sin líder.
   - B) Estructura Jerárquica, por su mando vertical formal y estricta cadena de responsabilidades.
   - C) Organización artesanal ágil sin control de cambios.
   - D) Ninguna de las anteriores.

6. **¿Qué diferencia fundamental existe entre un Hito (*Milestone*) y una Tarea (*Task*)?**
   - A) El hito consume horas-hombre; la tarea dura cero días.
   - B) El hito es un punto de control estratégico (duración = 0 días) asociado a un entregable tangible verificable; la tarea es una unidad atómica operativa que consume tiempo y recursos.
   - C) La tarea no tiene responsable único.
   - D) Ambos son sinónimos en un diagrama Gantt.

7. *(Selecciona TODAS las que apliquen)* **Sobre los factores determinantes del costo del software (Unidad III):**
   - A) El costo real radica en el esfuerzo intelectual y la ingeniería aplicada, no en materia prima.
   - B) Comprimir el cronograma a la mitad dispara exponencialmente costos y defectos (Ley de Brooks).
   - C) La "Regla de los 5 Nueves" (99.999%) permite hasta 5 horas de caída semanales.
   - D) Las herramientas CASE apoyan análisis, diseño, código y pruebas para mejorar productividad.

8. **El Equipo A escribe 1,500 LOC en C; el Equipo B logra lo mismo en 300 LOC con un framework reutilizable. ¿Qué limitación de LOC evidencia?**
   - A) Que el Equipo A fue cinco veces más productivo.
   - B) La dependencia del lenguaje de programación y el sesgo contra la reutilización de código.
   - C) Que hay que sumar comentarios para igualar métricas.
   - D) Que LOC debe aplicarse antes del levantamiento de requisitos.

9. *(Selecciona TODAS las que apliquen)* **¿Por qué los Puntos de Función (FP) superan a las LOC en fases tempranas?**
   - A) Son independientes del lenguaje de programación.
   - B) Pueden calcularse desde análisis y diseño antes de escribir código.
   - C) Miden el valor lógico entregado al usuario mediante 5 componentes (EE, SE, CE, ALI, AIE).
   - D) Requieren que el código esté compilado en producción.

10. **¿Qué problema de las reuniones grupales resuelve específicamente la Técnica DELFI (*Delphi*)?**
    - A) Sustituye al desarrollador por software automático.
    - B) Evita el sesgo por presión de autoridad o personalidades dominantes mediante rondas anónimas coordinadas.
    - C) Elimina la documentación del sistema.
    - D) Obliga a estimar sin leer los requisitos.

---

### Parte B: Verdadero o Falso (V / F)

11. `[ ]` En la definición del alcance, especificar lo que NO hará el sistema es opcional porque se sobreentiende.
12. `[ ]` Un Hito (*Milestone*) consume horas-hombre propias y tiene duración mínima de una semana en la gráfica Gantt.
13. `[ ]` Un coordinador puede delegar funciones operativas (como verificar respaldos), pero la responsabilidad sigue siendo intransferible.
14. `[ ]` En el conteo estándar de LOC, las líneas en blanco y los comentarios NO se contabilizan en el total.
15. `[ ]` Escribir más líneas de código (LOC) para una misma función demuestra automáticamente mejor calidad y mayor productividad real.
16. `[ ]` Un esfuerzo estimado de 30 Personas-Mes (PM) significa obligatoriamente que el proyecto tardará 30 meses calendario.
17. `[ ]` En un proyecto típico de software, la curva de distribución de esfuerzo es completamente plana del día 1 al cierre.
18. `[ ]` En COCOMO, el Modo Rígido aplica a sistemas sujetos a restricciones estrictas de hardware, software, normativas y procedimientos.

---

### Parte C: Matching / Emparejamiento

**Bloque C1 — Unidad II (Conceptos y 4 "P"):** Empareja la columna izquierda con la derecha:
1. `Límites (Boundaries)` — **|** — A) Factor externo (ley, presupuesto tope, servidor legado) que condiciona el diseño.
2. `Restricciones (Constraints)` — **|** — B) Punto de control estratégico con duración 0 días asociado a un entregable verificable.
3. `Plataforma (4 "P")` — **|** — C) Definen qué SÍ hará y qué NO hará el software para frenar el *Scope Creep*.
4. `Hito (Milestone)` — **|** — D) Mando vertical rígido ideal para banca, medicina o sistemas críticos.
5. `Estructura Jerárquica` — **|** — E) Hardware, servidores/nube, IDEs, herramientas CASE y licencias.

**Bloque C2 — Unidad III (Acrónimos y Puntos de Función):**
1. `LOC / KLOC` — **|** — A) Tablas maestras o grupos de datos mantenidos DENTRO del sistema.
2. `EE / EI` — **|** — B) Datos/archivos externos leídos de otro sistema (ej. API BCV o impresora fiscal).
3. `SE / EO` — **|** — C) Líneas de código ejecutable (sin comentarios/blancos) y su múltiplo en miles ($\div 1{,}000$).
4. `ALI / ILF` — **|** — D) Pantallas o formularios por donde el usuario ingresa o modifica datos.
5. `AIE / EIF` — **|** — E) Reportes, gráficos o comprobantes procesados con cálculos para el usuario.

---

### Parte D: Completación de Oraciones por Arrastre (Estilo Moodle)

*Selecciona la palabra correcta del banco para cada espacio en blanco (hay distractores trampa).*

1. **Planificación y Alcance:** *(Banco: `restricciones`, `alcance`, `hitos`, `scope creep`, `límites`, `comentarios`)*
   > La planificación establece el `___(1)___`, los recursos y el tiempo del proyecto. Los `___(2)___` definen qué hará y qué NO hará el sistema para evitar el `___(3)___`, mientras que las `___(4)___` son factores externos como leyes o presupuesto tope.

2. **Las 4 "P" y Equipos:** *(Banco: `personal`, `representantes funcionales`, `producto`, `plataforma`, `jerárquica`, `democrática`)*
   > En las 4 "P", el `___(1)___` es el recurso más valioso y se mide por habilidades; la `___(2)___` incluye servidores, IDEs y herramientas CASE. Al organizar el equipo, los `___(3)___` aportan reglas del negocio, mientras la estructura `___(4)___` aplica mando vertical estricto en sistemas bancarios o médicos.

3. **Hitos vs. Tareas:** *(Banco: `tareas`, `cero`, `diez`, `hito`, `atómicas`, `restricciones`)*
   > Un `___(1)___` es un punto de control estratégico con duración de `___(2)___` días asociado a un entregable verificable. En cambio, las `___(3)___` son unidades `___(4)___` con inicio, fin y consumo de horas-hombre.

4. **Métricas LOC/KLOC y CASE:** *(Banco: `comentarios`, `LOC`, `lenguaje`, `esfuerzo`, `KLOC`, `CASE`)*
   > La métrica `___(1)___` cuenta líneas de código fuente excluyendo líneas en blanco y `___(2)___`. Al dividirla entre mil se obtiene `___(3)___`, aunque presenta dependencia del `___(4)___` de programación. Para apoyar análisis, diseño y pruebas se usan herramientas `___(5)___`.

5. **Puntos de Función y EDT:** *(Banco: `Bottom-Up`, `Top-Down`, `Puntos de Función`, `EDT`, `Hombre-Hora`, `Scope Creep`)*
   > Los `___(1)___` miden funcionalidad al usuario desde etapas tempranas y sin depender del lenguaje. Para estimar proyectos grandes se usa la `___(2)___` (WBS) con enfoque `___(3)___`, sumando cada paquete desde las partes al todo en unidades de `___(4)___` o Persona-Mes (PM).

---

### Parte E: Ejercicios Prácticos de Cálculos, Fórmulas y Conversión LOC ↔ KLOC

1. **Conversión LOC → KLOC:** Un sistema tiene `18,500 LOC` ejecutables, `2,500` líneas de comentarios y `1,000` líneas en blanco. ¿Cuántos `KLOC` válidos tiene?
2. **Conversión KLOC → LOC:** Un microservicio mide `3.4 KLOC` y un script adicional mide `450 LOC`. ¿Cuántas `LOC` suman en total (y cuántos `KLOC`)?
3. **Productividad y Costo por KLOC:** Un equipo entrega `30,000 LOC` con esfuerzo de `6 PM` y costo total de `$45,000 USD`. Calcula: (a) `KLOC`, (b) Productividad (`LOC/PM`), (c) Costo por LOC (`$/LOC`) y (d) Costo por KLOC (`$/KLOC`).
4. **Densidad de Defectos:** Se detectaron `45 errores` en un software de `15,000 LOC`. Calcula `Errores / KLOC`.
5. **Cálculo Inverso:** Productividad histórica = `1,500 LOC/PM`, esfuerzo = `8 PM`, tarifa = `$1.20/LOC`. Halla `LOC`, `KLOC` y Costo Total.
6. **Puntos de Función (PFNA y PFA):** Calcula `PFNA` para: 4 EE Medias (`×4`), 3 SE Altas (`×7`), 5 CE Bajas (`×3`), 2 ALI Medios (`×10`), 1 AIE Alta (`×10`). Si $\sum F_i = 45$, calcula `VAF` y `PFA`.
7. **Esfuerzo y Duración Calendario:** Sistema de `240 FP`, productividad `6 FP/PM`, equipo de `5 desarrolladores` en paralelo. Halla esfuerzo (`PM`) y duración calendario (`meses`).
8. **EDT Bottom-Up y Presupuesto:** Módulos: Gestión `25 h-h`, Operativo `45 h-h`, Fiscal `30 h-h`, QA/Red `20 h-h`, tarifa `$40/h-h`. Halla total de `h-h`, presupuesto total y `%` de peso del Módulo Operativo.
9. **Disponibilidad (SLA) y Ley de Brooks:** (a) $\text{MTTF}=480\text{ h}$, $\text{MTTR}=30\text{ min}$: halla Disponibilidad $A$. (b) Si el equipo pasa de `3` a `6` personas, ¿cuántos canales de comunicación tiene antes y después?
10. **COCOMO Básico (Modo Orgánico):** Proyecto de `10,000 DSI` (`10 KDSI`) con $\text{PM} = 2.4 \cdot (\text{KDSI})^{1.05}$ y $\text{TDEV} = 2.5 \cdot (\text{PM})^{0.38}$ (dato: $10^{1.05} \approx 11.22$). Calcula `PM` y `TDEV`.

---

## 4. Clave de Respuestas y Soluciones Paso a Paso

### Parte A (Selección Múltiple)
1. **B** · 2. **A, B, C** *(D es un límite funcional)* · 3. **C** · 4. **A, B, D** *(C es falsa: la responsabilidad es intransferible)* · 5. **B** · 6. **B** · 7. **A, B, D** *(C es falsa: 99.999% $\approx 5.26\text{ min/año}$)* · 8. **B** · 9. **A, B, C** · 10. **B**

### Parte B (Verdadero / Falso)
11. **Falso** *(debe quedar explícito en blanco y negro)* · 12. **Falso** *(dura 0 días)* · 13. **Verdadero** · 14. **Verdadero** · 15. **Falso** *(sesgo contra reutilización)* · 16. **Falso** *(PM es esfuerzo, no calendario)* · 17. **Falso** *(pico en construcción y pruebas)* · 18. **Verdadero**

### Parte C (Matching)
- **C1:** `1-C` · `2-A` · `3-E` · `4-B` · `5-D`
- **C2:** `1-C` · `2-D` · `3-E` · `4-A` · `5-B`

### Parte D (Arrastre)
1. `(1) alcance`, `(2) límites`, `(3) scope creep`, `(4) restricciones`
2. `(1) personal`, `(2) plataforma`, `(3) representantes funcionales`, `(4) jerárquica`
3. `(1) hito`, `(2) cero`, `(3) tareas`, `(4) atómicas`
4. `(1) LOC`, `(2) comentarios`, `(3) KLOC`, `(4) lenguaje`, `(5) CASE`
5. `(1) Puntos de Función`, `(2) EDT`, `(3) Bottom-Up`, `(4) Hombre-Hora`

### Parte E (Cálculos Resueltos)
1. Comentarios y líneas en blanco se ignoran → $18{,}500 \div 1{,}000 = \mathbf{18.5\text{ KLOC}}$.
2. $3.4\text{ KLOC} \times 1{,}000 = 3{,}400\text{ LOC} \implies 3{,}400 + 450 = \mathbf{3{,}850\text{ LOC}}$ ($\mathbf{3.85\text{ KLOC}}$).
3. (a) $30\text{ KLOC}$ · (b) $30{,}000 \div 6 = \mathbf{5{,}000\text{ LOC/PM}}$ · (c) $\$45{,}000 \div 30{,}000 = \mathbf{\$1.50/\text{LOC}}$ · (d) $\$45{,}000 \div 30 = \mathbf{\$1{,}500/\text{KLOC}}$.
4. $15{,}000\text{ LOC} = 15\text{ KLOC} \implies 45 \div 15 = \mathbf{3.0\text{ errores/KLOC}}$. *(¡Ojo! $0.003$ sería errores/LOC)*.
5. $\text{LOC} = 1{,}500 \times 8 = \mathbf{12{,}000\text{ LOC}}$ ($\mathbf{12\text{ KLOC}}$) $\implies \text{Costo} = 12{,}000 \times \$1.20 = \mathbf{\$14{,}400\text{ USD}}$.
6. $\text{PFNA} = (4\times 4) + (3\times 7) + (5\times 3) + (2\times 10) + (1\times 10) = 16 + 21 + 15 + 20 + 10 = \mathbf{82\text{ FP}}$. Con $\sum F_i=45$: $\text{VAF} = 0.65 + 0.45 = \mathbf{1.10} \implies \text{PFA} = 82 \times 1.10 = \mathbf{90.2\text{ FP}}$.
7. $\text{Esfuerzo} = 240 \div 6 = \mathbf{40\text{ PM}}$ $\implies \text{Duración} = 40 \div 5 = \mathbf{8\text{ meses calendario}}$.
8. $\text{Total} = 25 + 45 + 30 + 20 = \mathbf{120\text{ h-h}}$ · $\text{Presupuesto} = 120 \times \$40 = \mathbf{\$4{,}800\text{ USD}}$ · Peso Operativo $= (45 \div 120)\times 100 = \mathbf{37.5\%}$.
9. (a) $30\text{ min} = 0.5\text{ h} \implies A = \dfrac{480}{480 + 0.5} = \mathbf{99.90\%}$. *(Trampa si no conviertes min a h: $94.12\%$)*. (b) $n=3 \implies 3$ canales; $n=6 \implies \dfrac{6\times 5}{2} = \mathbf{15\text{ canales}}$ (5× más comunicación).
10. $\text{KDSI} = 10$ $\implies \text{PM} = 2.4 \times 10^{1.05} \approx 2.4 \times 11.22 = \mathbf{26.93\text{ PM}}$ $\implies \text{TDEV} = 2.5 \times (26.93)^{0.38} \approx \mathbf{8.74\text{ meses}}$.
