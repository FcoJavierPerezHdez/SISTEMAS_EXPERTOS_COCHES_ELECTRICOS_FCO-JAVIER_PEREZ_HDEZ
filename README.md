# Sistema Experto: Cálculo de Ayudas para Vehículos Eléctricos (Región de Murcia 2026)

Sistema Experto basado en reglas desarrollado en Python mediante la librería **`clipspy`** (motor CLIPS) para determinar la elegibilidad y cuantía de las subvenciones disponibles en la compra de vehículos eléctricos (`EV`) e híbridos enchufables (`PHEV`) para residentes en la Región de Murcia.

Este proyecto corresponde a la tarea del **RA2** del módulo **Modelos de Inteligencia Artificial** (Curso de Especialización en Inteligencia Artificial y Big Data — CIFP Carlos III).

---

## Subvenciones contempladas

El motor de inferencia (encadenamiento hacia adelante) evalúa cuatro líneas de ayuda y sus dependencias entre sí:

1. **Plan Auto+ (Estatal — máx. 4.500 €):**
   * Excluye vehículos con precio superior a 54.450 € (IVA incluido).
   * Calcula el porcentaje sobre 4.500 € según los criterios **EEE**:
     * **Eléctrico:** `50 %` para `EV` / `25 %` para `PHEV`.
     * **Económico:** `25 %` si el precio con IVA es $\le 42.350\text{ €}$ / `15 %` en el resto de casos elegibles.
     * **Europeo:** `15 %` por ensamblaje en la UE y `10 %` por batería fabricada en la UE (verificado mediante la lista blanca oficial).
2. **CAE — Certificado de Ahorro Energético (900 €):**
   * Concede `900 €` si se entrega para achatarramiento (`A`) o se vende (`V`) un vehículo de combustión; `0 €` si no hay entrega (`N`).
3. **Deducción Estatal en el IRPF (máx. 3.000 €):**
   * Calcula el `15 %` sobre el precio neto del vehículo tras descontar la ayuda del Plan Auto+ ($\text{Precio}_{\text{neto}} = \text{Precio}_{\text{IVA}} - \text{Auto+}$).
4. **Deducción Autonómica en el IRPF — Región de Murcia (máx. 7.000 €):**
   * Excluye vehículos con precio superior a 45.000 € (IVA incluido) o compradores con base imponible $\ge 60.000\text{ €}$.
   * Aplica el tramo correspondiente (`30 %`, `22,5 %` o `15 %`) sobre el precio neto tras restar la ayuda del Plan Auto+.

---

## Estructura del repositorio

```text
Tarea_RA2_Sistema_Experto/
├── Tarea SE.ipynb        # Notebook principal (ETL, base de conocimiento CLIPS e informe)
├── dataset.csv           # Vehículos de entrada y perfiles de compra de prueba
├── lista_blanca.pdf      # Listado oficial de vehículos con fabricación/batería en la UE
└── README.md             # Documentación del proyecto
```

---

## Instalación y ejecución

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/Tarea_RA2_Sistema_Experto.git
   cd Tarea_RA2_Sistema_Experto
   ```

2. **Crear y activar un entorno virtual:**
   ```bash
   python -m venv .venv
   # En Windows:
   .venv\Scripts\activate
   # En Linux / macOS:
   source .venv/bin/activate
   ```

3. **Instalar las dependencias necesarias:**
   ```bash
   pip install pandas pdfplumber clipspy ipykernel
   ```

4. **Ejecutar el cuaderno:**
   Abre `Tarea SE.ipynb` en Visual Studio Code o Jupyter Notebook, selecciona el kernel del entorno `.venv` y ejecuta todas las celdas secuencialmente.

---

## Flujo de funcionamiento

1. **Extracción y preprocesamiento (ETL):** Lectura de `lista_blanca.pdf` mediante expresiones regulares con `pdfplumber`, limpieza de tipos numéricos (`float64`) y booleanos en `dataset.csv`, normalización de textos y cruce de tablas mediante `Left Join`.
2. **Base de hechos y reglas (`clipspy`):** Definición de plantillas (`coche`, `calculo-autoplus`, `ayuda`) y reglas (`defrule`) para encadenar el cálculo del Plan Auto+ antes de aplicar las deducciones de IRPF sobre la base neta.
3. **Generación de informes:** Recorrido de la memoria de trabajo (`env.facts()`) para mostrar el desglose detallado por vehículo y la tabla resumen comparativa.

---

## Autor

* **Francisco Javier Pérez Hernández**
