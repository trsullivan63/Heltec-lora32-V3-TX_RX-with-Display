#include "LoRaWan_APP.h"
#include "Arduino.h"
#include "DYPlayerArduino.h"
#include "pins_arduino.h"
#include <Wire.h>
//#include <Adafruit_SSD1306.h>
//#include <heltec_unofficial.h>
#include "HT_SSD1306Wire.h"
//#include "SSD1306Wire.h"
#include <Adafruit_NeoPixel.h>
// BlueLED = 45;
//nt RedLED = 46;
//int GreenLED = 42;
//int YellowLED = 41;
int demoMode = 0;
int counter = 1;


#define LED_PIN    48  // Onboard RGB LED pin on ESP32-S3 DevKitC-1
#define LED_COUNT 26   // Number of onboard NeoPixels

// Define free GPIO pins on the Heltec V3
#define DY_RX_PIN 2 // Connects to DY-Player TX
#define DY_TX_PIN 3 // Connects to DY-Player RX

// Declare our NeoPixel strip object:
Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);


DY::Player player(&Serial1);

// addr , freq , i2c group , resolution , rst
SSD1306Wire factory_display(0x3c, 500000, SDA_OLED, SCL_OLED, GEOMETRY_128_64, RST_OLED);  // addr , freq , i2c group , resolution , rst
#define RF_FREQUENCY 915000000                                                             // Hz

#define TX_OUTPUT_POWER 14  // dBm

#define LORA_BANDWIDTH 0         // [0: 125 kHz, \
                                 //  1: 250 kHz, \
                                 //  2: 500 kHz, \
                                 //  3: Reserved]
#define LORA_SPREADING_FACTOR 7  // [SF7..SF12]
#define LORA_CODINGRATE 1        // [1: 4/5, \
                                 //  2: 4/6, \
                                 //  3: 4/7, \
                                 //  4: 4/8]
#define LORA_PREAMBLE_LENGTH 8   // Same for Tx and Rx
#define LORA_SYMBOL_TIMEOUT 0    // Symbols
#define LORA_FIX_LENGTH_PAYLOAD_ON false
#define LORA_IQ_INVERSION_ON false



#define RX_TIMEOUT_VALUE 1000
#define BUFFER_SIZE 30  // Define the payload size here
#define __FILENAME__ (strrchr(__FILE__, '\\') ? strrchr(__FILE__, '\\') + 1 : __FILE__)//Prints File Name to Serial Monitor

#define VBAT_PIN 1          // GPIO1 reads the divided battery voltage
#define ADC_CTRL_PIN 37     // GPIO37 controls the MOSFET for the voltage divider

struct SensorData {
  float batteryVoltage;
};

SensorData rxData;
struct __attribute__((packed)) Payload {
    char deviceId[10]; // Make sure this exact size matches on both ends
    float batteryVoltage;
};
char txpacket[BUFFER_SIZE];
char rxpacket[BUFFER_SIZE];
//String rxpacket;

static RadioEvents_t RadioEvents;

int16_t txNumber;

int16_t rssi, rxSize;

bool lora_idle = true;

void VextON(void) {
  pinMode(Vext, OUTPUT);
  digitalWrite(Vext, LOW);
}
void VextOFF(void)  //Vext default OFF
{
  pinMode(Vext, OUTPUT);
  digitalWrite(Vext, HIGH);
}
void displayReset(void) {
  // Send a reset
  pinMode(RST_OLED, OUTPUT);
  digitalWrite(RST_OLED, HIGH);
  delay(1);
  digitalWrite(RST_OLED, LOW);
  delay(1);
  digitalWrite(RST_OLED, HIGH);
  delay(1);
}
void setup() {
  Serial.begin(115200);
  Serial.println(__FILENAME__);//Prints File Name to Serial Monitor
  Serial1.begin(9600, SERIAL_8N1, DY_RX_PIN, DY_TX_PIN);
  player.begin();
  delay(500);
  player.setVolume(20); // 0 to 30 

  // Enable the battery voltage divider circuit
  pinMode(ADC_CTRL_PIN, OUTPUT);
  digitalWrite(ADC_CTRL_PIN, LOW); 
  
  // Configure ADC resolution and attenuation
  analogReadResolution(12);
  analogSetAttenuation(ADC_11db);
  
  // Read raw ADC value (0 - 4095)
  int rawValue = analogRead(VBAT_PIN);
  int i = 0;
   // Convert to voltage (calibrated factor for Heltec V3's 390k/100k divider)
  float batteryVoltage = rawValue * 0.0041;  
  Serial.print("Battery Voltage: ");
  Serial.print(batteryVoltage, 2);
  Serial.println(" V"); 
  
  Mcu.begin(HELTEC_BOARD, SLOW_CLK_TPYE);
  factory_display.init();
  factory_display.clear();
  factory_display.display();

  while (!Serial) {
    delay(100);
  }
  Serial.println();
  Serial.println();
  // This turns on and resets the OLED on the Heltec boards
  VextON();
  displayReset();

  // Initialising the UI will init the display too.
  factory_display.init();
  factory_display.flipScreenVertically();
  factory_display.setFont(ArialMT_Plain_10);







  //edit
  //(BlueLED, OUTPUT);
  //digitalWrite(BlueLED, HIGH);
  //pinMode(RedLED, OUTPUT);
  //(RedLED, HIGH);
  //(GreenLED, OUTPUT);
  //digitalWrite(GreenLED, HIGH);
  //(YellowLED, OUTPUT);
  //digitalWrite(YellowLED, HIGH);
  txNumber = 0;
  rssi = 0;

  RadioEvents.RxDone = OnRxDone;
  Radio.Init(&RadioEvents);
  Radio.SetChannel(RF_FREQUENCY);
  Radio.SetRxConfig(MODEM_LORA, LORA_BANDWIDTH, LORA_SPREADING_FACTOR,
                    LORA_CODINGRATE, 0, LORA_PREAMBLE_LENGTH,
                    LORA_SYMBOL_TIMEOUT, LORA_FIX_LENGTH_PAYLOAD_ON,
                    0, true, 0, 0, LORA_IQ_INVERSION_ON, true);
  
  // for batt voltage display
  factory_display.clear();
  factory_display.display();
  factory_display.setFont(ArialMT_Plain_16);
  factory_display.setTextAlignment(TEXT_ALIGN_CENTER);
  factory_display.drawString(64, 0, "Battery Status");
  factory_display.setFont(ArialMT_Plain_24);  
  factory_display.setTextAlignment(TEXT_ALIGN_CENTER);
  //factory_display.drawString(0, 10, "  Blue LED");
  factory_display.drawString(48, 24, String(batteryVoltage));
  factory_display.setTextAlignment(TEXT_ALIGN_CENTER);
  factory_display.drawString(90, 24, "V");
  factory_display.display();
  delay(5000);
  factory_display.clear();
  factory_display.display();

}


void loop() {
  if (lora_idle) {
    lora_idle = false;
    Serial.println("into RX mode");
    Radio.Rx(0);
  }
  Radio.IrqProcess();
}


void OnRxDone(uint8_t *payload, uint16_t size, int16_t rssi, int8_t snr) {
  rssi = rssi;
  rxSize = size;
  memcpy(rxpacket, payload, size);
  rxpacket[size] = '\0';
  Radio.Sleep();
  Serial.printf("\r\nreceived packet \"%s\" with rssi %d , length %d\r\n", rxpacket, rssi, rxSize);
  lora_idle = true;
  //edit
  struct __attribute__((packed)) Payload {
    char deviceId[10]; // Make sure this exact size matches on both ends
    float batteryVoltage;
    };

  if (String(rxpacket) == "Blue") {
   //(rxpacket[0] == 'B')// to trigger receiver with just the first letter
   Payload rxData;
    memcpy(&rxData, rxpacket, sizeof(Payload)); // Copy raw bytes into the struct
  
  // Ensure the string is safely null-terminated
    rxData.deviceId[sizeof(rxData.deviceId) - 1] = '\0';
  
   //(rxpacket[0] == 'B')// to trigger receiver with just the first letter
    rxData.deviceId[sizeof(rxData.deviceId) - 1] = '\0';
    Serial.print("Device ID: ");
    Serial.println(rxData.deviceId);
    Serial.print("Sender Voltage: ");
    Serial.println(rxData.batteryVoltage, 2);
    Serial.println(size);
    Serial.print(rxpacket);
    Serial.print("RSSI: ");
    Serial.println(rssi);
    
    rxpacket[sizeof(rxpacket) - 1] = '\0'; 
    Serial.print("Sent data: ");
    
    player.playSpecified(1);

  
  int i = 0;
    factory_display.clear();
    factory_display.display();
    factory_display.setFont(ArialMT_Plain_24);
    factory_display.setTextAlignment(TEXT_ALIGN_LEFT);
    factory_display.drawString(0, 10, "  Blue LED");
    factory_display.drawString(32, 38, String(rxData.batteryVoltage, 2));
    factory_display.drawString(72, 38, "  V");
   
    factory_display.display();
    //Serial.println(String(rxData.batteryVoltage, 2)); 
    colorWipe(strip.Color(0, 0, 255), 0);
    delay(300);
    colorWipe(strip.Color(0, 0, 0), 0);    
    delay(300);
    colorWipe(strip.Color(0, 0, 255), 0);
    delay(300);// Blue
    //colorWipe(strip.Color(0, 0, 0), 10);
    colorWipe(strip.Color(0, 0, 0), 0);    
    delay(300);
    colorWipe(strip.Color(0, 0, 255), 0);
    delay(300);
    colorWipe(strip.Color(0, 0, 0), 0);
    delay(300);
    colorWipe(strip.Color(0, 0, 255), 0);
    delay(300);// Blue
    //colorWipe(strip.Color(0, 0, 0), 10);
    colorWipe(strip.Color(0, 0, 0), 0);   
    delay(300);
    colorWipe(strip.Color(0, 0, 255), 0);
    delay(300);
    colorWipe(strip.Color(0, 0, 0), 0);   
    delay(300);
    colorWipe(strip.Color(0, 0, 255), 0);
    delay(300);
    colorWipe(strip.Color(0, 0, 0), 0);
    
    delay(3000);

    factory_display.clear();
    
    factory_display.display();
    Serial.print(rxpacket);
    factory_display.display();
    
    
    //delay(5000);
   
    //digitalWrite(BlueLED, LOW);
    
    delay(2000);
    
    //digitalWrite(BlueLED, HIGH);
    //delay(200);
    //digitalWrite(BlueLED, LOW);
    //delay(2000);
    factory_display.clear();
    //digitalWrite(BlueLED, LOW);//test
    Serial.println(String(rxpacket));
    Serial.print(rxpacket);


    delay(2000);
    
  }
  if (String(rxpacket) == "Red") {
   //(rxpacket[0] == 'B')// to trigger receiver with just the first letter
   Payload rxData;
    memcpy(&rxData, rxpacket, sizeof(Payload)); // Copy raw bytes into the struct
  
  // Ensure the string is safely null-terminated
    rxData.deviceId[sizeof(rxData.deviceId) - 1] = '\0';
  
   //(rxpacket[0] == 'B')// to trigger receiver with just the first letter
    rxData.deviceId[sizeof(rxData.deviceId) - 1] = '\0';
    Serial.print("Device ID: ");
    Serial.println(rxData.deviceId);
    Serial.print("Sender Voltage: ");
    Serial.println(rxData.batteryVoltage, 2);
    Serial.println(size);
    Serial.print(rxpacket);
    Serial.print("RSSI: ");
    Serial.println(rssi);
    
    rxpacket[sizeof(rxpacket) - 1] = '\0'; 
    Serial.print("Sent data: ");


  
  int i = 0;
    factory_display.clear();
    factory_display.display();
    factory_display.setFont(ArialMT_Plain_24);
    factory_display.setTextAlignment(TEXT_ALIGN_LEFT);
    factory_display.drawString(0, 10, "  Red LED");
    factory_display.drawString(32, 38, String(rxData.batteryVoltage, 2));
    factory_display.drawString(72, 38, "  V");
   
    factory_display.display();
    //Serial.println(String(rxData.batteryVoltage, 2)); 
    colorWipe(strip.Color(255, 0, 0), 10);
    delay(5);// Green
    colorWipe(strip.Color(0, 255, 0), 10);
    delay(5);// Blue
    //colorWipe(strip.Color(0, 0, 0), 10);
    colorWipe(strip.Color(0, 0, 255), 10);
    delay(5);// Green
    colorWipe(strip.Color(255, 0, 0), 10);
    delay(5);// Blue
    //colorWipe(strip.Color(0, 0, 0), 10);
    colorWipe(strip.Color(0, 255, 0), 10);
    delay(5);// Green
    colorWipe(strip.Color(0, 0, 255), 10);
    delay(5);// Blue
    colorWipe(strip.Color(0, 0, 0), 10);
    
    delay(100);

    factory_display.clear();
    
    factory_display.display();
    Serial.print(rxpacket);
    factory_display.display();
    
    player.playSpecified(1);
    //delay(5000);
   
    //digitalWrite(BlueLED, LOW);
    
    delay(2000);
    
    //digitalWrite(BlueLED, HIGH);
    //delay(200);
    //digitalWrite(BlueLED, LOW);
    //delay(2000);
    factory_display.clear();
    //digitalWrite(BlueLED, LOW);//test
    Serial.println(String(rxpacket));
    Serial.print(rxpacket);


    delay(2000);
    
  }
if (String(rxpacket) == "Yellow") {
   //(rxpacket[0] == 'B')// to trigger receiver with just the first letter
   Payload rxData;
    memcpy(&rxData, rxpacket, sizeof(Payload)); // Copy raw bytes into the struct
  
  // Ensure the string is safely null-terminated
    rxData.deviceId[sizeof(rxData.deviceId) - 1] = '\0';
  
   //(rxpacket[0] == 'B')// to trigger receiver with just the first letter
    rxData.deviceId[sizeof(rxData.deviceId) - 1] = '\0';
    Serial.print("Device ID: ");
    Serial.println(rxData.deviceId);
    Serial.print("Sender Voltage: ");
    Serial.println(rxData.batteryVoltage, 2);
    Serial.println(size);
    Serial.print(rxpacket);
    Serial.print("RSSI: ");
    Serial.println(rssi);
    
    rxpacket[sizeof(rxpacket) - 1] = '\0'; 
    Serial.print("Sent data: ");


  
  int i = 0;
    factory_display.clear();
    factory_display.display();
    factory_display.setFont(ArialMT_Plain_24);
    factory_display.setTextAlignment(TEXT_ALIGN_LEFT);
    factory_display.drawString(0, 10, "  Red LED");
    factory_display.drawString(32, 38, String(rxData.batteryVoltage, 2));
    factory_display.drawString(72, 38, "  V");
   
    factory_display.display();
    //Serial.println(String(rxData.batteryVoltage, 2)); 
    colorWipe(strip.Color(255, 0, 0), 10);
    delay(5);// Green
    colorWipe(strip.Color(0, 0, 255), 10);
    delay(5);// Blue
    //colorWipe(strip.Color(0, 0, 0), 10);
    colorWipe(strip.Color(255, 0, 0), 10);
    delay(5);// Green
    colorWipe(strip.Color(0, 0, 255), 10);
    delay(5);// Blue
    //colorWipe(strip.Color(0, 0, 0), 10);
    colorWipe(strip.Color(255, 0, 0), 10);
    delay(5);// Green
    colorWipe(strip.Color(0, 0, 255), 10);
    delay(5);// Blue
    colorWipe(strip.Color(0, 0, 0), 10);
    
    delay(100);

    factory_display.clear();
    
    factory_display.display();
    Serial.print(rxpacket);
    factory_display.display();
    
    player.playSpecified(1);
    //delay(5000);
   
    //digitalWrite(BlueLED, LOW);
    
    delay(2000);
    
    //digitalWrite(BlueLED, HIGH);
    //delay(200);
    //digitalWrite(BlueLED, LOW);
    //delay(2000);
    factory_display.clear();
    //digitalWrite(BlueLED, LOW);//test
    Serial.println(String(rxpacket));
    Serial.print(rxpacket);


    delay(2000);
    
  }
}
void colorWipe(uint32_t color, int wait) {
  for(int i = 0; i < strip.numPixels(); i++) {
    strip.setPixelColor(i, color);
    strip.show();
    delay(wait);
  }
}  
