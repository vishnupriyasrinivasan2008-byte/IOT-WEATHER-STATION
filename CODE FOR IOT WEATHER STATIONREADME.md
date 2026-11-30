#include <WiFi.h>
#include <WebServer.h>
#include "DHT.h"

#define WIFI_SSID "Wokwi-GUEST"
#define WIFI_PASSWORD ""
#define WIFI_CHANNEL 6

#define DHTPIN 3
#define DHTTYPE DHT22
#define RED_LED 4
#define GREEN_LED 5
#define TEMP_LIMIT 35.0

DHT dht(DHTPIN, DHTTYPE);
WebServer server(80);

float temperature = 0;
float humidity = 0;

void readSensor() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  if (!isnan(t) && !isnan(h)) {
    temperature = t;
    humidity = h;
  }
}

void sendPage() {
  String status = temperature > TEMP_LIMIT ? "HOT" : "NORMAL";
  String html = "<html><head>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
  html += "<meta http-equiv='refresh' content='5'>";
  html += "<style>body{font-family:sans-serif;text-align:center;background:#eef2f7}";
  html += ".card{background:#fff;margin:20px auto;padding:20px;width:260px;";
  html += "border-radius:12px;box-shadow:0 2px 8px #0003}";
  html += ".val{font-size:36px;color:#e67e22}</style></head><body>";
  html += "<h1>ESP32 Weather Station</h1>";
  html += "<div class='card'><p>Temperature</p><div class='val'>";
  html += String(temperature, 1) + " &deg;C</div></div>";
  html += "<div class='card'><p>Humidity</p><div class='val'>";
  html += String(humidity, 1) + " %</div></div>";
  html += "<div class='card'><p>Status</p><div class='val'>" + status + "</div></div>";
  html += "</body></html>";
  server.send(200, "text/html", html);
}

void sendJson() {
  String json = "{\"temp\":" + String(temperature, 1) +
                ",\"hum\":" + String(humidity, 1) + "}";
  server.send(200, "application/json", json);
}

void setup() {
  Serial.begin(115200);
  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  dht.begin();

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD, WIFI_CHANNEL);
  while (WiFi.status() != WL_CONNECTED) {
    delay(100);
    Serial.print(".");
  }
  Serial.println();
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());

  server.on("/", sendPage);
  server.on("/data", sendJson);
  server.begin();
  Serial.println("HTTP server started");
}

void loop() {
  server.handleClient();

  static unsigned long last = 0;
  if (millis() - last > 2000) {
    last = millis();
    readSensor();
    Serial.printf("Temp: %.1f C, Hum: %.1f %%\n", temperature, humidity);

    if (temperature > TEMP_LIMIT) {
      digitalWrite(RED_LED, HIGH);
      digitalWrite(GREEN_LED, LOW);
    } else {
      digitalWrite(RED_LED, LOW);
      digitalWrite(GREEN_LED, HIGH);
    }
  }
}
