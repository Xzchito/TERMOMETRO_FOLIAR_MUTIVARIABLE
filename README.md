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
```

---

## Modelo de medición

Ecuaciones implementadas en el firmware del ESP32 para convertir las señales crudas en magnitudes físicas calibradas:

| Cantidad | Sensor / Etapa | Fórmula implementada | Parámetros / Notas |
| :--- | :--- | :--- | :--- |
| **Diámetro del spot** $D_{\text{spot}}$ | MLX90614 (FOV 90°) | $2 \cdot d \cdot \tan(90^\circ / 2) = 2 \cdot d$ | A $d = 50\text{ mm}$, $D_{\text{spot}} = 100\text{ mm}$ |
| **Temp. foliar corregida** $T_{\text{hoja}}$ | MLX90614 ($\varepsilon = 0.968$) | $1.05633084 \cdot T_{\text{MLX}} - 2.03073045$ | $R^2 = 0.9999$, $\text{MAE} = 0.0471\text{ °C}$ |
| **Temp. ambiente corregida** $T_{\text{air}}$ | SHT31 | $T_{\text{SHT31}} - 0.31\text{ °C}$ | Offset medio frente a Hanna HI98501 |
| **Diferencial térmico** $\Delta T$ | Derivado | $T_{\text{hoja}} - T_{\text{air}}$ | Indicador de enfriamiento / estrés |
| **Distancia calibrada** $D_{\text{cal}}$ | VL6180X (ToF) | $1.056143 \cdot D_{\text{filt}} - 2.460833$ | Error post-calibración: $-0.1$ a $+0.4\text{ mm}$ |
| **Tensión ADC humedad** $V_{\text{med}}$ | ADS1115 (16 bits) | $\text{Código}_{\text{ADC}} \times 0.125\text{ mV}$ | $\text{FSR} = \pm 4.096\text{ V}$, 128 SPS |
| **Humedad de suelo** $SM$ (%) | Capacitivo v1.2 | $\frac{\text{ADC}_{\text{seco}} - \text{ADC}_{\text{actual}}}{\text{ADC}_{\text{seco}} - \text{ADC}_{\text{húmedo}}} \times 100$ | Acotado con `constrain(H, 0.0, 100.0)` |

---

## Comunicaciones y registros

### 1. RS485 — Modbus RTU (Cableado)

Configuración del puerto `Serial2`: **Esclavo ID `1`**, **9600 baudios**, formato **8N1** (validado mediante adaptador USB–RS485 y **QModMaster**). Para proteger el pin `RX2` del ESP32 frente a los niveles lógicos de 5 V del MAX485, la salida `RO` pasa por un divisor resistivo ($R_5 = 1\text{ k}\Omega$, $R_6 = 2\text{ k}\Omega \rightarrow 3.33\text{ V}$).

| Holding Register | Variable | Unidad | Escalamiento | Ejemplo |
| :---: | :--- | :---: | :---: | :--- |
| `0` | Temperatura foliar | °C | $\text{Valor} \times 100$ | `28.65 °C` → `2865` |
| `1` | Temperatura ambiente | °C | $\text{Valor} \times 100$ | `24.50 °C` → `2450` |
| `2` | Distancia al objetivo | cm | $\text{Valor} \times 100$ | `5.00 cm` → `500` |
| `3` | Humedad de suelo | % | $\text{Valor} \times 100$ | `54.20 %` → `5420` |

### 2. Wi-Fi — MQTT sobre TLS (EMQX Cloud)

- **Broker:** `ze11d828.ala.us-east-1.emqxsl.com`
- **Puerto:** `8883` (MQTT sobre TLS con `WiFiClientSecure`)
- **Tópico:** `proyecto/foliar/datos`
- **Frecuencia de publicación:** cada `2 segundos`
- **Dashboard de supervisión:** [https://stellular-gelato-ad2a22.netlify.app/](https://stellular-gelato-ad2a22.netlify.app/)

Estructura JSON publicada (`ArduinoJson`):

| Campo JSON | Descripción | Unidad |
| :--- | :--- | :---: |
| `T_foliar` | Temperatura foliar corregida (MLX90614) | °C |
| `T_Ambiente` | Temperatura ambiental corregida (SHT31) | °C |
| `Distancia` | Distancia al objetivo (VL6180X) | cm |
| `Hum_suelo` | Índice de humedad del suelo (Capacitivo + ADS1115) | % |
| `Dif_temp` | Diferencial térmico ($\Delta T = T_{\text{hoja}} - T_{\text{air}}$) | °C |

---

## Diagnóstico y seguridad

- **Frecuencia de ejecución:** Lazo principal no bloqueante (`millis()`) a $T_s = 500\text{ ms}$ ($2.0\text{ Hz}$).
- **Detección de fallos de sensores:** Verificación de valores `NaN`/PEC en bus I2C y *timeout* en ToF; si falla la lectura se reporta `ERR_SENSOR` en lugar de congelar o mostrar `0`.
- **Alerta geométrica (`ALERTA_FOV`):** Se activa cuando la distancia supera los `100 mm`, advirtiendo que el diámetro del *spot* infrarrojo puede exceder la lámina foliar.
- **Protección eléctrica:** Operación en muy baja tensión ($\le 5\text{ V DC}$). El módulo **TP4056** protege la celda 18650 contra sobrecarga (`4.20 V`), sobredescarga (`2.50 V`) y sobrecorriente (`3 A`).

---

## Hardware

| Bloque | Implementación |
| :--- | :--- |
| **Unidad central** | ESP32-WROOM-32 (DevKit V1) |
| **Sensores I2C** | MLX90614ESF-BAA (`0x5A`), SHT31 (`0x44`), VL6180X (`0x29`) |
| **Cadena de humedad** | Capacitive Soil Moisture Sensor v1.2 → ADS1115 canal `A0` (`0x48`) |
| **Visualización e interacción** | Pantalla OLED 0.96" SSD1306 (`0x3C`) + 4 pulsadores físicos |
| **Comunicación industrial** | Transceptor MAX485 (5 V) con divisor resistivo 1 kΩ / 2 kΩ en `RO` |
| **Alimentación portátil** | Batería Li-Ion 18650 (3.7 V) + cargador TP4056 + elevador MT3608 (5.02 V) |

### Mapa de pines (ESP32)

| Función / Dispositivo | GPIO (ESP32) | Dirección I2C / Notas |
| :--- | :--- | :--- |
| **Bus I2C** (`SDA / SCL`) | `21 / 22` | MLX90614 (`0x5A`), SHT31 (`0x44`), VL6180X (`0x29`), ADS1115 (`0x48`), OLED (`0x3C`) |
| **RS485** (`TX2 / RX2 / DE+RE`) | `17 / 16 / 4` | `RX2` protegido con divisor 1 kΩ / 2 kΩ |
| **Botón 01** (Temp. Foliar) | `33` | Entrada digital |
| **Botón 02** (Temp. Ambiente) | `27` | Entrada digital |
| **Botón 03** (Distancia) | `14` | Entrada digital |
| **Botón 04** (Humedad Suelo) | `13` | Entrada digital |

---

## Diseño del repositorio

```text
termometro-foliar-multivariable/
├── README.md                 # Documentación principal del proyecto
├── firmware/                 # Código C/C++ para ESP32 (Arduino IDE)
│   └── main.ino              # Adquisición I2C, calibración, OLED, Modbus y MQTT
├── software/                 # Dashboard web (Python / MQTT / Netlify)
├── hardware/                 # Esquemáticos, diseño de PCBs y modelos 3D
├── calibration/              # Scripts de MATLAB, tablas de datos y gráficas
└── docs/                     # Informe final y hojas de datos de referencia
```

---

## Primeros pasos

### 1. Firmware (Arduino IDE)

1. Instala **Arduino IDE** y agrega el paquete de placas **ESP32** (Espressif Systems).
2. Instala las siguientes bibliotecas desde el Gestor de Librerías:
   - `Wire` (integrada)
   - `Adafruit MLX90614 Library`
   - `Adafruit SHT31 Library`
   - `Adafruit VL6180X`
   - `Adafruit ADS1X15`
   - `Adafruit SSD1306` y `Adafruit GFX Library`
   - `PubSubClient` y `ArduinoJson`
   - Librería de comunicación **Modbus RTU** para RS485.
3. Configura tus credenciales de Wi-Fi y EMQX Cloud en el código fuente.
4. Selecciona tu placa **ESP32 Dev Module**, el puerto COM correspondiente y carga el firmware.

### 2. Verificación rápida de comunicaciones

- **Modbus RTU:** Conecta el adaptador USB–RS485 a los bornes `A`/`B`, abre **QModMaster**, selecciona *Slave Addr* `1`, *Function Code* `0x03 (Read Holding Registers)`, *Start Address* `0` y *Number of Registers* `4`.
- **MQTT / Dashboard:** Verifica que el monitor serial muestre la conexión TLS exitosa y abre el [dashboard web](https://stellular-gelato-ad2a22.netlify.app/) para visualizar las lecturas en tiempo real.

---

## Flujo de trabajo de calibración

1. **Temperatura ambiente (SHT31):** Comparación directa frente al termómetro digital **Hanna HI98501 Checktemp®** en espacio cerrado y aire libre (20 muestras totales). Se determinó un desplazamiento medio de $+0.31\text{ °C}$, aplicando `tempCalibrada = tempCruda - 0.31`.
2. **Temperatura foliar (MLX90614):** Configuración de emisividad $\varepsilon = 0.968$ (*Spathiphyllum*) y comparación en 7 puntos (28.2 °C a 44.2 °C, 5 lecturas por punto) frente a un termómetro IR **Medsource**. Se obtuvo $Y = 1.05633084 \cdot X - 2.03073045$ ($R^2 = 0.9999$), reduciendo el MAE de $0.2629\text{ °C}$ a $0.0471\text{ °C}$.
3. **Distancia (VL6180X):** Contraste en 20 puntos (5 mm a 100 mm, 10 lecturas por punto) usando una regla metálica milimetrada. Mediante regresión lineal directa se implementó $D_{\text{cal}} = 1.056143 \cdot D_{\text{filt}} - 2.460833$ junto con un filtro de mediana móvil de 3 muestras y exponencial adaptativo ($\sigma = 0.07\text{ mm}$ a 50 mm).
4. **Humedad de suelo (Capacitivo v1.2 + ADS1115):** Método gravimétrico con muestra inicial de `195 g` de suelo seco e incrementos controlados de agua (`19.5 g` por cada 10 %). Se registraron los valores extremos en aire/suelo seco (`2.24–2.43 V`) y saturado (`0.93 V`) para el mapeo porcentual acotado entre `0 %` y `100 %`.

---

## BOM y costos estimados

| Ítem | Componente | Modelo / Descripción | Cant. | Costo (S/) |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Sensor de temperatura IR | MLX90614ESF-BAA I2C | 1 | S/ 55.00 |
| 2 | Sensor de humedad de suelo | Capacitivo v1.2 (analógico) | 1 | S/ 12.00 |
| 3 | Sensor de distancia ToF | VL6180X I2C | 1 | S/ 20.00 |
| 4 | Sensor de temp. ambiente | SHT31 I2C | 1 | S/ 25.00 |
| 5 | Microcontrolador | ESP32-WROOM-32 | 1 | S/ 35.00 |
| 6 | Pantalla OLED | 0.96" I2C (SSD1306) | 1 | S/ 15.00 |
| 7 | Elevador de voltaje | Módulo MT3608 | 1 | S/ 10.00 |
| 8 | Módulo de carga | TP4056 (USB-C) | 1 | S/ 4.00 |
| 9 | Batería | Li-Ion 18650 (3.7 V, 2500 mAh) | 1 | S/ 8.00 |
| 10 | ADC externo | ADS1115 (16 bits, I2C) | 1 | S/ 15.00 |
| 11 | Pulsadores | Botones de navegación | 4 | S/ 2.00 |
| 12 | Bornera | Bornera 3 pines (RS485) | 1 | S/ 2.00 |
| 13 | Resistencias y espadines | Divisor lógico y conectores | 3 | S/ 2.50 |
| 14 | Placa PCB | Placa de cobre prototipo | 1 | S/ 20.00 |
| 15 | Carcasa 3D | Impresión 3D | 1 | S/ 40.00 |
| 16 | Cableado | Jumpers | 16 | S/ 5.00 |
| **—** | **Presupuesto total** | **—** | **—** | **S/ 270.00** |

> En comparación con medidores IR comerciales de referencia (≈ USD 83 / S/ 310–320), este prototipo mantiene un costo inferior integrando variables adicionales (ambiente, distancia y humedad de suelo) y comunicaciones industriales/IoT.

---

## Autores

- **Yovera Sirlupu, Dany Smith** — Universidad Nacional de Piura
- **Viera Calle, Kevin Jaime** — Universidad Nacional de Piura
- **Docente asesor:** Ing. Yonatan Aguirre — *Instrumentación Industrial*
````[cite: 4]
