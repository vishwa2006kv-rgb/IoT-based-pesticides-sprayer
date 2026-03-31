# 🌱 IoT-Based Pesticide Sprayer

## 📌 Overview

This project is an IoT-based pesticide sprayer designed to automate the spraying process in agriculture. It reduces manual effort and improves efficiency using smart technology.

## 🎯 Objectives

* Reduce manual labor
* Improve spraying accuracy
* Enable remote control

## ⚙️ Features

* Remote control via mobile app
* Automatic pesticide spraying
* Obstacle detection
* Efficient and low-cost design

## 🧰 Components Used

* ESP8266 / ESP32
* L298N Motor Driver
* Relay Module
* DC Motors
* Water Pump
* Ultrasonic Sensor (HC-SR04)
* IR Sensors
* Battery

## 🔌 Circuit Diagram

![alt text](image-1.png)

## 🧠 Working

The system uses a microcontroller connected to motors and a pump. The robot moves and sprays pesticide based on user control through IoT.

## 📂 Project Structure

IoT-Pesticide-Sprayer/
├── code/
├── circuit/
├── images/
├── README.md

## 💻 Code

Available in the code/ folder.
#include <WiFi.h>

// Motor control pins
#define IN1 14
#define IN2 27
#define IN3 26
#define IN4 25

const char* ssid = "ESP32-CAR";
const char* password = "12345678";

WiFiServer server(80);

void setup() {
  Serial.begin(115200);

  // Motor pins
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  // Setup Wi-Fi Access Point
  WiFi.softAP(ssid, password);
  Serial.println("ESP32 AP Started");
  Serial.println(WiFi.softAPIP());

  server.begin();
}

void loop() {
  WiFiClient client = server.accept();  // updated: no deprecation warning
  if (client) {
    String request = client.readStringUntil('\r');
    client.clear();  // updated: no deprecation warning

    // Handle direction command
    if (request.indexOf("GET /?dir=forward") != -1) forward();
    else if (request.indexOf("GET /?dir=backward") != -1) backward();
    else if (request.indexOf("GET /?dir=left") != -1) left();
    else if (request.indexOf("GET /?dir=right") != -1) right();
    else if (request.indexOf("GET /?dir=stop") != -1) stop();

    // Send the joystick control webpage
    if (request.indexOf("GET / ") != -1 || request.indexOf("GET / HTTP") != -1) {
      client.println("HTTP/1.1 200 OK");
      client.println("Content-type:text/html\r\n");
      client.println("<!DOCTYPE html><html><head><meta name='viewport' content='width=device-width, initial-scale=1.0'>");
      client.println("<script src='https://cdnjs.cloudflare.com/ajax/libs/nipplejs/0.9.0/nipplejs.min.js'></script>");
      client.println("<style>body{text-align:center;font-family:sans-serif;}#zone{width:300px;height:300px;margin:auto;}</style>");
      client.println("</head><body><h2>ESP32 RC Car Joystick</h2>");
      client.println("<div id='zone'></div>");
      client.println("<script>");
      client.println("var dir = '', sent = ''; var options = {zone: document.getElementById('zone'), mode: 'static', position: {left: '50%', top: '50%'}, color: 'blue'};");
      client.println("var manager = nipplejs.create(options);");
      client.println("manager.on('dir', function(evt, data) { dir = data.direction.angle; send(dir); });");
      client.println("manager.on('end', function(evt) { send('stop'); });");
      client.println("function send(direction){ if(direction !== sent){ fetch('/?dir=' + direction); sent = direction; } }");
      client.println("</script></body></html>");
    }

    client.stop();
  }
}

// Motor control functions
void forward() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}
void backward() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
}
void left() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}
void right() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
}
void stop() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, LOW);
}
## 📸 Output

![alt text](image.png)

## 🚀 Future Scope

* AI-based detection
* GPS navigation
* Solar power

## 👨‍💻 Authors

Vishwa. K
Sivaganesh. H
Gurunathan. R
Noor Mohamed Halith. R
Saruganesh. G
Suman. R