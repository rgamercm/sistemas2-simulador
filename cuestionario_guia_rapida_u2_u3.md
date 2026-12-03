# Guía Relámpago, Diccionario de Acrónimos y Ejercicios Progresivos — Sistemas II (Unidades II y III)

> [!TIP]
> **Modo de Estudio Ultra-Rápido:**
> - **Web / Celular:** Abre tu simulador interactivo con **100 retos + 36 flashcards + generador infinito** en `https://rgamercm.github.io/sistemas2-simulador/` (o localmente en [simulador_examen_u2_u3.html](file:///C:/Users/rgerj/Documents/8VO%20SEMESTRE%20INGENIERIA%20DE%20SISTEMAS/SISTEMAS%20II%202026-2%20G/Segundo%20corte%20UNIDAD%20II.%20Planificaci%C3%B3n%20de%20Proyecto%20del%20Software/estudiar%20exmaen%202do%20corte%2020%25/simulador_examen_u2_u3.html)).
> - **Para copiar tu hoja de chuleta:** Revisa el PDF compacto tipo tarjeta [chuleta_flashcards_examen_u2_u3.pdf](file:///C:/Users/rgerj/Documents/8VO%20SEMESTRE%20INGENIERIA%20DE%20SISTEMAS/SISTEMAS%20II%202026-2%20G/Segundo%20corte%20UNIDAD%20II.%20Planificaci%C3%B3n%20de%20Proyecto%20del%20Software/estudiar%20exmaen%202do%20corte%2020%25/chuleta_flashcards_examen_u2_u3.pdf).

---

## 1. Diccionario Corto con Ejemplos (Todo lo que preguntaste, al grano)

### A. Modelos de Ciclo de Vida y Gestión (Unidad II)

| Concepto | ¿Qué es? (Corto y claro) | Ejemplo práctico rápido |
| :--- | :--- | :--- |
| **Modelo en Cascada (Clásico)** | Enfoque **lineal y secuencial estricto**: no pasas a la fase siguiente hasta cerrar y documentar la anterior (*Requisitos → Planificación → Diseño → Código → Pruebas → Soporte*). | Sistema de nómina gubernamental donde todas las leyes y reglas están 100% fijas desde el día 1. |
| **Modelo de Prototipos** | Se arma rápido una versión visual/funcional desechable o evolutiva para aclarar requisitos cuando el cliente no sabe exactamente qué quiere. | Crear 4 pantallas clicables de una app médica para que el doctor confirme el flujo antes de programar la BD. |
| **Modelo en Espiral (Barry Boehm, 1986)** | Combina ciclos evolutivos (prototipos) + control sistemático (cascada), guiado por **análisis continuo de riesgos** en cada vuelta de la espiral. | App bancaria de biometría: en cada ciclo se evalúa primero el riesgo de fraude y seguridad antes de avanzar. |
| **Modelo Incremental** | Entrega el software por **partes operacionales funcionales** (*Incremento 1, Incremento 2...*) siguiendo miniciclos lineales. | Entregar primero Ventas/Caja funcional; al mes siguiente agregar Inventario; al tercer mes Contabilidad. |
| **RAD** (*Rapid Application Development*) | Modelo incremental de **ciclos muy cortos** (60–90 días) que combina prototipos centrados en el usuario, componentes reutilizables y herramientas **CASE**. | Lanzar un portal de reservas usando componentes UI listos y generadores de código para salir rápido al mercado. |
| **RUP** (*Rational Unified Process*) | Marco de trabajo **bidimensional**: eje horizontal dinámico (**fases**, iteraciones e **hitos** over time) + eje vertical estático (**disciplinas**, roles y artefactos). | Proyecto empresarial grande dividido en fases (*Inicio, Elaboración, Construcción, Transición*) con disciplinas paralelas. |
| **Límites (*Boundaries*)** | Frontera funcional del producto: **qué SÍ hará** y **qué NO hará** el software para frenar el *Scope Creep*. | *"El sistema SÍ factura en bolívares/divisas; NO incluye contabilidad internacional ni criptomonedas en v1.0."* |
| **Restricciones (*Constraints*)** | **Imposiciones externas** que limitan tu diseño y no puedes cambiar (leyes, presupuesto tope, fecha fija, servidores legados). | Cumplir providencia del SENIAT, Ley Contra Delitos Informáticos, tope de `$5,000` y fecha fija de entrega. |
| **Scope Creep** | Expansión descontrolada del alcance (el cliente pide *"solo un botoncito más"* cada semana) sin aumentar tiempo ni presupuesto. | Se evita poniendo "qué NO hará", Línea Base y un **CCB** (*Change Control Board*). |

---

### B. Organización, Leyes, Técnicas y Confiabilidad (Unidades II y III)

| Concepto / Sigla | ¿Qué es? (Corto y claro) | Ejemplo práctico rápido |
| :--- | :--- | :--- |
| **Ley de Brooks** | *"Añadir más personas a un proyecto retrasado lo retrasa aún más"*, porque los nuevos necesitan inducción y explotan los canales de comunicación: $C = \dfrac{n(n-1)}{2}$. | Con 3 devs hay $\frac{3\times 2}{2} = \mathbf{3}$ canales; subes a 6 devs y saltan a $\frac{6\times 5}{2} = \mathbf{15}$ canales (5× más ruido). |
| **Top-Down** | Estimar **del TODO a las partes**: das un precio/tiempo global por analogía con otro proyecto pasado y luego lo repartes hacia abajo. | *"La app pasada de farmacia costó $8,000, así que esta de clínica costará ~$9,000"* (rápido pero riesgoso). |
| **Bottom-Up** | Estimar **de las PARTES al todo** sobre la **EDT/WBS**: calculas horas-hombre (`h-h`) de cada paquete pequeño y las sumas para obtener el total exacto. | Sumar: Login `12 h-h` + Ventas `40 h-h` + Fiscal `30 h-h` + QA `18 h-h` = **`100 h-h` totales** (mucho más preciso). |
| **EDT / WBS** | *Estructura de Desglose del Trabajo* (*Work Breakdown Structure*): árbol jerárquico por entregables (Proyecto → Módulos → Paquetes de trabajo). | Nivel 1: GastroControl → Nivel 2: Caja, Inventario → Nivel 3: Pantalla cobro, Cierre Z. |
| **Técnica DELFI (Delphi)** | Consenso de expertos mediante **rondas anónimas por escrito** coordinadas por un moderador, evitando que el jefe o quien habla más fuerte presione al resto. | 4 arquitectos envían en secreto su estimación en días; el moderador promedia sin decir nombres y repiten hasta converger. |
| **SLA** (*Service Level Agreement*) | Acuerdo contractual de disponibilidad/servicio exigido al sistema. La **Regla de los 5 Nueves** exige **99.999%** anual ($\approx 5.26\text{ min}$ máx. de caída/año). | Pasarela bancaria con SLA 99.999% cuesta mucho más que un blog interno con SLA 99%. |
| **MTTF** | *Mean Time To Failure* (**Tiempo Medio Hasta Fallar**): cuánto tiempo funciona bien el sistema antes de caerse. | El servidor trabaja **480 horas** seguidas antes de fallar. |
| **MTTR** | *Mean Time To Repair* (**Tiempo Medio Para Reparar**): cuánto tardas en levantarlo cuando falla. ¡Ojo! Pasarlo a las **mismas unidades** que MTTF. | Se tarda **30 minutos (`0.5 h`)** en reiniciar y restaurar el servidor. |
| **Disponibilidad ($A$)** | Porcentaje del tiempo en línea: $A = \dfrac{\text{MTTF}}{\text{MTTF} + \text{MTTR}} \times 100$. | $A = \dfrac{480}{480 + 0.5} = 0.99896 \implies \mathbf{99.90\%}$. |
| **CASE** | *Computer-Aided Software Engineering*: herramientas de software que automatizan análisis, diagramas, código, control de versiones o pruebas. | StarUML/Lucidchart (diagramas), Git/GitHub (versiones), VS Code, Jest/Cypress (pruebas). |

---

### C. Métricas de Tamaño, FP, COCOMO, PCU y SLIM (TODOS los acrónimos con ejemplo)

| Sigla | Significado exacto | ¿Para qué sirve y cómo se usa? | Mini ejemplo |
| :--- | :--- | :--- | :--- |
| **LOC / LDC** | *Lines of Code* / Líneas de Código | Cuenta líneas ejecutables del código fuente **SIN contar comentarios ni líneas en blanco**. | 2,500 líneas ejecutables + 400 comentarios + 100 blancas = **2,500 LOC** válidos. |
| **KLOC / KDSI** | Miles de Líneas (*Kilo LOC / Kilo Delivered Source Instructions*) | Simplifica números grandes: $\text{KLOC} = \text{LOC} \div 1{,}000$. (**KDSI** es el término usado en COCOMO). | $18{,}500\text{ LOC} \div 1{,}000 = \mathbf{18.5\text{ KLOC}}$. |
| **PM / MM** | *Person-Month* / Mes-Persona | Unidad de **ESFUERZO humano** (no de calendario): trabajo que hace 1 persona en 1 mes ($1\text{ PM} \approx 160\text{ h-h}$). | 30 PM entre 6 personas = **5 meses calendario** ($30 \div 6$). |
| **h-h** | Hombre-Hora (Persona-Hora) | Trabajo de 1 persona durante 1 hora; base para multiplicar por tarifa (`$/h-h`). | `120 h-h × $40/h-h = $4,800`. |
| **FP / PF** | *Function Points* / Puntos de Función | Mide **tamaño funcional entregado al usuario**, independiente del lenguaje y calculable **desde análisis/diseño** antes de programar. | Un sistema POS pequeño equivale a `150 FP` sin importar si se hace en Python o Java. |
| **`FP/PM`** *(¿para qué es?)* | **Productividad en Puntos de Función por Mes-Persona** | Indica cuántos FP entrega 1 persona en 1 mes según historial del equipo. **Usos:** 1) Hallar esfuerzo: $\text{PM} = \dfrac{\text{FP}}{\text{FP/PM}}$; 2) Calcular capacidad: $\text{FP} = \text{PM} \times (\text{FP/PM})$. | Si el sistema mide `150 FP` y el equipo rinde `5 FP/PM` $\implies$ necesita $150 \div 5 = \mathbf{30\text{ PM}}$. Si tienes `8 PM` disponibles $\implies$ haces $8 \times 5 = \mathbf{40\text{ FP}}$. |
| **EE / EI** | **Entradas Externas** (*External Inputs*) | Pantallas o formularios donde el usuario **ingresa o actualiza** datos en el sistema. Pesos B/M/A: **`3 / 4 / 6`**. | Formulario "Registrar Venta" o "Crear Producto". |
| **SE / EO** | **Salidas Externas** (*External Outputs*) | Reportes, comprobantes o gráficos generados hacia afuera **con cálculos o datos procesados**. Pesos B/M/A: **`4 / 5 / 7`**. | Reporte Z de cierre fiscal con totales de IVA e ingresos. |
| **CE / EQ** | **Consultas Externas** (*External Inquiries*) | Búsqueda o filtro rápido entrada→respuesta **sin modificar BD ni cálculos complejos**. Pesos B/M/A: **`3 / 4 / 6`**. | Consultar precio/stock de un producto por código de barras. |
| **ALI / ILF** | **Archivos Lógicos Internos** (*Internal Logical Files*) | Tablas o entidades maestras guardadas y **mantenidas DENTRO de nuestra base de datos**. Pesos B/M/A: **`7 / 10 / 15`**. | Tabla `clientes`, `productos`, `facturas` en tu PostgreSQL. |
| **AIE / EIF** | **Archivos de Interfaz Externos** (*External Interface Files*) *(si ves **AIF** es esta misma sigla mezclando español/inglés)* | Grupos de datos o APIs mantenidos por **OTRO sistema externo** que nuestra app solo lee/consulta. Pesos B/M/A: **`5 / 7 / 10`**. | API del BCV (tasa del día), Biopago BDV o impresora fiscal externa. |
| **PFNA** | **Puntos de Función Sin Ajustar** | Suma bruta: $\sum (\text{Cantidad} \times \text{Peso B/M/A})$ de EE, SE, CE, ALI y AIE. | `4 EE Med(×4) + 2 ALI Med(×10) = 16 + 20 = 36 FP`. |
| **VAF** | **Factor de Ajuste de Valor** (*Value Adjustment Factor*) | Ajuste técnico por 14 factores de complejidad ($\sum F_i$): $\text{VAF} = 0.65 + (0.01 \times \sum F_i)$. | Si $\sum F_i = 45 \implies \text{VAF} = 0.65 + 0.45 = \mathbf{1.10}$. |
| **PFA** | **Puntos de Función Ajustados** | Tamaño funcional final ajustado: $\text{PFA} = \text{PFNA} \times \text{VAF}$. | Si $\text{PFNA}=100$ y $\text{VAF}=1.10 \implies \text{PFA} = \mathbf{110\text{ FP}}$. |
| **COCOMO** | *COnstructive COst MOdel* | Modelo empírico que estima esfuerzo (`PM`) y tiempo (`TDEV`) según **KDSI** en 3 modos (**Orgánico**, **Semilibre**, **Rígido**) y 3 niveles (Básico, Intermedio con **15 conductores FM**, Detallado). | Orgánico ($10\text{ KDSI}$): $\text{PM}=2.4(10)^{1.05}\approx\mathbf{26.93\text{ PM}}$. |
| **PASA** | **Peso de Actores Sin Ajustar** (en **PCU**) | Suma de actores por complejidad: **Simple×1** (API), **Promedio×2** (protocolo TCP/IP), **Complejo×3** (persona vía GUI/Web). | `2 GUI(×3) + 1 API(×1) = 6 + 1 =` **7 PASA**. |
| **PTSA** | **Peso de Transacciones/Casos de Uso Sin Ajustar** | Suma de Casos de Uso según transacciones: **Simple×5** ($\le 3$ pasos), **Promedio×10** ($4\text{–}7$ pasos), **Complejo×15** ($>7$ pasos). | `3 Simples(×5) + 2 Promedio(×10) = 15 + 20 =` **35 PTSA**. |
| **PCUSA** | **Puntos de Casos de Uso Sin Ajustar** | Suma de actores y casos de uso antes de ajustar: $\text{PCUSA} = \text{PASA} + \text{PTSA}$. | `7 PASA + 35 PTSA =` **42 PCUSA**. |
| **FCT** | **Factor de Complejidad Técnica** (en PCU) | Pondera 13 atributos técnicos ($T_1\dots T_{13}$): $\text{FCT} = 0.6 + (0.01 \times \text{FactorT})$. | Si $\text{FactorT} = 30 \implies \text{FCT} = 0.6 + 0.30 = \mathbf{0.90}$. |
| **FA** | **Factor Ambiental** (en PCU) | Pondera 8 atributos del equipo ($F_1\dots F_8$): $\text{FA} = 1.4 + (-0.03 \times \text{FactorA})$. | Si $\text{FactorA} = 10 \implies \text{FA} = 1.4 - 0.30 = \mathbf{1.10}$. |
| **PCU** | **Puntos de Casos de Uso Ajustados** | Métrica final sobre casos de uso: $\text{PCU} = \text{PCUSA} \times \text{FCT} \times \text{FA}$. | $100 \times 0.90 \times 1.10 = \mathbf{99\text{ PCU}}$. |
| **SLIM / Rayleigh** | Modelo Multivariable Dinámico de Putnam | Relaciona tamaño $T$ (LOC), entorno $C$, esfuerzo $K$ (personas-año) y plazo $t_d$ (años): $T = C \cdot K^{1/3} \cdot t_d^{4/3}$. | $C=8{,}000, K=8, t_d=1 \implies T = 8{,}000 \times 2 \times 1 = \mathbf{16{,}000\text{ LOC}}$. |

---

## 2. Mapa Express de Unidad II y Unidad III (4 Clases c/u)

### Unidad II: Planificación de Proyecto del Software
1. **Clase 1 (Planificación y Alcance):** Planificar = marco de estimaciones medibles de recursos, costos y tiempo. Alcance = **Límites** (qué SÍ / qué NO hará $\to$ frena *Scope Creep*) + **Restricciones** (leyes, presupuesto, servidores). *Control de calidad* (técnico) $\neq$ *Verificación del alcance* (aceptación del cliente).
2. **Clase 2 (Las 4 "P"):** **Personal** (más valioso; por habilidades y roles, no cantidad), **Producto**, **Proceso** (Cascada, Prototipos, Espiral, Incremental, RAD, RUP, Scrum), **Plataforma** (hardware, servidores, IDEs, **CASE**, licencias).
3. **Clase 3 (Equipos y Gobierno):** Primero **modelo organizacional**, luego **roles**. 3 grupos: **Representantes Funcionales** (reglas de negocio), **Equipo Técnico** (construcción), **Soporte/QA** (preventivo $>$ reactivo). **Democrática Centralizada** (creativos + líder decide) vs. **Jerárquica** (mando vertical en banca/medicina). **Responsabilidad = intransferible**.
4. **Clase 4 (Cronograma):** Responde *¿Qué?* y *¿Cuándo?*. **Hito (*Milestone*)** = **0 días**, 0 `h-h`, entregable tangible verificable. **Tarea** = unidad atómica con inicio/fin, responsable único y consume `h-h`. Herramientas: **PERT** (red/ruta crítica) y **Gantt** (barras).

### Unidad III: Estimación de Costo de Software
1. **Clase 1 (Factores del Costo):** Costo = esfuerzo intelectual e ingeniería (no materia prima). **5 Factores:** Capacidad equipo, Complejidad (*Aplicación < Apoyo < Sistemas*), Tiempo disponible (**Ley de Brooks**), Confiabilidad (**SLA 5 Nueves = 99.999%**), Entorno (**CASE**).
2. **Clase 2 (LOC y KLOC):** Medir sirve para *estimar, controlar y evaluar*. `KLOC = LOC ÷ 1,000` (excluye comentarios y blancos). 3 limitaciones: depende del lenguaje, sesga contra reutilización, difícil al inicio. Indicadores: `LOC/PM`, `Costo/LOC`, `Costo/KLOC`, `Errores/KLOC`.
3. **Clase 3 (Puntos de Función - FP):** 5 componentes (`EE, SE, CE, ALI, AIE`), independiente del lenguaje y temprano. `PM = FP ÷ (FP/PM)`, `Meses = PM ÷ Personas`. 5 frentes de productividad (ergonomía, CASE, complejidad, estabilidad de requisitos, motivación).
4. **Clase 4 + Lecturas (EDT, COCOMO, PCU, SLIM):** **EDT/WBS**, **Top-Down** vs. **Bottom-Up**, curva de esfuerzo (pico en **Construcción y QA**, no plana), **Delphi** (rondas anónimas), **COCOMO**, **Jones** ($\text{TDEV}=\#\text{PF}^n$), **PCU** y **SLIM**.

---

## 3. Series de Ejercicios Progresivos (30 Ejercicios de Nivel 1 Muy Fácil a Nivel 4 Examen)

### Serie 1: Conversión `LOC ↔ KLOC` (6 niveles)
1. *(Nivel 1 — Muy fácil)* Tienes `4,000 LOC`. ¿Cuántos `KLOC` son?
   - **Solución:** $4{,}000 \div 1{,}000 = \mathbf{4\text{ KLOC}}$.
2. *(Nivel 1 — Muy fácil)* Un script mide `2.5 KLOC`. ¿Cuántas `LOC` representa?
   - **Solución:** $2.5 \times 1{,}000 = \mathbf{2{,}500\text{ LOC}}$.
3. *(Nivel 2 — Decimal menor a 1)* Un archivo tiene `650 LOC`. Pásalo a `KLOC`.
   - **Solución:** $650 \div 1{,}000 = \mathbf{0.65\text{ KLOC}}$.
4. *(Nivel 2 — Decimal corto)* Un módulo pesa `0.35 KLOC`. ¿Cuántas `LOC` son?
   - **Solución:** $0.35 \times 1{,}000 = \mathbf{350\text{ LOC}}$.
5. *(Nivel 3 — Suma mixta)* Un backend mide `3.4 KLOC` y un helper mide `450 LOC`. ¿Total en `LOC` y `KLOC`?
   - **Solución:** $3{,}400 + 450 = \mathbf{3{,}850\text{ LOC}}$ = $\mathbf{3.85\text{ KLOC}}$.
6. *(Nivel 4 — Trampa de examen)* Archivo con `18,500 LOC` ejecutables, `2,500` líneas de comentarios y `1,000` en blanco. ¿Cuántos `KLOC` válidos son?
   - **Solución:** Comentarios y blancos se ignoran $\implies 18{,}500 \div 1{,}000 = \mathbf{18.5\text{ KLOC}}$.

### Serie 2: Productividad (`LOC/PM`), Costos (`$/LOC`, `$/KLOC`) y Defectos (`Errores/KLOC`)
7. *(Nivel 1 — Muy fácil)* Un dev escribe `2,000 LOC` en `1 PM`. ¿Productividad?
   - **Solución:** $2{,}000 \div 1 = \mathbf{2{,}000\text{ LOC/PM}}$.
8. *(Nivel 1 — Muy fácil)* Un sistema de `5 KLOC` tuvo `10 errores`. ¿Cuántos `Errores/KLOC`?
   - **Solución:** $10 \div 5 = \mathbf{2\text{ errores/KLOC}}$.
9. *(Nivel 2 — Paso previo)* Se entregan `12,000 LOC` con esfuerzo de `4 PM`. Halla `LOC/PM`.
   - **Solución:** $12{,}000 \div 4 = \mathbf{3{,}000\text{ LOC/PM}}$.
10. *(Nivel 2 — Costo)* Un módulo de `10,000 LOC` costó `$15,000`. Halla `Costo/LOC` y `Costo/KLOC`.
    - **Solución:** `$/LOC` = $\$15{,}000 \div 10{,}000 = \mathbf{\$1.50/\text{LOC}}$ · `10,000 LOC = 10 KLOC` $\implies$ `$/KLOC` = $\$15{,}000 \div 10 = \mathbf{\$1{,}500/\text{KLOC}}$.
11. *(Nivel 3 — Conversión + densidad)* En `15,000 LOC` hubo `45 errores`. Halla `Errores/KLOC`.
    - **Solución:** `15,000 LOC = 15 KLOC` $\implies 45 \div 15 = \mathbf{3.0\text{ errores/KLOC}}$. *(No dividir por 15,000)*.
12. *(Nivel 4 — Inverso examen)* Equipo rinde `1,500 LOC/PM`, trabaja `8 PM` y cobra `$1.20/LOC`. Halla `LOC`, `KLOC` y Costo Total.
    - **Solución:** $\text{LOC} = 1{,}500 \times 8 = \mathbf{12{,}000\text{ LOC}}$ ($\mathbf{12\text{ KLOC}}$) $\implies$ Costo = $12{,}000 \times 1.20 = \mathbf{\$14{,}400}$.

### Serie 3: Puntos de Función (`PFNA`, `VAF`, `PFA`) y `FP/PM`
13. *(Nivel 1 — Muy fácil)* Un módulo solo tiene `3 EE Bajas` (peso `×3` c/u). ¿`PFNA`?
    - **Solución:** $3 \times 3 = \mathbf{9\text{ FP}}$.
14. *(Nivel 1 — Muy fácil)* Sistema de `40 FP` y productividad `4 FP/PM`. ¿Cuántos `PM` requiere?
    - **Solución:** $\text{PM} = 40 \div 4 = \mathbf{10\text{ PM}}$.
15. *(Nivel 2 — Uso inverso de `FP/PM`)* Un equipo tiene `6 PM` de presupuesto y rinde `5 FP/PM`. ¿Cuántos `FP` puede construir?
    - **Solución:** $\text{FP} = 6 \times 5 = \mathbf{30\text{ FP}}$.
16. *(Nivel 2 — PM a Calendario)* Proyecto de `150 FP`, equipo rinde `5 FP/PM` y hay `6 personas`. ¿Esfuerzo (`PM`) y `Meses`?
    - **Solución:** $\text{PM} = 150 \div 5 = \mathbf{30\text{ PM}}$ $\implies$ $\text{Meses} = 30 \div 6 = \mathbf{5\text{ meses}}$.
17. *(Nivel 3 — PFNA completo)* Calcula `PFNA`: `4 EE Medias (×4)`, `3 SE Altas (×7)`, `5 CE Bajas (×3)`, `2 ALI Medios (×10)`, `1 AIE Alta (×10)`.
    - **Solución:** $(4\times4)+(3\times7)+(5\times3)+(2\times10)+(1\times10) = 16+21+15+20+10 = \mathbf{82\text{ FP}}$.
18. *(Nivel 4 — Ajuste VAF + PFA)* Si $\text{PFNA} = 100$ y $\sum F_i = 45$, calcula `VAF` y `PFA`.
    - **Solución:** $\text{VAF} = 0.65 + (0.01 \times 45) = \mathbf{1.10} \implies \text{PFA} = 100 \times 1.10 = \mathbf{110\text{ FP}}$.

### Serie 4: Ley de Brooks (`C`) y Disponibilidad (`MTTF / MTTR / SLA`)
19. *(Nivel 1 — Muy fácil)* Un equipo de `3` personas. ¿Cuántos canales de comunicación hay con $C = \frac{n(n-1)}{2}$?
    - **Solución:** $C = \frac{3 \times 2}{2} = \mathbf{3\text{ canales}}$.
20. *(Nivel 2 — Equipo mediano)* Sube a `5` personas. ¿Cuántos canales hay?
    - **Solución:** $C = \frac{5 \times 4}{2} = \mathbf{10\text{ canales}}$.
21. *(Nivel 3 — Brooks en examen)* Un equipo de `7` integrantes. ¿Cuántos canales existen?
    - **Solución:** $C = \frac{7 \times 6}{2} = \mathbf{21\text{ canales}}$. *(Trampa clásica: olvidar dividir entre 2 y poner 42)*.
22. *(Nivel 1 — Muy fácil Disponibilidad)* Servidor con `MTTF = 99 h` y `MTTR = 1 h`. ¿Disponibilidad $A$?
    - **Solución:** $A = \frac{99}{99 + 1} = \frac{99}{100} = \mathbf{99\%}$.
23. *(Nivel 2 — Disponibilidad en horas)* `MTTF = 198 h`, `MTTR = 2 h`. ¿Disponibilidad $A$?
    - **Solución:** $A = \frac{198}{198 + 2} = \frac{198}{200} = \mathbf{99\%}$.
24. *(Nivel 4 — Trampa minutos → horas)* `MTTF = 480 h`, `MTTR = 30 min`. Halla $A$.
    - **Solución:** Primero convierte: $30\text{ min} = \mathbf{0.5\text{ h}}$. Luego $A = \frac{480}{480 + 0.5} = \mathbf{99.90\%}$.

### Serie 5: `PCU` (`PASA + PTSA`), `EDT / h-h`, `COCOMO` y `SLIM`
25. *(Nivel 1 — Muy fácil PCUSA)* `1 Actor Complejo GUI (×3)` y `2 Casos de Uso Simples (×5)`. ¿`PCUSA`?
    - **Solución:** $\text{PASA}=3$, $\text{PTSA}=2\times5=10 \implies \text{PCUSA} = 3+10 = \mathbf{13}$.
26. *(Nivel 2 — PCUSA mixto)* `2 Actores Complejos GUI (×3)`, `1 Actor Simple API (×1)`, `3 CU Simples (×5)` y `2 CU Promedio (×10)`. Halla `PASA`, `PTSA` y `PCUSA`.
    - **Solución:** $\text{PASA}=2(3)+1(1)=\mathbf{7}$; $\text{PTSA}=3(5)+2(10)=\mathbf{35}$; $\text{PCUSA}=7+35=\mathbf{42}$.
27. *(Nivel 3 — PCU completo)* Con $\text{PCUSA} = 100$, $\text{FactorT} = 30$ ($\text{FCT}=0.6+0.01\times 30$) y $\text{FactorA} = 10$ ($\text{FA}=1.4-0.03\times 10$). Halla `PCU`.
    - **Solución:** $\text{FCT}=0.90$, $\text{FA}=1.10 \implies \text{PCU} = 100 \times 0.90 \times 1.10 = \mathbf{99\text{ PCU}}$.
28. *(Nivel 2 — EDT Bottom-Up y `h-h`)* Paquetes: Gestión `25 h-h`, Operativo `45 h-h`, Fiscal `30 h-h`, QA `20 h-h` a `$40/h-h`. ¿Presupuesto total?
    - **Solución:** Total = $25+45+30+20 = \mathbf{120\text{ h-h}}$ $\implies 120 \times \$40 = \mathbf{\$4{,}800}$.
29. *(Nivel 3 — COCOMO Básico Orgánico)* Sistema Orgánico de `10,000 DSI` (`10 KDSI`) con $\text{PM}=2.4(\text{KDSI})^{1.05}$ (dato $10^{1.05}\approx 11.22$). ¿Esfuerzo `PM`?
    - **Solución:** $\text{PM} = 2.4 \times 11.22 = \mathbf{26.93\text{ PM}}$.
30. *(Nivel 4 — Modelo Dinámico SLIM)* Con $T = C \cdot K^{1/3} \cdot t_d^{4/3}$, si entorno es bueno ($C=8{,}000$), esfuerzo $K=8$ personas-año ($8^{1/3}=2$) y plazo $t_d=1$ año: halla $T$ en `LOC` y `KLOC`.
    - **Solución:** $T = 8{,}000 \times 2 \times 1 = \mathbf{16{,}000\text{ LOC}}$ ($\mathbf{16\text{ KLOC}}$).

---

## 4. Cuestionario Escrito de Práctica Rápida (39 Ítems Base + Clave)

*(Nota: en el simulador web tienes **100 retos interactivos** con estos mismos temas más retos adicionales de Drag & Drop, Matching y Selección Múltiple).*

### Parte A: Selección Múltiple
1. **Propósito de escribir "Lo que NO hará el sistema" en el Alcance:** A) Subir precio · **B) Prevenir *Scope Creep*** · C) Quitar pruebas · D) Bajar RAM
2. *(Varias)* **¿Cuáles son RESTRICCIONES externas?** **A) Leyes (Delitos Informáticos/SENIAT)** · **B) Servidores legados** · **C) Presupuesto/fecha tope** · D) Excluir un módulo en v1.0
3. **Recurso más valioso de las 4 "P" (Clase 2):** A) Plataforma · B) Proceso · **C) Personal** · D) Producto
4. *(Varias)* **Equipos en Unidad II:** **A) Funcionales validan reglas de negocio** · **B) Primero modelo organizacional, luego roles** · C) Delegar transfiere responsabilidad · **D) Soporte/QA debe ser preventivo**
5. **Core Bancario crítico exige estructura:** A) Democrática sin líder · **B) Jerárquica** · C) Artesanal · D) Ninguna
6. **Diferencia Hito vs. Tarea:** A) Hito dura 1 sem · **B) Hito = duración 0 y entregable verificable; Tarea = atómica con `h-h`** · C) Tarea sin dueño · D) Iguales
7. *(Varias)* **Costos en Unidad III:** **A) Costo = esfuerzo intelectual** · **B) Comprimir cronograma dispara costo/bugs (Brooks)** · C) 5 Nueves = 5h/sem · **D) Herramientas CASE automatizan el ciclo**
8. **1,500 LOC en C vs 300 LOC con librería refleja:** A) Equipo C mejor · **B) Dependencia del lenguaje y sesgo contra reutilización** · C) Faltan comentarios · D) Error
9. *(Varias)* **Ventajas de FP sobre LOC:** **A) Independiente del lenguaje** · **B) Aplicable desde diseño** · **C) Mide valor al usuario (EE, SE, CE, ALI, AIE)** · D) Exige código compilado
10. **Qué resuelve la Técnica DELFI:** A) Compila sola · **B) Evita presión de autoridad mediante rondas anónimas** · C) Quita requisitos · D) Ignora tiempo

### Parte B: Verdadero o Falso
11. Especificar lo que NO hará el sistema es opcional. (**Falso**)
12. Un Hito consume `h-h` y dura al menos 1 semana. (**Falso**, dura `0` días)
13. Al delegar funciones operativas, la responsabilidad es intransferible. (**Verdadero**)
14. En el conteo LOC se excluyen líneas en blanco y comentarios. (**Verdadero**)
15. Más LOC siempre significa mejor calidad y productividad. (**Falso**)
16. `30 PM` significa obligatoriamente `30 meses calendario`. (**Falso**)
17. La curva de esfuerzo es completamente plana de inicio a fin. (**Falso**, pico en construcción y QA)
18. Modo Rígido COCOMO aplica a restricciones estrictas de HW/SW/normativas. (**Verdadero**)

### Parte C: Matching Rápido
- **U2:** `1. Límites → Qué SÍ/NO hará` · `2. Restricciones → Ley/presupuesto` · `3. Plataforma → HW/IDE/CASE` · `4. Hito → 0 días` · `5. Jerárquica → Banca/médico`
- **U3:** `1. LOC/KLOC → Código÷1,000` · `2. EE → Formularios ingreso` · `3. SE → Reportes procesados` · `4. ALI → Tablas internas` · `5. AIE → API/impresora externa`

### Parte D: Completación por Arrastre
1. Planificación establece **`alcance`**, los **`límites`** frenan **`scope creep`** y las **`restricciones`** son externas.
2. En 4 "P", **`personal`** es más valioso; **`plataforma`** incluye IDEs/CASE; **`representantes funcionales`** validan negocio; banca usa **`jerárquica`**.
3. Un **`hito`** dura **`cero`** días; las **`tareas`** son **`atómicas`**.
4. **`LOC`** excluye **`comentarios`**, se divide entre mil para **`KLOC`**, depende del **`lenguaje`**, y apoya herramientas **`CASE`**.
5. **`Puntos de Función`** miden al usuario sin lenguaje; con **`EDT`** y enfoque **`Bottom-Up`** se suma cada paquete en **`Hombre-Hora`**.
