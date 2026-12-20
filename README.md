# Termómetro Foliar Multivariable

Termómetro foliar portátil y multivariable de código abierto y bajo costo basado en un microcontrolador **ESP32**, diseñado para medir la temperatura superficial de la hoja sin contacto (**MLX90614**), la temperatura ambiente (**SHT31**), la distancia de operación (**VL6180X**) y la humedad volumétrica del suelo (**Capacitivo v1.2 + ADS1115**).

El instrumento integra visualización local en pantalla OLED con navegación mediante 4 pulsadores, comunicación industrial cableada **RS485 (Modbus RTU)** y telemetría inalámbrica **Wi-Fi mediante MQTT sobre TLS (EMQX Cloud)** conectada a un dashboard web en tiempo real.

> **Estado:** prototipo funcional V1. Desarrollado para el curso de *Instrumentación Industrial* — Escuela Profesional de Ingeniería Electrónica y Telecomunicaciones, **Universidad Nacional de Piura (UNP)**, Piura, Perú (2026).

**Enlaces rápidos:** [Características](#características-principales) · [Descripción del sistema](#descripción-general-del-sistema) · [Modelo de medición](#modelo-de-medición) · [Comunicaciones](#comunicaciones-y-registros) · [Diagnóstico](#diagnóstico-y-seguridad) · [Hardware](#hardware) · [Repositorio](#diseño-del-repositorio) · [Primeros pasos](#primeros-pasos) · [Calibración](#flujo-de-trabajo-de-calibración) · [Costos](#bom-y-costos-estimados)

---

## Características principales

- **Temperatura foliar sin contacto ($T_{\text{hoja}}$):** Sensor infrarrojo **Melexis MLX90614ESF-BAA** (FOV de 90°, ADC interno de 17 bits, resolución de 0.02 °C) con emisividad configurada a $\varepsilon = 0.968$ (referencia para *Spathiphyllum*) y corrección por regresión lineal.
- **Temperatura ambiente ($T_{\text{air}}$):** Sensor digital **Sensirion SHT31** (resolución de 0.015 °C, exactitud típica $\pm 0.2\text{ °C}$) con compensación de offset experimental.
- **Control geométrico de distancia ($Dist$):** Sensor óptico de tiempo de vuelo (ToF) **STMicroelectronics VL6180X** (rango 0–100 mm, resolución de 1 mm) con filtro digital adaptativo para garantizar que el *spot* infrarrojo quede contenido dentro de la hoja.
- **Humedad volumétrica del suelo ($SM$):** Sonda capacitiva **v1.2** digitalizada mediante un ADC externo **ADS1115** de 16 bits ($\text{FSR} = \pm 4.096\text{ V}$, $\text{LSB} = 125\ \mu\text{V}$), evitando el ruido y la no linealidad del ADC interno del ESP32.
- **Interfaz local:** Pantalla **OLED 0.96" SSD1306** (I2C) y arreglo de **4 botones físicos** para consultar individualmente cada variable en campo.
- **Comunicación dual:**
  - **Industrial (cableada):** **RS485 / Modbus RTU** (esclavo ID `1`, 9600 baudios, 8N1) mediante transceptor **MAX485**.
  - **IoT (inalámbrica):** **Wi-Fi + MQTT sobre TLS** (puerto `8883`) hacia **EMQX Cloud**, publicando en formato JSON cada 2 segundos hacia un [dashboard web en Netlify](https://stellular-gelato-ad2a22.netlify.app/).
- **Alimentación portátil:** Celda Li-Ion **18650 (3.7 V, 2500 mAh)** con cargador **TP4056** y elevador step-up **MT3608** regulado a **5.02 V**.

---

## Descripción general del sistema

```text
  [MLX90614 (IR)] ───┐
  [SHT31 (T. Amb)] ──┼──► Bus I2C (SDA: GPIO21, SCL: GPIO22) ──┐
  [VL6180X (ToF)] ───┤                                         │
  [Cap. v1.2] ──► [ADS1115 (A0)] ──────────────────────────────┤
                                                               ▼
                                          ┌──────────────────────────────────────┐
                                          │          ESP32-WROOM-32              │
                                          │  Adquisición (2 Hz) + Filtrado       │
                                          │  Calibración + Cálculo ΔT            │
                                          └───┬──────────────┬───────────────┬───┘
                                              │              │               │
                        ┌─────────────────────┘              │               └─────────────────────┐
                        ▼                                    ▼                                     ▼
          [OLED 0.96" + 4 Botones]               [RS485 / MAX485 (Serial2)]             [Wi-Fi / MQTT TLS (8883)]
          Visualización local en campo           Modbus RTU (Slave 1, 9600 bps)         EMQX Cloud -> Dashboard Web
                                                 TX2:17 | RX2:16* | DE/RE:4             Tópico: proyecto/foliar/datos

  * Divisor resistivo (R5=1kΩ, R6=2kΩ) en línea RO -> RX2 para adaptar 5V a 3.33V.
