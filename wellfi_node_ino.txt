/*
  WellFi node - starter firmware
  ESP32-C3 SuperMini + OLED (I2C)

  اللي بيعمله:
   1. يتصل بالواي فاي
   2. يكتب سطرين على الشاشة
   3. كل شوية يسأل عن نسخة جديدة، ولو لقى بينزّلها ويحدّث نفسه (OTA)

  إعدادات Arduino IDE:
   Board            : ESP32C3 Dev Module
   USB CDC On Boot  : Enabled
   Flash Size       : 4MB
   Partition Scheme : No FS 4MB (2MB APP x2)   <-- مهم للـ OTA
*/

// ==================== 1. الإعدادات ====================

// رقم النسخة. غيّره لما تحب البورد تحدّث نفسها (مثلا 1.0.2)
#define FW_VERSION "1.0.1"

// الواي فاي
#define WIFI_SSID "YOUR_WIFI_NAME"
#define WIFI_PASS "YOUR_WIFI_PASSWORD"

// النص اللي على الشاشة
#define SCREEN_TITLE "Hello Hazem"
#define SCREEN_SUB   "WellFi node"

// الشاشة: 1 = SH1106 (اللي مكتوب على الموديول)، 2 = SSD1306 (المعتاد في 0.96)
#define OLED_DRIVER 1
#define OLED_ADDR   0x3C
#define I2C_SDA     8
#define I2C_SCL     9

// التحديث عن بعد
#define OTA_FROM_GITHUB 1
#define OTA_FROM_URL    2
#define OTA_OFF         0

#define OTA_MODE OTA_FROM_GITHUB

// مستودعك على جيت هاب (اسم المستودع: wellfi-node). لو غيّرت الاسم، غيّر السطر ده
#define OTA_GITHUB_BASE "https://github.com/hazemelabedy/wellfi-node/releases/latest/download"

// لو OTA_MODE = OTA_FROM_URL: فولدر فيه version.txt و firmware.bin
#define OTA_BASE_URL "http://192.168.1.50:8000"

#define OTA_CHECK_MINUTES 5    // كل كام دقيقة يسأل عن نسخة
#define WIFI_TIMEOUT_MS   15000
#define HEALTHY_AFTER_MS  30000  // بعد قد إيه نعتبر النسخة الجديدة سليمة
#define MAX_BAD_BOOTS     3      // بعد كام ريستارت نرجع للنسخة القديمة

// ==================== 2. المكتبات ====================

#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
#include <HTTPUpdate.h>
#include <Wire.h>
#include <U8g2lib.h>
#include <Preferences.h>
#include <esp_ota_ops.h>

// ترتيب الباراميترز: (الدوران، reset، SCL، SDA)
#if OLED_DRIVER == 1
U8G2_SH1106_128X64_NONAME_F_HW_I2C display(U8G2_R0, U8X8_PIN_NONE, I2C_SCL, I2C_SDA);
#elif OLED_DRIVER == 2
U8G2_SSD1306_128X64_NONAME_F_HW_I2C display(U8G2_R0, U8X8_PIN_NONE, I2C_SCL, I2C_SDA);
#else
#error "OLED_DRIVER لازم يكون 1 (SH1106) أو 2 (SSD1306)"
#endif

Preferences prefs;
WiFiClientSecure tlsClient;
WiFiClient plainClient;
String statusLine = "booting";
bool healthyMarked = false;
bool forceCheck = false;
unsigned long lastCheckMs = 0;

// ==================== 3. الشاشة ====================

String ipText() {
  if (WiFi.status() == WL_CONNECTED) return WiFi.localIP().toString();
  return String("wifi: ") + WIFI_SSID;
}

void drawScreen() {
  display.clearBuffer();
  display.setFont(u8g2_font_7x14B_tf);
  display.drawStr(0, 15, SCREEN_TITLE);
  display.setFont(u8g2_font_6x12_tf);
  display.drawStr(0, 31, SCREEN_SUB);
  String v = String("v") + FW_VERSION;
  display.drawStr(128 - (int)display.getStrWidth(v.c_str()), 31, v.c_str());
  display.setFont(u8g2_font_5x7_tf);
  display.drawStr(0, 45, statusLine.c_str());
  display.drawStr(0, 57, ipText().c_str());
  display.sendBuffer();
}

void drawProgress(int done, int total) {
  int pct = (total > 0) ? (done * 100) / total : 0;
  char buf[8];
  snprintf(buf, sizeof(buf), "%d%%", pct);
  display.clearBuffer();
  display.setFont(u8g2_font_6x12_tf);
  display.drawStr(0, 12, "updating...");
  display.setFont(u8g2_font_7x14B_tf);
  display.drawStr(0, 32, buf);
  display.drawFrame(0, 44, 128, 12);
  display.drawBox(2, 46, (124 * pct) / 100, 8);
  display.sendBuffer();
}

// ==================== 4. الواي فاي ====================

bool connectWifi() {
  if (WiFi.status() == WL_CONNECTED) return true;
  statusLine = "wifi...";
  drawScreen();
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  unsigned long start = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - start < WIFI_TIMEOUT_MS) {
    delay(200);
  }
  if (WiFi.status() == WL_CONNECTED) {
    Serial.printf("[wifi] %s\n", WiFi.localIP().toString().c_str());
    statusLine = "wifi ok";
  } else {
    Serial.println("[wifi] failed");
    statusLine = "wifi failed";
  }
  drawScreen();
  return WiFi.status() == WL_CONNECTED;
}

// ==================== 5. الحماية من نسخة بايظة ====================

// نرجع للنسخة القديمة اللي في البارتيشن التاني
void rollbackToPrevious(const char* why) {
  Serial.printf("[boot] rollback: %s\n", why);
  const esp_partition_t* prev = esp_ota_get_next_update_partition(NULL);
  esp_app_desc_t desc;
  if (prev != NULL && esp_ota_get_partition_description(prev, &desc) == ESP_OK) {
    statusLine = "rollback";
    drawScreen();
    esp_ota_set_boot_partition(prev);
    prefs.putUInt("boots", 0);
    delay(500);
    ESP.restart();
  }
  // مفيش نسخة قديمة (أول فلاشة USB): نكمل عادي
  prefs.putUInt("boots", 0);
}

// نعدّ الريستارت. لو بقوا كتير قبل ما نطمن على النسخة، نرجع
void bootGuard() {
  prefs.begin("wellfi", false);
  uint32_t boots = prefs.getUInt("boots", 0) + 1;
  prefs.putUInt("boots", boots);
  Serial.printf("[boot] attempt %u\n", boots);
  if (boots > MAX_BAD_BOOTS) {
    rollbackToPrevious("too many resets before healthy");
  }
}

// بعد ما الفيرموير يشتغل شوية بنقول للبوت لودر إنه سليم
void maybeMarkHealthy() {
  if (healthyMarked || millis() < HEALTHY_AFTER_MS) return;
  healthyMarked = true;
  prefs.putUInt("boots", 0);
  esp_ota_mark_app_valid_cancel_rollback();  // مافيش مشكلة لو مش مدعومة
  Serial.println("[boot] marked healthy");
}

// ==================== 6. التحديث عن بعد ====================

WiFiClient& clientFor(const String& url) {
  if (url.startsWith("https://")) return tlsClient;
  return plainClient;
}

String fetchText(const String& url) {
  HTTPClient http;
  http.setConnectTimeout(8000);
  http.setTimeout(8000);
  http.setFollowRedirects(HTTPC_FORCE_FOLLOW_REDIRECTS);
  if (!http.begin(clientFor(url), url)) {
    Serial.println("[ota] bad url");
    return "";
  }
  int code = http.GET();
  String body = "";
  if (code == HTTP_CODE_OK) {
    body = http.getString();
    body.trim();
  } else {
    Serial.printf("[ota] version check http %d\n", code);
  }
  http.end();
  return body;
}

// "1.0.10" أحدث من "1.0.9"
bool isNewer(const String& remote, const String& local) {
  int r1, r2, r3, l1, l2, l3;
  if (sscanf(remote.c_str(), "%d.%d.%d", &r1, &r2, &r3) != 3) return false;
  if (sscanf(local.c_str(), "%d.%d.%d", &l1, &l2, &l3) != 3) return false;
  if (r1 != l1) return r1 > l1;
  if (r2 != l2) return r2 > l2;
  return r3 > l3;
}

void checkForUpdate() {
  if (OTA_MODE == OTA_OFF) return;

  String base = String(OTA_MODE == OTA_FROM_GITHUB ? OTA_GITHUB_BASE : OTA_BASE_URL);
  base.trim();
  if (base.endsWith("/")) base.remove(base.length() - 1);

  statusLine = "checking...";
  drawScreen();

  String remote = fetchText(base + "/version.txt");
  if (remote.length() == 0) {
    statusLine = "no answer";
    drawScreen();
    return;
  }
  Serial.printf("[ota] remote %s / local %s\n", remote.c_str(), FW_VERSION);
  if (!isNewer(remote, FW_VERSION)) {
    statusLine = "up to date";
    drawScreen();
    return;
  }

  statusLine = "new: " + remote;
  drawScreen();

  String binUrl = base + "/firmware.bin";
  httpUpdate.rebootOnUpdate(true);
  httpUpdate.setFollowRedirects(HTTPC_FORCE_FOLLOW_REDIRECTS);
  httpUpdate.onProgress(drawProgress);

  t_httpUpdate_return ret = httpUpdate.update(clientFor(binUrl), binUrl, FW_VERSION);
  if (ret == HTTP_UPDATE_OK) {
    ESP.restart();  // عادة بيعملها لوحده، ده احتياط
  } else if (ret == HTTP_UPDATE_FAILED) {
    Serial.printf("[ota] failed: %s\n", httpUpdate.getLastErrorString().c_str());
    statusLine = "update failed";
    drawScreen();
  } else {
    statusLine = "no update";
    drawScreen();
  }
}

// ==================== 7. setup / loop ====================

void setup() {
  Serial.begin(115200);
  delay(200);
  Serial.printf("\n[boot] WellFi node %s\n", FW_VERSION);

  display.setI2CAddress(OLED_ADDR << 1);
  display.begin();   // U8g2 بيفتح الـ I2C على الأطراف اللي فوق
  drawScreen();

  bootGuard();       // ممكن يرجع للنسخة القديمة ويعمل reboot

  tlsClient.setInsecure();  // مؤقتا: من غير تحقق من شهادة السيرفر
  WiFi.setAutoReconnect(true);

  if (connectWifi()) checkForUpdate();

  lastCheckMs = millis();
}

void loop() {
  maybeMarkHealthy();

  if (WiFi.status() != WL_CONNECTED) {
    if (connectWifi()) forceCheck = true;  // نسأل عن نسخة بعد الرجوع
  }

  if (WiFi.status() == WL_CONNECTED &&
      (forceCheck || millis() - lastCheckMs > (unsigned long)OTA_CHECK_MINUTES * 60000UL)) {
    forceCheck = false;
    lastCheckMs = millis();
    checkForUpdate();
  }

  static unsigned long lastDraw = 0;
  if (millis() - lastDraw > 5000) {
    lastDraw = millis();
    drawScreen();
  }

  delay(50);
}
