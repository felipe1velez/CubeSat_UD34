# CubeSat UD34 — Hardware Electrónico (1U)

Repositorio oficial del diseño electrónico del nanosatélite académico **CubeSat UD34 (formato 1U)**, desarrollado en el **Laboratorio de Diseño de Productos Electrónicos** del Departamento de Ingeniería Electrónica y de Telecomunicaciones, Facultad de Ingeniería, **Universidad de Antioquia** (semestre 2026-2).

## Descripción de la Misión
El CubeSat UD34 es un nanosatélite 1U ($10\,\text{cm} \times 10\,\text{cm} \times 10\,\text{cm}$) orientado a la adquisición de imágenes multiespectrales de regiones productoras de café en Colombia y su transmisión hacia una estación terrestre de referencia en Medellín. El diseño toma como referencia una órbita terrestre baja (LEO) circular, heliosíncrona a $550\,\text{km}$ de altitud, con una vida útil nominal de 6 meses y sin sistema de propulsión.

---

## Tarjeta Asignada: PCB 1 — EPS (Electrical Power System)
Este repositorio contiene el desarrollo detallado del **Subsistema de Potencia y Distribución Eléctrica (PCB 1: EPS)**, encargado de la captación, almacenamiento, regulación, protección y telemetría de energía de todo el satélite:

* **Captación Solar (MPPT):** 3 canales independientes de seguimiento del punto de máxima potencia basados en el controlador Buck-Boost **TI `BQ25798RQMR`** (`02_MPPT_Channel.SchDoc`, diseño jerárquico multicanal).
* **Gestión y Protección de Batería (BMS 2S):** Supervisión de paquete Li-Ion 2S ($7{,}4\,\text{V}$ nominal / $8{,}4\,\text{V}$ máx.) mediante **TI `BQ76905RGRR`**, interruptores de inhibición (*Deployment/RBF Inhibits*) y protección térmica con **TI `TMP302BDRLR`** (`03_Battery_BMS_Inhibits.SchDoc`).
* **Regulación DC-DC:** Convertidores Buck síncronos **TI `TPS54302DDCR`** para generación de los rieles regulados de $3{,}3\,\text{V}$ (`3V3_REG`) y $5{,}0\,\text{V}$ (`5V0_REG`) (`04_POWER_REGULATION.SchDoc`).
* **Distribución y Protección de Cargas:** Conmutación y limitación de corriente contra *latch-up* (SEL) mediante fusibles electrónicos (*eFuses*) **TI `TPS25942ARVCR`** (`05_Load_Switches.SchDoc`).
* **Telemetría y Housekeeping ($\text{I}^2\text{C}$):** Medición triple de corriente y voltaje con dos monitores **TI `INA3221AIRGVR`**, adquisición de termistores NTC mediante el ADC de 12 bits **TI `ADS7828E`** y control de habilitación de cargas con el expansor GPIO **TI `TCA9534PWR`** (`06_Telemetry_Housekeeping.SchDoc`).
* **Interfaces Inter-Tarjeta:** Conectores de potencia, bus $\text{I}^2\text{C}$ y puntos de prueba (`07_Connectors_TestPoints.SchDoc`).

---

## Integrantes y Herramientas
* **Integrante(s):** Duván Felipe Vélez Restrepo (`@felipe1velez`)
* **Herramienta EDA:** Altium Designer (con bibliotecas integradas de *Manufacturer Part Search* y gestión de BOM).
* **Control de Versiones:** Git / GitHub (`https://github.com/felipe1velez/CubeSat_UD34`).

---

## Estructura del Repositorio

```text
CubeSat_UD34/
├── README.md                                  # Documentación general e instrucciones de apertura
├── Datasheets/                                # Hojas de datos (PDF) y notas de aplicación de componentes
├── Practica_3/                                # Requisitos, especificaciones, arquitectura y presupuestos
│   ├── Informe_P3_CubeSat_UD34.pdf
│   ├── Presupuestos_Matrices_CubeSat_UD34.xlsx
│   └── Diagramas_Editables/
├── Practica_4/                                # Diseño electrónico detallado y captura esquemática (PCB 1)
│   ├── Altium_EPS_P4/                         # Proyecto nativo (.PrjPcb), hojas (.SchDoc) y librerías (.SchLib/.PcbLib)
│   ├── Esquematicos_PCB1_EPS_P4.pdf           # Esquemáticos jerárquicos exportados en PDF
│   ├── BOM_CubeSat_UD34_PCB1_EPS.xlsx         # Lista de materiales exportada desde Altium
│   ├── Matriz_Restricciones_Costos_P4.xlsx    # Matriz de restricciones PCB y análisis de costos (10, 100, 1000 uds.)
│   ├── Evidencia_ERC_P4.png                   # Captura de validación eléctrica sin errores
│   └── Informe_P4_CubeSat_UD34.pdf
└── Practica_5/                                # Diseño físico PCB (_asistida y _auto), Draftsman y fabricación
