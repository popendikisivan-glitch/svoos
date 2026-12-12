// ==========================================
 // SVOOS v1.1 — PART 1/4
 // LIBRARIES + CONFIGURATION + DECLARATIONS
 // ==========================================

#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
#include <SPI.h>
#include <SD.h>
#include <Wire.h>
#include <time.h>
#include <Adafruit_GFX.h>
#include <Adafruit_ST7789.h>
#include <math.h>

// ==========================================
// OPENROUTER
// ==========================================

const char* OPENROUTER_API_KEY = "";
const char* AI_MODELS[] = {
  "google/gemma-4-26b-a4b-it:free",
  "meta/muse-ember-1.1:free",
 "nvidia/nemotron-3.5-embed-8b:free"
};

const char* AI_MODEL_NAMES[] = {
  "Google: Gemma 4 26B A4B (free)",
  "Meta: Muse Ember 1.1 (free)",
  "NVIDIA: Nemotron 3.5 Embed 8B (free)"
};

const int AI_MODEL_COUNT = 3;
int selectedModel = 0;

// ==========================================
// WIFI
// ==========================================

const char* WIFI_1_SSID = "";
const char* WIFI_1_PASSWORD = "";

const char* WIFI_2_SSID = "";
const char* WIFI_2_PASSWORD = "";

// ==========================================
// SYSTEM
// ==========================================

const char* DEVICE_NAME = "SVOOS";
const char* SYSTEM_VERSION = "1.2";

// ==========================================
// TFT ST7789
// ==========================================

#define TFT_SCLK 4
#define TFT_MOSI 6
#define TFT_CS   7
#define TFT_DC   3
#define TFT_RST  2

Adafruit_ST7789 tft(TFT_CS, TFT_DC, TFT_RST);

// ==========================================
// MICROSD
// ==========================================

#define SD_MISO 5
#define SD_CS   10

// ==========================================
// I2C + PCF8574
// ==========================================

#define I2C_SDA 0
#define I2C_SCL 1

#define PCF8574_ADDR 0x20

// ==========================================
// TOUCH SENSOR
// ==========================================

#define TOUCH_PIN 21

// ==========================================
// MENU
// ==========================================

const char* menuItems[] = {
  "AI ASSISTANT",
  "CALCULATOR",
  "WI-FI",
  "GAME",
  "SETTINGS",
  "COUNTDOWN",
  "SD STORAGE"
};

const int MENU_COUNT = 7;

int selected = 0;
int currentScreen = 0;

// MENU SCROLL
int menuScroll = 0;
const int MENU_VISIBLE_ITEMS = 5;

// ==========================================
// SYSTEM STATUS
// ==========================================

bool wifiConnected = false;
bool sdConnected = false;
bool pcfConnected = false;

bool systemReady = false;

// ==========================================
// KEYBOARD
// ==========================================

int lastButton = 0;

// GAME VARIABLES
int gameMenuChoice = 0;

// ===== MINECRAFT 3D ENGINE =====
#define MC_MAP_W 16
#define MC_MAP_H 16

#define MC_RENDER_W 120
#define MC_RENDER_H 160

#define MC_AIR 0
#define MC_GRASS 1
#define MC_DIRT 2
#define MC_STONE 3
#define MC_WOOD 4
#define MC_LEAVES 5
#define MC_WATER 6

float mcPosX = 4.5f;
float mcPosY = 4.5f;
float mcAngle = 0.0f;

byte mcWorld[MC_MAP_H][MC_MAP_W];

int mcSelectedSlot = 0;

byte mcHotbar[9] = {
  MC_GRASS, MC_DIRT, MC_STONE,
  MC_WOOD, MC_LEAVES, MC_WATER,
  MC_AIR, MC_AIR, MC_AIR
};

bool mcWorldReady = false;

// ==========================================
// AI VARIABLES
// ==========================================

String aiInput = "";
String aiAnswer = "";

// CALCULATOR VARIABLES
String calcExpressionText = "";
String calcAnswerText = "";
int calcSelectedKey = 0;

// ==========================================
// FUNCTION DECLARATIONS
// ==========================================

int keypadRead();

void handleKeyboard();
void handleTouchButton();

void bootScreen();
void drawMenu();
void openApp(int app);

void aiAssistant();
void calculator();
void wifiMenu();
void game();
void settings();

void countdown();
void sdStorage();

void connectWiFi();
void checkSD();
void checkPCF8574();

void drawCountdown();
void showSDInfo();

void saveSettings();
void loadSettings();

void selectAIModel();

void drawScreenKeyboard();
void handleScreenKeyboard(int button);

String sendAIRequest(String prompt);
void showAIAnswer();

// GAME
void drawGameMenu();
void minecraft();
void doomGame();
void handleGameMenu(int button);
void handleMinecraft(int button);
void handleDoom(int button);

// CALCULATOR
void drawCalculator();
void handleCalculatorKeyboard(int button);
void calculateExpression();

// ==========================================
// END OF PART 1/4
// ==========================================

// ==========================================
// SVOOS v1.1 — PART 2/4
// PHYSICAL KEYPAD + NAVIGATION + BOOT
// ==========================================

// ==========================================
// KEYPAD SCANNER
// ==========================================

// Матрица:
// R1: S1  S2  S3  S4
// R2: S5  S6  S7  S8
// R3: S9  S10 S11 S12
// R4: S13 S14 S15 S16
//
// R1-R4 -> P0-P3
// C1-C4 -> P4-P7

int keypadRead() {

  for (int row = 0; row < 4; row++) {

    Wire.beginTransmission(PCF8574_ADDR);
    Wire.write(0xFF & ~(1 << row));
    Wire.endTransmission();

    delayMicroseconds(100);

    Wire.requestFrom(PCF8574_ADDR, 1);

    if (Wire.available()) {

      byte data = Wire.read();

      for (int col = 0; col < 4; col++) {

        if (!(data & (1 << (col + 4)))) {

          Wire.beginTransmission(PCF8574_ADDR);
          Wire.write(0xFF);
          Wire.endTransmission();

          return row * 4 + col + 1;
        }
      }
    }
  }

  Wire.beginTransmission(PCF8574_ADDR);
  Wire.write(0xFF);
  Wire.endTransmission();

  return 0;
}

// ==========================================
// KEYBOARD CONTROL
// ==========================================

void handleKeyboard() {

  static int lastButtonPressed = 0;

  int button = keypadRead();

  if (button == 0) {
    lastButtonPressed = 0;
    return;
  }

  if (button == lastButtonPressed) {
    return;
  }

  lastButtonPressed = button;

  // AI SCREEN
  if (currentScreen == 1) {
    handleScreenKeyboard(button);
    return;
  }
  
// AI SCREEN
  if (currentScreen == 1) {
    handleScreenKeyboard(button);
    return;
  }

  // CALCULATOR
  if (currentScreen == 2) {
    handleCalculatorKeyboard(button);
    return;
  }

  // GAME MENU
  if (currentScreen == 4) {
    handleGameMenu(button);
    return;
  }

  // MINECRAFT
  if (currentScreen == 8) {
    handleMinecraft(button);
    return;
  }

  // DOOM
  if (currentScreen == 9) {
    handleDoom(button);
    return;
  }

  // MAIN MENU
if (currentScreen == 0) {

  if (button == 2) {
    selected--;

    if (selected < 0) {
      selected = MENU_COUNT - 1;
    }
  }

  else if (button == 10) {
    selected++;

    if (selected >= MENU_COUNT) {
      selected = 0;
    }
  }

  else if (button == 6) {
    openApp(selected);
    return;
  }

  // MENU SCROLL
  if (selected < menuScroll) {
    menuScroll = selected;
  }

  if (selected >= menuScroll + MENU_VISIBLE_ITEMS) {
    menuScroll = selected - MENU_VISIBLE_ITEMS + 1;
  }

  drawMenu();
  return;
}

  // BACK
  if (button == 1) {
    currentScreen = 0;
    drawMenu();
    return;
  }

  // WIFI CONNECT
  if (currentScreen == 3 && button == 6) {
    connectWiFi();
    return;
  }

  // MODEL SELECTOR
  if (currentScreen == 10) {

    if (button == 2) {
      selectedModel--;

      if (selectedModel < 0) {
        selectedModel = AI_MODEL_COUNT - 1;
      }

      selectAIModel();
    }

    else if (button == 10) {
      selectedModel++;

      if (selectedModel >= AI_MODEL_COUNT) {
        selectedModel = 0;
      }

      selectAIModel();
    }

    else if (button == 6) {
      settings();
    }

    return;
  }

  // SETTINGS
  if (currentScreen == 5 && button == 15) {
    selectAIModel();
    return;
  }
}

// ==========================================
// TOUCH BUTTON
// ==========================================

void handleTouchButton() {

  static bool wasPressed = false;
  static unsigned long pressStart = 0;

  bool pressed = digitalRead(TOUCH_PIN);

  if (pressed && !wasPressed) {
    pressStart = millis();
    wasPressed = true;
  }

  if (!pressed && wasPressed) {

    unsigned long pressTime = millis() - pressStart;

    wasPressed = false;

    if (pressTime >= 900) {
      currentScreen = 0;
      drawMenu();
    }

    else if (currentScreen == 0) {
      openApp(selected);
    }
  }
}

// ==========================================
// BOOT SCREEN
// ==========================================

void bootScreen() {

  tft.fillScreen(ST77XX_BLACK);

  tft.setTextColor(ST77XX_CYAN);
  tft.setTextSize(3);

  tft.setCursor(55, 105);
  tft.print("SVOOS");

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_WHITE);

  tft.setCursor(75, 150);
  tft.print("Starting system...");

  tft.setCursor(90, 180);
  tft.print("Version 1.1");

  delay(1500);
}

// ==========================================
// MAIN MENU
// ==========================================

void drawMenu() {

  tft.fillScreen(ST77XX_BLACK);

  tft.fillRect(0, 0, 240, 35, ST77XX_BLUE);

  tft.setTextColor(ST77XX_WHITE);
  tft.setTextSize(2);
  tft.setCursor(10, 10);
  tft.print("SVOOS MENU");

  for (
    int i = menuScroll;
    i < MENU_COUNT && i < menuScroll + MENU_VISIBLE_ITEMS;
    i++
  ) {

    int y = 43 + (i - menuScroll) * 39;

    if (i == selected) {
      tft.fillRoundRect(
        5, y, 230, 32, 5, ST77XX_CYAN
      );

      tft.setTextColor(ST77XX_BLACK);
    }
    else {
      tft.setTextColor(ST77XX_WHITE);
    }

    tft.setTextSize(2);
    tft.setCursor(14, y + 9);
    tft.print(menuItems[i]);
  }

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_YELLOW);
  tft.setCursor(5, 285);
  tft.print("S2: UP  S10: DOWN");
}

// ==========================================
// PCF8574 CHECK
// ==========================================

void checkPCF8574() {

  Wire.beginTransmission(PCF8574_ADDR);

  if (Wire.endTransmission() == 0) {

    pcfConnected = true;

    Wire.beginTransmission(PCF8574_ADDR);
    Wire.write(0xFF);
    Wire.endTransmission();

  }

  else {
    pcfConnected = false;
  }
}

// ==========================================
// END OF PART 2/4
// ==========================================

// ==================== 
// SVOOS 1.1 — PART 3/4 
// ====================

// Экранная клавиатура
const char* keyboardLetters[4] = {
  "qwertyuiop",
  "asdfghjkl",
  "zxcvbnm.,?",
  "@-_/:;!()"
};

const char* keyboardNumbers[4] = {
  "1234567890",
  "0987654321",
  "+-*/=%<>",
  ".,:;!?()"
};

const char* keyboardSymbols[4] = {
  "!@#$%^&*()",
  "[]{}<>?/\\",
  "~`|_+-=:;",
  ".,'\";!?()"
};

int keyboardRow = 0;
int keyboardCol = 0;
int keyboardLayout = 0; // 0 — буквы, 1 — цифры, 2 — символы
bool keyboardUpper = false;

// Получить текущую строку клавиатуры
String getKeyboardRow(int row) {
  if (row < 0 || row > 3) return "";

  String result;

  if (keyboardLayout == 0) {
    result = keyboardLetters[row];
    if (keyboardUpper) result.toUpperCase();
  } else if (keyboardLayout == 1) {
    result = keyboardNumbers[row];
  } else {
    result = keyboardSymbols[row];
  }

  return result;
}

// Нарисовать экран AI-клавиатуры
void drawScreenKeyboard() {
  tft.fillScreen(ST77XX_BLACK);

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 5);
  tft.println("SVOOS AI ASSISTANT");

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 22);
  tft.println("Input:");

  tft.setCursor(5, 35);
  tft.setTextColor(ST77XX_YELLOW);
  tft.println(aiInput.substring(0, 30));

  int startY = 65;

  for (int r = 0; r < 4; r++) {
    String line = getKeyboardRow(r);

    for (int c = 0; c < line.length(); c++) {
      int x = 8 + c * 22;
      int y = startY + r * 24;

      if (r == keyboardRow && c == keyboardCol) {
        tft.fillRoundRect(x - 2, y - 2, 19, 20, 3, ST77XX_BLUE);
        tft.setTextColor(ST77XX_WHITE);
      } else {
        tft.setTextColor(ST77XX_GREEN);
      }

      tft.setCursor(x, y);
      tft.print(line[c]);
    }
  }

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 165);
  tft.println("S2/S10: up/down");
  tft.setCursor(5, 177);
  tft.println("S5/S7: left/right");
  tft.setCursor(5, 189);
  tft.println("S6: select  S3: space");
  tft.setCursor(5, 201);
  tft.println("S8: send  S11: delete");
  tft.setCursor(5, 213);
  tft.println("S4: letters  S9: numbers");
  tft.setCursor(5, 225);
  tft.println("S13: symbols  S1: back");
}

// Открыть AI-помощника
void aiAssistant() {
  currentScreen = 1;
  aiInput = "";
  aiAnswer = "";
  keyboardRow = 0;
  keyboardCol = 0;
  keyboardLayout = 0;
  keyboardUpper = false;
  drawScreenKeyboard();
}

// Обработка кнопок экранной клавиатуры
void handleScreenKeyboard(int button) {
  if (button == 1) { // S1 — назад
    currentScreen = 0;
    drawMenu();
    return;
  }

  if (button == 2) { // S2 — вверх
    keyboardRow--;
    if (keyboardRow < 0) keyboardRow = 3;
  }

  else if (button == 10) { // S10 — вниз
    keyboardRow++;
    if (keyboardRow > 3) keyboardRow = 0;
  }

  else if (button == 5) { // S5 — влево
    keyboardCol--;
    if (keyboardCol < 0) {
      String line = getKeyboardRow(keyboardRow);
      keyboardCol = line.length() - 1;
    }
  }

  else if (button == 7) { // S7 — вправо
    String line = getKeyboardRow(keyboardRow);
    keyboardCol++;
    if (keyboardCol >= line.length()) keyboardCol = 0;
  }

  else if (button == 6) { // S6 — выбрать символ
    String line = getKeyboardRow(keyboardRow);
    if (keyboardCol >= 0 && keyboardCol < line.length()) {
      aiInput += line[keyboardCol];
    }
  }

  else if (button == 3) { // S3 — пробел
    aiInput += " ";
  }

  else if (button == 11) { // S11 — удалить символ
    if (aiInput.length() > 0) {
      aiInput.remove(aiInput.length() - 1);
    }
  }

  else if (button == 12) { // S12 — регистр
    keyboardUpper = !keyboardUpper;
  }

  else if (button == 4) { // S4 — переключить раскладку
    keyboardLayout = 0;
    keyboardUpper = !keyboardUpper;
  }

  else if (button == 8) { // S8 — отправить запрос
    if (aiInput.length() > 0) {
      tft.fillScreen(ST77XX_BLACK);
      tft.setCursor(5, 10);
      tft.setTextColor(ST77XX_YELLOW);
      tft.println("AI is thinking...");

      aiAnswer = sendAIRequest(aiInput);
      showAIAnswer();
      return;
    }
  }

  else if (button == 9) { // S9 — цифры
    keyboardLayout = 1;
    keyboardRow = 0;
    keyboardCol = 0;
  }

  else if (button == 13) { // S13 — символы
    keyboardLayout = 2;
    keyboardRow = 0;
    keyboardCol = 0;
  }

  else if (button == 14) { // S14 — очистить строку
    aiInput = "";
  }

  else if (button == 15) { // S15 — выбор модели
    selectAIModel();
    return;
  }

  else if (button == 16) { // S16 — точка
    aiInput += ".";
  }

  drawScreenKeyboard();
}

// Показать ответ AI
void showAIAnswer() {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 5);
  tft.println("AI ANSWER:");

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 25);

  // Выводим ответ построчно
  String line = "";
  int y = 25;

  for (int i = 0; i < aiAnswer.length(); i++) {
    char ch = aiAnswer[i];

    if (ch == '\n' || line.length() >= 36) {
      tft.println(line);
      line = "";
      y += 10;

      if (y > 225) break;
    }

    if (ch != '\n') line += ch;
  }

  if (y <= 225) tft.println(line);

  tft.setTextColor(ST77XX_YELLOW);
  tft.setCursor(5, 230);
  tft.print("S1: back");
}

// Экраны приложений
void calculator() {
  currentScreen = 2;

  calcExpressionText = "";
  calcAnswerText = "";
  calcSelectedKey = 0;

  drawCalculator();
}

void wifiMenu() {
  currentScreen = 3;
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 10);
  tft.println("WI-FI");

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 35);
  tft.println(wifiConnected ? "Connected" : "Not connected");

  tft.setCursor(5, 55);
  tft.println("S6: connect");
  tft.setCursor(5, 75);
  tft.println("S1: back");
}

void game() {
  currentScreen = 4;
  gameMenuChoice = 0;
  drawGameMenu();
}

void settings() {
  currentScreen = 5;
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 10);
  tft.println("SETTINGS");

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 40);
  tft.println("S15: choose AI model");
  tft.setCursor(5, 60);
  tft.println("S1: back");
}

void countdown() {
  currentScreen = 6;
  drawCountdown();
}

void sdStorage() {
  currentScreen = 7;
  showSDInfo();
}
// ==========================================
// END OF PART 3/4
// ==========================================

// ==================== 
// SVOOS 1.1 — PART 4/4
// ====================

#define TFT_WIDTH 240
#define TFT_HEIGHT 320

// ---------- Wi-Fi ----------

void connectWiFi() {
  wifiConnected = false;

  tft.fillScreen(ST77XX_BLACK);
  tft.setTextColor(ST77XX_YELLOW);
  tft.setCursor(5, 10);
  tft.println("Connecting Wi-Fi...");

  WiFi.mode(WIFI_STA);

  if (String(WIFI_1_SSID).length() > 0) {
    WiFi.begin(WIFI_1_SSID, WIFI_1_PASSWORD);

    for (int i = 0; i < 20 && WiFi.status() != WL_CONNECTED; i++) {
      delay(500);
    }
  }

  if (WiFi.status() != WL_CONNECTED &&
      String(WIFI_2_SSID).length() > 0) {
    WiFi.disconnect();
    WiFi.begin(WIFI_2_SSID, WIFI_2_PASSWORD);

    for (int i = 0; i < 20 && WiFi.status() != WL_CONNECTED; i++) {
      delay(500);
    }
  }

  wifiConnected = (WiFi.status() == WL_CONNECTED);

  tft.fillScreen(ST77XX_BLACK);
  tft.setCursor(5, 10);
  tft.setTextColor(wifiConnected ? ST77XX_GREEN : ST77XX_RED);

  if (wifiConnected) {
    tft.println("Wi-Fi connected!");
    tft.setTextColor(ST77XX_WHITE);
    tft.setCursor(5, 35);
    tft.println(WiFi.localIP().toString());
  } else {
    tft.println("Wi-Fi connection failed");
  }

  delay(1200);
  wifiMenu();
}

// ---------- SD-карта ----------

void checkSD() {
  sdConnected = SD.begin(SD_CS);
}

void showSDInfo() {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 10);
  tft.println("SD STORAGE");

  if (!sdConnected) {
    tft.setTextColor(ST77XX_RED);
    tft.setCursor(5, 40);
    tft.println("SD card not found");
    tft.setCursor(5, 65);
    tft.println("S1: back");
    return;
  }

  uint64_t totalBytes = SD.totalBytes();
  uint64_t usedBytes = SD.usedBytes();
  uint64_t freeBytes = totalBytes - usedBytes;

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 40);
  tft.print("Total: ");
  tft.print((double)totalBytes / 1048576.0, 2);
  tft.println(" MB");

  tft.setCursor(5, 60);
  tft.print("Used: ");
  tft.print((double)usedBytes / 1048576.0, 2);
  tft.println(" MB");

  tft.setCursor(5, 80);
  tft.print("Free: ");
  tft.print((double)freeBytes / 1048576.0, 2);
  tft.println(" MB");

  tft.setCursor(5, 110);
  tft.println("S1: back");
}

// ---------- Сохранение настроек ----------

void saveSettings() {
  if (!sdConnected) return;

  File file = SD.open("/settings.txt", FILE_WRITE);
  if (!file) return;

  file.println(selectedModel);
  file.close();
}

void loadSettings() {
  if (!sdConnected) return;

  File file = SD.open("/settings.txt", FILE_READ);
  if (!file) return;

  if (file.available()) {
    int savedModel = file.parseInt();

    if (savedModel >= 0 && savedModel < AI_MODEL_COUNT) {
      selectedModel = savedModel;
    }
  }

  file.close();
}

// ---------- Выбор AI-модели ----------

void selectAIModel() {
  currentScreen = 10;

  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 10);
  tft.println("SELECT AI MODEL");

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 35);
  tft.println("Use S2/S10 to change");
  tft.setCursor(5, 50);
  tft.println("S6: confirm");

  tft.setTextColor(ST77XX_YELLOW);
  tft.setCursor(5, 85);
  tft.println(AI_MODEL_NAMES[selectedModel]);

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 115);
  tft.println("S1: back");
}

// ---------- OpenRouter: JSON ----------

// Экранирование текста для JSON-запроса
String escapeJSON(String input) {
  String output = "";

  for (int i = 0; i < input.length(); i++) {
    char c = input[i];

    if (c == '"') output += "\\\"";
    else if (c == '\\') output += "\\\\";
    else if (c == '\n') output += "\\n";
    else if (c == '\r') output += "\\r";
    else if (c == '\t') output += "\\t";
    else output += c;
  }

  return output;
}

// Извлечение текста ответа из JSON
String extractAIContent(String json) {
  int messagePos = json.indexOf("\"message\"");
  if (messagePos < 0) messagePos = 0;

  int contentPos = json.indexOf("\"content\"",messagePos);
  if (contentPos < 0) return "AI response not found";

  int colonPos = json.indexOf(':', contentPos);
  if (colonPos < 0) return "Invalid AI response";

  int startQuote = json.indexOf('"', colonPos + 1);
  if (startQuote < 0) return "Empty AI response";

  String result = "";
  bool escaped = false;

  for (int i = startQuote + 1; i < json.length(); i++) {
    char c = json[i];

    if (escaped) {
      if (c == 'n') result += '\n';
      else if (c == 'r') result += '\r';
      else if (c == 't') result += '\t';
      else if (c == '"' || c == '\\' || c == '/') result += c;
      else {
        result += '\\';
        result += c;
      }

      escaped = false;
    } else if (c == '\\') {
      escaped = true;
    } else if (c == '"') {
      return result;
    } else {
      result += c;
    }
  }

  return "Could not read AI response";
}

// ---------- Отправка запроса AI ----------

String sendAIRequest(String prompt) {
  if (WiFi.status() != WL_CONNECTED) {
    return "Wi-Fi is not connected";
  }

  if (String(OPENROUTER_API_KEY).length() < 10 ||
      String(OPENROUTER_API_KEY) == "ВСТАВЬ_СВОЙ_КЛЮЧ") {
    return "OpenRouter API key is missing";
  }

  WiFiClientSecure client;

  // Для первого теста. Для постоянного использования
  // лучше настроить проверку сертификата сервера.
  client.setInsecure();

  HTTPClient http;

  if (!http.begin(client, "https://openrouter.ai/api/v1/chat/completions")) {
    return "Could not start HTTPS connection";
  }

  http.addHeader("Content-Type", "application/json");
  http.addHeader("Authorization", String("Bearer ") + OPENROUTER_API_KEY);
  http.addHeader("HTTP-Referer", "https://openrouter.ai/");
  http.addHeader("X-Title", DEVICE_NAME);

  String requestBody = "{";
  requestBody += "\"model\":\"";
  requestBody += AI_MODELS[selectedModel];
  requestBody += "\",";
  requestBody += "\"messages\":[{";
  requestBody += "\"role\":\"user\",";
  requestBody += "\"content\":\"";
  requestBody += escapeJSON(prompt);
  requestBody += "\"";
  requestBody += "}]";
  requestBody += "}";

  int httpCode = http.POST(requestBody);
  String response = http.getString();

  http.end();

  if (httpCode < 200 || httpCode >= 300) {
    return "API error: " + String(httpCode) + "\n" + response.substring(0, 180);
  }

  return extractAIContent(response);
}

// ---------- Обработка приложений ----------

void openApp(int app) {
  switch (app) {
    case 0:
      aiAssistant();
      break;

    case 1:
      calculator();
      break;

    case 2:
      wifiMenu();
      break;

    case 3:
      game();
      break;

    case 4:
      settings();
      break;

    case 5:
      countdown();
      break;

    case 6:
      sdStorage();
      break;

    default:
      drawMenu();
      break;
  }
}

// ---------- Обратный отсчёт ----------

void drawCountdown() {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 5);
  tft.println("COUNTDOWN");

  time_t now;
  time(&now);

  if (now < 1700000000) {
    tft.setTextColor(ST77XX_YELLOW);
    tft.setCursor(5, 40);
    tft.println("Waiting for internet time...");
    tft.setCursor(5, 65);
    tft.println("Connect Wi-Fi first");
    return;
  }

  // Отсчёт ведётся по UTC.
  setenv("TZ", "UTC0", 1);
  tzset();

  struct tm currentTime;
  gmtime_r(&now, &currentTime);

  int targetDays[2] = {26, 31};
  int targetMonths[2] = {12, 12};
  const char* targetNames[2] = {"26 DECEMBER", "31 DECEMBER"};

  for (int i = 0; i < 2; i++) {
    struct tm target = {};
    target.tm_year = currentTime.tm_year;
    target.tm_mon = targetMonths[i] - 1;
    target.tm_mday = targetDays[i];
    target.tm_hour = 0;
    target.tm_min = 0;
    target.tm_sec = 0;

    time_t targetTime = mktime(&target);

    if (targetTime <= now) {
      target.tm_year++;
      targetTime = mktime(&target);
    }

    long long remaining = (long long)targetTime - (long long)now;

    long days = remaining / 86400;
    long hours = (remaining % 86400) / 3600;
    long minutes = (remaining % 3600) / 60;
    long seconds = remaining % 60;

    int y = 35 + i * 85;

    tft.setTextColor(ST77XX_YELLOW);
    tft.setCursor(5, y);
    tft.println(targetNames[i]);

    tft.setTextColor(ST77XX_WHITE);
    tft.setCursor(5, y + 20);
    tft.print(days);
    tft.print("d ");
    tft.print(hours);
    tft.print("h ");
    tft.print(minutes);
    tft.print("m ");
    tft.print(seconds);
    tft.println("s");
  }

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(5, 220);
  tft.println("S1: back");
}

// ---------- Запуск SVOOS ----------

void setup() {
  Serial.begin(115200);

  pinMode(TOUCH_PIN, INPUT);

  tft.init(TFT_WIDTH, TFT_HEIGHT);
  tft.setRotation(0);
  tft.fillScreen(ST77XX_BLACK);

  SPI.begin(TFT_SCLK, SD_MISO, TFT_MOSI, TFT_CS);
  Wire.begin(I2C_SDA, I2C_SCL);

  bootScreen();

  checkPCF8574();
  checkSD();

  loadSettings();

  systemReady = true;

  drawMenu();

  // Подключение Wi-Fi для сети и синхронизации времени
  connectWiFi();

  if (wifiConnected) {
    configTime(0, 0, "pool.ntp.org", "time.nist.gov");
  }

  drawMenu();
}

// ---------- Главный цикл ----------

void loop() {
  handleKeyboard();
  handleTouchButton();

  static unsigned long lastCountdownUpdate = 0;

  if (currentScreen == 6 &&
      millis() - lastCountdownUpdate >= 1000) {
    lastCountdownUpdate = millis();
    drawCountdown();
  }

  delay(20);
}

// ==========================================
// SVOOS 1.2V — PART 5/7
// MINECRAFT FIRST PERSON RAYCAST ENGINE
// ==========================================

// ==========================================
// GAME MENU
// ==========================================

void drawGameMenu() {
  tft.fillScreen(ST77XX_BLACK);

  tft.setTextColor(ST77XX_CYAN);
  tft.setTextSize(2);
  tft.setCursor(48, 15);
  tft.println("SVOOS GAME");

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_WHITE);

  tft.setCursor(35, 65);
  tft.println(gameMenuChoice == 0 ? "> MINECRAFT 3D" : "  MINECRAFT 3D");

  tft.setCursor(35, 95);
  tft.println(gameMenuChoice == 1 ? "> DOOM RAYCAST" : "  DOOM RAYCAST");

  tft.setTextColor(ST77XX_YELLOW);
  tft.setCursor(20, 170);
  tft.println("S2/S10: SELECT");

  tft.setCursor(20, 190);
  tft.println("S6: OPEN");

  tft.setCursor(20, 210);
  tft.println("S1: BACK");
}

void handleGameMenu(int button) {
  if (button == 1) {
    currentScreen = 0;
    drawMenu();
    return;
  }

  if (button == 2 || button == 10) {
    gameMenuChoice = 1 - gameMenuChoice;
    drawGameMenu();
    return;
  }

  if (button == 6) {
    if (gameMenuChoice == 0) {
      minecraft();
    } else {
      doomGame();
    }
  }
}

// ==========================================
// MINECRAFT SETTINGS
// ==========================================

const float MC_FOV = 1.04719755f;
const float MC_MAX_DISTANCE = 12.0f;
const float MC_RAY_STEP = 0.04f;
const float MC_MOVE_SPEED = 0.22f;
const float MC_TURN_SPEED = 0.18f;

const int MC_HORIZON = 155;
const int MC_VIEW_TOP = 22;
const int MC_VIEW_BOTTOM = 286;

// ==========================================
// WORLD GENERATION
// ==========================================

void mcInitWorld() {
  for (int y = 0; y < MC_MAP_H; y++) {
    for (int x = 0; x < MC_MAP_W; x++) {
      if (x == 0 || y == 0 ||
          x == MC_MAP_W - 1 ||
          y == MC_MAP_H - 1) {
        mcWorld[y][x] = MC_STONE;
      } else {
        mcWorld[y][x] = MC_AIR;
      }
    }
  }

  // Камни
  mcWorld[5][6] = MC_STONE;
  mcWorld[8][9] = MC_STONE;
  mcWorld[11][5] = MC_STONE;

  // Деревья
  mcWorld[6][9] = MC_WOOD;
  mcWorld[5][9] = MC_LEAVES;
  mcWorld[6][8] = MC_LEAVES;
  mcWorld[6][10] = MC_LEAVES;
  mcWorld[7][9] = MC_LEAVES;

  mcWorld[10][12] = MC_WOOD;
  mcWorld[9][12] = MC_LEAVES;
  mcWorld[10][11] = MC_LEAVES;
  mcWorld[10][13] = MC_LEAVES;
  mcWorld[11][12] = MC_LEAVES;

  mcWorldReady = true;
}

// ==========================================
// BLOCK CHECK
// ==========================================

bool mcInside(int x, int y) {
  return x >= 0 && x < MC_MAP_W &&
         y >= 0 && y < MC_MAP_H;
}

bool mcSolid(int x, int y) {
  if (!mcInside(x, y)) return true;

  byte block = mcWorld[y][x];

  return block != MC_AIR &&
         block != MC_WATER;
}

bool mcCanMove(float x, float y) {
  return !mcSolid((int)x, (int)y);
}

// ==========================================
// RAYCAST
// ==========================================

bool mcCastRay(
  float angle,
  float &distance,
  int &hitX,
  int &hitY
) {
  float rayX = cosf(angle);
  float rayY = sinf(angle);

  for (float d = 0.08f;
       d < MC_MAX_DISTANCE;
       d += MC_RAY_STEP) {

    float testX = mcPosX + rayX * d;
    float testY = mcPosY + rayY * d;

    int mapX = (int)testX;
    int mapY = (int)testY;

    if (!mcInside(mapX, mapY)) {
      distance = d;
      hitX = mapX;
      hitY = mapY;
      return true;
    }

    if (mcWorld[mapY][mapX] != MC_AIR) {
      distance = d;
      hitX = mapX;
      hitY = mapY;
      return true;
    }
  }

  distance = MC_MAX_DISTANCE;
  hitX = -1;
  hitY = -1;
  return false;
}

// ==========================================
// BLOCK COLORS
// ==========================================

uint16_t mcGetBlockColor(byte block, float distance) {
  uint16_t color;

  switch (block) {
    case MC_GRASS:
      color = 0x07E0;
      break;

    case MC_DIRT:
      color = 0xA145;
      break;

    case MC_STONE:
      color = 0x8410;
      break;

    case MC_WOOD:
      color = 0xA145;
      break;

    case MC_LEAVES:
      color = 0x05E0;
      break;

    case MC_WATER:
      color = 0x001F;
      break;

    default:
      color = ST77XX_WHITE;
      break;
  }

  if (distance > 8.0f) return 0x4208;
  if (distance > 5.0f) return 0x7BEF;

  return color;
}

// ==========================================
// HOTBAR
// ==========================================

void mcDrawHotbar() {
  tft.fillRect(0, 286, 240, 34, ST77XX_BLACK);

  for (int i = 0; i < 9; i++) {
    int x = 12 + i * 24;

    uint16_t border =
      (i == mcSelectedSlot) ?
      ST77XX_YELLOW : ST77XX_WHITE;

    tft.drawRect(x, 290, 22, 24, border);

    uint16_t color = ST77XX_BLACK;

    switch (mcHotbar[i]) {
      case MC_GRASS: color = 0x07E0; break;
      case MC_DIRT: color = 0xA145; break;
      case MC_STONE: color = 0x8410; break;
      case MC_WOOD: color = 0xA145; break;
      case MC_LEAVES: color = 0x05E0; break;
      case MC_WATER: color = 0x001F; break;
    }

    if (mcHotbar[i] != MC_AIR) {
      tft.fillRect(x + 5, 296, 12, 12, color);
    }
  }
}

// ==========================================
// DRAW MINECRAFT
// ==========================================

void drawMinecraft() {
  // Небо
  tft.fillRect(
    0, MC_VIEW_TOP,
    240, MC_HORIZON - MC_VIEW_TOP,
    0x18FF
  );

  // Земля
  tft.fillRect(
    0, MC_HORIZON,
    240, MC_VIEW_BOTTOM - MC_HORIZON,
    0x4208
  );

  // Лучи
  for (int ray = 0; ray < MC_RENDER_W; ray++) {

    float camera =
      ((float)ray / (float)(MC_RENDER_W - 1) - 0.5f)
      * MC_FOV;

    float rayAngle = mcAngle + camera;

    float distance;
    int hitX;
    int hitY;

    bool hit = mcCastRay(
      rayAngle,
      distance,
      hitX,
      hitY
    );

    if (!hit) continue;

    float corrected =
      distance * cosf(camera);

    if (corrected < 0.1f) corrected = 0.1f;

    int wallHeight =
      (int)(160.0f / corrected);

    if (wallHeight > 260) wallHeight = 260;

    int top = MC_HORIZON - wallHeight / 2;
    int bottom = MC_HORIZON + wallHeight / 2;

    if (top < MC_VIEW_TOP) top = MC_VIEW_TOP;
    if (bottom > MC_VIEW_BOTTOM) bottom = MC_VIEW_BOTTOM;

    byte block = mcWorld[hitY][hitX];

    uint16_t color =
      mcGetBlockColor(block, corrected);

    int screenX = ray * 2;

    tft.fillRect(
      screenX,
      top,
      2,
      bottom - top,
      color
    );
  }

  // Прицел
  tft.drawFastHLine(
    115, MC_HORIZON, 10, ST77XX_WHITE
  );

  tft.drawFastVLine(
    120, MC_HORIZON - 5, 10, ST77XX_WHITE
  );

  // Заголовок
  tft.fillRect(0, 0, 240, 20, ST77XX_BLACK);

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 6);
  tft.print("SVOOS MINECRAFT");

  // Подсказки
  tft.fillRect(0, 264, 240, 22, ST77XX_BLACK);

  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(3, 266);
  tft.print("S2/S10 MOVE  S5/S7 TURN");

  tft.setCursor(3, 276);
  tft.print("S6 BREAK  S8 PLACE  S1 BACK");

  mcDrawHotbar();
}

// ==========================================
// PLAYER MOVEMENT
// ==========================================

void mcMovePlayer(float direction) {
  float nextX =
    mcPosX + cosf(mcAngle) * direction;

  float nextY =
    mcPosY + sinf(mcAngle) * direction;

  if (mcCanMove(nextX, mcPosY)) {
    mcPosX = nextX;
  }

  if (mcCanMove(mcPosX, nextY)) {
    mcPosY = nextY;
  }
}

// ==========================================
// BREAK BLOCK
// ==========================================

void mcBreakBlock() {
  float distance;
  int hitX;
  int hitY;

  if (mcCastRay(mcAngle, distance, hitX, hitY)) {
    if (mcInside(hitX, hitY)) {
      mcWorld[hitY][hitX] = MC_AIR;
    }
  }
}

// ==========================================
// PLACE BLOCK
// ==========================================

void mcPlaceBlock() {
  float distance;
  int hitX;
  int hitY;

  if (!mcCastRay(mcAngle, distance, hitX, hitY)) {
    return;
  }

  float placeDistance = distance - 0.20f;

  int placeX =(int)(mcPosX + cosf(mcAngle) * placeDistance);

  int placeY =
    (int)(mcPosY + sinf(mcAngle) * placeDistance);

  if (!mcInside(placeX, placeY)) return;

  if (mcWorld[placeY][placeX] != MC_AIR) return;

  if (placeX == (int)mcPosX &&
      placeY == (int)mcPosY) return;

  byte block = mcHotbar[mcSelectedSlot];

  if (block != MC_AIR) {
    mcWorld[placeY][placeX] = block;
  }
}

// ==========================================
// START MINECRAFT
// ==========================================

void minecraft() {
  currentScreen = 8;

  if (!mcWorldReady) {
    mcInitWorld();
  }

  mcPosX = 2.5f;
  mcPosY = 2.5f;
  mcAngle = 0.0f;

  mcSelectedSlot = 0;

  drawMinecraft();
}

// ==========================================
// MINECRAFT CONTROLS
// ==========================================

void handleMinecraft(int button) {
  if (button == 1) {
    currentScreen = 4;
    drawGameMenu();
    return;
  }

  // Вперёд
  if (button == 2) {
    mcMovePlayer(MC_MOVE_SPEED);
  }

  // Назад
  else if (button == 10) {
    mcMovePlayer(-MC_MOVE_SPEED);
  }

  // Поворот влево
  else if (button == 5) {
    mcAngle -= MC_TURN_SPEED;
  }

  // Поворот вправо
  else if (button == 7) {
    mcAngle += MC_TURN_SPEED;
  }

  // Сломать блок
  else if (button == 6) {
    mcBreakBlock();
  }

  // Поставить блок
  else if (button == 8) {
    mcPlaceBlock();
  }

  // Предыдущий слот
  else if (button == 9) {
    mcSelectedSlot--;
    if (mcSelectedSlot < 0) {
      mcSelectedSlot = 8;
    }
  }

  // Следующий слот
  else if (button == 11) {
    mcSelectedSlot++;
    if (mcSelectedSlot > 8) {
      mcSelectedSlot = 0;
    }
  }

  // Нормализация угла
  if (mcAngle < 0) {
    mcAngle += 6.2831853f;
  }

  if (mcAngle >= 6.2831853f) {
    mcAngle -= 6.2831853f;
  }

  drawMinecraft();
}

// ==========================================
// END OF PART 5/7
// ==========================================

// ==========================================
// SVOOS - PART 6/7
// DOOM-STYLE RAYCASTING
// ==========================================

const char* doomMap[10] = {
  "1111111111",
  "1000000001",
  "1011000001",
  "1000000101",
  "1000000101",
  "1000000001",
  "1010001101",
  "1000000001",
  "1000000001",
  "1111111111"
};

float doomPlayerX = 1.5;
float doomPlayerY = 1.5;
float doomAngle = 0.0;

const float DOOM_PI = 3.14159265;
const float DOOM_FOV = 1.04719755;

// Проверка: есть ли стена в клетке.
bool doomWall(int x, int y) {
  if (x < 0 || x >= 10 || y < 0 || y >= 10) {
    return true;
  }

  return doomMap[y][x] == '1';
}

// Проверка возможности перемещения.
bool doomCanMove(float x, float y) {
  return !doomWall((int)x, (int)y);
}

// Рисование игры.
void drawDoom() {
  // Небо.
  tft.fillRect(0, 0, 240, 120, 0x18E3);

  // Пол.
  tft.fillRect(0, 120, 240, 120, 0x4208);

  const int rays = 120;
  const float maxDistance = 10.0;

  for (int i = 0; i < rays; i++) {
    float camera = ((float)i / (float)rays) - 0.5;
    float rayAngle = doomAngle + camera * DOOM_FOV;

    float rayX = cosf(rayAngle);
    float rayY = sinf(rayAngle);

    float distance = 0.05;

    // Ищем ближайшую стену.
    while (distance < maxDistance) {
      float testX = doomPlayerX + rayX * distance;
      float testY = doomPlayerY + rayY * distance;

      if (doomWall((int)testX, (int)testY)) {
        break;
      }

      distance += 0.04;
    }

    // Коррекция искажения по краям экрана.
    float correctedDistance =
      distance * cosf(rayAngle - doomAngle);

    if (correctedDistance < 0.1) {
      correctedDistance = 0.1;
    }

    int wallHeight = (int)(150.0 / correctedDistance);

    if (wallHeight > 220) wallHeight = 220;

    int wallTop = 120 - wallHeight / 2;
    int wallBottom = wallTop + wallHeight;

    if (wallTop < 0) wallTop = 0;
    if (wallBottom > 240) wallBottom = 240;

    // Чем дальше стена, тем темнее.
    uint16_t wallColor;

    if (distance < 2.0) {
      wallColor = ST77XX_WHITE;
    } else if (distance < 4.0) {
      wallColor = 0xBDF7;
    } else if (distance < 6.0) {
      wallColor = 0x7BEF;
    } else {
      wallColor = 0x4208;
    }

    int screenX = i * 2;

    tft.fillRect(
      screenX,
      wallTop,
      2,
      wallBottom - wallTop,
      wallColor
    );
  }

  // Прицел.
  tft.drawFastHLine(116, 120, 9, ST77XX_RED);
  tft.drawFastVLine(120, 116, 9, ST77XX_RED);

  // Заголовок и управление.
  tft.fillRect(0, 0, 240, 12, ST77XX_BLACK);
  tft.setTextSize(1);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 2);
  tft.print("SVOOS DOOM");

  tft.fillRect(0, 222, 240, 18, ST77XX_BLACK);
  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(3, 227);
  tft.print("S2/S10 MOVE  S5/S7 TURN");
}

// Запуск Doom.
void doomGame() {
  currentScreen = 9;

  doomPlayerX = 1.5;
  doomPlayerY = 1.5;
  doomAngle = 0.0;

  drawDoom();
}

// Управление Doom.
void handleDoom(int button) {
  if (button == 1) {
    currentScreen = 4;
    drawGameMenu();
    return;
  }

  if (button == 5) {
    doomAngle -= 0.15;
  }

  if (button == 7) {
    doomAngle += 0.15;
  }

  if (doomAngle < 0) {
    doomAngle += 2.0 * DOOM_PI;
  }

  if (doomAngle > 2.0 * DOOM_PI) {
    doomAngle -= 2.0 * DOOM_PI;
  }

  float moveX = cosf(doomAngle) * 0.2;
  float moveY = sinf(doomAngle) * 0.2;

  if (button == 2) {
    float nextX = doomPlayerX + moveX;
    float nextY = doomPlayerY + moveY;

    if (doomCanMove(nextX, nextY)) {
      doomPlayerX = nextX;
      doomPlayerY = nextY;
    }
  }

  if (button == 10) {
    float nextX = doomPlayerX - moveX;
    float nextY = doomPlayerY - moveY;

    if (doomCanMove(nextX, nextY)) {
      doomPlayerX = nextX;
      doomPlayerY = nextY;
    }
  }

  drawDoom();
}

// ==========================================
// SVOOS - PART 7/7
// CALCULATOR WITH SCREEN KEYBOARD
// ==========================================

// Раскладка экранной клавиатуры.
const char calcKeys[16] = {
  '7', '8', '9', '/',
  '4', '5', '6', '*',
  '1', '2', '3', '-',
  '0', '.', '=', '+'
};

// Переменные для вычисления выражения.
String calcParseInput = "";
int calcParsePos = 0;
bool calcParseError = false;

// Прототипы парсера.
double calcParseExpression();
double calcParseTerm();
double calcParseFactor();

// Запуск калькулятора.
// ЭТУ ФУНКЦИЮ НУЖНО ПОСТАВИТЬ ВМЕСТО СТАРОЙ calculator().
// Рисование калькулятора.
void drawCalculator() {
  tft.fillScreen(ST77XX_BLACK);

  tft.setTextSize(2);
  tft.setTextColor(ST77XX_CYAN);
  tft.setCursor(5, 5);
  tft.println("CALCULATOR");

  tft.drawRect(4, 30, 232, 37, ST77XX_WHITE);

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_WHITE);
  tft.setCursor(8, 36);

  if (calcExpressionText.length() > 29) {
    tft.print(calcExpressionText.substring(
      calcExpressionText.length() - 29
    ));
  } else {
    tft.print(calcExpressionText);
  }

  tft.setTextColor(ST77XX_GREEN);
  tft.setCursor(8, 52);
  tft.print(calcAnswerText);

  // Экранная клавиатура 4x4.
  for (int i = 0; i < 16; i++) {
    int col = i % 4;
    int row = i / 4;

    int x = 5 + col * 58;
    int y = 76 + row * 34;

    uint16_t color = (i == calcSelectedKey)
      ? ST77XX_BLUE
      : 0x4208;

    tft.fillRect(x, y, 52, 29, color);
    tft.drawRect(x, y, 52, 29, ST77XX_WHITE);

    tft.setTextSize(2);
    tft.setTextColor(ST77XX_WHITE);
    tft.setCursor(x + 19, y + 6);
    tft.print(calcKeys[i]);
  }

  tft.setTextSize(1);
  tft.setTextColor(ST77XX_YELLOW);
  tft.setCursor(5, 218);
  tft.print("S6: SELECT  S8: CALC");

  tft.setCursor(5, 230);
  tft.print("S11: DEL S12: CLEAR S1: EXIT");
}

// Добавление символа в выражение.
void calcAddCharacter(char symbol) {
  if (symbol == '=') {
    calculateExpression();
    return;
  }

  if (calcExpressionText.length() < 25) {
    calcExpressionText += symbol;
    calcAnswerText = "";
  }

  drawCalculator();
}

// Управление экранной клавиатурой.
void handleCalculatorKeyboard(int button) {
  if (button == 1) {
    currentScreen = 0;
    drawMenu();
    return;
  }

  // Влево.
  if (button == 5) {
    if (calcSelectedKey % 4 > 0) {
      calcSelectedKey--;
    }
    drawCalculator();
    return;
  }

  // Вправо.
  if (button == 7) {
    if (calcSelectedKey % 4 < 3) {
      calcSelectedKey++;
    }
    drawCalculator();
    return;
  }

  // Вверх.
  if (button == 2) {
    if (calcSelectedKey >= 4) {
      calcSelectedKey -= 4;
    }
    drawCalculator();
    return;
  }

  // Вниз.
  if (button == 10) {
    if (calcSelectedKey < 12) {
      calcSelectedKey += 4;
    }
    drawCalculator();
    return;
  }

  // Выбрать символ.
  if (button == 6) {
    calcAddCharacter(calcKeys[calcSelectedKey]);
    return;
  }

  // Вычислить.
  if (button == 8) {
    calculateExpression();
    return;
  }

  // Удалить последний символ.
  if (button == 11) {
    if (calcExpressionText.length() > 0) {
      calcExpressionText.remove(
        calcExpressionText.length() - 1
      );
    }

    calcAnswerText = "";
    drawCalculator();
    return;
  }

  // Очистить.
  if (button == 12) {
    calcExpressionText = "";
    calcAnswerText = "";
    drawCalculator();
    return;
  }
}

// Чтение числа.
double calcParseFactor() {
  if (calcParsePos >= calcParseInput.length()) {
    calcParseError = true;
    return 0;
  }

  // Унарный плюс.
  if (calcParseInput.charAt(calcParsePos) == '+') {
    calcParsePos++;
    return calcParseFactor();
  }

  // Унарный минус.
  if (calcParseInput.charAt(calcParsePos) == '-') {
    calcParsePos++;
    return -calcParseFactor();
  }

  double number = 0;
  double decimalPlace = 0.1;
  bool hasDigit = false;
  bool decimalStarted = false;

  while (calcParsePos < calcParseInput.length()) {
    char c = calcParseInput.charAt(calcParsePos);

    if (c >= '0' && c <= '9') {
      hasDigit = true;

      if (!decimalStarted) {
        number = number * 10 + (c - '0');
      } else {
        number += (c - '0') * decimalPlace;
        decimalPlace *= 0.1;
      }

      calcParsePos++;
    }
    else if (c == '.' && !decimalStarted) {
      decimalStarted = true;
      calcParsePos++;
    }
    else {
      break;
    }
  }

  if (!hasDigit) {
    calcParseError = true;
    return 0;
  }

  return number;
}

// Умножение и деление.
double calcParseTerm() {
  double value = calcParseFactor();

  while (calcParsePos < calcParseInput.length()) {
    char operation = calcParseInput.charAt(calcParsePos);

    if (operation != '*' && operation != '/') {
      break;
    }

    calcParsePos++;

    double nextValue = calcParseFactor();

    if (operation == '*') {
      value *= nextValue;
    } else {
      if (nextValue == 0) {
        calcParseError = true;
        return 0;
      }

      value /= nextValue;
    }
  }

  return value;
}

// Сложение и вычитание.
double calcParseExpression() {
  double value = calcParseTerm();

  while (calcParsePos < calcParseInput.length()) {
    char operation = calcParseInput.charAt(calcParsePos);

    if (operation != '+' && operation != '-') {
      break;
    }

    calcParsePos++;

    double nextValue = calcParseTerm();

    if (operation == '+') {
      value += nextValue;
    } else {
      value -= nextValue;
    }
  }

  return value;
}

// Вычисление.
void calculateExpression() {
  if (calcExpressionText.length() == 0) {
    calcAnswerText = "EMPTY";
    drawCalculator();
    return;
  }

  calcParseInput = calcExpressionText;
  calcParsePos = 0;
  calcParseError = false;

  double result = calcParseExpression();

  if (calcParsePos != calcParseInput.length()) {
    calcParseError = true;
  }

  if (calcParseError) {
    calcAnswerText = "ERROR";
  } else {
    calcAnswerText = "= " + String(result, 6);
  }

  drawCalculator();
}
