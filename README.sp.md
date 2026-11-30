[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Plantilla Excel de flujo de caja de construcción y libro automatizado de curva S

<img width="1920" height="828" alt="imagen" src="https://github.com/user-attachments/assets/3dedcabb-bf31-4cc6-8f10-513988fa20ed" />

> **Convierta su calendario de valores (partidas de oferta) y las fechas del proyecto en un pronóstico automatizado de flujo de caja de construcción, un cronograma Gantt y una curva S del proyecto en minutos.** Diseñado para contratistas pequeños y medianos, estimadores y gestores de proyecto que desean bases financieras claras y listas para el cliente en Excel — sin pagar $300+/month por software empresarial complejo.

![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Excel%20%2B%20Free%20Web%20Demo-informational.svg)
![Tool Type](https://img.shields.io/badge/Tool-Construction%20Cash%20Flow%20%26%20S--Curve-success.svg)

> **Empiece probando la lógica de cronograma a efectivo en la demo web gratuita de abajo. ¿Listo para ejecutar proyectos reales sin conexión, mantener registros de auditoría locales y reutilizar la herramienta en cada oferta? Obtenga el libro de Excel completo.**
>
> **🌐 Pruebe la lógica gratis (sandbox web de 2 min)** → [Iniciar la demo web interactiva de flujo de caja de construcción](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
> 
> **📥 Obtenga el libro de Excel completo (.xlsx)** → [Vea todas las funciones y descargue la plantilla Excel reutilizable en Theseus Workshop](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README) *(Compra única · Sin cuotas mensuales de SaaS · Mantenimiento continuo)*

---

## Por qué fallan la mayoría de las hojas de cálculo de flujo de caja de construcción (3 puntos ciegos costosos)

Si alguna vez ganó un proyecto rentable sobre el papel — solo para sentir una repentina escasez de efectivo a mitad de la construcción —, ya se ha topado con la regla más difícil de las finanzas de construcción: **el efectivo sigue al cronograma, no al promedio del calendario.**

Muchos contratistas en crecimiento y gestores de proyecto recientes se apoyan en hojas de cálculo hechas a mano que caen en tres trampas previsibles:

### 1. La trampa del "promedio plano" (Por qué dividir el valor del contrato entre los meses causa escasez de efectivo)
Suponga que gana un **proyecto de $600,000 y 6 meses de duración**. El error habitual es planificar $100,000 de trabajo y facturar cada mes.

En la construcción real, el trabajo nunca ocurre en línea recta — sigue una **curva S de construcción**:
- **Fase inicial (movilización y permisos):** Gasto lento y facturación baja.
- **Fase intermedia (superposición máxima):** Movimiento de tierras, hormigón, estructura e instalaciones MEP en bruto coinciden al mismo tiempo. Un solo mes puede exigir fácilmente **$180,000–$220,000** en mano de obra, subcontratistas y anticipos de materiales.
- **Fase final (acabados y lista de pendientes):** La actividad disminuye hacia el 100% de finalización.

Si pronostica con promedios planos, no verá llegar el **mes pico de efectivo** hasta que las facturas de los subcontratistas ya estén sobre su escritorio.

### 2. La trampa de la "deriva de dos archivos" (cronograma en una hoja, flujo de caja en otra)
En una obra activa, las fechas se deslizan y surgen órdenes de cambio. Cuando su cronograma Gantt vive en un archivo y su pronóstico de flujo de caja en una hoja de cálculo separada, retrasar *"Cimentación"* dos semanas nunca actualiza su curva de flujo de caja mensual. En poco tiempo, su cronograma dice una cosa, su pronóstico de efectivo dice otra, y usted toma decisiones de capital de trabajo con cifras obsoletas.

### 3. La trampa de la "curva suave falsa" (matemáticas ocultas que rompen la confianza del propietario y del prestamista)
Arrastrar fórmulas a lo largo de más de 20 columnas semanales o mensuales es tedioso y frágil. Una celda omitida o un rango roto puede restar silenciosamente $25,000 de su pronóstico — o contar dos veces un hito. El gráfico todavía *parece* una curva S suave, hasta que el propietario, el banco o un revisor del proyecto nota que sus cifras faseadas ya no suman el 100% del contrato.

---

## Cómo resuelve esto este libro (El principio basado en el cronograma)

No necesita Primavera P6, Procore ni un título en contabilidad para solucionar esto. Solo necesita una regla clara: **ingrese sus partidas de oferta y fechas una sola vez, y deje que un único motor de cálculo impulse tanto su cronograma como su curva de flujo de caja.**

```text
Your Bid List (Schedule of Values) + Planned Start & End Dates
                            │
                            ▼
          Automated Schedule-Driven Excel Engine
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  Gantt Schedule      Cash Flow S-Curve    100% Bid Audit
 (When work runs)    (Peak cash periods)  (PASS / CHECK)
```

- **Cero doble entrada:** Cambie una fecha de inicio o un importe de oferta una vez, y el diagrama Gantt, la curva de flujo de caja mensual/semanal y los porcentajes de avance se actualizan al instante.
- **Diseñado para reglas de facturación reales:** Cambie entre **prorrateo lineal** (distribuido uniformemente entre las semanas/meses activos) y **suma global al completar** (liberación del 100% al finalizar la partida) con una sola configuración.
- **Verificación de conciliación automática:** El libro comprueba continuamente que su pronóstico faseado iguala exactamente el total original de la oferta y alcanza una finalización de `100.00%` — lo que le otorga una insignia **`PASS / CHECK`** clara antes de compartir el informe.

---

## Hojas de cálculo manuales frente a este libro de Excel basado en el cronograma

| Lucha diaria del contratista | Hojas de cálculo manuales (DIY) | Este libro basado en el cronograma |
| :--- | :--- | :--- |
| **Escasez sorpresa de capital de trabajo** | Los promedios mensuales planos ocultan cuándo se solapan los oficios pesados. | **Foco en el pico de efectivo:** Resalta automáticamente las semanas o meses exactos con mayor valor y demanda de efectivo. |
| **Desajuste entre cronograma y flujo de caja** | Mover una fecha de inicio rompe el pronóstico financiero hasta que lo corrige manualmente. | **Fuente única de verdad:** El cronograma Gantt y la curva S de flujo de caja extraen dinámicamente de la misma tabla de partidas de oferta. |
| **Reconstruir columnas para cada proyecto nuevo** | Copiar y pegar fórmulas para trabajos de 12 semanas frente a 18 meses pierde horas. | **Línea de tiempo autoexpansible:** Cambia limpiamente entre vistas semanal y mensual y se ajusta automáticamente a las fechas de su proyecto. |
| **Errores matemáticos embarazosos en reuniones** | Los gráficos suaves pueden ocultar sumas rotas o partidas de oferta omitidas. | **Estado de auditoría integrado:** Verifica automáticamente el total de la oferta frente al total del pronóstico y marca las desviaciones antes de enviarlo. |
| **Adivinar el avance físico (%)** | Seguir el porcentaje de finalización planificado requiere una hoja de ponderación manual separada. | **Avance ponderado automáticamente:** Convierte los valores en dólares de cada período en avance planificado acumulado (de `0%` a `100%`) automáticamente. |
| **Pagar por software empresarial inflado** | Suscripciones de $300–$1,000+/month con funciones que los equipos pequeños nunca usan. | **Excel sencillo y económico:** Pague una vez, abra en Microsoft Excel y obtenga resultados listos para el cliente en minutos. |

---

## De la hoja de oferta bruta a la curva S lista para el cliente en 4 pasos

Sin macros que combatir, sin fórmulas que escribir y sin una curva de aprendizaje pronunciada:

1. **Configure los conceptos básicos de su proyecto (`00_CONFIG`)**  
   Elija su símbolo de moneda, la escala temporal (**semanal** o **mensual**) y la regla de asignación (**prorrateo lineal** frente a **suma global al completar**).

2. **Pegue sus partidas de oferta y fechas (`01_INPUT`)**  
   Inserte su calendario de valores: *código de partida, descripción, importe del contrato, fecha de inicio prevista* y *fecha de finalización prevista*. La validación integrada de filas detecta de inmediato las fechas faltantes o los errores tipográficos antes de que afecten sus cifras.

3. **Revise su cronograma y curva S generados automáticamente (`03_MODULE_A` y `04_MODULE_B`)**  
   - **Módulo A (vista de cronograma y Gantt):** Visualiza las ventanas activas de los oficios junto con el avance planificado semanal/mensual (%).
   - **Módulo B (vista de flujo de caja y curva S):** Resume el valor total del contrato, la duración del proyecto, el **requerimiento de efectivo en el período pico** y las tablas acumuladas de curva S listas para la revisión de la dirección o del prestamista.

4. **Verifique `Audit: PASS` y reutilícelo en su próxima oferta**  
   Confirme que su estado de conciliación está en verde, guarde una copia limpia de la línea base para los registros de su proyecto y reutilice la plantilla maestra en cada estimación futura.

---

## Demo web gratuita frente al libro de Excel completo y reutilizable (.xlsx)

¿No está seguro de que el flujo de trabajo se ajuste a su proyecto? Pruebe la lógica ahora y luego decida si desea el libro de Excel completo sin conexión para el uso diario.

| Característica | Demo de aplicación web gratuita | Vista previa del diseño en Google Sheets | Libro de Excel completo (`.xlsx`) |
| :--- | :--- | :--- | :--- |
| **Ideal para** | Probar el concepto de curva S en 2 minutos | Vistazo rápido a pestañas y diseño | Ofertas reales, proyectos activos e informes para clientes/prestamistas |
| **Guardar y reutilizar proyectos ilimitados** | Solo sesión del navegador | Vista previa de solo lectura | **Sí — copias locales de proyectos ilimitadas** |
| **Privacidad de datos 100% sin conexión** | Se ejecuta en el navegador | Vista previa en la nube | **Sí — los precios de oferta permanecen en su PC** |
| **Motor completo de matrices dinámicas** | Versión web simplificada | Vista previa estática* | **Fórmulas nativas de Excel completas y controles de auditoría** |
| **Impresiones de Gantt y curva S listas para el cliente** | Vista básica | Solo vista previa | **Sí — formateado para propietarios, bancos y preparación AIA** |
| **Precio y actualizaciones** | Gratis | Gratis | **Compra única · Corrección de errores y actualizaciones continuas** |

- **🌐 Pruebe la demo web gratuita:** [Iniciar sandbox del navegador](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
- **👀 Vista previa del diseño de la hoja:** [Ver vista previa de solo lectura en Google Sheets](https://docs.google.com/spreadsheets/d/1cosaKeNFCte7ThkHfIxc985elPG_3twP/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)
  > *\*Nota de compatibilidad: Como el libro `.xlsx` real utiliza las funciones modernas de matrices dinámicas de Microsoft Excel (`MAKEARRAY`, `SCAN`, `LET`, `HSTACK`) para que nunca tenga que arrastrar fórmulas manualmente, Google Sheets puede mostrar `#NAME?` en la vista previa de solo lectura. Se trata estrictamente de una limitación de la vista previa de Google Sheets — todas las fórmulas se calculan correctamente en Microsoft Excel (365 / 2021+).*
- **📥 ¿Listo para proyectos reales?** → **[Obtenga el libro de Excel completo de flujo de caja de construcción (.xlsx)](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README)**

---

## Para quién está diseñada esta plantilla

Este libro está diseñado para personas que desempeñan múltiples roles en proyectos de construcción reales — donde verse organizado, proteger el flujo de caja y tomar decisiones rápidas importa más que dominar software empresarial:

- **Contratistas generales pequeños y medianos:** Pronostique los pagos a subcontratistas frente a las facturaciones de avance esperadas para conocer sus necesidades exactas de capital de trabajo con semanas de antelación.
- **Gestores de proyecto de construcción nuevos y en crecimiento:** Llegue a las reuniones con el propietario, el superintendente o el banco con un cronograma Gantt y una curva S de flujo de caja limpios y conciliados — sin pasar el fin de semana luchando con fórmulas de Excel.
- **Estimadores y equipos de preconstrucción:** Sometan a prueba de estrés si la curva de flujo de caja de una oferta es sostenible *antes* de firmar el contrato.
- **Propietarios, prestamistas y revisores de proyectos:** Verifique que el cronograma presentado por el contratista realmente concuerda con el 100% del calendario de valores.

> **Comprobación honesta del alcance:** Esta herramienta está deliberadamente enfocada — un proyecto, una fuente de partidas de oferta, un motor de cálculo y dos paneles de gestión claros. **No** está pensada para sustituir suites contables completas (como QuickBooks/Sage) ni planificadores empresariales pesados (como Primavera P6). Salva la distancia práctica entre ambos para que obtenga respuestas fiables en 10 minutos en lugar de 10 semanas.

---

## Acerca de Theseus Workshop

**Theseus Workshop** crea kits de herramientas de decisión en Excel prácticos y listos para usar para pequeñas y medianas empresas.

Nuestra filosofía es simple: **no debería tener que pagar miles de dólares al año por software empresarial inflado solo para resolver una decisión comercial clara y cotidiana.** Cada libro de nuestro catálogo está diseñado para ser:
- **Rápido de adoptar:** Pegue sus cifras reales y obtenga resultados listos para decidir de inmediato.
- **Económico:** Pague una vez por una herramienta que se amortiza en su primer proyecto.
- **Diseñado para durar:** Mantenido, refinado y corregido activamente según comentarios reales de usuarios.

La pregunta central detrás de cada herramienta que creamos:
> **¿Qué información debe estar en un solo lugar claro para que pueda tomar su próxima decisión comercial con confianza?**

---

## Detalles técnicos y transparencia de fórmulas

<details>
<summary>Bajo el capó: arquitectura del libro, fórmulas de matrices dinámicas y lógica de auditoría (para profesionales de Excel y revisores)</summary>

### Arquitectura del libro

El libro utiliza una **arquitectura 1-1-2**:

- **1 capa de entrada** — `01_INPUT`
- **1 motor de cálculo** — `02_ENGINE`
- **2 vistas de presentación** — `03_MODULE_A` y `04_MODULE_B`
- **1 capa de configuración/control** — `00_CONFIG`

El principio de diseño central es que el motor de cálculo actúa como la **fuente única de verdad (SSOT)** del modelo de proyecto faseado en el tiempo. Los módulos A y B no reconstruyen de forma independiente el cronograma ni la curva de flujo de caja; consumen las salidas del motor.

```text
                    External Bid / Schedule Data
                              │
                              ▼
                 ┌──────────────────────────┐
                 │       01_INPUT           │
                 │   Bid Items & Dates      │
                 └────────────┬─────────────┘
                              │
                              │ referenced
                              ▼
        ┌───────────────────────────────────────────┐
        │                02_ENGINE                   │
        │                                             │
        │  Unified Timeline                           │
        │  Time-Phased Allocation                     │
        │  Progress Aggregation                       │
        │  Reconciliation & Integrity Checks          │
        └───────────────────┬─────────────────────────┘
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
       ┌──────────────────┐   ┌─────────────────────┐
       │ 03_MODULE_A      │   │ 04_MODULE_B         │
       │ Schedule / Gantt │   │ Value / Cash Curve  │
       │ Planned Progress │   │ Period Value / S    │
       └──────────────────┘   └─────────────────────┘

                 ▲
                 │
       ┌─────────┴─────────┐
       │    00_CONFIG      │
       │ Currency          │
       │ Time Scale        │
       │ Allocation Rule   │
       │ Tolerance         │
       │ Warning Limit     │
       └───────────────────┘
```

### Capas del libro

| Hoja | Función | Usuario principal | Responsabilidad central |
| :--- | :--- | :--- | :--- |
| `00_CONFIG` | Capa de control | Encargado del modelo / analista | Parámetros centrales y umbrales de auditoría |
| `01_INPUT` | Capa de entrada de datos | Gestor de proyecto / estimador | Metadatos del proyecto y cronograma de partidas |
| `02_ENGINE` | Capa de cálculo | Backend protegido | Línea de tiempo, matriz de asignación, agregación, conciliación |
| `03_MODULE_A` | Capa de presentación | Gestor de proyecto / superintendente / revisor DOT | Cronograma y vista de avance estilo Gantt |
| `04_MODULE_B` | Capa de presentación | Dirección / propietario / finanzas | Valor planificado, período pico y vista de curva S |

El plano original separa explícitamente estas cinco hojas para evitar la contaminación entre capas y la duplicación de datos.

### Flujo de datos principal

El modelo sigue una canalización unidireccional:

```text
Configuration
     │
     ▼
Input & Validation
     │
     ▼
Timeline Generation
     │
     ▼
Item x Period Allocation Matrix
     │
     ├───────────────┐
     ▼               ▼
Progress View     Cash/Value View
     │               │
     └───────┬───────┘
             ▼
       Audit / Reconciliation
```

La capa de entrada contiene los metadatos del proyecto y la información de las partidas de oferta. Cada fila de entrada se valida antes de pasar a la capa de cálculo. Luego, el motor determina la línea de tiempo global del proyecto y asigna el valor contractual de cada partida a los períodos activos según la regla de asignación configurada.

### `00_CONFIG` — Capa de control

La capa de configuración centraliza cinco parámetros del modelo:

| Parámetro | Propósito | Ejemplo |
| :--- | :--- | :--- |
| `CFG_CURRENCY` | Símbolo de moneda para informes | `$` |
| `CFG_TIME_SCALE` | Granularidad de la línea de tiempo | `Weekly` |
| `CFG_ALLOC_RULE` | Método de faseación temporal | `1` |
| `CFG_ROUND_TOLER` | Tolerancia de conciliación | `0.01` |
| `CFG_WARN_LIMIT` | Umbral de advertencia | `0.00` |

El principio de diseño es evitar incrustar constantes de negocio en las fórmulas posteriores. En su lugar, los valores de configuración se referencian desde la capa de control.

### `01_INPUT` — Entrada del proyecto y de partidas de oferta

La hoja de entrada es la interfaz de operación habitual.

Los metadatos a nivel de proyecto incluyen:

- `Project_Name`
- `Contract_Number`
- `County_Location`
- `Contractor_Name`
- `Schedule_Data_Date`

La tabla de partidas de oferta contiene:

- `Bid_Item_Code`
- `Bid_Item_Description`
- `Bid_Item_Amount`
- `Planned_Start_Date`
- `Planned_Completion_Date`
- `Manual_Weight_Pct`

El sistema deduce entonces:

- `Calculated_Duration_Days`
- `Calculated_Weight_Pct`
- `Row_Validation_Status`

La ponderación manual es opcional. Cuando se deja en blanco, el modelo deduce la ponderación efectiva del valor de la partida de oferta.

### Validación de entrada

La capa de validación a nivel de fila comprueba:

```text
Missing description
        │
        ├── FAIL -> "Item description missing"
        │
Valid amount?
        │
        ├── FAIL -> "Amount must be > 0"
        │
Valid dates?
        │
        ├── FAIL -> "Start/end date missing"
        │
Completion >= Start?
        │
        ├── FAIL -> "Completion before start"
        │
        ▼
      PASS
```

Esto evita que las filas mal formadas se propaguen silenciosamente a la matriz de cálculo faseado.

### `02_ENGINE` — Fuente de cálculo única

El motor de cálculo realiza cuatro funciones principales:

1. Determinar la fecha de inicio planificada más temprana del proyecto.
2. Determinar la fecha de finalización planificada más tardía del proyecto.
3. Generar la línea de tiempo semanal o mensual del proyecto.
4. Asignar cada partida de oferta válida a los períodos resultantes.

También agrega los valores de los períodos, calcula los valores acumulados y los porcentajes de avance, y mantiene los controles de conciliación.

Las salidas resultantes del motor incluyen:

```text
Project_Min_Start
Project_Max_Finish
Project_Total_Periods

Timeline_Period_Index
Timeline_Period_Start
Timeline_Period_End

Period_Total_Planned_Value
Period_Total_Planned_Weight

Cumulative_Planned_Value
Cumulative_Progress_Pct

Audit_Bid_Total
Audit_Engine_Total
Audit_Variance_Amount
Audit_Final_Pct
Audit_System_Status
```

### Generación dinámica de la línea de tiempo

La línea de tiempo del proyecto se genera horizontalmente mediante matrices dinámicas.

```excel
=SEQUENCE(1, $C$3, 1, 1)
```

Luego, la fecha de inicio de cada período se deriva de la escala de tiempo configurada:

```excel
=LET(
    p_seq, I8#,
    scale, '00_CONFIG'!$C$4,
    IF(
        scale="Weekly",
        $B$3 + (p_seq - 1) * 7,
        EDATE(DATE(YEAR($B$3), MONTH($B$3), 1), p_seq - 1)
    )
)
```

Los períodos semanales usan incrementos de siete días y los mensuales avanzan por mes calendario. Las fechas de fin de período se derivan luego usando `+6` días para períodos semanales o `EOMONTH` para los mensuales.

### Asignación faseada en el tiempo

Cada partida de oferta se evalúa frente a cada período del proyecto mediante lógica de superposición de intervalos.

Para una partida de oferta:

```text
Item Start ───────────────────── Item Finish
                 │
                 │ overlap
                 ▼
Period Start ─────────────── Period End
```

Un período se considera activo cuando:

```text
Period End   >= Item Start
AND
Period Start <= Item Finish
```

El motor cuenta el número de períodos activos para cada partida y usa ese número como denominador para la asignación lineal.

Se admiten dos reglas de asignación:

**Regla 1 — Prorrateo lineal**

```text
Period Allocation = Bid Item Amount / Number of Active Periods
```

**Regla 2 — Suma global al completar**

```text
If the item's completion date falls within the period:
    Period Allocation = 100% of Item Amount
Otherwise:
    Period Allocation = 0
```

La regla de asignación se controla centralmente mediante `CFG_ALLOC_RULE`.

### Matriz de asignación bidimensional

El motor principal usa `MAKEARRAY` para construir la matriz partida por período.

Conceptualmente:

```text
                         Project Period
                 W1       W2       W3       W4
              ┌────────┬────────┬────────┬────────┐
Item 001      │ value  │ value  │ value  │   0    │
              ├────────┼────────┼────────┼────────┤
Item 002      │   0    │ value  │ value  │ value  │
              ├────────┼────────┼────────┼────────┤
Item 003      │ value  │ value  │   0    │   0    │
              └────────┴────────┴────────┴────────┘
```

La implementación real determina dinámicamente el número de filas y columnas a partir de las matrices de entrada y de la línea de tiempo, evitando la expansión manual de fórmulas.

### Agregación por período

Una vez existe la matriz partida por período, el motor agrega cada columna al valor planificado total del proyecto para ese período.

```excel
=LET(
    n_cols, COLUMNS(I8#),
    n_rows, ROWS(A17#),
    matrix, TAKE(
        I17:INDEX(17:1048576, 17+n_rows-1, 9+n_cols-1),
        n_rows,
        n_cols
    ),
    BYCOL(matrix, LAMBDA(col, SUM(col)))
)
```

Luego, los valores de período resultantes se normalizan frente al valor total del contrato para derivar la contribución de avance planificado del período.

### Datos acumulados de la curva S

El valor planificado acumulado se genera con `SCAN`:

```excel
=LET(
    p_vals, I11#,
    SCAN(0, p_vals, LAMBDA(prev, curr, prev + curr))
)
```

Luego, el avance planificado acumulado se calcula dividiendo el valor planificado acumulado entre el valor total del contrato:

```excel
=LET(
    cum_vals, I13#,
    total_val, $B$6,
    IF(total_val>0, cum_vals / total_val, 0)
)
```

Esto produce los datos subyacentes para las curvas S acumuladas del proyecto de valor planificado y avance planificado.

### `03_MODULE_A` — Vista de cronograma / Gantt

El módulo A convierte el cronograma faseado del motor en una presentación orientada a la construcción.

Contiene:

- encabezados de proyecto y contrato;
- fecha de los datos;
- estado de auditoría;
- línea de tiempo de períodos;
- avance planificado del período;
- avance planificado acumulado;
- cronograma de partidas de oferta;
- barras Gantt dinámicas.

La visualización Gantt se genera como una matriz de texto dinámica en lugar de una colección de objetos de dibujo colocados manualmente.

La lógica de renderizado principal es conceptualmente:

```text
If Period overlaps Item Schedule:
    render Gantt block
Otherwise:
    render blank
```

La matriz resultante se expande verticalmente con partidas de oferta adicionales y horizontalmente con períodos de proyecto adicionales.

### `04_MODULE_B` — Vista de valor planificado / curva de flujo de caja

El módulo B es la vista financiera orientada a la dirección.

Sus KPI principales son:

- Valor total del contrato
- Duración del proyecto
- Valor planificado del período pico
- Estado de salud de la auditoría

Su tabla de informes detallada contiene:

- etiqueta del período;
- rango de fechas del período;
- valor planificado del período;
- valor planificado acumulado;
- porcentaje planificado acumulado.

La salida horizontal del motor se transforma en una tabla de gestión vertical para que pueda leerse con mayor naturalidad, exportarse o utilizarse como fuente de un gráfico.

### Transformación dinámica de informes

La tabla de informes del módulo B utiliza una sola construcción de matriz dinámica:

```excel
=LET(
    p_seq, TRANSPOSE('02_ENGINE'!$I$8#),
    p_starts, TRANSPOSE('02_ENGINE'!$I$9#),
    p_ends, TRANSPOSE('02_ENGINE'!$I$10#),
    period_vals, TRANSPOSE('02_ENGINE'!$I$11#),
    cum_vals, TRANSPOSE('02_ENGINE'!$I$13#),
    cum_pcts, TRANSPOSE('02_ENGINE'!$I$14#),
    p_labels, "Week " & p_seq,
    date_ranges,
        TEXT(p_starts, "yyyy-mm-dd")
        & " ~ "
        & TEXT(p_ends, "yyyy-mm-dd"),
    HSTACK(
        p_labels,
        date_ranges,
        period_vals,
        cum_vals,
        cum_pcts
    )
)
```

Esto mantiene el informe de gestión sincronizado con la línea de tiempo subyacente del proyecto, en lugar de requerir una tabla de informes mantenida por separado.

### Arquitectura de auditoría

El modelo trata la conciliación como parte del cálculo y no como una revisión manual final.

El invariante principal es:

```text
Original Bid Total = Time-Phased Engine Total
```

El modelo espera además que el avance planificado acumulado converja a `100.00%`.

```text
                    ┌───────────────────────┐
                    │ Original Bid Total    │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Time-Phased Total     │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Variance within       │
                    │ configured tolerance? │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Final cumulative      │
                    │ progress = 100%?      │
                    └──────────┬────────────┘
                               │
                     ┌─────────┴─────────┐
                     ▼                   ▼
                  PASS                 CHECK
```

El indicador de estado central combina la prueba de conciliación de valor con la prueba de convergencia del avance final.

### Mapa de dependencias del libro

```text
00_CONFIG
    │
    ├── Currency
    ├── Time Scale
    ├── Allocation Rule
    ├── Reconciliation Tolerance
    └── Warning Threshold
             │
             ▼
01_INPUT
    │
    ├── Project Metadata
    └── Bid Items
             │
             ▼
02_ENGINE
    │
    ├── Global Dates
    ├── Timeline
    ├── Active Period Counts
    ├── Allocation Matrix
    ├── Period Planned Value
    ├── Cumulative Value
    ├── Cumulative Progress
    └── Audit Status
             │
       ┌─────┴─────┐
       ▼           ▼
03_MODULE_A   04_MODULE_B
 Schedule      Planned Value
 Gantt         Cash Curve
 Progress      S-Curve
```

</details>

---

## Complete su kit de herramientas de decisión para construcción

El pronóstico de flujo de caja es solo un paso para gestionar proyectos rentables. Explore otras plantillas Excel ligeras y listas para usar en nuestra serie **Construcción y operaciones de proyectos**:

- **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — *¿Cuál es un precio de oferta defendible y auditable para este proyecto MEP comercial?* — Estime y siga los costos de proyectos MEP comerciales desde el cómputo hasta la presentación final de la oferta.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — *¿Podrá mi cuadrilla actual manejar la carga de trabajo cuando las fechas del proyecto se desplacen y se solapen?* — Pronostique la demanda de cuadrillas y las brechas de personal en un horizonte de 12 meses para apoyar la planificación de capacidad en campo.
- **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — *¿Qué proyectos activos se desvían en costo de mano de obra o margen?* — Analice la asignación de costos de mano de obra y la rentabilidad en carteras de proyectos activos.
- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — *¿Estamos consumiendo las horas contratadas más rápido de lo previsto antes de que las horas extras se descontrolen?* — Consolide el gasto de nóminas, las horas contratadas, las tasas de horas extras y la utilización de la fuerza laboral.

<details>
<summary>Explore más kits de herramientas de decisión para PYMES de Theseus Workshop (operaciones, finanzas, hostelería y propiedad)</summary>

- **[Caf-audit-tool-for-efficient-reviews](https://github.com/HyVoid/Caf-audit-tool-for-efficient-reviews)** — ¿Qué dimensión operativa cuesta más ingresos y exige la fuga financiera una intervención inmediata? — Convierta observaciones estructuradas de cafetería en una puntuación diagnóstica ponderada, una estimación de la fuga financiera y una lista priorizada de acciones correctivas.
- **[Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit](https://github.com/HyVoid/Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit)** — ¿El menú tiene precios coherentes en todas las combinaciones de complementos y tamaños, o hay errores de precios ocultos a punto de aparecer? — Centralice la configuración del menú del restaurante, las reglas de precios de complementos y los datos del menú listos para POS en una única fuente de verdad gobernada.
- **[wedding-planner](https://github.com/HyVoid/wedding-planner)** — ¿Qué tareas, costos y cronogramas de planificación de bodas necesitan coordinación? — Coordine la gestión de proveedores, el seguimiento de tareas y el control presupuestario en los flujos de planificación de bodas.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — ¿Se está utilizando la capacidad laboral de forma eficiente o la operación necesita otro personal o programación? — Transforme los planes de producción y los datos de mano de obra en utilización de capacidad, asignación de costos laborales y decisiones de dotación.
- **[cin7-excel-reporting-template](https://github.com/HyVoid/cin7-excel-reporting-template)** — ¿Qué dicen los datos operativos de Cin7 sobre el rendimiento empresarial? — Traduzca los datos de inventario y operaciones de Cin7 en percepciones accionables del rendimiento empresarial.
- **[employee-performance-dashboard-excel](https://github.com/HyVoid/employee-performance-dashboard-excel)** — ¿Qué empleados y proyectos corren riesgo de fallar en la entrega y dónde debe intervenir la dirección antes de que venzan los plazos? — Conecte la planificación anual del trabajo, el seguimiento de la ejecución, la evaluación ponderada del desempeño y los informes de gestión en un flujo operativo continuo.
- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — ¿Qué unidades pierden ingresos por vacancia no detectada y qué rotaciones requieren acción inmediata? — Transforme los registros de reservas en estado de ocupación en vivo, inteligencia de vacancia y alertas operativas en toda una cartera de alquiler.
- **[warehouse-billing-excel-template](https://github.com/HyVoid/warehouse-billing-excel-template)** — ¿Son exactos los cargos de facturación del almacén y se pueden rastrear hasta los registros operativos subyacentes? — Calcule los cargos de almacenamiento, manipulación y transporte en estados de facturación al cliente auditables.
- **[landed-cost-calculator-excel](https://github.com/HyVoid/landed-cost-calculator-excel)** — ¿Por qué el costo de importación por SKU de mi ERP difiere de la API del transitario y qué método de asignación causa la erosión del margen? — Concilie y compare los cálculos de costo de importación con una plantilla profesional para rastrear las diferencias de asignación por SKU hasta su lógica contable subyacente.
- **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — ¿Se están asignando correctamente los fondos de la HOA y vamos por buen camino con el presupuesto? — Clasifique las transacciones y genere informes de desviación presupuestaria para la gestión financiera de la HOA.
- **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — ¿Cuál es el costo total real de ser propietario de una vivienda, incluidos todos los gastos ocultos? — Calcule el costo total de la propiedad integrando la hipoteca, los servicios públicos, el mantenimiento y las mejoras de capital.
- **[shop-floor-mrp-kanban-excel-system](https://github.com/HyVoid/shop-floor-mrp-kanban-excel-system)** — ¿Funcionará nuestro cronograma de soldadura por turno sin escasez de materiales que detenga la línea? — Calcule los requerimientos de materiales basados en BOM y las señales de reposición Kanban a partir de los cronogramas de producción por turno.

</details>

---

## Preguntas, informes de errores y actualizaciones del producto

Mantenemos activamente el **Schedule-Driven Construction Cash Curve Workbook** para corregir casos límite y mantener cada fórmula confiable en proyectos reales. Utilice los canales siguientes para que los defectos reproducibles permanezcan separados de las preguntas generales y las ideas de mejoras:

- **Informe de un problema técnico reproducible:** [Abrir un informe de error](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook/issues/new?template=bug-report.yml). Incluya el flujo de trabajo afectado, la versión de Excel y los pasos para reproducirlo.
- **Haga una pregunta de uso:** [Preguntas y respuestas de la comunidad de Theseus Workshop](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions).
- **Sugerir una mejora o analizar un caso de uso:** [Compartir una idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas).
- **Seguir los anuncios del producto y las actualizaciones de versión:** [Actualizaciones del producto](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates).

### Privacidad y ejemplos seguros

No publique información comercial confidencial de clientes, proveedores, empleados, propietarios, viajeros, inquilinos, transacciones, reservas, pagos u otros asuntos en Issues o Discussions públicas de GitHub. No adjunte exportaciones contables sin censurar, extractos bancarios, facturas, contratos, documentos de identidad, credenciales ni conjuntos de datos operativos completos.

Utilice ejemplos sintéticos siempre que sea posible. Si es necesario un ejemplo real, elimine los identificadores directos e indirectos y los valores comercialmente sensibles. Por lo general, bastan los nombres de columnas, las filas de ejemplo inventadas, los recuentos aproximados de filas, los mensajes de error exactos y los resultados esperados frente a los reales para reproducir un problema.

Para cualquier demo gratuita basada en navegador, no cargue datos de producción hasta que haya revisado de forma independiente la información actual de privacidad y tratamiento de datos de la demo y haya confirmado que su uso es apropiado. Este README no afirma que los datos del navegador se procesen solo en su dispositivo ni que nunca se transmitan o conserven.

## Licencia

Este repositorio (documentación y código fuente de la demo web abierta) se publica bajo **Apache License 2.0**. Consulte el archivo [`LICENSE`](LICENSE) para ver el texto completo de la licencia.
