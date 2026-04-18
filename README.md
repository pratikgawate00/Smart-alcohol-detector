# Alcohol Detection & Monitoring System (IoT Enabled)

# 🍺 Alcohol Detection & Monitoring System (IoT Enabled)

## 📌 Overview

This project detects alcohol levels using an MQ-3 sensor and sends real-time data to the Blynk IoT platform. It also displays temperature and humidity using a DHT sensor.

## 🌐 IoT Dashboard

The system uses Blynk Console to monitor:

* 🌡 Temperature
* 💧 Humidity
* 🍺 Alcohol Level

## ⚙️ Components Used

* Arduino / ESP8266 / ESP32
* MQ-3 Alcohol Sensor
* DHT11/DHT22 Sensor
* LED / Laser Module
* Jumper Wires
* WiFi Module (if using Arduino)

## 📊 Dashboard Preview

(Add your Blynk screenshot here)

## 🔌 Working

1. Sensors collect real-world data
2. Microcontroller processes values
3. Data sent to Blynk Cloud via WiFi
4. User monitors data in real-time dashboard

## 💻 Sample Code (ESP8266)


#define BLYNK_TEMPLATE_ID "YourTemplateID"
#define BLYNK_DEVICE_NAME "Alcohol Detector"
#define BLYNK_AUTH_TOKEN "YourAuthToken"

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>
#include <DHT.h>

char ssid[] = "YourWiFi";
char pass[] = "YourPassword";

#define DHTPIN D4
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

int alcoholPin = A0;

BlynkTimer timer;

void sendData() {
  float temp = dht.readTemperature();
  float hum = dht.readHumidity();
  int alcohol = analogRead(alcoholPin);

  Blynk.virtualWrite(V0, temp);
  Blynk.virtualWrite(V1, hum);
  Blynk.virtualWrite(V2, alcohol);
}

void setup() {
  Serial.begin(9600);
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  dht.begin();
  timer.setInterval(2000L, sendData);
}

void loop() {
  Blynk.run();
  timer.run();
}
```

 👨‍💻 Author

Pratik Gawate
