#include <Wire.h>
#include <U8g2lib.h>
#include <SPI.h>
#include <SD.h>
#include <time.h>
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
#include <WebServer.h>
#include <esp_sleep.h> 
#include <math.h> 
#include "driver/i2s.h"

// --- KONFIGURASI WIFI & NTP ---
const char* ssid = "LAWAS GANK";     
const char* password = "BogorSukabumi01"; 
const char* ntpServer1 = "ntp.bmkg.go.id"; 
const char* ntpServer2 = "time.cloudflare.com";
const char* ntpServer3 = "time.google.com";
const long  gmtOffset_sec = 7 * 3600;   
const int   daylightOffset_sec = 0;

// --- KONFIGURASI PIN ---
#define OLED_SDA 7
#define OLED_SCL 6
U8G2_SSD1306_128X64_NONAME_F_HW_I2C u8g2(U8G2_R0, U8X8_PIN_NONE);

#define SD_CS    3
#define SD_SCK   4
#define SD_MOSI  5
#define SD_MISO  10 

#define BTN1 21 
#define BTN2 20 
#define BTN3 2  

#define I2S_BCLK 0
#define I2S_LRC  1
#define I2S_DIN  8

WebServer server(80); 

bool webUp = false;
bool webDown = false;
bool webSelect = false;
bool webBack = false; 
bool webOpPlus = false, webOpMinus = false, webOpMul = false, webOpDiv = false;
bool wirelessEnabled = false; 

// --- VARIABEL MENU ---
#define MAX_MENU 99
String menuNames[MAX_MENU];
String menuSubFiles[MAX_MENU];
int totalMenu = 0;
int menuTerpilih = 0;

#define MAX_SUB_MENU 99
String subMenuNames[MAX_SUB_MENU];
String subMenuFiles[MAX_SUB_MENU];
char subMenuTypes[MAX_SUB_MENU]; 
unsigned long subMenuDurations[MAX_SUB_MENU];
int totalSubMenu = 0;
int subMenuTerpilih = 0;
String currentSubMenuFile = "";

#define MAX_LIRIK 999
struct LirikData {
  unsigned long startMs;
  unsigned long endMs;
  String baris1;
  String baris2;
};
LirikData daftarLirik[MAX_LIRIK];
int totalLirik = 0;

// --- VARIABEL ALARM ---
#define MAX_ALARM 99
int alarmYear[MAX_ALARM];
int alarmMonth[MAX_ALARM];
int alarmDay[MAX_ALARM];
int alarmHour[MAX_ALARM];
int alarmMinute[MAX_ALARM];
bool alarmActive[MAX_ALARM];
int totalAlarm = 0;
int alarmTerpilih = 0;
bool isAlarmRinging = false;
String lastAlarmTimeString = ""; 
int alarmMenuState = 0; 
int alarmActionChoice = 0; 
int alarmDeleteChoice = 0; 

// --- VARIABEL TIMER ---
unsigned long swStartTime = 0;
unsigned long swElapsedTime = 0;
bool isTimerRunning = false;

// --- VARIABEL KALKULATOR ---
String calcNum1 = "0";
String calcNum2 = "0";
char calcOp = '+';
int calcState = 0; 

// --- VARIABEL PENGATURAN (0..7) ---
const int TOTAL_SET_ITEMS = 8;
int setItemIdx = 0;
bool setEditMode = false;
int kecerahanPersen = 80; // 0..100
int suaraPersen = 50;     // 0..100
String setSdInfo = "Cek...";
String setWifiActionInfo = "";

// --- VARIABEL AUDIO WAV (I2S + SD) ---
struct WavPlayerState {
  File file;
  bool active;
  uint32_t sampleRate;
  uint16_t numChannels;
  uint16_t bitsPerSample;
  uint32_t bytesRemaining;
};

WavPlayerState sfxWav;
uint32_t currentI2sRate = 16000;
uint8_t wavRawBuf[512];
int16_t wavOutBuf[512];

// --- VARIABEL CHECK CRYPTO ---
int cryptoCoinIdx = 0;      // 0: BTC, 1: ETH, 2: SOL
bool cryptoUseIDR = true;   // true: IDR, false: USD
String cryptoPriceStr = "-";
String cryptoStatusStr = "Siap";
bool cryptoLoaded = false;
int wifiPromptChoice = 0;   // 0: Konek, 1: Skip/Engk dulu
int wifiPromptReturnState = 0;

// --- VARIABEL CHECK SAHAM ---
int sahamIdx = 0;           // 0: BBCA, 1: BBRI, 2: TLKM
String sahamPriceStr = "-";
String sahamStatusStr = "Siap";

// --- VARIABEL JADWAL SHOLAT (KOTA SUKABUMI) ---
String sholatFajr = "--:--";
String sholatDhuhr = "--:--";
String sholatAsr = "--:--";
String sholatMaghrib = "--:--";
String sholatIsha = "--:--";
String sholatStatusStr = "Siap";
int sholatPage = 0;         // 0: Subuh/Dzuhur/Ashar, 1: Maghrib/Isya

// --- VARIABEL DINO GAME ---
int dinoY = 38; 
int dinoVy = 0;
int obsX = 128;
int gameScore = 0;
int bestDino = 0;
int groundOffset = 0;
bool gameOver = false;

// --- VARIABEL FLAPPY BIRD ---
float birdY = 30.0;
float birdVy = 0.0;
int pipeX = 128;
int pipeGapY = 28;
int pipeGapH = 22;
int flappyScore = 0;
int bestFlappy = 0;
int flappyGroundOffset = 0;
bool flappyGameOver = false;

// --- VARIABEL MARIO GAME ---
float marioX = 20.0, marioY = 38.0, marioVy = 0.0;
int marioScore = 0;
int bestMario = 0;
int marioScroll = 0;
int enemyX = 110;
int enemyDir = -1;
bool enemyAlive = true;
bool qBlockHit = false;
bool marioGameOver = false;

// --- VARIABEL BALAP MOBIL ---
int carLane = 1;
int carObsLane = 0;
int carObsY = 12;
int rallyScore = 0;
int bestRally = 0;
int roadScroll = 0;
bool rallyGameOver = false;

// --- VARIABEL BALAP MOTOR ---
int motoLane = 1;
int motoObsLane = 2;
int motoObsY = 12;
int motoScore = 0;
int bestMoto = 0;
int motoRoadScroll = 0;
bool motoGameOver = false;

// --- VARIABEL GALAGA / SPACE GAME ---
#define GALAGA_COLS 6
#define GALAGA_ROWS 2
#define MAX_PLAYER_BULLETS 6
#define MAX_ENEMY_BULLETS 5

int galagaPlayerX = 60;
const int galagaPlayerY = 55;
int galagaScore = 0;
int bestGalaga = 0;
bool galagaGameOver = false;
bool galagaWinner = false;
int galagaWave = 1;
bool galagaBossActive = false;
int galagaBossX = 52;
int galagaBossY = 13;
int galagaBossHp = 50;
int galagaBossDir = 1;

int galagaEnemyX[GALAGA_ROWS][GALAGA_COLS];
int galagaEnemyY[GALAGA_ROWS][GALAGA_COLS];
int galagaEnemyHp[GALAGA_ROWS][GALAGA_COLS];
bool galagaEnemyAlive[GALAGA_ROWS][GALAGA_COLS];
unsigned long galagaEnemyRespawnAt[GALAGA_ROWS][GALAGA_COLS];

int galagaEnemyDir = 1;
int galagaMoveTick = 0;
unsigned long galagaLastShotMs = 0;
unsigned long galagaLastEnemyShotMs = 0;

struct GalagaBullet {
  bool active;
  int x;
  int y;
};
GalagaBullet pBullets[MAX_PLAYER_BULLETS];
GalagaBullet eBullets[MAX_ENEMY_BULLETS];

// --- VARIABEL RAYCASTER GAME ---
float px = 1.5, py = 1.5, pa = 0.0; 
const int MAP_W = 40;
const int MAP_H = 40;
const int mazeMap[MAP_H][MAP_W] = {
  {1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1},
  {1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1},
  {1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1},
  {1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,1},
  {1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,0,1},
  {1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,1},
  {1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,0,1},
  {1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,0,1},
  {1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,0,1},
  {1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,0,1},
  {1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,1,0,0,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,0,1},
  {1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2,1},
  {1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1}
};

// --- STATE MACHINE ---
int appState = 0; 
int wifiMenuTerpilih = 0;
int wifiRetryChoice = 0;
uint8_t frameBuffer[1024]; 

// --- VARIABEL DETEKSI 3 TOMBOL BERSAMAAN ---
unsigned long btn1Time = 0, btn2Time = 0, btn3Time = 0;
const unsigned long MULTI_PRESS_WINDOW = 250;

void gambarMenu(int offsetX = 0);
void gambarSubMenu(int offsetY = 0);
bool konekWiFi();
void setupWebServerRoutes();

// --- FUNGSI AUDIO I2S & WAV ---
void initAudioI2S() {
  i2s_config_t cfg = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_TX),
    .sample_rate = currentI2sRate,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
    .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
    .communication_format = I2S_COMM_FORMAT_STAND_I2S,
    .intr_alloc_flags = 0,
    .dma_buf_count = 6,
    .dma_buf_len = 256,
    .use_apll = false,
    .tx_desc_auto_clear = true,
    .fixed_mclk = 0
  };

  i2s_pin_config_t pins = {
    .bck_io_num = I2S_BCLK,
    .ws_io_num = I2S_LRC,
    .data_out_num = I2S_DIN,
    .data_in_num = I2S_PIN_NO_CHANGE
  };

  i2s_driver_install(I2S_NUM_0, &cfg, 0, NULL);
  i2s_set_pin(I2S_NUM_0, &pins);
  i2s_zero_dma_buffer(I2S_NUM_0);
  sfxWav.active = false;
}

void tutupWav(WavPlayerState &w) {
  if (w.file) w.file.close();
  w.active = false;
  w.bytesRemaining = 0;
}

bool bukaWav(WavPlayerState &w, const char* path) {
  tutupWav(w);
  File f = SD.open(path, FILE_READ);
  if (!f) return false;

  uint8_t hdr[12];
  if (f.read(hdr, 12) != 12 || memcmp(hdr, "RIFF", 4) != 0 || memcmp(hdr + 8, "WAVE", 4) != 0) {
    f.close();
    return false;
  }

  uint16_t audioFormat = 0;
  uint16_t numChannels = 0;
  uint32_t sampleRate = 0;
  uint16_t bitsPerSample = 0;
  uint32_t dataSize = 0;
  bool foundFmt = false;
  bool foundData = false;

  while (f.available() >= 8) {
    uint8_t chunkHdr[8];
    if (f.read(chunkHdr, 8) != 8) break;
    uint32_t chunkSize = (uint32_t)chunkHdr[4] |
                         ((uint32_t)chunkHdr[5] << 8) |
                         ((uint32_t)chunkHdr[6] << 16) |
                         ((uint32_t)chunkHdr[7] << 24);

    if (memcmp(chunkHdr, "fmt ", 4) == 0 && chunkSize >= 16) {
      uint8_t fmt[16];
      if (f.read(fmt, 16) != 16) break;
      audioFormat = (uint16_t)fmt[0] | ((uint16_t)fmt[1] << 8);
      numChannels = (uint16_t)fmt[2] | ((uint16_t)fmt[3] << 8);
      sampleRate = (uint32_t)fmt[4] | ((uint32_t)fmt[5] << 8) |
                   ((uint32_t)fmt[6] << 16) | ((uint32_t)fmt[7] << 24);
      bitsPerSample = (uint16_t)fmt[14] | ((uint16_t)fmt[15] << 8);
      if (chunkSize > 16) f.seek(f.position() + (chunkSize - 16));
      foundFmt = true;
    } else if (memcmp(chunkHdr, "data", 4) == 0) {
      dataSize = chunkSize;
      foundData = true;
      break;
    } else {
      uint32_t skip = chunkSize + (chunkSize & 1);
      f.seek(f.position() + skip);
    }
  }

  if (!foundFmt || !foundData || audioFormat != 1 ||
      (numChannels != 1 && numChannels != 2) ||
      (bitsPerSample != 8 && bitsPerSample != 16) ||
      sampleRate < 4000 || sampleRate > 48000 || dataSize == 0) {
    f.close();
    return false;
  }

  if (sampleRate != currentI2sRate) {
    i2s_set_sample_rates(I2S_NUM_0, sampleRate);
    currentI2sRate = sampleRate;
  }

  w.file = f;
  w.active = true;
  w.sampleRate = sampleRate;
  w.numChannels = numChannels;
  w.bitsPerSample = bitsPerSample;
  w.bytesRemaining = dataSize;
  return true;
}

void pompaWavStep(WavPlayerState &w, int maxChunks) {
  if (!w.active) return;

  int bytesPerSample = w.bitsPerSample / 8;
  int frameBytes = bytesPerSample * w.numChannels;
  if (frameBytes <= 0) {
    tutupWav(w);
    return;
  }

  int vol = constrain(suaraPersen, 0, 100);

  for (int c = 0; c < maxChunks && w.active; c++) {
    if (w.bytesRemaining < (uint32_t)frameBytes) {
      tutupWav(w);
      i2s_zero_dma_buffer(I2S_NUM_0);
      break;
    }

    size_t toRead = sizeof(wavRawBuf);
    toRead -= (toRead % frameBytes);
    if (toRead > w.bytesRemaining) {
      toRead = w.bytesRemaining - (w.bytesRemaining % frameBytes);
    }
    if (toRead == 0) {
      tutupWav(w);
      i2s_zero_dma_buffer(I2S_NUM_0);
      break;
    }

    int n = w.file.read(wavRawBuf, toRead);
    if (n <= 0) {
      tutupWav(w);
      i2s_zero_dma_buffer(I2S_NUM_0);
      break;
    }

    n -= (n % frameBytes);
    if (n <= 0) {
      tutupWav(w);
      i2s_zero_dma_buffer(I2S_NUM_0);
      break;
    }

    w.bytesRemaining -= n;
    int outCount = 0;

    for (int i = 0; i < n; i += frameBytes) {
      int32_t sample = 0;
      if (w.bitsPerSample == 16) {
        int16_t left = (int16_t)((uint16_t)wavRawBuf[i] | ((uint16_t)wavRawBuf[i + 1] << 8));
        if (w.numChannels == 2) {
          int16_t right = (int16_t)((uint16_t)wavRawBuf[i + 2] | ((uint16_t)wavRawBuf[i + 3] << 8));
          sample = ((int32_t)left + (int32_t)right) / 2;
        } else {
          sample = left;
        }
      } else {
        int16_t left = ((int16_t)wavRawBuf[i] - 128) << 8;
        if (w.numChannels == 2) {
          int16_t right = ((int16_t)wavRawBuf[i + 1] - 128) << 8;
          sample = ((int32_t)left + (int32_t)right) / 2;
        } else {
          sample = left;
        }
      }

      sample = (sample * vol) / 100;
      if (sample > 32767) sample = 32767;
      if (sample < -32768) sample = -32768;
      wavOutBuf[outCount++] = (int16_t)sample;
    }

    if (outCount > 0) {
      size_t written = 0;
      i2s_write(I2S_NUM_0, wavOutBuf, outCount * sizeof(int16_t), &written, portMAX_DELAY);
    }

    if (w.bytesRemaining == 0) {
      tutupWav(w);
      i2s_zero_dma_buffer(I2S_NUM_0);
      break;
    }
  }
}

void putarScrollAudio() {
  tutupWav(sfxWav);
  i2s_zero_dma_buffer(I2S_NUM_0);
  if (suaraPersen <= 0) return;
  if (bukaWav(sfxWav, "/scroll.wav")) {
    pompaWavStep(sfxWav, 2);
  }
}

String buatNamaWavDariBin(const char* binPath) {
  String p = String(binPath);
  if (!p.startsWith("/")) p = "/" + p;
  int dotIdx = p.lastIndexOf('.');
  if (dotIdx > 0) {
    return p.substring(0, dotIdx) + ".wav";
  }
  return p + ".wav";
}

const char* htmlPage = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ESP32 Remote</title>
  <style>
    body { font-family: Arial; text-align: center; margin-top: 10px; background-color: #222; color: white; }
    .btn { background-color: #4CAF50; border: none; color: white; padding: 12px 20px; text-align: center; text-decoration: none; display: inline-block; font-size: 16px; margin: 5px; cursor: pointer; border-radius: 8px; width: 180px; outline: none; }
    .btn:active { background-color: #3e8e41; }
    .red { background-color: #f44336; }
    .red:active { background-color: #da190b; }
    .blue { background-color: #2196F3; }
    .input-group { margin: 10px auto; background: #333; padding: 10px; border-radius: 8px; width: 250px; }
    input[type="datetime-local"] { font-size: 16px; padding: 5px; border-radius: 5px; border: none; width: 90%; }
    .op-btn { width: 40px; padding: 10px; font-size: 18px; background-color: #ff9800; }
  </style>
</head>
<body>
  <h3>Remote OLED</h3>
  <button class="btn" onclick="sendCmd('up')">ATAS / KIRI (B1)</button><br>
  <button class="btn" onclick="sendCmd('down')">BAWAH / KANAN (B2)</button><br>
  <button class="btn" onclick="sendCmd('select')">SELECT / KELUAR (B3)</button><br>
  <button class="btn red" onclick="sendCmd('back')">BACK / EXIT</button>
  
  <div class="input-group">
    <h4>Operator Kalkulator</h4>
    <button class="btn op-btn" onclick="sendCmd('op+')">+</button>
    <button class="btn op-btn" onclick="sendCmd('op-')">-</button>
    <button class="btn op-btn" onclick="sendCmd('op*')">*</button>
    <button class="btn op-btn" onclick="sendCmd('op/')">/</button>
  </div>
  
  <div class="input-group">
    <h4>Set Alarm (Tgl & Jam)</h4>
    <input type="datetime-local" id="alarmTime"><br><br>
    <button class="btn blue" onclick="addAlarm()">Tambah</button>
  </div>
  
  <script>
    function sendCmd(cmd) {
      fetch('/' + cmd).then(response => {
        let btn = event.target;
        btn.style.backgroundColor = '#555';
        setTimeout(() => { btn.style.backgroundColor = ''; }, 150);
      }).catch(err => console.error(err));
    }
    function addAlarm() {
      let time = document.getElementById('alarmTime').value;
      if(!time) return alert('Pilih tanggal dan waktu dulu!');
      fetch('/addalarm?t=' + time).then(response => {
        alert('Alarm ' + time + ' ditambahkan!');
      });
    }
  </script>
</body>
</html>
)rawliteral";

void handleRoot() { server.send(200, "text/html", htmlPage); }
void handleUp() { webUp = true; server.send(200, "text/plain", "OK"); }
void handleDown() { webDown = true; server.send(200, "text/plain", "OK"); }
void handleSelect() { webSelect = true; server.send(200, "text/plain", "OK"); }
void handleBack() { webBack = true; server.send(200, "text/plain", "OK"); }
void handleOpPlus() { webOpPlus = true; server.send(200, "text/plain", "OK"); }
void handleOpMinus() { webOpMinus = true; server.send(200, "text/plain", "OK"); }
void handleOpMul() { webOpMul = true; server.send(200, "text/plain", "OK"); }
void handleOpDiv() { webOpDiv = true; server.send(200, "text/plain", "OK"); }

void handleAddAlarm() {
  String timeStr = server.arg("t"); 
  if (timeStr.length() >= 16 && totalAlarm < MAX_ALARM) {
    int y = timeStr.substring(0, 4).toInt();
    int m = timeStr.substring(5, 7).toInt();
    int d = timeStr.substring(8, 10).toInt();
    int h = timeStr.substring(11, 13).toInt();
    int min = timeStr.substring(14, 16).toInt();
    
    alarmYear[totalAlarm] = y;
    alarmMonth[totalAlarm] = m;
    alarmDay[totalAlarm] = d;
    alarmHour[totalAlarm] = h;
    alarmMinute[totalAlarm] = min;
    alarmActive[totalAlarm] = true;
    totalAlarm++;
    
    File file = SD.open("/alarm.txt", FILE_APPEND);
    if (file) { 
      file.printf("%04d-%02d-%02d %02d:%02d,1\n", y, m, d, h, min); 
      file.close(); 
    }
  }
  server.send(200, "text/plain", "OK");
}

// --- ANIMASI TRANSISI MENU GENERIK & HELPER BATAL FETCH ---
void animasiMasukMenuUmum(const char* judul = "MENU") {
  for (int step = 1; step <= 4; step++) {
    pompaWavStep(sfxWav, 2);
    u8g2.clearBuffer();
    int w = step * 32;
    if (w > 128) w = 128;
    u8g2.drawFrame(64 - (w / 2), 32 - (step * 8), w, step * 16);
    u8g2.setFont(u8g2_font_6x10_tr);
    int tw = u8g2.getStrWidth(judul);
    u8g2.drawStr(64 - (tw / 2), 35, judul);
    u8g2.sendBuffer();
    delay(20);
  }
}

void animasiKeluarMenuUmum(const char* judul = "MENU") {
  for (int step = 4; step >= 1; step--) {
    pompaWavStep(sfxWav, 2);
    u8g2.clearBuffer();
    int w = step * 32;
    u8g2.drawFrame(64 - (w / 2), 32 - (step * 8), w, step * 16);
    u8g2.setFont(u8g2_font_6x10_tr);
    int tw = u8g2.getStrWidth(judul);
    u8g2.drawStr(64 - (tw / 2), 35, judul);
    u8g2.sendBuffer();
    delay(20);
  }
}

int tungguAtauBatalFetch(unsigned long maxWaitMs) {
  unsigned long t0 = millis();
  while (millis() - t0 < maxWaitMs) {
    pompaWavStep(sfxWav, 2);
    if (wirelessEnabled) server.handleClient();
    if (digitalRead(BTN1) == LOW) {
      delay(200);
      return 1;
    }
    if (digitalRead(BTN2) == LOW || webBack) {
      webBack = false;
      delay(200);
      return 2;
    }
    delay(10);
  }
  return 0;
}

void gambarStatusFetch(const char* judul, const char* detail) {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(0, 11, judul);
  u8g2.drawStr(0, 26, detail);
  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 46, "B1:Stop(Menu) B2:Close");
  u8g2.sendBuffer();
}

// --- PENGATURAN (KECERAHAN, SUARA, SUHU, RAM, UPTIME, SD, WIFI) ---
void terapkanKecerahanOled() {
  if (kecerahanPersen < 0) kecerahanPersen = 0;
  if (kecerahanPersen > 100) kecerahanPersen = 100;
  uint8_t c = (uint8_t)((kecerahanPersen * 255) / 100);
  u8g2.setContrast(c);
}

void perbaruiInfoSdPengaturan() {
  uint8_t cType = SD.cardType();
  if (cType == CARD_NONE) {
    setSdInfo = "FAIL/NONE";
  } else {
    uint64_t mb = SD.cardSize() / (1024ULL * 1024ULL);
    setSdInfo = "OK " + String((unsigned long)mb) + "MB";
  }
}

void aksiToggleWifiPengaturan() {
  if (WiFi.status() == WL_CONNECTED || wirelessEnabled) {
    wirelessEnabled = false;
    server.stop();
    WiFi.disconnect(true);
    WiFi.mode(WIFI_OFF);
    setWifiActionInfo = "OFF";
    return;
  }

  setWifiActionInfo = "Konek...";
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(0, 24, "Konek WiFi...");
  u8g2.drawStr(0, 40, ssid);
  u8g2.sendBuffer();

  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);
  delay(200);
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);
  WiFi.begin(ssid, password);

  int t = 0;
  while (WiFi.status() != WL_CONNECTED && t < 30) {
    delay(400);
    t++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    configTime(gmtOffset_sec, daylightOffset_sec, ntpServer1, ntpServer2, ntpServer3);
    wirelessEnabled = true;
    setupWebServerRoutes();
    setWifiActionInfo = "OK " + WiFi.localIP().toString();
  } else {
    WiFi.disconnect(true);
    WiFi.mode(WIFI_OFF);
    setWifiActionInfo = "Gagal";
  }
}

String nilaiSingkatItemPengaturan(int idx) {
  if (idx == 0) return String(kecerahanPersen) + "%";
  if (idx == 1) return String(suaraPersen) + "%";
  if (idx == 2) {
    char b[16];
    #if defined(CONFIG_IDF_TARGET_ESP32C3)
    sprintf(b, "%.1fC", temperatureRead());
    #else
    sprintf(b, "-");
    #endif
    return String(b);
  }
  if (idx == 3) {
    return String(ESP.getFreeHeap() / 1024) + "KB";
  }
  if (idx == 4) {
    unsigned long s = millis() / 1000;
    char b[16];
    sprintf(b, "%02lu:%02lu:%02lu", s / 3600, (s % 3600) / 60, s % 60);
    return String(b);
  }
  if (idx == 5) return setSdInfo;
  if (idx == 6) {
    return (WiFi.status() == WL_CONNECTED) ? "ON" : "OFF";
  }
  if (setWifiActionInfo.length() > 0) return setWifiActionInfo;
  return (WiFi.status() == WL_CONNECTED) ? "ON" : "OFF";
}

const char* namaItemPengaturan(int idx) {
  switch (idx) {
    case 0: return "Kecerahan";
    case 1: return "Suara";
    case 2: return "Cek Suhu";
    case 3: return "Sisa RAM";
    case 4: return "Uptime";
    case 5: return "Status SD";
    case 6: return "Detail WiFi";
    default: return "WiFi Konek/Putus";
  }
}

void tampilkanPengaturan() {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(2, 9, "PENGATURAN");

  char idxStr[12];
  sprintf(idxStr, "%d/%d", setItemIdx + 1, TOTAL_SET_ITEMS);
  u8g2.drawStr(126 - u8g2.getStrWidth(idxStr), 9, idxStr);
  u8g2.drawHLine(0, 11, 128);

  int startIdx = setItemIdx - 1;
  if (startIdx < 0) startIdx = 0;
  if (startIdx > TOTAL_SET_ITEMS - 3) startIdx = max(0, TOTAL_SET_ITEMS - 3);

  u8g2.setFont(u8g2_font_5x7_tr);
  for (int row = 0; row < 3 && (startIdx + row) < TOTAL_SET_ITEMS; row++) {
    int item = startIdx + row;
    int yPos = 20 + row * 9;
    bool terpilih = (item == setItemIdx);
    String kiri = String(terpilih ? ">" : " ") + String(namaItemPengaturan(item));
    if (terpilih && setEditMode) kiri += "*";
    u8g2.drawStr(0, yPos, kiri.c_str());

    String kanan = nilaiSingkatItemPengaturan(item);
    int wKanan = u8g2.getStrWidth(kanan.c_str());
    u8g2.drawStr(127 - wKanan, yPos, kanan.c_str());
  }

  u8g2.drawHLine(0, 44, 128);
  if (setItemIdx == 6) {
    if (WiFi.status() == WL_CONNECTED) {
      String wifiDet = WiFi.localIP().toString() + " " + String(WiFi.RSSI()) + "dBm";
      u8g2.drawStr(0, 52, wifiDet.substring(0, 25).c_str());
    } else {
      u8g2.drawStr(0, 52, "WiFi: OFF / Terputus");
    }
  } else {
    u8g2.drawStr(0, 52, " ");
  }

  u8g2.drawHLine(0, 54, 128);
  if (setEditMode) {
    u8g2.drawStr(0, 62, "B1:-1% B2:+1% B3:Simpan");
  } else {
    u8g2.drawStr(0, 62, "B1/2:Geser B3:OK B1+2:Ex");
  }
  u8g2.sendBuffer();
}

// --- FUNGSI BEST SCORE SD CARD ---
int bacaBestDariSD(const char* path) {
  File file = SD.open(path, FILE_READ);
  if (!file) return 0;
  String isi = file.readStringUntil('\n');
  isi.trim();
  file.close();
  return isi.toInt();
}

void simpanBestKeSD(const char* path, int val) {
  File file = SD.open(path, FILE_WRITE);
  if (file) {
    file.seek(0);
    file.println(val);
    file.close();
  }
}

bool pastikanWifiSiapUntukFitur() {
  if (WiFi.status() == WL_CONNECTED) {
    time_t now = time(nullptr);
    if (now < 1600000000) {
      configTime(gmtOffset_sec, daylightOffset_sec, ntpServer1, ntpServer2, ntpServer3);
      unsigned long startWait = millis();
      while (time(nullptr) < 1600000000 && millis() - startWait < 3000) {
        delay(50);
      }
    }
    return true;
  }
  return false;
}

// --- FUNGSI CHECK CRYPTO ---
const char* cryptoCoinId(int idx) {
  if (idx == 1) return "ethereum";
  if (idx == 2) return "solana";
  return "bitcoin";
}

const char* cryptoCoinSymbol(int idx) {
  if (idx == 1) return "ETH";
  if (idx == 2) return "SOL";
  return "BTC";
}

void ambilHargaCrypto() {
  if (WiFi.status() != WL_CONNECTED) {
    cryptoStatusStr = "WiFi Off";
    cryptoPriceStr = "-";
    return;
  }

  cryptoStatusStr = "Loading...";
  gambarStatusFetch("Ambil Crypto", cryptoCoinSymbol(cryptoCoinIdx));
  int act = tungguAtauBatalFetch(120);
  if (act == 1) {
    cryptoStatusStr = "Stopped";
    cryptoLoaded = true;
    return;
  }
  if (act == 2) {
    putarScrollAudio();
    animasiKeluarMenuUmum("CRYPTO");
    appState = 0;
    gambarMenu();
    return;
  }

  const char* coinId = cryptoCoinId(cryptoCoinIdx);
  const char* vsCurr = cryptoUseIDR ? "idr" : "usd";
  String url = "https://api.coingecko.com/api/v3/simple/price?ids=" + String(coinId) + "&vs_currencies=" + String(vsCurr);

  WiFiClientSecure client;
  client.setInsecure();
  HTTPClient http;
  http.setTimeout(5000);

  if (!http.begin(client, url)) {
    cryptoStatusStr = "Gagal URL";
    cryptoPriceStr = "-";
    cryptoLoaded = true;
    return;
  }

  int code = http.GET();
  if (digitalRead(BTN2) == LOW || webBack) {
    webBack = false;
    http.end();
    delay(200);
    putarScrollAudio();
    animasiKeluarMenuUmum("CRYPTO");
    appState = 0;
    gambarMenu();
    return;
  }
  if (digitalRead(BTN1) == LOW) {
    http.end();
    cryptoStatusStr = "Stopped";
    cryptoLoaded = true;
    delay(200);
    return;
  }

  if (code == HTTP_CODE_OK) {
    String payload = http.getString();
    String key = "\"" + String(vsCurr) + "\":";
    int pos = payload.indexOf(key);
    if (pos >= 0) {
      int startNum = pos + key.length();
      int endNum = startNum;
      while (endNum < (int)payload.length()) {
        char c = payload.charAt(endNum);
        if ((c >= '0' && c <= '9') || c == '.') endNum++;
        else break;
      }
      String valStr = payload.substring(startNum, endNum);
      if (valStr.length() > 0) {
        if (cryptoUseIDR) {
          long long valInt = (long long)valStr.toDouble();
          cryptoPriceStr = "Rp " + String(valInt);
        } else {
          cryptoPriceStr = "$" + valStr;
        }
        cryptoStatusStr = "OK";
      } else {
        cryptoStatusStr = "Data kosong";
        cryptoPriceStr = "-";
      }
    } else {
      cryptoStatusStr = "Parse gagal";
      cryptoPriceStr = "-";
    }
  } else {
    cryptoStatusStr = "HTTP " + String(code);
    cryptoPriceStr = "-";
  }

  http.end();
  cryptoLoaded = true;
}

void tampilkanCrypto() {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  String judul = String(cryptoCoinSymbol(cryptoCoinIdx)) + " / " + (cryptoUseIDR ? "IDR" : "USD");
  u8g2.drawStr(0, 11, judul.c_str());

  u8g2.setFont(u8g2_font_7x14B_tr);
  u8g2.drawStr(0, 32, cryptoPriceStr.c_str());

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 46, ("Status: " + cryptoStatusStr).c_str());
  u8g2.drawStr(0, 58, "B1:Ganti B2:Curr B1+2:Exit");
  u8g2.sendBuffer();
}

// --- FUNGSI CHECK SAHAM ---
const char* sahamSymbol(int idx) {
  if (idx == 1) return "BBRI";
  if (idx == 2) return "TLKM";
  return "BBCA";
}

const char* sahamYahooTicker(int idx) {
  if (idx == 1) return "BBRI.JK";
  if (idx == 2) return "TLKM.JK";
  return "BBCA.JK";
}

void ambilHargaSaham() {
  if (WiFi.status() != WL_CONNECTED) {
    sahamStatusStr = "WiFi Off";
    sahamPriceStr = "-";
    return;
  }

  sahamStatusStr = "Loading...";
  gambarStatusFetch("Ambil Saham", sahamSymbol(sahamIdx));
  int act = tungguAtauBatalFetch(120);
  if (act == 1) {
    sahamStatusStr = "Stopped";
    return;
  }
  if (act == 2) {
    putarScrollAudio();
    animasiKeluarMenuUmum("SAHAM");
    appState = 0;
    gambarMenu();
    return;
  }

  String url = "https://query1.finance.yahoo.com/v8/finance/chart/" + String(sahamYahooTicker(sahamIdx)) + "?interval=1d&range=1d";

  WiFiClientSecure client;
  client.setInsecure();
  HTTPClient http;
  http.setTimeout(5000);

  if (!http.begin(client, url)) {
    sahamStatusStr = "Gagal URL";
    sahamPriceStr = "-";
    return;
  }

  int code = http.GET();
  if (digitalRead(BTN2) == LOW || webBack) {
    webBack = false;
    http.end();
    delay(200);
    putarScrollAudio();
    animasiKeluarMenuUmum("SAHAM");
    appState = 0;
    gambarMenu();
    return;
  }
  if (digitalRead(BTN1) == LOW) {
    http.end();
    sahamStatusStr = "Stopped";
    delay(200);
    return;
  }

  if (code == HTTP_CODE_OK) {
    String payload = http.getString();
    String key = "\"regularMarketPrice\":";
    int pos = payload.indexOf(key);
    if (pos >= 0) {
      int startNum = pos + key.length();
      int endNum = startNum;
      while (endNum < (int)payload.length()) {
        char c = payload.charAt(endNum);
        if ((c >= '0' && c <= '9') || c == '.') endNum++;
        else break;
      }
      String valStr = payload.substring(startNum, endNum);
      if (valStr.length() > 0) {
        long valInt = (long)valStr.toDouble();
        sahamPriceStr = "Rp " + String(valInt);
        sahamStatusStr = "OK";
      } else {
        sahamStatusStr = "Data kosong";
        sahamPriceStr = "-";
      }
    } else {
      sahamStatusStr = "Parse gagal";
      sahamPriceStr = "-";
    }
  } else {
    sahamStatusStr = "HTTP " + String(code);
    sahamPriceStr = "-";
  }

  http.end();
}

void tampilkanSaham() {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  String judul = String(sahamSymbol(sahamIdx)) + " (IDX)";
  u8g2.drawStr(0, 11, judul.c_str());

  u8g2.setFont(u8g2_font_7x14B_tr);
  u8g2.drawStr(0, 32, sahamPriceStr.c_str());

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 46, ("Status: " + sahamStatusStr).c_str());
  u8g2.drawStr(0, 58, "B1/B2:Ganti B1+2:Exit");
  u8g2.sendBuffer();
}

// --- FUNGSI JADWAL SHOLAT (KOTA SUKABUMI) ---
String ambilFieldJamSholat(const String& payload, const char* fieldName) {
  String key = "\"" + String(fieldName) + "\":\"";
  int pos = payload.indexOf(key);
  if (pos < 0) return "--:--";
  int startIdx = pos + key.length();
  if (startIdx + 5 > (int)payload.length()) return "--:--";
  return payload.substring(startIdx, startIdx + 5);
}

void ambilJadwalSholatSukabumi() {
  if (WiFi.status() != WL_CONNECTED) {
    sholatStatusStr = "WiFi Off";
    return;
  }

  sholatStatusStr = "Loading...";
  gambarStatusFetch("Jadwal Sholat", "Kota Sukabumi");
  int act = tungguAtauBatalFetch(120);
  if (act == 1) {
    sholatStatusStr = "Stopped";
    return;
  }
  if (act == 2) {
    putarScrollAudio();
    animasiKeluarMenuUmum("SHOLAT");
    appState = 0;
    gambarMenu();
    return;
  }

  String url = "https://api.aladhan.com/v1/timingsByCity?city=Sukabumi&country=Indonesia&method=20";

  WiFiClientSecure client;
  client.setInsecure();
  HTTPClient http;
  http.setTimeout(5000);

  if (!http.begin(client, url)) {
    sholatStatusStr = "Gagal URL";
    return;
  }

  int code = http.GET();
  if (digitalRead(BTN2) == LOW || webBack) {
    webBack = false;
    http.end();
    delay(200);
    putarScrollAudio();
    animasiKeluarMenuUmum("SHOLAT");
    appState = 0;
    gambarMenu();
    return;
  }
  if (digitalRead(BTN1) == LOW) {
    http.end();
    sholatStatusStr = "Stopped";
    delay(200);
    return;
  }

  if (code == HTTP_CODE_OK) {
    String payload = http.getString();
    sholatFajr = ambilFieldJamSholat(payload, "Fajr");
    sholatDhuhr = ambilFieldJamSholat(payload, "Dhuhr");
    sholatAsr = ambilFieldJamSholat(payload, "Asr");
    sholatMaghrib = ambilFieldJamSholat(payload, "Maghrib");
    sholatIsha = ambilFieldJamSholat(payload, "Isha");
    if (sholatFajr != "--:--" && sholatDhuhr != "--:--") {
      sholatStatusStr = "OK";
    } else {
      sholatStatusStr = "Parse gagal";
    }
  } else {
    sholatStatusStr = "HTTP " + String(code);
  }

  http.end();
}

void tampilkanJadwalSholat() {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(0, 11, "Sholat Sukabumi");

  u8g2.setFont(u8g2_font_6x10_tr);
  if (sholatPage == 0) {
    u8g2.drawStr(0, 25, ("Subuh  : " + sholatFajr).c_str());
    u8g2.drawStr(0, 37, ("Dzuhur : " + sholatDhuhr).c_str());
    u8g2.drawStr(0, 49, ("Ashar  : " + sholatAsr).c_str());
  } else {
    u8g2.drawStr(0, 25, ("Maghrib: " + sholatMaghrib).c_str());
    u8g2.drawStr(0, 37, ("Isya   : " + sholatIsha).c_str());
    u8g2.drawStr(0, 49, ("Sts    : " + sholatStatusStr).c_str());
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 61, "B1/B2:Hal B1+2:Exit");
  u8g2.sendBuffer();
}

void gambarPromptWifi(const char* judul, const char* opsi1, const char* opsi2) {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(0, 11, judul);
  String l1 = (wifiPromptChoice == 0) ? ("> " + String(opsi1)) : ("  " + String(opsi1));
  String l2 = (wifiPromptChoice == 1) ? ("> " + String(opsi2)) : ("  " + String(opsi2));
  u8g2.drawStr(0, 28, l1.c_str());
  u8g2.drawStr(0, 44, l2.c_str());
  u8g2.sendBuffer();
}

void jalankanFiturMenuTerpilih(int idx) {
  if (idx == 1) {
    animasiMasukMenuUmum("CRYPTO");
    appState = 16;
    cryptoLoaded = false;
    ambilHargaCrypto();
  } else if (idx == 2) {
    animasiMasukMenuUmum("SAHAM");
    appState = 19;
    ambilHargaSaham();
  } else if (idx == 3) {
    animasiMasukMenuUmum("SHOLAT");
    appState = 20;
    sholatPage = 0;
    ambilJadwalSholatSukabumi();
  }
}

// --- FUNGSI SD CARD ---
void bacaMenuDariSD() {
  File file = SD.open("/menu.txt"); 
  if (!file) return;
  totalMenu = 0;
  while (file.available() && totalMenu < MAX_MENU) {
    String baris = file.readStringUntil('\n'); 
    baris.trim();
    if (baris.length() > 0) {
      int koma = baris.indexOf(',');
      if (koma > 0) {
        menuNames[totalMenu] = baris.substring(0, koma); 
        menuNames[totalMenu].trim();
        String fileSub = baris.substring(koma + 1); 
        fileSub.trim();
        if (!fileSub.startsWith("/")) fileSub = "/" + fileSub;
        menuSubFiles[totalMenu] = fileSub; 
        totalMenu++;
      } else { 
        menuNames[totalMenu] = baris; 
        menuSubFiles[totalMenu] = ""; 
        totalMenu++; 
      }
    }
  }
  file.close();
}

void bacaSubMenuDariSD(String namaFile) {
  totalSubMenu = 0; 
  File file = SD.open(namaFile); 
  if (!file) return;
  while (file.available() && totalSubMenu < MAX_SUB_MENU) {
    String baris = file.readStringUntil('\n'); 
    baris.trim();
    if (baris.length() > 0) {
      int koma1 = baris.indexOf(',');
      if (koma1 > 0) {
        subMenuNames[totalSubMenu] = baris.substring(0, koma1); 
        subMenuNames[totalSubMenu].trim();
        String sisa = baris.substring(koma1 + 1); 
        sisa.trim();
        int koma2 = sisa.indexOf(','); 
        String namaFileAnim = "";
        if (koma2 > 0) { 
          namaFileAnim = sisa.substring(0, koma2); 
          namaFileAnim.trim(); 
        } else { 
          namaFileAnim = sisa; 
        }
        if (!namaFileAnim.startsWith("/")) namaFileAnim = "/" + namaFileAnim;
        subMenuFiles[totalSubMenu] = namaFileAnim;
        subMenuDurations[totalSubMenu] = 0;
        
        String namaLower = subMenuNames[totalSubMenu];
        namaLower.toLowerCase();
        String fileLower = namaFileAnim;
        fileLower.toLowerCase();

        if (namaFileAnim.endsWith(".txt")) { 
          subMenuTypes[totalSubMenu] = 'T'; 
        } else if (namaFileAnim.endsWith(".game")) { 
          if (fileLower.indexOf("raycast") >= 0) { 
            subMenuTypes[totalSubMenu] = 'R'; 
          } else if (fileLower.indexOf("flappy") >= 0 || fileLower.indexOf("fb") >= 0 || namaLower.indexOf("flappy") >= 0) {
            subMenuTypes[totalSubMenu] = 'F';
          } else if (fileLower.indexOf("mario") >= 0 || namaLower.indexOf("mario") >= 0) {
            subMenuTypes[totalSubMenu] = 'M';
          } else if (fileLower.indexOf("rally") >= 0 || fileLower.indexOf("mobil") >= 0 || namaLower.indexOf("rally") >= 0 || namaLower.indexOf("mobil") >= 0) {
            subMenuTypes[totalSubMenu] = 'C';
          } else if (fileLower.indexOf("motor") >= 0 || fileLower.indexOf("moto") >= 0 || namaLower.indexOf("motor") >= 0 || namaLower.indexOf("moto") >= 0) {
            subMenuTypes[totalSubMenu] = 'B';
          } else if (fileLower.indexOf("galaga") >= 0 || fileLower.indexOf("space") >= 0 || fileLower.indexOf("invader") >= 0 || namaLower.indexOf("galaga") >= 0 || namaLower.indexOf("space") >= 0) {
            subMenuTypes[totalSubMenu] = 'S';
          } else { 
            subMenuTypes[totalSubMenu] = 'G'; 
          }
        } else if (koma2 > 0) { 
          String setelahKoma2 = sisa.substring(koma2 + 1);
          setelahKoma2.trim();
          int koma3 = setelahKoma2.indexOf(',');
          if (koma3 > 0) {
            subMenuTypes[totalSubMenu] = setelahKoma2.substring(0, koma3).charAt(0);
            String durStr = setelahKoma2.substring(koma3 + 1);
            durStr.trim();
            subMenuDurations[totalSubMenu] = (unsigned long)durStr.toInt();
          } else {
            subMenuTypes[totalSubMenu] = setelahKoma2.charAt(0);
          }
        } else { 
          subMenuTypes[totalSubMenu] = 'X'; 
        }
        totalSubMenu++;
      }
    }
  }
  file.close();
}

void bacaAlarmDariSD() {
  totalAlarm = 0; 
  File file = SD.open("/alarm.txt"); 
  if (!file) return;
  while (file.available() && totalAlarm < MAX_ALARM) {
    String baris = file.readStringUntil('\n'); 
    baris.trim();
    if (baris.length() >= 18) { 
      int koma = baris.indexOf(',');
      if (koma > 0) {
        String waktu = baris.substring(0, koma);
        int aktif = baris.substring(koma + 1).toInt();
        
        alarmYear[totalAlarm] = waktu.substring(0, 4).toInt();
        alarmMonth[totalAlarm] = waktu.substring(5, 7).toInt();
        alarmDay[totalAlarm] = waktu.substring(8, 10).toInt();
        alarmHour[totalAlarm] = waktu.substring(11, 13).toInt();
        alarmMinute[totalAlarm] = waktu.substring(14, 16).toInt();
        alarmActive[totalAlarm] = (aktif == 1);
        totalAlarm++;
      }
    }
  }
  file.close();
}

void simpanAlarmKeSD() {
  File file = SD.open("/alarm.txt", FILE_WRITE);
  if (file) { 
    file.seek(0); 
    for (int i = 0; i < totalAlarm; i++) { 
      file.printf("%04d-%02d-%02d %02d:%02d,%d\n", alarmYear[i], alarmMonth[i], alarmDay[i], alarmHour[i], alarmMinute[i], alarmActive[i] ? 1 : 0); 
    } 
    file.close(); 
  }
}

// --- IKON KUSTOM ---
void gambarIkonAM(int x, int y, bool besar) {
  if (besar) {
    u8g2.drawCircle(x, y, 8, U8G2_DRAW_UPPER_RIGHT | U8G2_DRAW_LOWER_RIGHT | U8G2_DRAW_UPPER_LEFT);
    u8g2.drawCircle(x - 1, y, 5, U8G2_DRAW_UPPER_RIGHT | U8G2_DRAW_LOWER_RIGHT);
    u8g2.drawCircle(x - 2, y + 1, 3, U8G2_DRAW_LOWER_RIGHT | U8G2_DRAW_LOWER_LEFT);
  } else {
    u8g2.drawCircle(x, y, 5, U8G2_DRAW_UPPER_RIGHT | U8G2_DRAW_LOWER_RIGHT | U8G2_DRAW_UPPER_LEFT);
    u8g2.drawCircle(x - 1, y, 3, U8G2_DRAW_UPPER_RIGHT | U8G2_DRAW_LOWER_RIGHT);
  }
}

void gambarIkonEyes(int x, int y, bool besar) {
  if (besar) {
    u8g2.drawDisc(x - 5, y - 1, 4, U8G2_DRAW_LOWER_LEFT | U8G2_DRAW_LOWER_RIGHT);
    u8g2.drawDisc(x + 5, y - 1, 4, U8G2_DRAW_LOWER_LEFT | U8G2_DRAW_LOWER_RIGHT);
  } else {
    u8g2.drawDisc(x - 3, y - 1, 2, U8G2_DRAW_LOWER_LEFT | U8G2_DRAW_LOWER_RIGHT);
    u8g2.drawDisc(x + 3, y - 1, 2, U8G2_DRAW_LOWER_LEFT | U8G2_DRAW_LOWER_RIGHT);
  }
}

void gambarIkonJamPasir(int x, int y, bool besar) {
  if (besar) {
    u8g2.drawRBox(x - 8, y - 9, 16, 3, 1);
    u8g2.drawRBox(x - 8, y + 6, 16, 3, 1);
    u8g2.drawLine(x - 6, y - 6, x + 6, y - 6);
    u8g2.drawLine(x - 6, y - 6, x, y);
    u8g2.drawLine(x + 6, y - 6, x, y);
    u8g2.drawLine(x - 6, y + 6, x + 6, y + 6);
    u8g2.drawLine(x - 6, y + 6, x, y);
    u8g2.drawLine(x + 6, y + 6, x, y);
    u8g2.drawTriangle(x - 4, y + 5, x + 4, y + 5, x, y + 1);
  } else {
    u8g2.drawHLine(x - 4, y - 4, 9);
    u8g2.drawHLine(x - 4, y + 4, 9);
    u8g2.drawLine(x - 3, y - 4, x + 3, y + 4);
    u8g2.drawLine(x + 3, y - 4, x - 3, y + 4);
  }
}

void gambarIkonLoncengAlarm(int x, int y, bool besar) {
  if (besar) {
    u8g2.drawDisc(x, y - 7, 2);
    u8g2.drawDisc(x, y - 1, 6, U8G2_DRAW_UPPER_LEFT | U8G2_DRAW_UPPER_RIGHT);
    u8g2.drawBox(x - 6, y - 1, 13, 5);
    u8g2.drawHLine(x - 8, y + 4, 17);
    u8g2.drawDisc(x, y + 7, 2, U8G2_DRAW_LOWER_LEFT | U8G2_DRAW_LOWER_RIGHT);
    u8g2.drawCircle(x, y, 9, U8G2_DRAW_UPPER_LEFT);
    u8g2.drawCircle(x, y, 9, U8G2_DRAW_UPPER_RIGHT);
  } else {
    u8g2.drawDisc(x, y - 1, 3, U8G2_DRAW_UPPER_LEFT | U8G2_DRAW_UPPER_RIGHT);
    u8g2.drawBox(x - 3, y - 1, 7, 3);
    u8g2.drawHLine(x - 4, y + 2, 9);
    u8g2.drawPixel(x, y + 4);
  }
}

void gambarIkonKalkulator(int x, int y, bool besar) {
  if (besar) {
    u8g2.drawFrame(x - 9, y - 9, 8, 8);
    u8g2.drawFrame(x + 1, y - 9, 8, 8);
    u8g2.drawFrame(x - 9, y + 1, 8, 8);
    u8g2.drawFrame(x + 1, y + 1, 8, 8);
    u8g2.drawHLine(x - 7, y - 5, 4);
    u8g2.drawLine(x + 3, y - 7, x + 7, y - 3);
    u8g2.drawLine(x + 7, y - 7, x + 3, y - 3);
    u8g2.drawHLine(x - 7, y + 5, 5);
    u8g2.drawVLine(x - 5, y + 3, 5);
    u8g2.drawHLine(x + 3, y + 4, 4);
    u8g2.drawHLine(x + 3, y + 6, 4);
  } else {
    u8g2.drawFrame(x - 5, y - 5, 4, 4);
    u8g2.drawFrame(x + 1, y - 5, 4, 4);
    u8g2.drawFrame(x - 5, y + 1, 4, 4);
    u8g2.drawFrame(x + 1, y + 1, 4, 4);
  }
}

void gambarIkonKecil(int x, int y, String nama) {
  nama.toLowerCase();
  u8g2.drawRFrame(x - 8, y - 8, 16, 16, 2);
  if (nama.indexOf("lyric") >= 0 || nama.indexOf("lirik") >= 0) {
    gambarIkonAM(x, y, false);
  } else if (nama.indexOf("eye") >= 0 || nama.indexOf("mata") >= 0) {
    gambarIkonEyes(x, y, false);
  } else if (nama.indexOf("musik") >= 0 || nama.indexOf("anim") >= 0 || nama.indexOf("audio") >= 0) {
    u8g2.drawDisc(x - 2, y + 3, 2);
    u8g2.drawVLine(x, y - 4, 7);
    u8g2.drawHLine(x, y - 4, 4);
  } else if (nama.indexOf("game") >= 0 || nama.indexOf("dino") >= 0 || nama.indexOf("ray") >= 0 || nama.indexOf("flappy") >= 0 || nama.indexOf("mario") >= 0 || nama.indexOf("rally") >= 0 || nama.indexOf("mobil") >= 0 || nama.indexOf("motor") >= 0 || nama.indexOf("moto") >= 0 || nama.indexOf("galaga") >= 0 || nama.indexOf("space") >= 0) {
    u8g2.drawRFrame(x - 4, y - 2, 8, 5, 1);
  } else if (nama.indexOf("timer") >= 0) {
    gambarIkonJamPasir(x, y, false);
  } else if (nama.indexOf("alarm") >= 0) {
    gambarIkonLoncengAlarm(x, y, false);
  } else if (nama.indexOf("jam") >= 0) {
    u8g2.drawCircle(x, y, 4);
    u8g2.drawVLine(x, y - 3, 3);
  } else if (nama.indexOf("kalk") >= 0) {
    gambarIkonKalkulator(x, y, false);
  } else {
    u8g2.drawBox(x - 3, y - 3, 6, 6);
  }
}

void gambarIkonBesar(int x, int y, String nama) {
  nama.toLowerCase();
  u8g2.drawRBox(x - 14, y - 12, 28, 24, 3);
  u8g2.setDrawColor(0);
  if (nama.indexOf("lyric") >= 0 || nama.indexOf("lirik") >= 0) {
    gambarIkonAM(x, y, true);
  } else if (nama.indexOf("eye") >= 0 || nama.indexOf("mata") >= 0) {
    gambarIkonEyes(x, y, true);
  } else if (nama.indexOf("musik") >= 0 || nama.indexOf("anim") >= 0 || nama.indexOf("audio") >= 0) {
    u8g2.drawDisc(x - 3, y + 5, 3);
    u8g2.drawVLine(x, y - 6, 11);
    u8g2.drawHLine(x, y - 6, 6);
    u8g2.drawVLine(x + 6, y - 6, 5);
  } else if (nama.indexOf("game") >= 0 || nama.indexOf("dino") >= 0 || nama.indexOf("ray") >= 0 || nama.indexOf("flappy") >= 0 || nama.indexOf("mario") >= 0 || nama.indexOf("rally") >= 0 || nama.indexOf("mobil") >= 0 || nama.indexOf("motor") >= 0 || nama.indexOf("moto") >= 0 || nama.indexOf("galaga") >= 0 || nama.indexOf("space") >= 0) {
    u8g2.drawRFrame(x - 8, y - 4, 16, 9, 2);
    u8g2.drawPixel(x - 4, y);
    u8g2.drawDisc(x + 4, y, 1);
  } else if (nama.indexOf("timer") >= 0) {
    gambarIkonJamPasir(x, y, true);
  } else if (nama.indexOf("alarm") >= 0) {
    gambarIkonLoncengAlarm(x, y, true);
  } else if (nama.indexOf("jam") >= 0) {
    u8g2.drawCircle(x, y, 7);
    u8g2.drawLine(x, y, x + 3, y - 3);
  } else if (nama.indexOf("kalk") >= 0) {
    gambarIkonKalkulator(x, y, true);
  } else {
    u8g2.drawFrame(x - 7, y - 5, 14, 10);
    u8g2.drawLine(x - 7, y - 5, x, y + 1);
    u8g2.drawLine(x + 7, y - 5, x, y + 1);
  }
  u8g2.setDrawColor(1);
}

void putarAnimasiMasukSD(const char* filename = "/boot.bin", char mode = 'X') {
  File file = SD.open(filename, FILE_READ);
  if (!file) return;
  while (file.available() >= 1024) {
    file.read(frameBuffer, 1024);
    u8g2.clearBuffer();
    if (mode == 'B' || mode == 'b') u8g2.drawBitmap(0, 0, 16, 64, frameBuffer);
    else u8g2.drawXBMP(0, 0, 128, 64, frameBuffer);
    u8g2.sendBuffer();
    if (digitalRead(BTN1) == LOW) { delay(150); break; }
    delay(160);
  }
  file.close();
}

// --- FUNGSI UI ---
void gambarMenu(int offsetX) {
  u8g2.clearBuffer(); 
  if (totalMenu <= 0) {
    u8g2.setFont(u8g2_font_6x10_tr);
    u8g2.drawStr(10, 32, "Menu Kosong");
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(2, 9, "menu");
  char infoAtas[16];
  sprintf(infoAtas, "%d/%d", menuTerpilih + 1, totalMenu);
  int wPage = u8g2.getStrWidth(infoAtas);
  u8g2.drawStr(126 - wPage, 9, infoAtas);
  u8g2.drawHLine(0, 11, 128);
  u8g2.drawHLine(0, 13, 128);

  int prevIdx = (menuTerpilih - 1 + totalMenu) % totalMenu;
  int nextIdx = (menuTerpilih + 1) % totalMenu;

  if (totalMenu > 1) gambarIkonKecil(22 + offsetX, 31, menuNames[prevIdx]);
  gambarIkonBesar(64 + offsetX, 31, menuNames[menuTerpilih]);
  if (totalMenu > 1) gambarIkonKecil(106 + offsetX, 31, menuNames[nextIdx]);

  u8g2.drawHLine(0, 48, 128);
  u8g2.drawHLine(0, 50, 128);
  u8g2.setFont(u8g2_font_6x10_tr);
  String label = "< " + menuNames[menuTerpilih] + " >";
  int textW = u8g2.getStrWidth(label.c_str());
  int xLabel = (128 - textW) / 2;
  if (xLabel < 0) xLabel = 0;
  u8g2.drawStr(xLabel, 61, label.c_str());
  u8g2.drawHLine(0, 63, 128);

  u8g2.sendBuffer();
}

void geserMenu(int arah) {
  for (int step = 1; step <= 3; step++) {
    pompaWavStep(sfxWav, 2);
    gambarMenu(arah * step * 12);
    delay(20);
  }
  if (arah > 0) {
    if (menuTerpilih > 0) menuTerpilih--;
    else menuTerpilih = totalMenu - 1;
  } else {
    if (menuTerpilih < totalMenu - 1) menuTerpilih++;
    else menuTerpilih = 0;
  }
  for (int step = 2; step >= 0; step--) {
    pompaWavStep(sfxWav, 2);
    gambarMenu(-arah * step * 12);
    delay(20);
  }
}

void gambarSubMenu(int offsetY) {
  u8g2.clearBuffer(); 
  if (totalSubMenu <= 0) {
    u8g2.setFont(u8g2_font_6x10_tr);
    u8g2.drawStr(10, 32, "SubMenu Kosong");
    u8g2.sendBuffer();
    return;
  }

  u8g2.drawCircle(-22, 32, 34, U8G2_DRAW_UPPER_RIGHT | U8G2_DRAW_LOWER_RIGHT);

  u8g2.setFont(u8g2_font_6x10_tr);
  char infoAtas[16];
  sprintf(infoAtas, "%d/%d", subMenuTerpilih + 1, totalSubMenu);
  int wPage = u8g2.getStrWidth(infoAtas);
  int xCounter = 126 - wPage;
  if (xCounter < 45) xCounter = 45;
  u8g2.drawStr(xCounter, 9, infoAtas);
  u8g2.drawHLine(xCounter - 2, 11, 128 - (xCounter - 2));
  u8g2.drawHLine(xCounter - 2, 13, 128 - (xCounter - 2));

  int prev2Idx = (subMenuTerpilih - 2 + totalSubMenu) % totalSubMenu;
  int prev1Idx = (subMenuTerpilih - 1 + totalSubMenu) % totalSubMenu;
  int next1Idx = (subMenuTerpilih + 1) % totalSubMenu;
  int next2Idx = (subMenuTerpilih + 2) % totalSubMenu;

  int centerY = 34 + offsetY;

  u8g2.drawHLine(24, centerY - 11, 102);
  u8g2.drawHLine(24, centerY - 9, 102);
  u8g2.drawHLine(24, centerY + 3, 102);
  u8g2.drawHLine(24, centerY + 5, 102);

  u8g2.drawHLine(28, centerY - 4, 6);
  u8g2.drawLine(32, centerY - 6, 34, centerY - 4);
  u8g2.drawLine(32, centerY - 2, 34, centerY - 4);

  u8g2.setFont(u8g2_font_5x7_tr);
  if (totalSubMenu > 1) {
    u8g2.drawStr(40, centerY - 13, subMenuNames[prev1Idx].substring(0, 16).c_str());
    u8g2.drawStr(40, centerY + 13, subMenuNames[next1Idx].substring(0, 16).c_str());
  }
  if (totalSubMenu > 2) {
    u8g2.drawStr(36, centerY - 22, subMenuNames[prev2Idx].substring(0, 14).c_str());
    u8g2.drawStr(36, centerY + 23, subMenuNames[next2Idx].substring(0, 14).c_str());
  }

  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(40, centerY, subMenuNames[subMenuTerpilih].substring(0, 14).c_str());

  u8g2.sendBuffer();
}

void geserSubMenu(int arah) {
  for (int step = 1; step <= 2; step++) {
    pompaWavStep(sfxWav, 2);
    gambarSubMenu(arah * step * 5);
    delay(15);
  }
  if (arah > 0) {
    if (subMenuTerpilih > 0) subMenuTerpilih--;
    else subMenuTerpilih = totalSubMenu - 1;
  } else {
    if (subMenuTerpilih < totalSubMenu - 1) subMenuTerpilih++;
    else subMenuTerpilih = 0;
  }
  gambarSubMenu(0);
}

void animasiMasukSubMenu() {
  String namaAktif = (totalMenu > 0) ? menuNames[menuTerpilih] : "MENU";
  String itemPertama = (totalSubMenu > 0) ? subMenuNames[0] : namaAktif;
  for (int step = 1; step <= 5; step++) {
    pompaWavStep(sfxWav, 2);
    u8g2.clearBuffer();
    int shiftX = step * 24;
    int splitY = 24 - step * 3;
    if (splitY < 10) splitY = 10;

    u8g2.setFont(u8g2_font_6x10_tr);
    u8g2.drawStr(2 - shiftX, 9, namaAktif.c_str());
    u8g2.drawHLine(0 - shiftX, splitY, 128);
    u8g2.drawHLine(0 - shiftX, splitY + 2, 128);

    int xSub = 128 - (step * 18);
    if (xSub < 40) xSub = 40;
    u8g2.drawCircle(-22 - (128 - step * 25), 32, 34, U8G2_DRAW_UPPER_RIGHT | U8G2_DRAW_LOWER_RIGHT);
    u8g2.drawStr(xSub, 34, itemPertama.substring(0, 13).c_str());
    u8g2.drawHLine(xSub - 4, 24, 98);
    u8g2.drawHLine(xSub - 4, 38, 98);
    u8g2.sendBuffer();
    delay(25);
  }
}

void animasiKeluarSubMenu() {
  String namaMenuAktif = (totalMenu > 0) ? menuNames[menuTerpilih] : "MENU";
  String itemSubAktif = (totalSubMenu > 0) ? subMenuNames[subMenuTerpilih] : namaMenuAktif;
  for (int step = 1; step <= 5; step++) {
    pompaWavStep(sfxWav, 2);
    u8g2.clearBuffer();
    int shiftRight = step * 24;

    u8g2.setFont(u8g2_font_6x10_tr);
    u8g2.drawStr(40 + shiftRight, 34, itemSubAktif.substring(0, 13).c_str());
    u8g2.drawHLine(24 + shiftRight, 24, 98);
    u8g2.drawHLine(24 + shiftRight, 38, 98);

    int xMenu = -120 + (step * 24);
    if (xMenu > 2) xMenu = 2;
    u8g2.drawStr(xMenu, 9, namaMenuAktif.c_str());
    u8g2.drawHLine(xMenu - 2, 11, 128);
    u8g2.drawHLine(xMenu - 2, 63, 128);
    u8g2.sendBuffer();
    delay(25);
  }
}

void gambarMenuWifiGagal() {
  u8g2.clearBuffer(); 
  u8g2.setFont(u8g2_font_6x10_tr); 
  u8g2.drawStr(0, 9, "Konek gagal");
  String opsi1 = (wifiMenuTerpilih == 0) ? "> Konek lagi" : "  Konek lagi";
  String opsi2 = (wifiMenuTerpilih == 1) ? "> Skip aja" : "  Skip aja";
  u8g2.drawStr(0, 22, opsi1.c_str()); 
  u8g2.drawStr(0, 35, opsi2.c_str());
  u8g2.sendBuffer();
}

void tampilkanJam() {
  u8g2.clearBuffer(); 
  time_t now = time(nullptr); 
  struct tm* timeinfo = localtime(&now);

  int jam24 = timeinfo->tm_hour;
  int menit = timeinfo->tm_min;
  int detik = timeinfo->tm_sec;
  int wday = timeinfo->tm_wday;

  int sunX = 11;
  int sunY = 10;
  u8g2.drawCircle(sunX, sunY, 4);
  u8g2.drawLine(sunX, sunY - 7, sunX, sunY - 5);
  u8g2.drawLine(sunX, sunY + 5, sunX, sunY + 7);
  u8g2.drawLine(sunX - 7, sunY, sunX - 5, sunY);
  u8g2.drawLine(sunX + 5, sunY, sunX + 7, sunY);
  u8g2.drawLine(sunX - 5, sunY - 5, sunX - 4, sunY - 4);
  u8g2.drawLine(sunX + 4, sunY + 4, sunX + 5, sunY + 5);
  u8g2.drawLine(sunX + 4, sunY - 4, sunX + 5, sunY - 5);
  u8g2.drawLine(sunX - 5, sunY + 5, sunX - 4, sunY + 4);

  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(23, 9, "Sukabumi");
  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(23, 17, "WIB (UTC+7)");

  char tglStr[16];
  sprintf(tglStr, "%02d/%02d/%02d", timeinfo->tm_mday, timeinfo->tm_mon + 1, (timeinfo->tm_year + 1900) % 100);
  u8g2.drawStr(90, 9, tglStr);

  char jamMenitStr[8];
  sprintf(jamMenitStr, "%02d:%02d", jam24, menit);
  u8g2.setFont(u8g2_font_logisoso20_tr);
  u8g2.drawStr(6, 40, jamMenitStr);

  char detikStr[4];
  sprintf(detikStr, "%02d", detik);
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(88, 39, detikStr);
  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(88, 29, "WIB");

  const char* hariPendek[7] = {"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"};
  int dayOrder[7] = {1, 2, 3, 4, 5, 6, 0};
  for (int i = 0; i < 7; i++) {
    int dIdx = dayOrder[i];
    int hx = 2 + i * 18;
    if (dIdx == wday) {
      u8g2.drawBox(hx - 1, 42, 16, 9);
      u8g2.setDrawColor(0);
      u8g2.drawStr(hx, 49, hariPendek[dIdx]);
      u8g2.setDrawColor(1);
    } else {
      u8g2.drawStr(hx, 49, hariPendek[dIdx]);
    }
  }

  u8g2.drawHLine(0, 52, 128);
  bool adaAlarm = false;
  char alarmInfo[16] = "--:--";
  for (int i = 0; i < totalAlarm; i++) {
    if (alarmActive[i]) {
      sprintf(alarmInfo, "%02d:%02d", alarmHour[i], alarmMinute[i]);
      adaAlarm = true;
      break;
    }
  }
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(2, 62, alarmInfo);
  if (adaAlarm) {
    u8g2.drawDisc(38, 56, 2, U8G2_DRAW_UPPER_LEFT | U8G2_DRAW_UPPER_RIGHT);
    u8g2.drawBox(36, 56, 5, 3);
    u8g2.drawHLine(35, 59, 7);
  }

  int gx = 118;
  int gy = 58;
  u8g2.drawCircle(gx, gy, 5);
  u8g2.drawHLine(gx - 4, gy, 9);
  u8g2.drawEllipse(gx, gy, 2, 5);

  u8g2.sendBuffer();
}

void tampilkanTimer() {
  u8g2.clearBuffer();
  unsigned long totalMs = swElapsedTime;
  int ms = (totalMs % 1000) / 10; 
  int detik = (totalMs / 1000) % 60; 
  int menit = (totalMs / 60000) % 60; 
  int jam = (totalMs / 3600000);

  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.drawStr(2, 10, "StopWatch");
  u8g2.drawHLine(0, 12, 128);

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(4, 23, "Hr|Min|Sec|ms");

  char rowVal[24];
  sprintf(rowVal, "%02d %02d  %02d  %02d", jam, menit, detik, ms);
  u8g2.setFont(u8g2_font_7x14B_tr);
  u8g2.drawStr(4, 39, rowVal);

  u8g2.drawRFrame(6, 46, 54, 15, 3);
  u8g2.drawRFrame(68, 46, 54, 15, 3);
  u8g2.setFont(u8g2_font_6x10_tr);

  const char* lblKiri = isTimerRunning ? "stop" : "start";
  int wKiri = u8g2.getStrWidth(lblKiri);
  u8g2.drawStr(6 + (54 - wKiri) / 2, 57, lblKiri);

  const char* lblKanan = "rst";
  int wKanan = u8g2.getStrWidth(lblKanan);
  u8g2.drawStr(68 + (54 - wKanan) / 2, 57, lblKanan);

  u8g2.sendBuffer();
}

void tampilkanMenuAlarm() {
  u8g2.clearBuffer(); 
  u8g2.setFont(u8g2_font_6x10_tr);
  if (alarmMenuState == 0) {
    u8g2.drawStr(0, 9, "=== ALARM ===");
    if (totalAlarm == 0) { 
      u8g2.drawStr(0, 25, "Belum ada alarm"); 
      u8g2.drawStr(0, 40, "Buka Web utk nambah"); 
    } else {
      int startIdx = 0; 
      if (alarmTerpilih >= 4) startIdx = alarmTerpilih - 3;
      for (int i = 0; i < 4; i++) {
        int idx = startIdx + i; 
        if (idx >= totalAlarm) break;
        char teks[25]; 
        sprintf(teks, "%02d/%02d %02d:%02d [%s]", alarmDay[idx], alarmMonth[idx], alarmHour[idx], alarmMinute[idx], alarmActive[idx] ? "ON" : "OFF");
        if (idx == alarmTerpilih) u8g2.drawStr(0, 22 + (i*11), ("> " + String(teks)).c_str());
        else u8g2.drawStr(0, 22 + (i*11), ("  " + String(teks)).c_str());
      }
    }
  } else if (alarmMenuState == 1) {
    u8g2.drawStr(0, 9, "Pilih Aksi:");
    String opsi1 = (alarmActionChoice == 0) ? "> Toggle ON/OFF" : "  Toggle ON/OFF";
    String opsi2 = (alarmActionChoice == 1) ? "> Hapus Alarm" : "  Hapus Alarm";
    u8g2.drawStr(0, 25, opsi1.c_str()); 
    u8g2.drawStr(0, 40, opsi2.c_str());
  } else if (alarmMenuState == 2) {
    u8g2.drawStr(0, 9, "Yakin Hapus?");
    String opsi1 = (alarmDeleteChoice == 0) ? "> Tidak" : "  Tidak";
    String opsi2 = (alarmDeleteChoice == 1) ? "> Ya" : "  Ya";
    u8g2.drawStr(0, 25, opsi1.c_str()); 
    u8g2.drawStr(0, 40, opsi2.c_str());
  }
  u8g2.sendBuffer();
}

String incrementLastDigit(String numStr) {
  if (numStr.length() == 0) return "0";
  char lastChar = numStr.charAt(numStr.length() - 1);
  int d = lastChar - '0';
  d = (d + 1) % 10;
  return numStr.substring(0, numStr.length() - 1) + String(d);
}

void tampilkanKalkulator() {
  u8g2.clearBuffer(); 
  u8g2.setFont(u8g2_font_5x7_tr); 
  u8g2.drawStr(0, 10, "Hold B3: Keluar");
  char line1[32], line2[32];
  if (calcState == 0) { 
    sprintf(line1, "Input Angka 1 (B1/B2)"); 
    sprintf(line2, "%s", calcNum1.c_str()); 
  } else if (calcState == 1) { 
    sprintf(line1, "Pilih Op (B1/B2)"); 
    sprintf(line2, "%s %c", calcNum1.c_str(), calcOp); 
  } else if (calcState == 2) { 
    sprintf(line1, "%s %c", calcNum1.c_str(), calcOp); 
    sprintf(line2, "%s", calcNum2.c_str()); 
  } else {
    float n1 = calcNum1.toFloat(), n2 = calcNum2.toFloat(), res = 0;
    if (calcOp == '+') res = n1 + n2;
    else if (calcOp == '-') res = n1 - n2;
    else if (calcOp == '*') res = n1 * n2;
    else if (calcOp == '/') res = (n2 != 0) ? (n1 / n2) : 0;
    sprintf(line1, "%s%c%s=", calcNum1.c_str(), calcOp, calcNum2.c_str());
    sprintf(line2, "%.2f", res);
  }
  u8g2.setFont(u8g2_font_7x14B_tr); 
  u8g2.drawStr(0, 32, line1); 
  u8g2.drawStr(0, 52, line2);
  u8g2.sendBuffer();
}

void gambarKotakStatusAkhir(const char* judul, const char* statusTengah, int scoreVal, int bestVal, bool isNight) {
  if (isNight) {
    u8g2.setDrawColor(1);
    u8g2.drawBox(0, 0, 128, 64);
    u8g2.setDrawColor(0);
  } else {
    u8g2.setDrawColor(1);
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 8, judul);
  char sTop[16];
  sprintf(sTop, "S:%d", scoreVal);
  int wTop = u8g2.getStrWidth(sTop);
  u8g2.drawStr(128 - wTop, 8, sTop);
  u8g2.drawHLine(0, 10, 128);

  u8g2.setDrawColor(0);
  u8g2.drawRBox(10, 14, 108, 46, 3);
  u8g2.setDrawColor(1);
  u8g2.drawRFrame(10, 14, 108, 46, 3);

  u8g2.setFont(u8g2_font_6x10_tr);
  int wGo = u8g2.getStrWidth(statusTengah);
  u8g2.drawStr(64 - (wGo / 2), 25, statusTengah);

  u8g2.setFont(u8g2_font_5x7_tr);
  char bufScore[24];
  sprintf(bufScore, "SCORE %-4d BEST %-4d", scoreVal, bestVal);
  int wSc = u8g2.getStrWidth(bufScore);
  u8g2.drawStr(64 - (wSc / 2), 37, bufScore);
  u8g2.drawStr(64 - (u8g2.getStrWidth("B1:MAIN LAGI B2:MENU") / 2), 51, "B1:MAIN LAGI B2:MENU");

  u8g2.setDrawColor(1);
}

void gambarKotakGameOver(const char* judul, int scoreVal, int bestVal, bool isNight) {
  gambarKotakStatusAkhir(judul, "GAME OVER", scoreVal, bestVal, isNight);
}

void tampilkanGameDino() {
  bool isNight = ((gameScore / 100) % 2 == 1);
  u8g2.clearBuffer();

  if (isNight) {
    u8g2.drawBox(0, 0, 128, 64);
    u8g2.setDrawColor(0);
  } else {
    u8g2.setDrawColor(1);
  }

  if (gameOver) {
    gambarKotakGameOver("DINO RUN", gameScore, bestDino, isNight);
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 8, "DINO RUN");
  char scTxt[16];
  sprintf(scTxt, "S:%d", gameScore);
  int wSc = u8g2.getStrWidth(scTxt);
  u8g2.drawStr(128 - wSc, 8, scTxt);
  u8g2.drawHLine(0, 10, 128);

  int groundY = 54;
  u8g2.drawHLine(0, groundY, 128);
  for (int gx = -groundOffset; gx < 128; gx += 8) {
    if (gx >= 0 && gx < 126) u8g2.drawPixel(gx, groundY + 3);
    if (gx + 4 >= 0 && gx + 4 < 126) u8g2.drawHLine(gx + 4, groundY + 6, 2);
  }

  int dx = 12;
  int dy = dinoY;
  u8g2.drawBox(dx, dy + 6, 4, 5);
  u8g2.drawBox(dx + 4, dy + 3, 7, 9);
  u8g2.drawBox(dx + 7, dy - 3, 7, 6);
  u8g2.setDrawColor(isNight ? 1 : 0);
  u8g2.drawPixel(dx + 11, dy - 1);
  u8g2.setDrawColor(isNight ? 0 : 1);
  if ((gameScore / 2) % 2 == 0 || dinoY < 38) {
    u8g2.drawVLine(dx + 5, dy + 12, 4);
    u8g2.drawVLine(dx + 9, dy + 12, 2);
  } else {
    u8g2.drawVLine(dx + 5, dy + 12, 2);
    u8g2.drawVLine(dx + 9, dy + 12, 4);
  }

  int ox = obsX;
  int oy = 42;
  u8g2.drawBox(ox + 2, oy, 4, 12);
  u8g2.drawBox(ox, oy + 3, 2, 4);
  u8g2.drawBox(ox + 6, oy + 2, 2, 5);

  u8g2.setDrawColor(1);
  u8g2.sendBuffer();
}

void tampilkanFlappyBird() {
  u8g2.clearBuffer();

  if (flappyGameOver) {
    gambarKotakGameOver("FLAPPY BIRD", flappyScore, bestFlappy, false);
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 8, "FLAPPY BIRD");
  char scTxt[16];
  sprintf(scTxt, "S:%d", flappyScore);
  int wSc = u8g2.getStrWidth(scTxt);
  u8g2.drawStr(128 - wSc, 8, scTxt);
  u8g2.drawHLine(0, 10, 128);

  int groundY = 55;
  for (int gx = -flappyGroundOffset; gx < 128; gx += 4) {
    if (gx >= 0 && gx < 127) u8g2.drawHLine(gx, groundY, 2);
  }

  int pipeW = 10;
  int topBottomY = pipeGapY;
  int botTopY = pipeGapY + pipeGapH;
  if (topBottomY > 11) {
    u8g2.drawFrame(pipeX, 11, pipeW, topBottomY - 11);
    u8g2.drawBox(pipeX + 2, 11, pipeW - 4, topBottomY - 11);
  }
  if (botTopY < groundY) {
    u8g2.drawFrame(pipeX, botTopY, pipeW, groundY - botTopY);
    u8g2.drawBox(pipeX + 2, botTopY, pipeW - 4, groundY - botTopY);
  }

  int bx = 24;
  int by = (int)birdY;
  u8g2.drawBox(bx, by, 7, 5);
  u8g2.drawPixel(bx + 7, by + 2);
  u8g2.drawPixel(bx + 5, by + 1);
  if (birdVy < 0) {
    u8g2.drawPixel(bx + 2, by - 1);
  } else {
    u8g2.drawPixel(bx + 2, by + 5);
  }

  u8g2.sendBuffer();
}

void tampilkanGameMario() {
  u8g2.clearBuffer();

  if (marioGameOver) {
    gambarKotakGameOver("MARIO RUN", marioScore, bestMario, false);
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 8, "MARIO RUN");
  char scTxt[16];
  sprintf(scTxt, "S:%d", marioScore);
  u8g2.drawStr(128 - u8g2.getStrWidth(scTxt), 8, scTxt);
  u8g2.drawHLine(0, 10, 128);

  int cloudX = 90 - ((marioScroll / 2) % 128);
  if (cloudX < -14) cloudX += 128;
  u8g2.drawHLine(cloudX, 16, 10);
  u8g2.drawPixel(cloudX + 2, 15);
  u8g2.drawPixel(cloudX + 6, 15);

  int groundY = 54;
  for (int x = 0; x < 128; x += 2) {
    int wx = (x + marioScroll) & 63;
    if (wx < 50) {
      u8g2.drawHLine(x, groundY, 2);
    }
  }

  int qx = 56 - (marioScroll & 127);
  if (qx < -10) qx += 128;
  if (qx >= 0 && qx <= 120) {
    u8g2.drawFrame(qx, 28, 8, 8);
    if (!qBlockHit) {
      u8g2.drawPixel(qx + 3, 30);
      u8g2.drawPixel(qx + 4, 30);
      u8g2.drawPixel(qx + 4, 32);
      u8g2.drawPixel(qx + 4, 34);
    } else {
      u8g2.drawHLine(qx + 2, 32, 4);
    }
  }

  int pipePx = 94 - (marioScroll & 127);
  if (pipePx < -12) pipePx += 128;
  if (pipePx >= 0 && pipePx <= 118) {
    u8g2.drawFrame(pipePx, groundY - 10, 10, 10);
    u8g2.drawHLine(pipePx - 1, groundY - 10, 12);
  }

  if (enemyAlive && enemyX >= 0 && enemyX <= 122) {
    u8g2.drawBox(enemyX, groundY - 6, 6, 6);
  }

  int mx = (int)marioX;
  int my = (int)marioY;
  u8g2.drawBox(mx + 1, my, 5, 3);
  u8g2.drawBox(mx, my + 3, 7, 7);
  u8g2.drawVLine(mx + 1, my + 10, 2);
  u8g2.drawVLine(mx + 5, my + 10, 2);

  u8g2.sendBuffer();
}

void tampilkanGameBalapMobil() {
  u8g2.clearBuffer();

  if (rallyGameOver) {
    gambarKotakGameOver("BALAP MOBIL", rallyScore, bestRally, false);
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 8, "BALAP MOBIL");
  char scTxt[16];
  sprintf(scTxt, "S:%d", rallyScore);
  u8g2.drawStr(128 - u8g2.getStrWidth(scTxt), 8, scTxt);
  u8g2.drawHLine(0, 10, 128);

  int roadLeft = 34;
  int roadRight = 94;
  u8g2.drawVLine(roadLeft, 11, 53);
  u8g2.drawVLine(roadRight, 11, 53);

  int laneW = 20;
  for (int y = 12 + (roadScroll & 7); y < 64; y += 8) {
    u8g2.drawVLine(roadLeft + laneW, y, 4);
    u8g2.drawVLine(roadLeft + laneW * 2, y, 4);
  }

  int obsXPos = roadLeft + carObsLane * laneW + 6;
  u8g2.drawFrame(obsXPos, carObsY, 8, 10);
  u8g2.drawBox(obsXPos + 2, carObsY + 2, 4, 6);

  int playerXPos = roadLeft + carLane * laneW + 6;
  int playerYPos = 50;
  u8g2.drawBox(playerXPos, playerYPos, 8, 10);
  u8g2.drawPixel(playerXPos, playerYPos + 1);
  u8g2.drawPixel(playerXPos + 7, playerYPos + 1);
  u8g2.drawPixel(playerXPos, playerYPos + 8);
  u8g2.drawPixel(playerXPos + 7, playerYPos + 8);

  u8g2.sendBuffer();
}

void tampilkanGameBalapMotor() {
  u8g2.clearBuffer();

  if (motoGameOver) {
    gambarKotakGameOver("BALAP MOTOR", motoScore, bestMoto, false);
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  u8g2.drawStr(0, 8, "BALAP MOTOR");
  char scTxt[16];
  sprintf(scTxt, "S:%d", motoScore);
  u8g2.drawStr(128 - u8g2.getStrWidth(scTxt), 8, scTxt);
  u8g2.drawHLine(0, 10, 128);

  int roadLeft = 34;
  int roadRight = 94;
  u8g2.drawVLine(roadLeft, 11, 53);
  u8g2.drawVLine(roadRight, 11, 53);

  int laneW = 20;
  for (int y = 12 + (motoRoadScroll & 7); y < 64; y += 8) {
    u8g2.drawVLine(roadLeft + laneW, y, 4);
    u8g2.drawVLine(roadLeft + laneW * 2, y, 4);
  }

  int obsXPos = roadLeft + motoObsLane * laneW + 7;
  u8g2.drawBox(obsXPos + 1, motoObsY, 4, 8);
  u8g2.drawPixel(obsXPos + 2, motoObsY - 1);
  u8g2.drawPixel(obsXPos + 2, motoObsY + 8);

  int playerXPos = roadLeft + motoLane * laneW + 7;
  int playerYPos = 50;
  u8g2.drawBox(playerXPos + 1, playerYPos, 4, 8);
  u8g2.drawHLine(playerXPos, playerYPos + 2, 6);
  u8g2.drawPixel(playerXPos + 2, playerYPos - 1);
  u8g2.drawPixel(playerXPos + 2, playerYPos + 8);

  u8g2.sendBuffer();
}

int hitungWaveGalaga(int scoreVal) {
  int w = 1 + (scoreVal / 100);
  if (w > 5) w = 5;
  return w;
}

int hpNpcUntukWave(int w) {
  if (w <= 1) return 1;
  if (w == 2) return 2;
  if (w == 3) return 3;
  if (w == 4) return 4;
  return 5;
}

void resetGalagaWave(bool bossMode) {
  galagaEnemyDir = 1;
  galagaMoveTick = 0;
  galagaBossActive = bossMode;
  if (bossMode) {
    galagaBossX = 52;
    galagaBossY = 12;
    galagaBossHp = 50;
    galagaBossDir = 1;
    for (int r = 0; r < GALAGA_ROWS; r++) {
      for (int c = 0; c < GALAGA_COLS; c++) {
        galagaEnemyX[r][c] = 10 + c * 18;
        galagaEnemyY[r][c] = 13 + r * 9;
        galagaEnemyRespawnAt[r][c] = 0;
        if (r == 0) {
          galagaEnemyAlive[r][c] = true;
          galagaEnemyHp[r][c] = 3;
        } else {
          galagaEnemyAlive[r][c] = false;
          galagaEnemyHp[r][c] = 0;
        }
      }
    }
  } else {
    int hpCur = hpNpcUntukWave(galagaWave);
    for (int r = 0; r < GALAGA_ROWS; r++) {
      for (int c = 0; c < GALAGA_COLS; c++) {
        galagaEnemyX[r][c] = 10 + c * 18;
        galagaEnemyY[r][c] = 13 + r * 9;
        galagaEnemyAlive[r][c] = true;
        galagaEnemyHp[r][c] = hpCur;
        galagaEnemyRespawnAt[r][c] = 0;
      }
    }
  }
}

void initGameGalaga() {
  galagaPlayerX = 60;
  galagaScore = 0;
  galagaGameOver = false;
  galagaWinner = false;
  galagaWave = 1;
  galagaBossActive = false;
  galagaBossHp = 50;
  bestGalaga = bacaBestDariSD("/best_galaga.txt");
  galagaLastShotMs = 0;
  galagaLastEnemyShotMs = millis();
  for (int i = 0; i < MAX_PLAYER_BULLETS; i++) pBullets[i].active = false;
  for (int i = 0; i < MAX_ENEMY_BULLETS; i++) eBullets[i].active = false;
  resetGalagaWave(false);
}

void tampilkanGameGalaga() {
  u8g2.clearBuffer();

  if (galagaWinner) {
    gambarKotakStatusAkhir("GALAGA", "WINNER", galagaScore, bestGalaga, false);
    u8g2.sendBuffer();
    return;
  }

  if (galagaGameOver) {
    gambarKotakGameOver("GALAGA", galagaScore, bestGalaga, false);
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tr);
  char infoKiri[24];
  if (galagaBossActive) {
    sprintf(infoKiri, "BOSS HP:%d", galagaBossHp);
  } else {
    sprintf(infoKiri, "GALAGA W%d", galagaWave);
  }
  u8g2.drawStr(0, 8, infoKiri);

  char scTxt[16];
  sprintf(scTxt, "S:%d", galagaScore);
  u8g2.drawStr(128 - u8g2.getStrWidth(scTxt), 8, scTxt);
  u8g2.drawHLine(0, 10, 128);

  if (galagaBossActive) {
    int bx = galagaBossX;
    int by = galagaBossY;
    u8g2.drawBox(bx + 4, by, 12, 3);
    u8g2.drawFrame(bx + 1, by + 3, 18, 6);
    u8g2.drawBox(bx + 5, by + 4, 10, 4);
    u8g2.drawBox(bx, by + 5, 2, 4);
    u8g2.drawBox(bx + 18, by + 5, 2, 4);
  }

  for (int r = 0; r < GALAGA_ROWS; r++) {
    for (int c = 0; c < GALAGA_COLS; c++) {
      if (!galagaEnemyAlive[r][c]) continue;
      int ex = galagaEnemyX[r][c];
      int ey = galagaEnemyY[r][c];
      u8g2.drawBox(ex + 2, ey, 4, 4);
      u8g2.drawPixel(ex, ey + 1);
      u8g2.drawPixel(ex + 7, ey + 1);
      u8g2.drawPixel(ex + 1, ey + 4);
      u8g2.drawPixel(ex + 6, ey + 4);
      if (galagaEnemyHp[r][c] >= 2) {
        u8g2.drawHLine(ex + 1, ey - 1, 6);
      }
    }
  }

  for (int i = 0; i < MAX_PLAYER_BULLETS; i++) {
    if (pBullets[i].active) {
      u8g2.drawVLine(pBullets[i].x, pBullets[i].y, 4);
    }
  }

  for (int i = 0; i < MAX_ENEMY_BULLETS; i++) {
    if (eBullets[i].active) {
      u8g2.drawVLine(eBullets[i].x, eBullets[i].y, 3);
    }
  }

  int pxShip = galagaPlayerX;
  int pyShip = galagaPlayerY;
  u8g2.drawBox(pxShip + 3, pyShip, 2, 2);
  u8g2.drawBox(pxShip + 1, pyShip + 2, 6, 3);
  u8g2.drawBox(pxShip, pyShip + 5, 8, 2);

  u8g2.sendBuffer();
}

void tampilkanRaycaster() {
  u8g2.clearBuffer();
  float fov = 3.14159 / 3.0; 
  for (int x = 0; x < 128; x += 2) {
    float rayAngle = pa - fov/2.0 + (x / 128.0) * fov;
    float sinA = sin(rayAngle);
    float cosA = cos(rayAngle);
    float dist = 0.0;
    bool hit = false;
    bool isFinish = false;
    
    while (!hit && dist < 40.0) {
      dist += 0.1;
      int mx = (int)(px + cosA * dist);
      int my = (int)(py + sinA * dist);
      if (mx < 0 || mx >= MAP_W || my < 0 || my >= MAP_H) { 
        hit = true; 
        break; 
      }
      if (mazeMap[my][mx] == 1) { 
        hit = true; 
      } else if (mazeMap[my][mx] == 2) { 
        hit = true; 
        isFinish = true; 
      }
    }
    
    int lineH = (int)(64.0 / dist);
    if (lineH > 64) lineH = 64;
    if (lineH < 1) lineH = 1;
    
    if (isFinish) lineH = lineH / 2;
    
    int startY = 32 - lineH / 2;
    u8g2.drawVLine(x, startY, lineH);
    u8g2.drawVLine(x+1, startY, lineH);
  }
  u8g2.sendBuffer();
}

unsigned long parseWaktu(String str) {
  int c1 = str.indexOf(':'); 
  int c2 = str.indexOf(':', c1 + 1);
  if (c1 == -1 || c2 == -1) return 0;
  unsigned long menit = str.substring(0, c1).toInt(); 
  unsigned long detik = str.substring(c1 + 1, c2).toInt();
  String msStr = str.substring(c2 + 1); 
  unsigned long ms = msStr.toInt();
  unsigned long multiplier = 1; 
  if (msStr.length() == 1) multiplier = 100; 
  else if (msStr.length() == 2) multiplier = 10;
  return (menit * 60000UL) + (detik * 1000UL) + (ms * multiplier);
}

void putarLirikFile(String namaFile) {
  totalLirik = 0; 
  File file = SD.open(namaFile); 
  if (!file) return;
  while (file.available() && totalLirik < MAX_LIRIK) {
    String baris = file.readStringUntil('\n'); 
    baris.trim();
    if (baris.length() > 0) {
      int k1 = baris.indexOf(','); 
      int k2 = baris.indexOf(',', k1 + 1);
      if (k1 > 0 && k2 > 0) {
        daftarLirik[totalLirik].startMs = parseWaktu(baris.substring(0, k1));
        daftarLirik[totalLirik].endMs = parseWaktu(baris.substring(k1 + 1, k2));
        String teks = baris.substring(k2 + 1); 
        int pipa = teks.indexOf('|');
        if (pipa > 0) { 
          daftarLirik[totalLirik].baris1 = teks.substring(0, pipa); 
          daftarLirik[totalLirik].baris2 = teks.substring(pipa + 1); 
        } else { 
          daftarLirik[totalLirik].baris1 = teks; 
          daftarLirik[totalLirik].baris2 = ""; 
        }
        totalLirik++;
      }
    }
  }
  file.close();
  if (totalLirik == 0) return;
  unsigned long startTime = millis(); 
  bool isPlaying = true;
  while (isPlaying) {
    if (wirelessEnabled) server.handleClient(); 
    unsigned long elapsed = millis() - startTime;
    u8g2.clearBuffer(); 
    u8g2.setFont(u8g2_font_6x10_tr);
    bool adaLirik = false;
    for (int i = 0; i < totalLirik; i++) {
      if (elapsed >= daftarLirik[i].startMs && elapsed <= daftarLirik[i].endMs) {
        u8g2.drawStr(0, 22, daftarLirik[i].baris1.c_str());
        if (daftarLirik[i].baris2 != "") u8g2.drawStr(0, 42, daftarLirik[i].baris2.c_str());
        adaLirik = true; 
        break;
      }
    }
    if (!adaLirik) u8g2.drawStr(0, 30, "...");
    u8g2.sendBuffer();
    if (digitalRead(BTN1) == LOW || webBack) { 
      isPlaying = false; 
      webBack = false; 
      delay(300); 
    }
    if (elapsed > daftarLirik[totalLirik - 1].endMs + 2000) { 
      isPlaying = false; 
    }
    delay(30); 
  }
}

void playAnimation(const char* filename, char mode, unsigned long durasiDetik) {
  tutupWav(sfxWav);
  i2s_zero_dma_buffer(I2S_NUM_0);

  File file = SD.open(filename, FILE_READ); 
  if (!file) return;

  unsigned long totalFrames = file.size() / 1024;
  if (totalFrames == 0) {
    file.close();
    return;
  }

  unsigned long stepMs = 41;
  if (durasiDetik > 0) {
    stepMs = (durasiDetik * 1000UL) / totalFrames;
    if (stepMs < 1) stepMs = 1;
  }

  WavPlayerState animWav;
  animWav.active = false;
  animWav.bytesRemaining = 0;
  String wavPath = buatNamaWavDariBin(filename);
  bool hasAudio = false;
  if (suaraPersen > 0 && SD.exists(wavPath.c_str())) {
    hasAudio = bukaWav(animWav, wavPath.c_str());
  }

  unsigned long animStartMs = millis();
  unsigned long framesPlayed = 0;
  bool cancelled = false;

  while (framesPlayed < totalFrames) {
    unsigned long targetFrameStart = animStartMs + (framesPlayed * stepMs);

    while ((long)(millis() - targetFrameStart) < 0) {
      if (wirelessEnabled) server.handleClient();
      if (digitalRead(BTN1) == LOW || webBack) {
        cancelled = true;
        webBack = false;
        break;
      }
      if (hasAudio && animWav.active) {
        pompaWavStep(animWav, 2);
      } else {
        delay(1);
      }
    }
    if (cancelled) break;

    if (file.available() < 1024) break;
    file.read(frameBuffer, 1024);
    framesPlayed++;

    if (hasAudio && animWav.active) {
      pompaWavStep(animWav, 2);
    }

    u8g2.clearBuffer();
    if (mode == 'B' || mode == 'b') u8g2.drawBitmap(0, 0, 16, 64, frameBuffer); 
    else u8g2.drawXBMP(0, 0, 128, 64, frameBuffer);  
    u8g2.sendBuffer();

    if (digitalRead(BTN1) == LOW || webBack) { 
      cancelled = true;
      webBack = false; 
      break;
    }
  }

  while (!cancelled && hasAudio && animWav.active) {
    if (wirelessEnabled) server.handleClient();
    if (digitalRead(BTN1) == LOW || webBack) {
      cancelled = true;
      webBack = false;
      break;
    }
    pompaWavStep(animWav, 4);
  }

  tutupWav(animWav);
  i2s_zero_dma_buffer(I2S_NUM_0);
  file.close();
  if (cancelled) delay(250);
}

void matikanWireless() {
  wirelessEnabled = false; 
  server.stop(); 
  WiFi.disconnect(true); 
  WiFi.mode(WIFI_OFF);
  u8g2.clearBuffer(); 
  u8g2.setFont(u8g2_font_6x10_tr); 
  u8g2.drawStr(20, 32, "Wireless OFF"); 
  u8g2.sendBuffer(); 
  delay(1000);
  appState = 0; 
  gambarMenu();
}

void nyalakanWireless() {
  u8g2.clearBuffer(); 
  u8g2.setFont(u8g2_font_6x10_tr); 
  u8g2.drawStr(0, 32, "Konek WiFi..."); 
  u8g2.sendBuffer();
  WiFi.disconnect(true); 
  delay(1000); 
  WiFi.mode(WIFI_STA); 
  WiFi.begin(ssid, password);
  int timeout = 0; 
  while (WiFi.status() != WL_CONNECTED && timeout < 40) { 
    delay(500); 
    timeout++; 
  }
  if (WiFi.status() == WL_CONNECTED) {
    server.begin(); 
    wirelessEnabled = true;
    u8g2.clearBuffer(); 
    u8g2.drawStr(0, 22, "IP Address:"); 
    u8g2.drawStr(0, 42, WiFi.localIP().toString().c_str()); 
    u8g2.sendBuffer(); 
    delay(2000);
    appState = 0; 
    gambarMenu();
  } else {
    u8g2.clearBuffer(); 
    u8g2.drawStr(10, 32, "WiFi Gagal!"); 
    u8g2.sendBuffer(); 
    delay(1500); 
    appState = 0; 
    gambarMenu();
  }
}

void setupWebServerRoutes() {
  server.on("/", handleRoot); 
  server.on("/up", handleUp); 
  server.on("/down", handleDown); 
  server.on("/select", handleSelect); 
  server.on("/back", handleBack); 
  server.on("/addalarm", handleAddAlarm);
  server.on("/op+", handleOpPlus); 
  server.on("/op-", handleOpMinus); 
  server.on("/op*", handleOpMul); 
  server.on("/op/", handleOpDiv);
  server.begin();
}

bool konekWiFi() {
  u8g2.clearBuffer(); 
  u8g2.setFont(u8g2_font_6x10_tr); 
  u8g2.drawStr(0, 24, "Konek WiFi..."); 
  u8g2.drawStr(0, 40, ssid);
  u8g2.sendBuffer();
  WiFi.disconnect(true); 
  WiFi.mode(WIFI_OFF);
  delay(300); 
  WiFi.mode(WIFI_STA); 
  WiFi.setSleep(false);
  WiFi.begin(ssid, password);
  int timeout = 0; 
  while (WiFi.status() != WL_CONNECTED && timeout < 40) { 
    delay(500); 
    timeout++; 
  }
  if (WiFi.status() == WL_CONNECTED) {
    bool ntpSynced = false; 
    int ntpAttempt = 1; 
    bool batalNtp = false;
    while (!ntpSynced && !batalNtp) {
      configTime(gmtOffset_sec, daylightOffset_sec, ntpServer1, ntpServer2, ntpServer3);
      time_t now = time(nullptr); 
      int countdown = 15; 
      unsigned long lastTick = millis();
      String teksNtp = (ntpAttempt == 1) ? "Sinkron Ntp.." : "Sinkron ntp lagi..";
      u8g2.clearBuffer(); 
      u8g2.setFont(u8g2_font_logisoso24_tr); 
      char numStr[3]; 
      sprintf(numStr, "%d", countdown); 
      u8g2.drawStr(5, 45, numStr);
      u8g2.setFont(u8g2_font_6x10_tr); 
      u8g2.drawStr(35, 20, teksNtp.c_str()); 
      u8g2.drawStr(35, 35, "Mohon Tunggu"); 
      u8g2.drawStr(35, 50, "B1: Exit"); 
      u8g2.sendBuffer();
      while (now < 1600000000 && countdown > 0) {
        if (digitalRead(BTN1) == LOW) { 
          batalNtp = true; 
          delay(300); 
          break; 
        }
        if (millis() - lastTick >= 1000) {
          countdown--; 
          lastTick = millis();
          if (countdown > 0) {
            u8g2.clearBuffer(); 
            u8g2.setFont(u8g2_font_logisoso24_tr); 
            sprintf(numStr, "%d", countdown); 
            u8g2.drawStr(5, 45, numStr);
            u8g2.setFont(u8g2_font_6x10_tr); 
            u8g2.drawStr(35, 20, teksNtp.c_str()); 
            u8g2.drawStr(35, 35, "Mohon Tunggu"); 
            u8g2.drawStr(35, 50, "B1: Exit"); 
            u8g2.sendBuffer();
          }
        }
        now = time(nullptr); 
        delay(10); 
      }
      if (batalNtp) break; 
      if (now >= 1600000000) ntpSynced = true;
      else { 
        ntpAttempt++; 
        delay(1000); 
      }
    }
    if (batalNtp) return false;
    if (ntpSynced) {
      bool pilihIP = true; 
      bool memilih = false;
      while (!memilih) {
        pompaWavStep(sfxWav, 2);
        u8g2.clearBuffer(); 
        u8g2.setFont(u8g2_font_6x10_tr); 
        u8g2.drawStr(0, 15, "Wireless Control?");
        String ipStr = "IP: " + WiFi.localIP().toString();
        if (pilihIP) { 
          u8g2.drawStr(0, 32, ("> " + ipStr).c_str()); 
          u8g2.drawStr(0, 48, "  Skip Saja"); 
        } else { 
          u8g2.drawStr(0, 32, ("  " + ipStr).c_str()); 
          u8g2.drawStr(0, 48, "> Skip Saja"); 
        }
        u8g2.sendBuffer();
        if (digitalRead(BTN1) == LOW) { 
          putarScrollAudio();
          pilihIP = true; 
          delay(200); 
        }
        if (digitalRead(BTN2) == LOW) { 
          putarScrollAudio();
          pilihIP = false; 
          delay(200); 
        }
        if (digitalRead(BTN3) == LOW) { 
          putarScrollAudio();
          memilih = true; 
          delay(200); 
        }
      }
      if (pilihIP) { 
        wirelessEnabled = true; 
        setupWebServerRoutes();
        return true; 
      } else { 
        wirelessEnabled = false; 
        return true; 
      }
    }
  }
  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);
  return false;
}

void setup() {
  Serial.begin(115200);
  pinMode(BTN1, INPUT_PULLUP); 
  pinMode(BTN2, INPUT_PULLUP); 
  pinMode(BTN3, INPUT_PULLUP);
  Wire.begin(OLED_SDA, OLED_SCL); 
  u8g2.begin();
  terapkanKecerahanOled();
  randomSeed(millis());
  
  bool sdOk = false;
  while (!sdOk) {
    u8g2.clearBuffer(); 
    u8g2.setFont(u8g2_font_6x10_tr); 
    u8g2.drawStr(0, 32, "Membaca SD..."); 
    u8g2.sendBuffer();
    SPI.begin(SD_SCK, SD_MISO, SD_MOSI, SD_CS);
    if (!SD.begin(SD_CS)) {
      int countdown = 10; 
      bool exitCountdown = false; 
      unsigned long lastTick = millis();
      u8g2.clearBuffer(); 
      u8g2.setFont(u8g2_font_logisoso24_tr); 
      char numStr[3]; 
      sprintf(numStr, "%d", countdown); 
      u8g2.drawStr(5, 45, numStr);
      u8g2.setFont(u8g2_font_6x10_tr); 
      u8g2.drawStr(35, 20, "SD CARD FAIL!"); 
      u8g2.drawStr(35, 40, "Tekan B1 to exit"); 
      u8g2.sendBuffer();
      while (countdown > 0 && !exitCountdown) {
        if (digitalRead(BTN1) == LOW) { 
          exitCountdown = true; 
          delay(300); 
          break; 
        }
        if (millis() - lastTick >= 1000) {
          countdown--; 
          lastTick = millis();
          if (countdown > 0) {
            u8g2.clearBuffer(); 
            u8g2.setFont(u8g2_font_logisoso24_tr); 
            sprintf(numStr, "%d", countdown); 
            u8g2.drawStr(5, 45, numStr);
            u8g2.setFont(u8g2_font_6x10_tr); 
            u8g2.drawStr(35, 20, "SD CARD FAIL!"); 
            u8g2.drawStr(35, 40, "Tekan B1 to exit"); 
            u8g2.sendBuffer();
          }
        }
        delay(10); 
      }
      if (exitCountdown) { 
        delay(500); 
      } else { 
        u8g2.clearBuffer(); 
        u8g2.drawStr(10, 32, "Deep Sleep..."); 
        u8g2.sendBuffer(); 
        delay(1000); 
        esp_deep_sleep_start(); 
      }
    } else { 
      sdOk = true; 
    }
  }

  initAudioI2S();

  bacaMenuDariSD();
  bacaAlarmDariSD();
  bestDino = bacaBestDariSD("/best_dino.txt");
  bestFlappy = bacaBestDariSD("/best_flappy.txt");
  bestMario = bacaBestDariSD("/best_mario.txt");
  bestRally = bacaBestDariSD("/best_rally.txt");
  bestMoto = bacaBestDariSD("/best_motor.txt");
  bestGalaga = bacaBestDariSD("/best_galaga.txt");

  appState = 14;
  wifiPromptChoice = 0;
  gambarPromptWifi("Konek wifi?", "Konek", "Skip aja");
}

void loop() {
  pompaWavStep(sfxWav, 2);

  bool b1 = (digitalRead(BTN1) == LOW);
  bool b2 = (digitalRead(BTN2) == LOW);
  bool b3 = (digitalRead(BTN3) == LOW);

  if (b1 && btn1Time == 0) btn1Time = millis();
  if (!b1) btn1Time = 0;
  
  if (b2 && btn2Time == 0) btn2Time = millis();
  if (!b2) btn2Time = 0;
  
  if (b3 && btn3Time == 0) btn3Time = millis();
  if (!b3) btn3Time = 0;
        
  if (appState == 1 && b1 && b2 && b3) {
    unsigned long maxT = max(btn1Time, max(btn2Time, btn3Time));
    unsigned long minT = min(btn1Time, min(btn2Time, btn3Time));
    if ((maxT - minT) < MULTI_PRESS_WINDOW) {
      while (digitalRead(BTN1) == LOW || digitalRead(BTN2) == LOW || digitalRead(BTN3) == LOW) {
        delay(10);
      }
      btn1Time = btn2Time = btn3Time = 0;
      putarScrollAudio();
      animasiKeluarSubMenu();
      appState = 0;
      gambarMenu();
      return;
    }
  }

  if (wirelessEnabled) server.handleClient();

  if (appState != 7 && appState != 14 && appState != 15 && appState != 17 && appState != 18 && appState != 22 && appState != 23 && appState != 24 && appState != 25) { 
    time_t now = time(nullptr); 
    struct tm* timeinfo = localtime(&now);
    char currentTimeStr[20];
    sprintf(currentTimeStr, "%04d%02d%02d%02d%02d", timeinfo->tm_year + 1900, timeinfo->tm_mon + 1, timeinfo->tm_mday, timeinfo->tm_hour, timeinfo->tm_min);
    
    if (String(currentTimeStr) != lastAlarmTimeString) { 
      lastAlarmTimeString = String(currentTimeStr);
      for (int i = 0; i < totalAlarm; i++) {
        if (alarmActive[i] && 
            timeinfo->tm_year + 1900 == alarmYear[i] && 
            timeinfo->tm_mon + 1 == alarmMonth[i] && 
            timeinfo->tm_mday == alarmDay[i] && 
            timeinfo->tm_hour == alarmHour[i] && 
            timeinfo->tm_min == alarmMinute[i]) {
          appState = 7; 
          break;
        }
      }
    }
  }

  bool btnUpFisik = (digitalRead(BTN1) == LOW);
  bool btnDownFisik = (digitalRead(BTN2) == LOW);
  bool btnSelectFisik = (digitalRead(BTN3) == LOW);

  if (appState == 14) {
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      wifiPromptChoice = 0;
      gambarPromptWifi("Konek wifi?", "Konek", "Skip aja");
      delay(200);
      webUp = false;
    }
    if (btnDownFisik || webDown) {
      putarScrollAudio();
      wifiPromptChoice = 1;
      gambarPromptWifi("Konek wifi?", "Konek", "Skip aja");
      delay(200);
      webDown = false;
    }
    if (btnSelectFisik || webSelect) {
      putarScrollAudio();
      webSelect = false;
      delay(200);
      if (wifiPromptChoice == 0) {
        if (konekWiFi()) {
          appState = 0;
          gambarMenu();
        } else {
          appState = 17;
          wifiMenuTerpilih = 0;
          gambarMenuWifiGagal();
        }
      } else {
        appState = 0;
        gambarMenu();
      }
    }
  } else if (appState == 17) {
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      wifiMenuTerpilih = 0;
      gambarMenuWifiGagal();
      delay(200);
      webUp = false;
    }
    if (btnDownFisik || webDown) {
      putarScrollAudio();
      wifiMenuTerpilih = 1;
      gambarMenuWifiGagal();
      delay(200);
      webDown = false;
    }
    if (btnSelectFisik || webSelect) {
      putarScrollAudio();
      webSelect = false;
      delay(200);
      if (wifiMenuTerpilih == 0) {
        if (konekWiFi()) {
          appState = 0;
          gambarMenu();
        } else {
          appState = 17;
          wifiMenuTerpilih = 0;
          gambarMenuWifiGagal();
        }
      } else {
        appState = 0;
        gambarMenu();
      }
    }
  } else if (appState == 15) {
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      wifiPromptChoice = 0;
      gambarPromptWifi("WiFi blm konek", "Konek", "Engk dulu");
      delay(200);
      webUp = false;
    }
    if (btnDownFisik || webDown) {
      putarScrollAudio();
      wifiPromptChoice = 1;
      gambarPromptWifi("WiFi blm konek", "Konek", "Engk dulu");
      delay(200);
      webDown = false;
    }
    if (btnSelectFisik || webSelect) {
      putarScrollAudio();
      webSelect = false;
      delay(200);
      if (wifiPromptChoice == 0) {
        if (konekWiFi()) {
          jalankanFiturMenuTerpilih(wifiPromptReturnState);
        } else {
          appState = 18;
          wifiRetryChoice = 0;
          gambarPromptWifi("Konek gagal", "Konek lagi", "Skip aja");
        }
      } else {
        appState = 0;
        gambarMenu();
      }
    }
    if (webBack) {
      putarScrollAudio();
      webBack = false;
      appState = 0;
      gambarMenu();
      delay(200);
    }
  } else if (appState == 18) {
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      wifiRetryChoice = 0;
      gambarPromptWifi("Konek gagal", "Konek lagi", "Skip aja");
      delay(200);
      webUp = false;
    }
    if (btnDownFisik || webDown) {
      putarScrollAudio();
      wifiRetryChoice = 1;
      gambarPromptWifi("Konek gagal", "Konek lagi", "Skip aja");
      delay(200);
      webDown = false;
    }
    if (btnSelectFisik || webSelect) {
      putarScrollAudio();
      webSelect = false;
      delay(200);
      if (wifiRetryChoice == 0) {
        if (konekWiFi()) {
          jalankanFiturMenuTerpilih(wifiPromptReturnState);
        } else {
          wifiRetryChoice = 0;
          gambarPromptWifi("Konek gagal", "Konek lagi", "Skip aja");
        }
      } else {
        appState = 0;
        gambarMenu();
      }
    }
    if (webBack) {
      putarScrollAudio();
      webBack = false;
      appState = 0;
      gambarMenu();
      delay(200);
    }
  } else if (appState == 16) {
    tampilkanCrypto();
    if ((btnUpFisik && btnDownFisik) || webBack) {
      putarScrollAudio();
      webBack = false;
      animasiKeluarMenuUmum("CRYPTO");
      appState = 0;
      gambarMenu();
      delay(250);
    } else {
      if (btnUpFisik || webUp) {
        putarScrollAudio();
        cryptoCoinIdx = (cryptoCoinIdx + 1) % 3;
        ambilHargaCrypto();
        delay(200);
        webUp = false;
      }
      if (btnDownFisik || webDown) {
        putarScrollAudio();
        cryptoUseIDR = !cryptoUseIDR;
        ambilHargaCrypto();
        delay(200);
        webDown = false;
      }
      if (btnSelectFisik || webSelect) {
        putarScrollAudio();
        ambilHargaCrypto();
        delay(200);
        webSelect = false;
      }
    }
  } else if (appState == 19) {
    tampilkanSaham();
    if ((btnUpFisik && btnDownFisik) || webBack) {
      putarScrollAudio();
      webBack = false;
      animasiKeluarMenuUmum("SAHAM");
      appState = 0;
      gambarMenu();
      delay(250);
    } else {
      if (btnUpFisik || webUp) {
        putarScrollAudio();
        sahamIdx = (sahamIdx + 1) % 3;
        ambilHargaSaham();
        delay(200);
        webUp = false;
      }
      if (btnDownFisik || webDown) {
        putarScrollAudio();
        sahamIdx = (sahamIdx + 2) % 3;
        ambilHargaSaham();
        delay(200);
        webDown = false;
      }
      if (btnSelectFisik || webSelect) {
        putarScrollAudio();
        ambilHargaSaham();
        delay(200);
        webSelect = false;
      }
    }
  } else if (appState == 20) {
    tampilkanJadwalSholat();
    if ((btnUpFisik && btnDownFisik) || webBack) {
      putarScrollAudio();
      webBack = false;
      animasiKeluarMenuUmum("SHOLAT");
      appState = 0;
      gambarMenu();
      delay(250);
    } else {
      if (btnUpFisik || webUp || btnDownFisik || webDown) {
        putarScrollAudio();
        sholatPage = (sholatPage == 0) ? 1 : 0;
        delay(200);
        webUp = false;
        webDown = false;
      }
      if (btnSelectFisik || webSelect) {
        putarScrollAudio();
        ambilJadwalSholatSukabumi();
        delay(200);
        webSelect = false;
      }
    }
  } else if (appState == 26) {
    static unsigned long holdStart1 = 0, lastStep1 = 0;
    static unsigned long holdStart2 = 0, lastStep2 = 0;

    if ((btnUpFisik && btnDownFisik) || webBack) {
      putarScrollAudio();
      webBack = false;
      setEditMode = false;
      holdStart1 = holdStart2 = 0;
      animasiKeluarMenuUmum("PENGATURAN");
      appState = 0;
      gambarMenu();
      delay(250);
    } else {
      if (btnUpFisik || webUp) {
        if (holdStart1 == 0) holdStart1 = millis();
        unsigned long held = millis() - holdStart1;
        unsigned long interval = setEditMode ? ((held > 600) ? 35 : 180) : 200;
        if (millis() - lastStep1 >= interval || lastStep1 == 0) {
          lastStep1 = millis();
          if (setEditMode) {
            if (setItemIdx == 0) {
              if (kecerahanPersen > 0) kecerahanPersen--;
              terapkanKecerahanOled();
              putarScrollAudio();
            } else if (setItemIdx == 1) {
              if (suaraPersen > 0) suaraPersen--;
              putarScrollAudio();
            }
          } else {
            setItemIdx = (setItemIdx - 1 + TOTAL_SET_ITEMS) % TOTAL_SET_ITEMS;
            putarScrollAudio();
          }
        }
        webUp = false;
      } else {
        holdStart1 = 0;
        lastStep1 = 0;
      }

      if (btnDownFisik || webDown) {
        if (holdStart2 == 0) holdStart2 = millis();
        unsigned long held = millis() - holdStart2;
        unsigned long interval = setEditMode ? ((held > 600) ? 35 : 180) : 200;
        if (millis() - lastStep2 >= interval || lastStep2 == 0) {
          lastStep2 = millis();
          if (setEditMode) {
            if (setItemIdx == 0) {
              if (kecerahanPersen < 100) kecerahanPersen++;
              terapkanKecerahanOled();
              putarScrollAudio();
            } else if (setItemIdx == 1) {
              if (suaraPersen < 100) suaraPersen++;
              putarScrollAudio();
            }
          } else {
            setItemIdx = (setItemIdx + 1) % TOTAL_SET_ITEMS;
            putarScrollAudio();
          }
        }
        webDown = false;
      } else {
        holdStart2 = 0;
        lastStep2 = 0;
      }

      if (btnSelectFisik || webSelect) {
        putarScrollAudio();
        webSelect = false;
        if (setItemIdx == 0 || setItemIdx == 1) {
          setEditMode = !setEditMode;
        } else if (setItemIdx == 5) {
          perbaruiInfoSdPengaturan();
        } else if (setItemIdx == 7) {
          aksiToggleWifiPengaturan();
        }
        delay(200);
      }

      tampilkanPengaturan();
    }
  } else if (appState == 0) {
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      geserMenu(1); 
      delay(100); 
      webUp = false;
    }
    if (btnDownFisik || webDown) {
      putarScrollAudio();
      geserMenu(-1); 
      delay(100); 
      webDown = false;
    }
    if (btnSelectFisik || webSelect) {
      putarScrollAudio();
      if (totalMenu > 0) {
        String cekMenu = menuNames[menuTerpilih]; 
        cekMenu.toLowerCase(); 
        if (cekMenu == "jam") { 
          animasiMasukMenuUmum("JAM");
          appState = 3; 
        } else if (cekMenu == "timer") { 
          animasiMasukMenuUmum("STOPWATCH");
          appState = 6; 
          isTimerRunning = false; 
          swElapsedTime = 0; 
        } else if (cekMenu == "alarm") { 
          animasiMasukMenuUmum("ALARM");
          appState = 8; 
          alarmTerpilih = 0; 
          alarmMenuState = 0; 
          tampilkanMenuAlarm(); 
        } else if (cekMenu == "kalkulator") { 
          animasiMasukMenuUmum("KALKULATOR");
          appState = 9; 
          calcState = 0; 
          calcNum1 = "0"; 
          calcNum2 = "0"; 
          calcOp = '+'; 
        } else if (cekMenu == "pengaturan" || cekMenu == "setting" || menuSubFiles[menuTerpilih] == "/pengaturan") {
          animasiMasukMenuUmum("PENGATURAN");
          appState = 26;
          setItemIdx = 0;
          setEditMode = false;
          setWifiActionInfo = "";
          perbaruiInfoSdPengaturan();
          tampilkanPengaturan();
        } else if (cekMenu == "crypto" || cekMenu == "check crypto" || menuSubFiles[menuTerpilih] == "/crypto") {
          wifiPromptReturnState = 1;
          if (!pastikanWifiSiapUntukFitur()) {
            appState = 15;
            wifiPromptChoice = 0;
            gambarPromptWifi("WiFi blm konek", "Konek", "Engk dulu");
          } else {
            jalankanFiturMenuTerpilih(1);
          }
        } else if (cekMenu == "saham" || cekMenu == "check saham" || menuSubFiles[menuTerpilih] == "/saham") {
          wifiPromptReturnState = 2;
          if (!pastikanWifiSiapUntukFitur()) {
            appState = 15;
            wifiPromptChoice = 0;
            gambarPromptWifi("WiFi blm konek", "Konek", "Engk dulu");
          } else {
            jalankanFiturMenuTerpilih(2);
          }
        } else if (cekMenu == "sholat" || cekMenu == "jadwal sholat" || menuSubFiles[menuTerpilih] == "/sholat") {
          wifiPromptReturnState = 3;
          if (!pastikanWifiSiapUntukFitur()) {
            appState = 15;
            wifiPromptChoice = 0;
            gambarPromptWifi("WiFi blm konek", "Konek", "Engk dulu");
          } else {
            jalankanFiturMenuTerpilih(3);
          }
        } else if (menuSubFiles[menuTerpilih] != "") {
          currentSubMenuFile = menuSubFiles[menuTerpilih];
          bacaSubMenuDariSD(currentSubMenuFile);
          if (totalSubMenu > 0) { 
            animasiMasukSubMenu();
            appState = 1; 
            subMenuTerpilih = 0; 
            gambarSubMenu(); 
          }
        }
      }
      delay(200); 
      webSelect = false;
    }
    if (webBack) { 
      putarScrollAudio();
      webBack = false; 
      if (wirelessEnabled) matikanWireless(); 
    }
  } else if (appState == 1) { 
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      geserSubMenu(1); 
      delay(100); 
      webUp = false;
    }
    if (btnDownFisik || webDown) { 
      putarScrollAudio();
      geserSubMenu(-1); 
      delay(100); 
      webDown = false;
    }
    if (btnSelectFisik || webSelect) { 
      putarScrollAudio();
      if (totalSubMenu > 0) {
        if (subMenuTypes[subMenuTerpilih] == 'T') {
          putarLirikFile(subMenuFiles[subMenuTerpilih]);
        } else if (subMenuTypes[subMenuTerpilih] == 'G') { 
          appState = 10; 
          gameOver = false; 
          gameScore = 0; 
          bestDino = bacaBestDariSD("/best_dino.txt");
          groundOffset = 0;
          dinoY = 38; 
          dinoVy = 0; 
          obsX = 128;
        } else if (subMenuTypes[subMenuTerpilih] == 'F') {
          appState = 21;
          flappyGameOver = false;
          flappyScore = 0;
          bestFlappy = bacaBestDariSD("/best_flappy.txt");
          flappyGroundOffset = 0;
          birdY = 30.0;
          birdVy = 0.0;
          pipeX = 128;
          pipeGapY = random(18, 34);
        } else if (subMenuTypes[subMenuTerpilih] == 'M') {
          appState = 22;
          marioGameOver = false;
          marioScore = 0;
          bestMario = bacaBestDariSD("/best_mario.txt");
          marioScroll = 0;
          marioX = 20.0;
          marioY = 38.0;
          marioVy = 0.0;
          enemyX = 110;
          enemyDir = -1;
          enemyAlive = true;
          qBlockHit = false;
        } else if (subMenuTypes[subMenuTerpilih] == 'C') {
          appState = 23;
          rallyGameOver = false;
          rallyScore = 0;
          bestRally = bacaBestDariSD("/best_rally.txt");
          carLane = 1;
          carObsLane = random(0, 3);
          carObsY = 12;
          roadScroll = 0;
        } else if (subMenuTypes[subMenuTerpilih] == 'B') {
          appState = 24;
          motoGameOver = false;
          motoScore = 0;
          bestMoto = bacaBestDariSD("/best_motor.txt");
          motoLane = 1;
          motoObsLane = random(0, 3);
          motoObsY = 12;
          motoRoadScroll = 0;
        } else if (subMenuTypes[subMenuTerpilih] == 'S') {
          appState = 25;
          initGameGalaga();
        } else if (subMenuTypes[subMenuTerpilih] == 'R') {
          appState = 11; 
          px = 1.5; 
          py = 1.5; 
          pa = 0.0; 
        } else {
          playAnimation(subMenuFiles[subMenuTerpilih].c_str(), subMenuTypes[subMenuTerpilih], subMenuDurations[subMenuTerpilih]);
        }
        if (appState != 10 && appState != 11 && appState != 21 && appState != 22 && appState != 23 && appState != 24 && appState != 25) { 
          gambarSubMenu(); 
          delay(200); 
        } 
      }
      webSelect = false;
    }
    if (webBack) { 
      putarScrollAudio();
      webBack = false; 
      animasiKeluarSubMenu();
      appState = 0; 
      gambarMenu(); 
      delay(200); 
    }
  } else if (appState == 3) { 
    tampilkanJam(); 
    if ((btnUpFisik && btnDownFisik) || btnUpFisik || webBack) { 
      putarScrollAudio();
      animasiKeluarMenuUmum("JAM");
      appState = 0; 
      gambarMenu(); 
      delay(300); 
      webBack = false; 
    }
  } else if (appState == 4) { 
    if (btnUpFisik || webUp) { 
      putarScrollAudio();
      wifiMenuTerpilih = 0;
      gambarMenuWifiGagal(); 
      delay(200); 
      webUp = false; 
    }
    if (btnDownFisik || webDown) { 
      putarScrollAudio();
      wifiMenuTerpilih = 1;
      gambarMenuWifiGagal(); 
      delay(200); 
      webDown = false; 
    }
    if (btnSelectFisik || webSelect) { 
      putarScrollAudio();
      if (wifiMenuTerpilih == 0) { 
        if (konekWiFi()) { 
          appState = 0; 
          gambarMenu(); 
        } else { 
          gambarMenuWifiGagal(); 
        } 
      } else { 
        WiFi.disconnect(true); 
        WiFi.mode(WIFI_OFF); 
        appState = 0; 
        gambarMenu(); 
      }
      delay(200); 
      webSelect = false;
    }
    if (webBack) { 
      putarScrollAudio();
      webBack = false; 
      WiFi.disconnect(true); 
      WiFi.mode(WIFI_OFF); 
      appState = 0; 
      gambarMenu(); 
      delay(200); 
    }
  } else if (appState == 6) { 
    tampilkanTimer();
    if (digitalRead(BTN3) == LOW || webSelect) {
      putarScrollAudio();
      if (!isTimerRunning) { 
        swStartTime = millis() - swElapsedTime; 
        isTimerRunning = true; 
      } else { 
        isTimerRunning = false; 
      }
      webSelect = false; 
      delay(250);
    }
    if (isTimerRunning) { 
      swElapsedTime = millis() - swStartTime; 
    }
    if (digitalRead(BTN2) == LOW) {
      putarScrollAudio();
      isTimerRunning = false;
      swElapsedTime = 0;
      delay(200);
    }
    if ((btnUpFisik && btnDownFisik) || webBack) {
      putarScrollAudio();
      isTimerRunning = false; 
      swElapsedTime = 0; 
      animasiKeluarMenuUmum("STOPWATCH");
      appState = 0; 
      gambarMenu(); 
      webBack = false; 
      delay(300);
    }
  } else if (appState == 7) { 
    u8g2.clearBuffer(); 
    u8g2.setFont(u8g2_font_7x14B_tr); 
    u8g2.drawStr(30, 30, "ALARM!"); 
    u8g2.drawStr(30, 48, "B1 Stop"); 
    u8g2.sendBuffer();
    delay(500); 
    u8g2.clearBuffer(); 
    u8g2.sendBuffer(); 
    delay(500); 
    if (btnUpFisik || btnDownFisik || btnSelectFisik || webSelect || webBack) {
      putarScrollAudio();
      webSelect = false; 
      webBack = false; 
      appState = 0; 
      gambarMenu(); 
      delay(300);
    }
  } else if (appState == 8) { 
    if (alarmMenuState == 0) {
      if (btnUpFisik && btnDownFisik) {
        putarScrollAudio();
        animasiKeluarMenuUmum("ALARM");
        appState = 0;
        gambarMenu();
        delay(300);
      } else {
        if (btnUpFisik || webUp) { 
          putarScrollAudio();
          if (alarmTerpilih > 0) alarmTerpilih--; 
          else alarmTerpilih = totalAlarm - 1; 
          tampilkanMenuAlarm(); 
          delay(200); 
          webUp = false; 
        }
        if (btnDownFisik || webDown) { 
          putarScrollAudio();
          if (alarmTerpilih < totalAlarm - 1) alarmTerpilih++; 
          else alarmTerpilih = 0; 
          tampilkanMenuAlarm(); 
          delay(200); 
          webDown = false; 
        }
        if (btnSelectFisik || webSelect) {
          putarScrollAudio();
          if (totalAlarm > 0) { 
            alarmMenuState = 1; 
            alarmActionChoice = 0; 
            tampilkanMenuAlarm(); 
          }
          delay(200); 
          webSelect = false;
        }
        if (webBack) { 
          putarScrollAudio();
          animasiKeluarMenuUmum("ALARM");
          appState = 0; 
          gambarMenu(); 
          delay(300); 
          webBack = false; 
        }
      }
    } else if (alarmMenuState == 1) {
      if (btnUpFisik || webUp) { 
        putarScrollAudio();
        alarmActionChoice = 0; 
        tampilkanMenuAlarm(); 
        delay(200); 
        webUp = false; 
      }
      if (btnDownFisik || webDown) { 
        putarScrollAudio();
        alarmActionChoice = 1; 
        tampilkanMenuAlarm(); 
        delay(200); 
        webDown = false; 
      }
      if (btnSelectFisik || webSelect) {
        putarScrollAudio();
        if (alarmActionChoice == 0) { 
          alarmActive[alarmTerpilih] = !alarmActive[alarmTerpilih]; 
          simpanAlarmKeSD(); 
          alarmMenuState = 0; 
          tampilkanMenuAlarm(); 
        } else { 
          alarmMenuState = 2; 
          alarmDeleteChoice = 0; 
          tampilkanMenuAlarm(); 
        }
        delay(200); 
        webSelect = false;
      }
      if (webBack) { 
        putarScrollAudio();
        webBack = false; 
        alarmMenuState = 0; 
        tampilkanMenuAlarm(); 
        delay(200); 
      }
    } else if (alarmMenuState == 2) {
      if (btnUpFisik || webUp) { 
        putarScrollAudio();
        alarmDeleteChoice = 0; 
        tampilkanMenuAlarm(); 
        delay(200); 
        webUp = false; 
      }
      if (btnDownFisik || webDown) { 
        putarScrollAudio();
        alarmDeleteChoice = 1; 
        tampilkanMenuAlarm(); 
        delay(200); 
        webDown = false; 
      }
      if (btnSelectFisik || webSelect) {
        putarScrollAudio();
        if (alarmDeleteChoice == 1) {
          for (int i = alarmTerpilih; i < totalAlarm - 1; i++) {
            alarmYear[i] = alarmYear[i+1];
            alarmMonth[i] = alarmMonth[i+1];
            alarmDay[i] = alarmDay[i+1];
            alarmHour[i] = alarmHour[i+1];
            alarmMinute[i] = alarmMinute[i+1];
            alarmActive[i] = alarmActive[i+1];
          }
          totalAlarm--;
          simpanAlarmKeSD();
          if (alarmTerpilih >= totalAlarm && totalAlarm > 0) alarmTerpilih = totalAlarm - 1;
          else if (totalAlarm == 0) alarmTerpilih = 0;
        }
        alarmMenuState = 0; 
        tampilkanMenuAlarm(); 
        delay(200); 
        webSelect = false;
      }
      if (webBack) { 
        putarScrollAudio();
        webBack = false; 
        alarmMenuState = 0; 
        tampilkanMenuAlarm(); 
        delay(200); 
      }
    }
  } else if (appState == 9) { 
    tampilkanKalkulator();
    if (webOpPlus) { putarScrollAudio(); calcOp = '+'; webOpPlus = false; }
    if (webOpMinus) { putarScrollAudio(); calcOp = '-'; webOpMinus = false; }
    if (webOpMul) { putarScrollAudio(); calcOp = '*'; webOpMul = false; }
    if (webOpDiv) { putarScrollAudio(); calcOp = '/'; webOpDiv = false; }
    if ((btnUpFisik && btnDownFisik) || webBack) {
      putarScrollAudio();
      webBack = false;
      animasiKeluarMenuUmum("KALKULATOR");
      appState = 0;
      gambarMenu();
      delay(300);
      return;
    }
    if (btnUpFisik || webUp) {
      putarScrollAudio();
      if (calcState == 0) { 
        calcNum1 = incrementLastDigit(calcNum1); 
      } else if (calcState == 1) { 
        if (calcOp == '+') calcOp = '-'; 
        else if (calcOp == '-') calcOp = '*'; 
        else if (calcOp == '*') calcOp = '/'; 
        else if (calcOp == '/') calcOp = '+'; 
      } else if (calcState == 2) { 
        calcNum2 = incrementLastDigit(calcNum2); 
      } else if (calcState == 3) { 
        calcState = 0; 
        calcNum1 = "0"; 
        calcNum2 = "0"; 
        calcOp = '+'; 
      }
      delay(200); 
      webUp = false;
    }
    if (btnDownFisik || webDown) {
      putarScrollAudio();
      if (calcState == 0) { 
        if (calcNum1 != "0" && calcNum1.length() < 5) calcNum1 += "0"; 
      } else if (calcState == 1) { 
        if (calcOp == '+') calcOp = '/'; 
        else if (calcOp == '/') calcOp = '*'; 
        else if (calcOp == '*') calcOp = '-'; 
        else if (calcOp == '-') calcOp = '+'; 
      } else if (calcState == 2) { 
        if (calcNum2 != "0" && calcNum2.length() < 5) calcNum2 += "0"; 
      }
      delay(200); 
      webDown = false;
    }
    static unsigned long btn3PressTime = 0;
    if (btnSelectFisik) {
      if (btn3PressTime == 0) btn3PressTime = millis();
      if (millis() - btn3PressTime > 1000) {
        putarScrollAudio();
        btn3PressTime = 0; 
        animasiKeluarMenuUmum("KALKULATOR");
        appState = 0; 
        gambarMenu(); 
        delay(300); 
        return;
      }
    } else {
      if (btn3PressTime > 0 && millis() - btn3PressTime < 1000) {
        putarScrollAudio();
        if (calcState == 0) { 
          calcState = 1; 
        } else if (calcState == 1) { 
          calcState = 2; 
          calcNum2 = "0"; 
        } else if (calcState == 2) { 
          calcState = 3; 
        } else if (calcState == 3) { 
          calcState = 0; 
          calcNum1 = "0"; 
          calcNum2 = "0"; 
          calcOp = '+'; 
        }
        delay(200); 
      }
      btn3PressTime = 0;
    }
    if (webSelect) {
      putarScrollAudio();
      if (calcState == 0) { 
        calcState = 1; 
      } else if (calcState == 1) { 
        calcState = 2; 
        calcNum2 = "0"; 
      } else if (calcState == 2) { 
        calcState = 3; 
      } else if (calcState == 3) { 
        calcState = 0; 
        calcNum1 = "0"; 
        calcNum2 = "0"; 
        calcOp = '+'; 
      }
      webSelect = false; 
      delay(200);
    }
  } else if (appState == 10) { 
    if (gameOver) {
      tampilkanGameDino();
      if (btnUpFisik || webSelect) { 
        putarScrollAudio();
        gameOver = false; 
        gameScore = 0; 
        groundOffset = 0;
        dinoY = 38; 
        dinoVy = 0; 
        obsX = 128; 
        webSelect = false; 
        delay(250);
      }
      if (btnDownFisik || webBack) { 
        putarScrollAudio();
        appState = 1; 
        gambarSubMenu(); 
        webBack = false; 
        delay(250);
      }
    } else {
      int speedStep = 3 + (gameScore / 20);
      if (speedStep > 10) speedStep = 10;

      dinoVy += 2; 
      dinoY += dinoVy;
      if (dinoY > 38) { 
        dinoY = 38; 
        dinoVy = 0; 
      }
      
      obsX -= speedStep; 
      groundOffset = (groundOffset + speedStep) % 8;
      if (obsX < -10) { 
        obsX = 128; 
        gameScore++; 
        if (gameScore > bestDino) {
          bestDino = gameScore;
          simpanBestKeSD("/best_dino.txt", bestDino);
        }
      }
      
      if (obsX < 24 && obsX > 10 && dinoY > 30) { 
        gameOver = true; 
      }
      
      if (btnUpFisik || webUp) {
        if (dinoY >= 38) { 
          dinoVy = -12; 
        }
        webUp = false;
      }
      
      if (webBack) {
        putarScrollAudio();
        appState = 1; 
        gambarSubMenu(); 
        webBack = false;
      }
      
      tampilkanGameDino();
      delay(45); 
    }
  } else if (appState == 21) {
    if (flappyGameOver) {
      tampilkanFlappyBird();
      if (btnUpFisik || webSelect) {
        putarScrollAudio();
        flappyGameOver = false;
        flappyScore = 0;
        flappyGroundOffset = 0;
        birdY = 30.0;
        birdVy = 0.0;
        pipeX = 128;
        pipeGapY = random(18, 34);
        webSelect = false;
        delay(250);
      }
      if (btnDownFisik || webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
        delay(250);
      }
    } else {
      if (btnUpFisik || webUp) {
        birdVy = -2.8f;
        webUp = false;
      }

      birdVy += 0.45f;
      if (birdVy > 3.2f) birdVy = 3.2f;
      if (birdVy < -3.2f) birdVy = -3.2f;
      birdY += birdVy;

      int pSpeed = 3 + (flappyScore / 10);
      if (pSpeed > 6) pSpeed = 6;
      pipeX -= pSpeed;
      flappyGroundOffset = (flappyGroundOffset + pSpeed) % 4;

      if (pipeX < -10) {
        pipeX = 128;
        pipeGapY = random(18, 34);
        flappyScore++;
        if (flappyScore > bestFlappy) {
          bestFlappy = flappyScore;
          simpanBestKeSD("/best_flappy.txt", bestFlappy);
        }
      }

      if (birdY < 11) {
        birdY = 11;
        flappyGameOver = true;
      }
      if (birdY + 5 > 55) {
        birdY = 50;
        flappyGameOver = true;
      }

      if (pipeX < 31 && pipeX + 10 > 24) {
        if (birdY < pipeGapY || birdY + 5 > pipeGapY + pipeGapH) {
          flappyGameOver = true;
        }
      }

      if (webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
      }

      tampilkanFlappyBird();
      delay(40);
    }
  } else if (appState == 22) {
    if (marioGameOver) {
      tampilkanGameMario();
      if (btnUpFisik || webSelect) {
        putarScrollAudio();
        marioGameOver = false;
        marioScore = 0;
        marioScroll = 0;
        marioX = 20.0;
        marioY = 38.0;
        marioVy = 0.0;
        enemyX = 110;
        enemyDir = -1;
        enemyAlive = true;
        qBlockHit = false;
        webSelect = false;
        delay(250);
      }
      if (btnDownFisik || webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
        delay(250);
      }
    } else {
      if (btnUpFisik || webUp) {
        marioX -= 2.4f;
        if (marioX < 2.0f) marioX = 2.0f;
        webUp = false;
      }
      if (btnSelectFisik || webSelect) {
        marioX += 2.4f;
        if (marioX > 118.0f) {
          marioX = 118.0f;
          marioScroll = (marioScroll + 16) & 127;
          enemyAlive = true;
          enemyX = 110;
          qBlockHit = false;
          marioScore++;
          if (marioScore > bestMario) bestMario = marioScore;
        }
        webSelect = false;
      }
      if (btnDownFisik || webDown) {
        int pipePx = 94 - (marioScroll & 127);
        if (pipePx < -12) pipePx += 128;
        bool onPipe = ((int)marioX + 6 >= pipePx && (int)marioX <= pipePx + 10 && marioY >= 31.0f && marioY <= 44.0f);
        if (onPipe) {
          marioScore += 2;
          if (marioScore > bestMario) bestMario = marioScore;
          marioScroll = (marioScroll + 24) & 127;
          marioX = 20.0f;
          marioY = 36.0f;
          marioVy = -4.5f;
          enemyAlive = true;
          enemyX = 110;
          qBlockHit = false;
        } else if (marioY >= 42.0f) {
          marioVy = -6.4f;
        }
        webDown = false;
      }

      marioVy += 0.55f;
      if (marioVy > 4.5f) marioVy = 4.5f;
      marioY += marioVy;

      int qx = 56 - (marioScroll & 127);
      if (qx < -10) qx += 128;
      if (!qBlockHit && (int)marioX + 6 >= qx && (int)marioX <= qx + 8 && marioY <= 37.0f && marioY >= 24.0f) {
        qBlockHit = true;
        marioVy = -5.2f;
        marioScroll = (marioScroll + 12) & 127;
        marioScore++;
        if (marioScore > bestMario) bestMario = marioScore;
      }

      int wxFoot = ((int)marioX + 3 + marioScroll) & 63;
      bool overGap = (wxFoot >= 50);

      if (!overGap && marioY > 42.0f) {
        marioY = 42.0f;
        marioVy = 0.0f;
      } else if (marioY > 54.0f) {
        marioGameOver = true;
      }

      if (enemyAlive) {
        enemyX += enemyDir * 2;
        if (enemyX < 40) enemyDir = 1;
        if (enemyX > 115) enemyDir = -1;

        bool hitX = (abs((int)marioX - enemyX) < 6);
        if (hitX && marioY >= 36.0f && marioY <= 44.0f) {
          if (marioVy > 0.0f && marioY < 41.0f) {
            enemyAlive = false;
            marioVy = -4.8f;
            marioScore++;
            if (marioScore > bestMario) bestMario = marioScore;
          } else {
            marioGameOver = true;
          }
        }
      }

      if (marioGameOver) {
        if (marioScore > bestMario) bestMario = marioScore;
        simpanBestKeSD("/best_mario.txt", bestMario);
      }

      if (webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
      }

      tampilkanGameMario();
      delay(40);
    }
  } else if (appState == 23) {
    if (rallyGameOver) {
      tampilkanGameBalapMobil();
      if (btnUpFisik || webSelect) {
        putarScrollAudio();
        rallyGameOver = false;
        rallyScore = 0;
        carLane = 1;
        carObsLane = random(0, 3);
        carObsY = 12;
        roadScroll = 0;
        webSelect = false;
        delay(250);
      }
      if (btnDownFisik || webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
        delay(250);
      }
    } else {
      if (btnDownFisik || webDown) {
        if (carLane > 0) carLane--;
        webDown = false;
        delay(120);
      }
      if (btnSelectFisik || webSelect) {
        if (carLane < 2) carLane++;
        webSelect = false;
        delay(120);
      }

      int cSpeed = 4 + (rallyScore / 15);
      if (cSpeed > 9) cSpeed = 9;
      carObsY += cSpeed;
      roadScroll = (roadScroll + cSpeed) & 7;

      if (carObsY > 64) {
        carObsY = 12;
        carObsLane = random(0, 3);
        rallyScore++;
        if (rallyScore > bestRally) bestRally = rallyScore;
      }

      if (carObsLane == carLane && carObsY + 10 >= 50 && carObsY <= 60) {
        rallyGameOver = true;
        if (rallyScore > bestRally) bestRally = rallyScore;
        simpanBestKeSD("/best_rally.txt", bestRally);
      }

      if (webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
      }

      tampilkanGameBalapMobil();
      delay(35);
    }
  } else if (appState == 24) {
    if (motoGameOver) {
      tampilkanGameBalapMotor();
      if (btnUpFisik || webSelect) {
        putarScrollAudio();
        motoGameOver = false;
        motoScore = 0;
        motoLane = 1;
        motoObsLane = random(0, 3);
        motoObsY = 12;
        motoRoadScroll = 0;
        webSelect = false;
        delay(250);
      }
      if (btnDownFisik || webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
        delay(250);
      }
    } else {
      if (btnDownFisik || webDown) {
        if (motoLane > 0) motoLane--;
        webDown = false;
        delay(120);
      }
      if (btnSelectFisik || webSelect) {
        if (motoLane < 2) motoLane++;
        webSelect = false;
        delay(120);
      }

      int mSpeed = 5 + (motoScore / 15);
      if (mSpeed > 10) mSpeed = 10;
      motoObsY += mSpeed;
      motoRoadScroll = (motoRoadScroll + mSpeed) & 7;

      if (motoObsY > 64) {
        motoObsY = 12;
        motoObsLane = random(0, 3);
        motoScore++;
        if (motoScore > bestMoto) bestMoto = motoScore;
      }

      if (motoObsLane == motoLane && motoObsY + 8 >= 50 && motoObsY <= 58) {
        motoGameOver = true;
        if (motoScore > bestMoto) bestMoto = motoScore;
        simpanBestKeSD("/best_motor.txt", bestMoto);
      }

      if (webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
      }

      tampilkanGameBalapMotor();
      delay(32);
    }
  } else if (appState == 25) {
    if (galagaWinner || galagaGameOver) {
      tampilkanGameGalaga();
      if (btnUpFisik || webSelect) {
        putarScrollAudio();
        initGameGalaga();
        webSelect = false;
        delay(220);
      }
      if (btnDownFisik || webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
        delay(220);
      }
    } else {
      unsigned long nowMs = millis();

      if (!galagaBossActive) {
        int waveBaru = hitungWaveGalaga(galagaScore);
        if (waveBaru > galagaWave) {
          galagaWave = waveBaru;
          int hpBaru = hpNpcUntukWave(galagaWave);
          for (int r = 0; r < GALAGA_ROWS; r++) {
            for (int c = 0; c < GALAGA_COLS; c++) {
              if (galagaEnemyAlive[r][c] && galagaEnemyHp[r][c] < hpBaru) {
                galagaEnemyHp[r][c] = hpBaru;
              }
            }
          }
        }
      }

      if (btnUpFisik || webUp) {
        galagaPlayerX -= 3;
        if (galagaPlayerX < 2) galagaPlayerX = 2;
        webUp = false;
      }
      if (btnDownFisik || webDown) {
        galagaPlayerX += 3;
        if (galagaPlayerX > 118) galagaPlayerX = 118;
        webDown = false;
      }

      if (btnSelectFisik || webSelect) {
        if (nowMs - galagaLastShotMs >= 130) {
          for (int i = 0; i < MAX_PLAYER_BULLETS; i++) {
            if (!pBullets[i].active) {
              pBullets[i].active = true;
              pBullets[i].x = galagaPlayerX + 4;
              pBullets[i].y = galagaPlayerY - 2;
              galagaLastShotMs = nowMs;
              break;
            }
          }
        }
        webSelect = false;
      }

      for (int i = 0; i < MAX_PLAYER_BULLETS; i++) {
        if (!pBullets[i].active) continue;
        pBullets[i].y -= 5;
        if (pBullets[i].y < 11) {
          pBullets[i].active = false;
          continue;
        }

        if (galagaBossActive && pBullets[i].active) {
          if (pBullets[i].x >= galagaBossX && pBullets[i].x <= galagaBossX + 19 &&
              pBullets[i].y >= galagaBossY && pBullets[i].y <= galagaBossY + 9) {
            pBullets[i].active = false;
            galagaBossHp--;
            galagaScore += 5;
            if (galagaScore > bestGalaga) {
              bestGalaga = galagaScore;
              simpanBestKeSD("/best_galaga.txt", bestGalaga);
            }
            if (galagaBossHp <= 0) {
              galagaBossHp = 0;
              galagaBossActive = false;
              galagaWinner = true;
              if (galagaScore > bestGalaga) {
                bestGalaga = galagaScore;
                simpanBestKeSD("/best_galaga.txt", bestGalaga);
              }
            }
            continue;
          }
        }

        for (int r = 0; r < GALAGA_ROWS && pBullets[i].active; r++) {
          for (int c = 0; c < GALAGA_COLS; c++) {
            if (!galagaEnemyAlive[r][c]) continue;
            int ex = galagaEnemyX[r][c];
            int ey = galagaEnemyY[r][c];
            if (pBullets[i].x >= ex && pBullets[i].x <= ex + 7 &&
                pBullets[i].y >= ey && pBullets[i].y <= ey + 4) {
              pBullets[i].active = false;
              galagaEnemyHp[r][c]--;
              if (galagaEnemyHp[r][c] <= 0) {
                galagaEnemyAlive[r][c] = false;
                galagaScore += 10;
                if (galagaScore > bestGalaga) {
                  bestGalaga = galagaScore;
                  simpanBestKeSD("/best_galaga.txt", bestGalaga);
                }
                if (!galagaBossActive) {
                  unsigned long respawnDelay = 2200UL - (unsigned long)(galagaWave * 260UL);
                  if (respawnDelay < 700UL) respawnDelay = 700UL;
                  galagaEnemyRespawnAt[r][c] = nowMs + respawnDelay;
                }
              }
              break;
            }
          }
        }
      }

      if (!galagaWinner) {
        if (!galagaBossActive) {
          for (int r = 0; r < GALAGA_ROWS; r++) {
            for (int c = 0; c < GALAGA_COLS; c++) {
              if (!galagaEnemyAlive[r][c] && galagaEnemyRespawnAt[r][c] > 0 && nowMs >= galagaEnemyRespawnAt[r][c]) {
                galagaWave = hitungWaveGalaga(galagaScore);
                galagaEnemyAlive[r][c] = true;
                galagaEnemyHp[r][c] = hpNpcUntukWave(galagaWave);
                galagaEnemyRespawnAt[r][c] = 0;
              }
            }
          }
          if (galagaWave >= 5 && galagaScore >= 500) {
            resetGalagaWave(true);
          }
        } else {
          for (int c = 0; c < GALAGA_COLS; c++) {
            if (!galagaEnemyAlive[0][c] && galagaEnemyRespawnAt[0][c] > 0 && nowMs >= galagaEnemyRespawnAt[0][c]) {
              galagaEnemyAlive[0][c] = true;
              galagaEnemyHp[0][c] = 3;
              galagaEnemyRespawnAt[0][c] = 0;
            }
          }
        }
      }

      galagaMoveTick++;
      int moveInterval = 6 - (galagaScore / 120);
      if (moveInterval < 2) moveInterval = 2;

      if (!galagaWinner && galagaMoveTick >= moveInterval) {
        galagaMoveTick = 0;
        bool hitEdge = false;

        if (galagaBossActive) {
          int nextBossX = galagaBossX + galagaBossDir * 2;
          if (nextBossX <= 2 || nextBossX >= 106) hitEdge = true;
          if (hitEdge) {
            galagaBossDir = -galagaBossDir;
            if (galagaBossY + 10 < galagaPlayerY - 8) galagaBossY += 2;
          } else {
            galagaBossX = nextBossX;
          }
        }

        for (int r = 0; r < GALAGA_ROWS; r++) {
          for (int c = 0; c < GALAGA_COLS; c++) {
            if (!galagaEnemyAlive[r][c]) continue;
            int nextX = galagaEnemyX[r][c] + galagaEnemyDir * 2;
            if (nextX <= 2 || nextX >= 118) hitEdge = true;
          }
        }

        if (hitEdge && !galagaBossActive) {
          galagaEnemyDir = -galagaEnemyDir;
          for (int r = 0; r < GALAGA_ROWS; r++) {
            for (int c = 0; c < GALAGA_COLS; c++) {
              if (!galagaEnemyAlive[r][c]) continue;
              galagaEnemyY[r][c] += 2;
              if (galagaEnemyY[r][c] + 5 >= galagaPlayerY) {
                galagaGameOver = true;
              }
            }
          }
        } else {
          if (!galagaBossActive && hitEdge) galagaEnemyDir = -galagaEnemyDir;
          for (int r = 0; r < GALAGA_ROWS; r++) {
            for (int c = 0; c < GALAGA_COLS; c++) {
              if (!galagaEnemyAlive[r][c]) continue;
              galagaEnemyX[r][c] += galagaEnemyDir * 2;
            }
          }
        }
      }

      unsigned long enemyShotCooldown = galagaBossActive ? 550UL : 850UL;
      if (!galagaWinner && !galagaGameOver && nowMs - galagaLastEnemyShotMs >= enemyShotCooldown) {
        if (galagaBossActive && random(0, 2) == 0) {
          for (int i = 0; i < MAX_ENEMY_BULLETS; i++) {
            if (!eBullets[i].active) {
              eBullets[i].active = true;
              eBullets[i].x = galagaBossX + 10;
              eBullets[i].y = galagaBossY + 10;
              galagaLastEnemyShotMs = nowMs;
              break;
            }
          }
        } else {
          int shooterR = -1, shooterC = -1;
          for (int attempt = 0; attempt < 12; attempt++) {
            int rr = random(0, GALAGA_ROWS);
            int cc = random(0, GALAGA_COLS);
            if (galagaEnemyAlive[rr][cc]) {
              shooterR = rr;
              shooterC = cc;
              break;
            }
          }
          if (shooterR >= 0) {
            for (int i = 0; i < MAX_ENEMY_BULLETS; i++) {
              if (!eBullets[i].active) {
                eBullets[i].active = true;
                eBullets[i].x = galagaEnemyX[shooterR][shooterC] + 4;
                eBullets[i].y = galagaEnemyY[shooterR][shooterC] + 5;
                galagaLastEnemyShotMs = nowMs;
                break;
              }
            }
          }
        }
      }

      for (int i = 0; i < MAX_ENEMY_BULLETS; i++) {
        if (!eBullets[i].active) continue;
        eBullets[i].y += 3;
        if (eBullets[i].y >= 63) {
          eBullets[i].active = false;
          continue;
        }
        if (eBullets[i].x >= galagaPlayerX && eBullets[i].x <= galagaPlayerX + 7 &&
            eBullets[i].y + 2 >= galagaPlayerY && eBullets[i].y <= galagaPlayerY + 6) {
          eBullets[i].active = false;
          galagaGameOver = true;
        }
      }

      if (galagaGameOver) {
        if (galagaScore > bestGalaga) {
          bestGalaga = galagaScore;
          simpanBestKeSD("/best_galaga.txt", bestGalaga);
        }
      }

      if (webBack) {
        putarScrollAudio();
        appState = 1;
        gambarSubMenu();
        webBack = false;
      }

      tampilkanGameGalaga();
      delay(25);
    }
  } else if (appState == 11) {
    tampilkanRaycaster();
    
    if (px >= 38.0 && px < 39.0 && py >= 38.0 && py < 39.0) {
      appState = 13; 
    } else if (digitalRead(BTN1) == LOW && digitalRead(BTN2) == LOW && digitalRead(BTN3) == LOW) {
      putarScrollAudio();
      appState = 1;
      gambarSubMenu();
      delay(500);
      while(digitalRead(BTN1) == LOW || digitalRead(BTN2) == LOW || digitalRead(BTN3) == LOW) { 
        delay(10); 
      }
    } else if (digitalRead(BTN1) == LOW && digitalRead(BTN2) == LOW) {
      float nx = px - cos(pa) * 0.15;
      float ny = py - sin(pa) * 0.15;
      if (nx >= 0 && nx < MAP_W && ny >= 0 && ny < MAP_H) {
        if (mazeMap[(int)ny][(int)nx] == 0) {
          px = nx; 
          py = ny;
        }
      }
    } else {
      if (btnUpFisik || webUp) {
        float nx = px + cos(pa) * 0.15;
        float ny = py + sin(pa) * 0.15;
        if (nx >= 0 && nx < MAP_W && ny >= 0 && ny < MAP_H) {
          if (mazeMap[(int)ny][(int)nx] == 0) {
            px = nx; 
            py = ny;
          }
        }
      }
      if (btnDownFisik || webDown) { 
        pa -= 0.1; 
      } 
      if (btnSelectFisik || webSelect) { 
        pa += 0.1; 
      } 
      if (webBack) { 
        putarScrollAudio();
        appState = 1; 
        gambarSubMenu(); 
        webBack = false; 
        delay(300); 
      }
    }
  } else if (appState == 13) {
    u8g2.clearBuffer();
    u8g2.setFont(u8g2_font_ncenB14_tr);
    u8g2.drawStr(20, 35, "FINISH!");
    u8g2.setFont(u8g2_font_5x7_tr);
    u8g2.drawStr(20, 50, "B1/B3: Kembali");
    u8g2.sendBuffer();
    
    if (btnUpFisik || btnSelectFisik || webBack || webSelect) {
      putarScrollAudio();
      appState = 1; 
      gambarSubMenu();
      delay(300);
    }
  }
}
