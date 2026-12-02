# C3-Mini-Sensor-MLX90614-Plug-n-Play
MLX90614 IR thermometer plug-and-play adapter for C3 Mini, D1 Mini and other 3.3V boards.

<p>
  <img src="./MLX90614%20Adapter%20Front%20View.png" alt="MLX90614 Adapter Front View" width="48%" />
  <img src="./MLX90614%20Adapter%20Back%20View.png" alt="MICS-6814 Adapter Back View" width="48%" />
</p>

Carenuity plug-and-play adapter for the Melexis MLX90614 digital non-contact IR temperature sensor.

# Overview 
The MLX90614 is a digital infrared thermometer from Melexis that measures the temperature of an object without touching it. 

It reports both :
- the object temperature 
- and the ambient temperature over I²C.

This PCB carries an MLX90614 sensor module and plugs directly into the Carenuity headers. It follows the Wemos D1 Mini form factor, so it allows easy integration with development platforms such as ESP8266 (D1 Mini), C3 Mini and other 3.3V microcontroller systems, with no jumper wires.

# Specifications 

| Parameter | Value |
|---|---|
| Sensor | Melexis MLX90614 | 
| Output | Object temperature and ambient temperature | 
| Interface | I²C (SMBus), default address `0x5A`| 
| Supply and logic level | 3.3V |
| Form factor | Wemos D1 Mini | 
| Dimensions | 25.6 mm (W) x 28.3 mm (H) | 
| Compatible boards| ESP8266 (D1 Mini), ESP32-C3 Mini, other 3.3V boards | 
| PCB version| 	V1.0 | 

# Sensor Module Pins 

| Pin | Description |
|---|---|
| VIN | 3.3V Power | 
| GND | Ground | 
| SCL | I²C clock| 
| SDA | I²C data |

# Typical Wiring

| MLX90614 | ESP32-C3 Mini Pin | ESP8266 D1 Mini |
|---|---|---|
| SDA | GPIO8 | D2(GPIO4) | 
| SCL | GPIO10 | D1(GPIO5) | 
| VIN | 3V3 | 3V3 | 
| GND | GND | GND | 

# Schematic
[MLX90614 Adapter Schematic](./MLX90614%20Adapter.pdf)

# Example Usage
MLX90614 adapter with a C3 Mini and a 0.96" OLED showing Ambient Temperature and  Object Temperature. 
 ![MLX90614 adapter with a C3 Mini and a 0.96" OLED showing Object Temperature and  Ambient Temperature.](./MLX90614%20C3%20Mini%20OLED%20Display%20Example.jpeg)

 [Get MLX90614 Adapter, C3-Mini & OLED example code here](https://github.com/Chumba4209/MLX90614/blob/main/src/main.cpp)

# Applications 
- Non-contact temperature measurement
- Contactless thermometer projects
- HVAC and building monitoring
- Industrial and equipment temperature monitoring
- Smart home and IoT nodes

# Melexis Support Files 
[Melexis MLX90614 Datasheet](https://www.melexis.com/en/documents/documentation/datasheets/datasheet-mlx90614)

# License 
[MIT License](./LICENSE)

# Example Test Code 

```cpp

/*
  MLX90614 Basic Test  code for ESP32-C3 Mini

  Pin Mapping:
  VIN   -> 3.3V
  GND  -> GND
  SCL  -> GPIO10
  SDA  -> GPIO8

First install - Adafruit MLX90614 Library 
*/


#include <Wire.h>
#include <Adafruit_MLX90614.h>

#define SDA_PIN 8    // GPIO8
#define SCL_PIN 10   // GPIO10

Adafruit_MLX90614 mlx = Adafruit_MLX90614();

void setup()
{
    Serial.begin(115200);
    Wire.begin(SDA_PIN, SCL_PIN);

    Serial.println("Initializing MLX90614...");

    if (!mlx.begin())
    {
        Serial.println("Error connecting to MLX90614 sensor. Check wiring.");
        while (1) delay(10);
    }

    Serial.println("Sensor initialized successfully");
    Serial.println("================================================");
}

void loop()
{
    Serial.print("Ambient = ");
    Serial.print(mlx.readAmbientTempC());
    Serial.print(" *C\tObject = ");
    Serial.print(mlx.readObjectTempC());
    Serial.println(" *C");

    Serial.print("Ambient = ");
    Serial.print(mlx.readAmbientTempF());
    Serial.print(" *F\tObject = ");
    Serial.print(mlx.readObjectTempF());
    Serial.println(" *F");

    Serial.println();
    delay(500);
} 

