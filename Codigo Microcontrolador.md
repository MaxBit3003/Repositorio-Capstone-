## Anexo F: Código fuente del firmware de adquisición, control local y telemetría (ESP32)

El siguiente código corresponde al programa cargado en el microcontrolador **ESP32** del nodo pluviométrico **HydroTech**. Su función es leer la celda de carga mediante el conversor **HX711**, gestionar la tara manual mediante pulsador físico, actualizar el semáforo LED local según los umbrales definidos y enviar los registros de volumen y estado de alerta hacia **Firebase Realtime Database** cada 10 segundos.

```cpp
#include <WiFi.h>
#include <Firebase_ESP_Client.h>
#include "HX711.h"

// --- 1. CREDENCIALES DE RED Y BASE DE DATOS ---
#define WIFI_SSID "iPhone de Omar Yoel"
#define WIFI_PASSWORD "********" // Reemplazar por clave real en entorno local
#define API_KEY "<API_KEY_FIREBASE>"
#define DATABASE_URL "hydrotech-4efc6-default-rtdb.firebaseio.com"

// --- 2. PINES DE HARDWARE ---
const int LOADCELL_DOUT_PIN = 16;
const int LOADCELL_SCK_PIN = 4;

const int TARE_BUTTON_PIN = 15; // Pulsador entre GPIO 15 y GND

const int LED_VERDE_PIN = 18;
const int LED_AMARILLO_PIN = 19;
const int LED_ROJO_PIN = 23;

// --- 3. CALIBRACIÓN Y UMBRALES DE LLUVIA (LITROS) ---
HX711 scale;
float factor_calibracion = 87176.8; // Ajustado tras la prueba de 500 g -> 0.40 L

const float UMBRAL_AMARILLO = 0.50; // Desde 0.50 L -> Precaución
const float UMBRAL_ROJO = 1.50;     // Desde 1.50 L -> Alerta crítica

// --- 4. FIREBASE Y TEMPORIZADORES ---
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;

unsigned long tiempoEnvioFirebase = 0;
const unsigned long INTERVALO_FIREBASE_MS = 10000; // Cada 10 segundos

unsigned long ultimoCambioBoton = 0;
const unsigned long DEBOUNCE_MS = 300;

float litrosActuales = 0.0;
String estadoAlerta = "VERDE";

void actualizarSemaforo(float litros) {
  if (litros >= UMBRAL_ROJO) {
    digitalWrite(LED_VERDE_PIN, LOW);
    digitalWrite(LED_AMARILLO_PIN, LOW);
    digitalWrite(LED_ROJO_PIN, HIGH);
    estadoAlerta = "ROJO";
  } else if (litros >= UMBRAL_AMARILLO) {
    digitalWrite(LED_VERDE_PIN, LOW);
    digitalWrite(LED_AMARILLO_PIN, HIGH);
    digitalWrite(LED_ROJO_PIN, LOW);
    estadoAlerta = "AMARILLO";
  } else {
    digitalWrite(LED_VERDE_PIN, HIGH);
    digitalWrite(LED_AMARILLO_PIN, LOW);
    digitalWrite(LED_ROJO_PIN, LOW);
    estadoAlerta = "VERDE";
  }
}

void ejecutarTara() {
  Serial.println("Tarando balanza a 0.00 L...");
  for (int i = 0; i < 3; i++) {
    digitalWrite(LED_VERDE_PIN, HIGH);
    digitalWrite(LED_AMARILLO_PIN, HIGH);
    digitalWrite(LED_ROJO_PIN, HIGH);
    delay(120);
    digitalWrite(LED_VERDE_PIN, LOW);
    digitalWrite(LED_AMARILLO_PIN, LOW);
    digitalWrite(LED_ROJO_PIN, LOW);
    delay(120);
  }
  scale.tare(10);
  litrosActuales = 0.0;
  actualizarSemaforo(litrosActuales);
  Serial.println("Tara completada.");
}

void setup() {
  Serial.begin(115200);
  delay(500);

  pinMode(LED_VERDE_PIN, OUTPUT);
  pinMode(LED_AMARILLO_PIN, OUTPUT);
  pinMode(LED_ROJO_PIN, OUTPUT);
  pinMode(TARE_BUTTON_PIN, INPUT_PULLUP);

  digitalWrite(LED_VERDE_PIN, LOW);
  digitalWrite(LED_AMARILLO_PIN, LOW);
  digitalWrite(LED_ROJO_PIN, LOW);

  Serial.print("Conectando a WiFi");
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi OK!");

  config.api_key = API_KEY;
  config.database_url = DATABASE_URL;
  config.signer.test_mode = true;

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);

  scale.begin(LOADCELL_DOUT_PIN, LOADCELL_SCK_PIN);
  scale.set_scale(factor_calibracion);
  ejecutarTara();

  Serial.println("Sistema HydroTech listo.");
}

void loop() {
  if (digitalRead(TARE_BUTTON_PIN) == LOW && (millis() - ultimoCambioBoton > DEBOUNCE_MS)) {
    ultimoCambioBoton = millis();
    ejecutarTara();
  }

  if (scale.is_ready()) {
    float lectura = scale.get_units(3);
    if (lectura < 0.0) lectura = 0.0;
    litrosActuales = lectura;
  }

  actualizarSemaforo(litrosActuales);

  if (millis() - tiempoEnvioFirebase >= INTERVALO_FIREBASE_MS || tiempoEnvioFirebase == 0) {
    tiempoEnvioFirebase = millis();

    bool okLitros = Firebase.RTDB.setFloat(&fbdo, "/Pluviometro/Litros", litrosActuales);
    bool okEstado = Firebase.RTDB.setString(&fbdo, "/Pluviometro/Alerta", estadoAlerta);

    if (okLitros && okEstado) {
      Serial.print("Guardado en nube -> Litros: ");
      Serial.print(litrosActuales, 2);
      Serial.print(" | Estado: ");
      Serial.println(estadoAlerta);
    } else {
      Serial.print("Error Firebase: ");
      Serial.println(fbdo.errorReason());
    }
  }

  delay(200);
}
