# 3. Diseño Hardware

## Visión General

El diseño hardware del sistema se basa en la integración de sensores ambientales, actuadores y un microcontrolador con capacidades de procesamiento y conectividad.

El sistema está implementado sobre un **ESP32**, el cual centraliza la adquisición de datos, procesamiento, comunicación y control de actuadores.

---

## Componentes del Sistema

El hardware del sistema está compuesto por los siguientes elementos:

### Microcontrolador

- **ESP32 DevKit**

Funciones principales:
- Lectura de sensores  
- Procesamiento de datos  
- Ejecución de lógica de fusión  
- Control de actuadores  
- Servidor web embebido  

---

### Sensores

#### PMS5003 – Material Particulado

- Tipo: Sensor óptico de partículas  
- Comunicación: UART  
- Función: Medición de concentración de PM2.5 y PM10  

Justificación:
Permite medir uno de los contaminantes más relevantes para la salud humana.

---

#### MQ135 – Gases

- Tipo: Sensor de gases  
- Comunicación: Analógica (ADC)  
- Función: Estimación de gases contaminantes (CO₂, NH₃, entre otros)

Justificación:
Complementa la medición de calidad del aire al detectar compuestos gaseosos.

---

#### BME280 – Variables Meteorológicas

- Comunicación: I2C  
- Variables:
  - Temperatura  
  - Humedad  
  - Presión  

Justificación:
Estas variables influyen en la dispersión y concentración de contaminantes.

---

### Actuadores

#### LED RGB

- Tipo: Salida digital (PWM)  
- Función: Indicar visualmente el estado del aire  

Estados:
- Verde → Bueno  
- Amarillo → Advertencia  
- Rojo → Peligroso  

---

#### Buzzer

- Tipo: Salida digital  
- Función: Generar alertas sonoras  

Se activa en condiciones de riesgo para alertar al usuario.

---

#### Pantalla LCD I2C

- Comunicación: I2C  
- Función: Mostrar variables y estado del sistema  

Permite monitoreo local sin necesidad del dashboard.

---

## Interconexión de Componentes

El sistema utiliza diferentes protocolos de comunicación:

- **UART** → PMS5003  
- **I2C** → BME280 y LCD  
- **ADC** → MQ135  
- **GPIO/PWM** → LED RGB y buzzer  

Esta combinación permite una integración eficiente sin conflictos de comunicación.

---

## Distribución de Pines

El ESP32 se configura de la siguiente manera:

| Componente | Pin |
|----------|-----|
| BME280 SDA | GPIO 21 |
| BME280 SCL | GPIO 22 |
| LCD SDA | GPIO 21 |
| LCD SCL | GPIO 22 |
| PMS5003 RX | GPIO 16 |
| PMS5003 TX | GPIO 17 |
| MQ135 | GPIO 34 |
| LED R | GPIO 25 |
| LED G | GPIO 26 |
| LED B | GPIO 27 |
| Buzzer | GPIO 14 |

---

## Consideraciones de Diseño

Durante el desarrollo del hardware se tuvieron en cuenta:

### Compatibilidad de Voltajes

- El ESP32 opera a 3.3V  
- Se verificó compatibilidad de sensores para evitar daños  

---

### Estabilidad de Comunicación

- Uso de I2C compartido (BME280 + LCD)  
- Separación de UART para PMS5003  

---

### Integración Física

- Montaje en protoboard  
- Organización de cableado para evitar interferencias  

---

### Limitaciones del Prototipo

- No cuenta con encapsulado final  
- Sensores no calibrados a nivel industrial  
- Dependencia de alimentación por USB  

---

## Escalabilidad del Hardware

El sistema permite futuras mejoras como:

- Adición de más nodos sensores  
- Integración de comunicación entre dispositivos  
- Uso de fuentes de energía autónomas  
- Incorporación de sensores adicionales  

---

## Conclusión del Diseño Hardware

El diseño hardware implementado permite una integración eficiente de sensores, actuadores y procesamiento en un solo dispositivo, cumpliendo con los requerimientos del sistema IoT y garantizando un funcionamiento estable para la captura y procesamiento de variables ambientales.