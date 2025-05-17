
# **1. Firebase**

---

- **Firebase**는 Google이 제공하는 **모바일 및 웹 애플리케이션 개발 플랫폼**.
- 서버 없이 빠르게 앱을 개발하고, 사용자 데이터를 저장·분석하며, 실시간으로 기능을 확장 가능.

## **2. Firebase의 특징**

---

| **특징** | **설명** |
| --- | --- |
| **BaaS (Backend-as-a-Service)** | 서버 구축 없이 데이터 저장, 인증, 호스팅 등 백엔드 기능 제공 |
| **실시간 데이터 처리** | 데이터 변경을 클라이언트에 실시간으로 반영 |
| **크로스 플랫폼 지원** | Android, iOS, 웹 등 다양한 플랫폼 지원 |
| **구글 생태계와의 통합** | Google Cloud, Analytics, AdMob 등과 손쉽게 연동 |

## **3. Firebase 주요 서비스**

---

| **서비스명** | **기능** |
| --- | --- |
| **Realtime Database** | JSON 기반 NoSQL 실시간 데이터베이스 |
| **Firestore** | 확장성과 쿼리 기능이 강화된 클라우드 NoSQL DB |
| **Authentication** | 사용자 인증 (이메일, 구글, 페이스북, 익명 등) |
| **Hosting** | 정적 웹 사이트 배포 |
| **Cloud Functions** | 서버리스 함수 실행 |
| **Cloud Storage** | 이미지, 동영상 등 대용량 파일 저장 |
| **Analytics** | 사용자 행동 분석 및 보고서 제공 |

## **4. Firebase 장점**

---

- 서버 개발 없이 빠른 MVP 제작 가능
- 실시간 데이터 처리에 최적화
- 보안 규칙 설정이 유연함
- 다양한 라이브러리 및 SDK 제공
- IoT, 모바일, 웹 프로젝트에 모두 적합

# **1. NTP**

---

**NTP(Network Time Protocol)**는 컴퓨터 시스템이 인터넷을 통해 정확한 시간을 동기화할 수 있도록 도와주는 통신 프로토콜, 국제 표준 시간(UTC)을 기준으로 여러 장치들이 동일한 시각을 유지하게 함.

## **2. NTP 필요 이유**

---

- **시간 동기화** | 여러 장치 간에 동일한 기준 시각 유지 필요
- **타임스탬프 기록** | 센서값을 시간 순으로 기록하거나 분석하려면 정확한 시간 정보 필요
- **로그 정렬 및 추적** | Firebase나 클라우드 DB에 저장된 데이터를 시간 순서로 정렬
- **보안 프로토콜** | 인증서 만료 시간 등 시간 기준의 보안 기술 구현에 필수

## **3. NTP 원리**

---

- ESP32와 같은 디바이스가 인터넷상의 **NTP 서버**에 현재 시간을 요청
- 서버는 응답으로 정확한 UTC **시간**을 전송
- ESP32는 이를 수신하여 내부 시간을 보정

## **4. 대표 NTP Server**

---

| **주소** | **설명** |
| --- | --- |
| **pool.ntp.org** | 전 세계적으로 가장 널리 사용되는 NTP 서버 |
| **time.google.com** | 구글이 제공하는 안정적인 NTP 서버 |
| **ntp.korea.kr** | 한국인터넷진흥원(KISA)에서 제공하는 한국 공식 시간 서버 |
| **asia.pool.ntp.org** | 아시아 지역 최적화 서버 그룹 |

# **조도 센서**

---

조도 센서는 빛의 밝기를 측정하는 센서. 아날로그 or 디지털 값으로 광량을 감지해 기기에 전달

사람이 느끼는 밝기와 유사하게 반응하며, IoT 환경 등에 사용됨

## **조도 센서 원리**

---

- 빛이 강할수록 센서 내부의 **저항값이 감소** (CDS 기준)
- 마이크로컨트롤러(예: ESP32, 아두이노)는 **아날로그** 핀을 통해 입력값을 읽음.
- 예) 0 (어두움) ~ 4095 (밝음) 범위의 값이 출력

# **1. Firebase를 통한 LED 컨트롤**

---

## 코드

---

```cpp
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <time.h>
#include <FirebaseClient.h>

#define LED_PIN 2
#define WIFI_SSID ""
#define WIFI_PASSWORD ""
#define DATABASE_URL ""
#define API_KEY ""

void process_data(AsyncResult &aResult);
void auth_debug_print(AsyncResult &aResult);

WiFiClientSecure ssl_client;
using AsyncClient = AsyncClientClass;
AsyncClient aClient(ssl_client);

UserAccount user(API_KEY);
FirebaseApp app;
RealtimeDatabase Database;
AsyncResult databaseResult;
String defaultErrorMessage;

void setup()
{
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);

    setupWifi(WIFI_SSID, WIFI_PASSWORD);
    setupTime("pool.ntp.org");
    checkDNS();
    setFirebase();

    Serial.println("waiting for ready...");
    while (!app.ready()) {}

    Serial.print("initializing ledState...");
    if (setValue<int>("/ledState", 0))
        Serial.println("succesful");
    else
        Serial.println("failed");
}
void loop()
{
    app.loop();
    if (app.ready())
    {
        int ledState = getValue<int>("/ledState");
        if (ledState)
            digitalWrite(LED_PIN, HIGH);
        else
            digitalWrite(LED_PIN, LOW);
    }
    process_data(databaseResult);
    delay(100);
}

void setupWifi(String ssid, String password)
{
    delay(10);
    Serial.println("");
    Serial.print("연결 중인 Wi-Fi: ");
    Serial.println(ssid);

    WiFi.begin(ssid, password);

    while (WiFi.status() != WL_CONNECTED)
    {
        // delay(500);
        Serial.print(".");
    }
    Serial.println("");

    Serial.println("Wi-Fi 연결됨");
    Serial.println("IP 주소: ");
    Serial.println(WiFi.localIP());
}
void setFirebase()
{
    Firebase.printf("Firebase Client v%s\n", FIREBASE_CLIENT_VERSION);
    ssl_client.setInsecure();

    Serial.println("Initializing app...");
    signup(aClient, app, getAuth(user), auth_debug_print, "🔐 authTask");
    app.getApp<RealtimeDatabase>(Database);
    Database.url(DATABASE_URL);
}
void setupTime(const char *ntpURL)
{
    configTime(0, 0, ntpURL);
    Serial.println("Synchronizing time");
    time_t now;
    while (time(nullptr) < 100000)
    {
        delay(500);
        now = time(nullptr);
        Serial.print(ctime(&now));
    }
    Serial.println("\nTime synchronized");
    Serial.print(ctime(&now));
}
/* void setupTimeManual(int timeValue)
{
  time_t fixedTime = timeValue;
  struct timeval now = { .tv_sec = fixedTime };
  settimeofday(&now, nullptr);
  Serial.println("\nTime synchronized");
} */
void checkDNS()
{
    IPAddress ip;
    if (WiFi.hostByName("firebase.googleapis.com", ip))
    {
        Serial.print("Firebase API IP: ");
        Serial.println(ip);
    }
    else
    {
        Serial.println("DNS lookup failed for firebase.googleapis.com");
    }
}

template<typename T>
bool setValue(String path, T value) {
    return Database.set<T>(aClient, path, value);
}

template<typename T>
T getValue(String path) {
    T value = Database.get<T>(aClient, path);
    if (aClient.lastError().code() != 0)
        Serial.printf("Error, msg: %s, code: %d\n",
                      aClient.lastError().message().c_str(),
                      aClient.lastError().code());
    return value;
}

void process_data(AsyncResult &aResult)
{
    // Exits when no result available when calling from the loop.
    if (!aResult.isResult())
        return;
    if (aResult.isEvent())
        Serial.printf("Event task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.eventLog().message().c_str(), aResult.eventLog().code());
    if (aResult.isDebug())
        Serial.printf("Debug task: %s, msg: %s\n", aResult.uid().c_str(), aResult.debug().c_str());
    if (aResult.isError())
        Serial.printf("Error task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.error().message().c_str(), aResult.error().code());
    if (aResult.available())
        Serial.printf("task: %s, payload: %s\n", aResult.uid().c_str(), aResult.c_str());
}
void auth_debug_print(AsyncResult &aResult)
{
    if (aResult.isEvent())
        Firebase.printf("Event task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.eventLog().message().c_str(), aResult.eventLog().code());
    if (aResult.isDebug())
        Firebase.printf("Debug task: %s, msg: %s\n", aResult.uid().c_str(), aResult.debug().c_str());
    if (aResult.isError())
        Firebase.printf("Error task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.error().message().c_str(), aResult.error().code());
}
```

## 코드 설명

---

### ✅ **기능**

- ESP32가 Firebase Realtime Database의 `/ledState` 값을 읽고
- 해당 값이 1이면 LED 켜기, 0이면 끄기

---

### 🔌 **초기 설정 (`setup()`)**

1. **Wi-Fi 연결** → `setupWifi()`
2. **NTP 시간 동기화** → `setupTime()`
3. **DNS 확인** → `checkDNS()`
4. **Firebase 설정 및 익명 로그인** → `setFirebase()`
5. **앱 준비 완료 대기 후 `/ledState` 초기화 (0)**

---

### 🔁 **반복 동작 (`loop()`)**

- Firebase 처리 루프 실행: `app.loop()`
- DB에서 `/ledState` 읽고 LED 제어
- 비동기 결과 로그 출력
- 100ms 대기

---

### 🔧 **핵심 함수**

- `setupWifi(ssid, password)` → Wi-Fi 연결
- `setupTime(ntp)` → 시간 동기화
- `setFirebase()` → Firebase 인증 및 DB 설정
- `getValue<T>(path)` / `setValue<T>(path, value)` → DB 읽기/쓰기
- `process_data(result)` → Firebase 작업 로그 출력

<aside>
❗

#define LED_PIN 2

#define WIFI_SSID ""   와이파이 아이디

#define WIFI_PASSWORD ""     와이파이 패스워드

#define DATABASE_URL ""     데이터베이스 URL

#define API_KEY ""              API 키 값

</aside>

# 1.1 실행 과정

---

### 1. firebase 접속 및 로그인

---

![1](https://github.com/user-attachments/assets/654eab49-b65a-4561-bed2-50cb276b6267)


### 2. firebase 새 프로젝트 제작

---

![2](https://github.com/user-attachments/assets/193a46aa-4c50-4d12-8953-31b6d8652988)


![3](https://github.com/user-attachments/assets/aa863c3a-d62f-4252-971b-6489eeb90e51)


![4](https://github.com/user-attachments/assets/ca572f52-b2c5-48f2-becf-ea173cc7f571)


### 3. 데이터베이스 설정

---

![5](https://github.com/user-attachments/assets/659ab9bd-ea6c-466c-b927-57b2fb4bc640)


![6](https://github.com/user-attachments/assets/ab25187e-8039-475e-94ca-54ec0fc37958)


![7](https://github.com/user-attachments/assets/6ec8b6a3-6659-4efb-b947-b066e4b338ee)


![8](https://github.com/user-attachments/assets/88b188e9-8c85-4dd3-be25-e6f8bcaa48cb)


<aside>
❗

결과 화면 위 URL 복사

</aside>

### 3. Database의 읽기, 쓰기 규칙을 설정

---

![9](https://github.com/user-attachments/assets/ed323b1a-11b9-41ab-8150-21806f075d74)


### 4. Authentication 설정

---

![10](https://github.com/user-attachments/assets/812e94bc-16fe-4258-a088-6057bff8981c)


![11](https://github.com/user-attachments/assets/177b7e07-11ee-47ec-9fd5-62d896070a7a)


![12](https://github.com/user-attachments/assets/1bc43980-4587-4aa3-ba20-b040648e4545)


### 5. 웹API키를 확인하고 복사

---

![13](https://github.com/user-attachments/assets/832e7aee-e8d3-4ae3-bf8a-4ecd2bfe1bf9)


![14](https://github.com/user-attachments/assets/f529c2de-dd8e-4022-b370-b5542c61e2e6)


### 6. 라이브러리 Firebase ESP32 Client by Mobizt 설치

---

![15](https://github.com/user-attachments/assets/440fb64e-f177-4942-a055-c55e7c402ccc)


### 7. 컴파일

---

![16](https://github.com/user-attachments/assets/90a40924-fb7e-4726-8529-c1c51a2ac131)


## 8. 결과

---



https://github.com/user-attachments/assets/07c2906f-bd0c-4fd7-8b28-6064048bab6f



# **2. 빛 감지 센서값 읽기**

---

## 준비물

---

- ESP32
- ESP32 확장 쉴드
- 조도 센서

## 회로연결

---

![17](https://github.com/user-attachments/assets/e30b9c98-4cfb-4480-a6f8-85d7bae25284)


## 코드

---

```
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

## 코드 설명

---

### ✅ **기능 요약**

- ESP32의 GPIO 34번 핀에서 아날로그 값을 읽고
- 그 값을 시리얼 모니터에 출력

---

### 🔧 **코드 구성**

```cpp
int sensorPin = 34;  // 센서 입력 핀 (ESP32의 아날로그 입력 핀 중 하나)
int value = 0;       // 센서 값을 저장할 변수
```

```cpp
void setup() {
  Serial.begin(115200);  // 시리얼 통신 시작 (속도: 115200bps)
}
```

```cpp
void loop() {
  value = analogRead(sensorPin);  // 아날로그 값 읽기 (0 ~ 4095 범위)
  Serial.println(value);          // 읽은 값 출력
  delay(500);                     // 0.5초 대기 후 반복
}
```

---

### ⚙️ **동작 설명**

| 항목 | 내용 |
| --- | --- |
| 🧠 `analogRead(pin)` | ESP32의 ADC를 이용해 0~~3.3V를 정수값(0~~4095)로 변환 |
| 📤 `Serial.println(value)` | 읽은 값을 시리얼 모니터로 출력 |
| ⏱️ `delay(500)` | 500ms 간격으로 측정 |

# 2.1 실행과정

---

### 1. 코드 업로드

---

![18](https://github.com/user-attachments/assets/77b92131-87c5-4560-ae58-5985581d9e90)


## 2. 결과

---


https://github.com/user-attachments/assets/d6d42bb3-23ce-4aaa-b3b3-4c1a6848bcdb



# **3. 빛 센서값 데이터 로깅**

---

<aside>
❗

**Firebase에 조도와 현재시간 업로드**

</aside>

## 코드

---

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST ""
#define FIREBASE_AUTH ""
#define WIFI_SSID ""
#define WIFI_PASSWORD ""

// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```

## 코드 설명

---

### 📦 사용 라이브러리

| 라이브러리 | 설명 |
| --- | --- |
| 📡 `WiFi.h` | ESP32의 Wi-Fi 기능 사용 |
| ☁️ `FirebaseESP32.h` | Firebase RTDB와 연동 |
| 🧩 `TokenHelper.h` / `RTDBHelper.h` | Firebase 인증 & 디버그 도우미 |

---

### 🔧 주요 설정

```cpp
#define FIREBASE_HOST "https://esp32-led-xxx.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyA..."     // 🔑 Firebase API 키
#define WIFI_SSID "📶 WiFi 이름"
#define WIFI_PASSWORD "🔒 비밀번호"
```

---

### 📌 변수 설명

| 변수 | 의미 |
| --- | --- |
| `sensorPin = 34` | 🌞 조도 센서 핀 |
| `databasePath = "/room1"` | 🔗 Firebase 경로 |
| `timerDelay = 60000` | ⏱️ 1분마다 데이터 전송 |
| `fbdo` | ☁️ Firebase 연결 객체 |
| `auth`, `config` | 🔐 인증 및 설정 정보 |

---

### ⚙️ `setup()` 단계별 동작

1. 🖨️ 시리얼 시작: `Serial.begin(115200)`
2. 📡 Wi-Fi 연결: `setup_wifi()`
3. ⏰ 시간 동기화: `configTime(0, 0, ntpServer)`
4. ☁️ Firebase 설정:
    - API 키 등록
    - DB URL 등록
    - 재연결 설정
5. 👤 익명 로그인 (`Firebase.signUp`)
6. ✅ 로그인 성공 시 Firebase 시작: `Firebase.begin()`

---

### 🔄 `loop()` 작동 순서

⏳ 매 1분마다 반복:

1. 🕒 현재 시간(Epoch) 가져오기
    
    → `timestamp = getTime()`
    
2. 🌞 조도 값 읽기
    
    → `analogRead(sensorPin)`
    
3. 🧱 JSON 데이터 구성:
    
    ```json

    {
      "lightsensor": 3123,
      "timestamp": 1715930000
    }
    
    ```
    
4. ☁️ Firebase에 업로드:
    
    → `/room1/<epoch_timestamp>` 경로에 저장
    

---

### ✅ 요약

- 📡 ESP32가 Wi-Fi에 연결
- ⏱️ 1분마다 조도 센서 값을 읽어
- ☁️ Firebase 실시간 데이터베이스에 업로드
- 🔒 인증은 익명 로그인 방식으로 처리

# 3.1 실행과정

---

## 코드 업로드 및 결과 확인

---

![19](https://github.com/user-attachments/assets/4ffb1e7d-4fe6-4ec0-a9d9-72da84242a0c)


# 4. **HTML을 통해 시간별 조도 그래프**

---

<aside>
❗

**ESP32** 보드가 **조도 센서(아날로그 입력)** 값을 측정하고, 측정된 값을 **Firebase Realtime Database**에 **1분마다 업로드**

</aside>

## 코드

---

```html
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST ""
#define FIREBASE_AUTH ""
#define WIFI_SSID ""
#define WIFI_PASSWORD ""

// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}

```

## 코드 설명

---

### 📶 **Wi-Fi 연결**

- `setup_wifi()` 함수에서 지정된 SSID와 비밀번호로 Wi-Fi에 연결.
- 연결이 완료되면 IP 주소를 시리얼 모니터에 출력.

---

### ☁️ **Firebase 설정**

- Firebase RTDB의 URL과 API 키를 사용해 인증 및 설정을 초기화.
- 익명 사용자로 Firebase에 로그인한 뒤, 토큰을 자동으로 갱신.

---

### ⏱️ **시간 동기화 (NTP)**

- `pool.ntp.org`를 통해 현재 시간을 동기화하고, epoch 시간(1970년 1월 1일 이후 경과한 초 단위 시간)을 가져옴.

---

### 🌞 **조도 센서 읽기 및 업로드**

- 조도 센서는 `GPIO34` 핀에 연결되어 있으며 `analogRead(sensorPin)`을 통해 값을 읽음.
- 1분마다 (`timerDelay = 60000`) 다음을 수행:
    1. 현재 시간을 기준으로 Firebase 경로를 생성 (예: `/room1/1715934012`)
    2. JSON 형식으로 센서값과 타임스탬프를 구성
    3. Firebase에 데이터 업로드 시도 (`Firebase.setJSON()`)

# 실습 과정

---

## 1. 새 프로젝트 생성

---

![20](https://github.com/user-attachments/assets/44956eeb-e0ef-4d6b-9a0e-4406950aaf1b)


## 2. 웹 앱 아이콘을 선택하여 앱 설정으로 진입

---


![21](https://github.com/user-attachments/assets/6d641619-f214-4142-9302-355243cf63ef)


## 3. 앱 등록

---

![22](https://github.com/user-attachments/assets/f0f2ea1a-0737-4e73-9344-f6e9acadb932)


![23](https://github.com/user-attachments/assets/4abd7fdb-d9f6-4cf5-bb9f-74b20a1c179f)


<aside>
❗

위  script는 copy한 뒤 나중에 html 파일 작성시 사용

</aside>

## 4. html 코드 작성

---

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
    // 여기에 복사한 script 추가

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```

<aside>
❗

    <script>
    // 웹 앱의 Firebase 구성
    // 여기에 복사한 script 추가
    </script>

</aside>

<aside>
❗

**index.html 로 저장**

</aside>

## 5. 실행 결과

---

![24](https://github.com/user-attachments/assets/e73abf99-b012-4e5a-8061-dda63bdbee3b)


# 5. **Firebase 웹 앱 호스팅**

---

# 실행과정

---

## 1. CLI 설치 및 실행

---

![25](https://github.com/user-attachments/assets/24b9db58-5cb9-4ad9-bdd7-9e6527c32802)


## 2. 명령어를 실행하여 Working Directory를 설정

---

![26](https://github.com/user-attachments/assets/8674ad8b-dbf2-4f05-ac6f-11c5e2e24f9c)


① cd: 현재 폴더 확인하거나 지정한 폴더로 이동

② d: d:\ 드라이브로 이동

③ mkdir project: 현재 폴더에 project폴더 만들기

④ cd project: project폴더로 이동

⑤ cd: 현재 폴더 확인 “d:\project”

## 3. firebase projects:list 명령어를 사용하여 Firebase 프로젝트 리스트를 확인

---

![27](https://github.com/user-attachments/assets/f304f135-4360-4eb9-8d3f-75dcbb9487c5)


## 4. firebase init 명령어, 프로젝트 및 hosting 설정

---

![28](https://github.com/user-attachments/assets/c90b874e-87e6-45da-b76f-736d0a74e610)


<aside>
❗

Hosting 선택

</aside>

## 5. firebase 프로젝트 초기화

---

![29](https://github.com/user-attachments/assets/bce22e6c-d24f-46dd-81e4-1e2616d9f90f)


① “Use an existing project”를 선택

② 화살표 키로 “ESP32-LIGHT-SENSOR”를 선택 후 엔터

③ 호스팅 설정은 기본값을 사용할 예정이므로 다음 질문에 모두 엔터를 쳐 종료

What do you want to use as your public directory? (public) <엔터>

Configure as a single-page app (rewrite all urls to /index.html)? (y/N) <엔터>

Set up automatic builds and deploys with GitHub? (y/N) <엔터>

## 6.  챕터 4에서 만든 index.html을 d:\project\public 폴더로 복사

---

![30](https://github.com/user-attachments/assets/f9e5623d-a70d-4918-a267-d3a5a154a9ee)


## 7. Firebase deploy 명령어 사용, 웹 앱 호스팅

---

![31](https://github.com/user-attachments/assets/6ec06e00-a25c-43f2-a44a-930a10c593cb)


<aside>
❗

명령어ㄹ르 통해 나온 Hosting URL에 접속하여 결과 확인

</aside>

## 8. 결과 확인

---

![32](https://github.com/user-attachments/assets/8e46400c-a374-452f-9626-9375410c7202)

