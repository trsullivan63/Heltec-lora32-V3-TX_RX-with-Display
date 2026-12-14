#include "LoRaWan_APP.h"
#include "Arduino.h"
#include "driver/rtc_io.h"
#include <iostream>//.........................................
#include <cstring>//.........................................
#define BUTTON_PIN_BITMASK(GPIO) (1ULL << GPIO)  // 2 ^ GPIO_NUMBER in hex
#define USE_EXT0_WAKEUP          1               // 1 = EXT0 wakeup, 0 = EXT1 wakeup
#define WAKEUP_GPIO              GPIO_NUM_2

#define RF_FREQUENCY 915000000  // Hz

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
//#define msgBUFFER_SIZE                              12 //message size
#define __FILENAME__ (strrchr(__FILE__, '\\') ? strrchr(__FILE__, '\\') + 1 : __FILE__)//Prints File Name to Serial Monitor

#define VBAT_PIN 1          // GPIO1 reads the divided battery voltage
#define ADC_CTRL_PIN 37     // GPIO37 controls the MOSFET for the voltage divider

struct __attribute__((packed)) SensorPacket {
  char deviceId[10]; // 5 characters + 1 null terminator ('\0')
  float batteryVoltage; // 4 bytes
};

SensorPacket txData;

char txpacket[BUFFER_SIZE];
char rxpacket[BUFFER_SIZE];

double txNumber;

bool lora_idle = true;
//edit
int BlueLED = 3;  //changed from 46 for deep sleep
int RedLED = 45;
int GreenLED = 42;
int x = 0;
int Y = 0;

static RadioEvents_t RadioEvents;
//void OnTxDone(void);
//void OnTxTimeout(void);

void setup() {
  Serial.begin(115200);
  Serial.println(__FILENAME__);//Prints File Name to Serial Monitor
  pinMode(ADC_CTRL_PIN, OUTPUT);
  digitalWrite(ADC_CTRL_PIN, LOW); 
  
  // Configure ADC resolution and attenuation
  analogReadResolution(12);
  analogSetAttenuation(ADC_11db);
  
  // Read raw ADC value (0 - 4095)
  int rawValue = analogRead(VBAT_PIN);
  float batteryVoltage = rawValue * 0.0041;// 0.0041  
  char tempString[10];
  dtostrf(batteryVoltage, 4, 2, tempString);//.....................
  Serial.print("Battery Voltage: ");
  Serial.print(batteryVoltage, 2);
  Serial.println(" V"); 
  // put your setup code here, to run once:

struct __attribute__((packed)) Payload {
    char deviceId[10];
    float batteryVoltage;
};

#if USE_EXT0_WAKEUP
  esp_sleep_enable_ext0_wakeup(WAKEUP_GPIO, 1);  //1 = High, 0 = 
  
  #else  // EXT1 WAKEUP
  //If you were to use ext1, you would use it like
  esp_sleep_enable_ext1_wakeup_io(BUTTON_PIN_BITMASK(WAKEUP_GPIO), ESP_EXT1_WAKEUP_ANY_HIGH);
  /*
    If there are no external pull-up/downs, tie wakeup pins to inactive level with internal pull-up/downs via RTC IO
         during deepsleep. However, RTC IO relies on the RTC_PERIPH power domain. Keeping this power domain on will
         increase some power consumption. However, if we turn off the RTC_PERIPH domain or if certain chips lack the RTC_PERIPH
         domain, we will use the HOLD feature to maintain the pull-up and pull-down on the pins during sleep.
  */
  rtc_gpio_pulldown_en(WAKEUP_GPIO);  // GPIO33 is tie to GND in order to wake up in HIGH
  rtc_gpio_pullup_dis(WAKEUP_GPIO);   // Disable PULL_UP in order to allow it to wakeup on HIGH
#endif
  Serial.begin(115200);
  Mcu.begin(HELTEC_BOARD, SLOW_CLK_TPYE);
  //edit
  pinMode(BlueLED, INPUT);
  pinMode(RedLED, INPUT);
  pinMode(GreenLED, INPUT);

  txNumber = 0;

 // RadioEvents.TxDone = OnTxDone;
  //.TxTimeout = OnTxTimeout;

  Radio.Init(&RadioEvents);
  Radio.SetChannel(RF_FREQUENCY);
  Radio.SetTxConfig(MODEM_LORA, TX_OUTPUT_POWER, 0, LORA_BANDWIDTH,
                    LORA_SPREADING_FACTOR, LORA_CODINGRATE,
                    LORA_PREAMBLE_LENGTH, LORA_FIX_LENGTH_PAYLOAD_ON,
                    true, 0, 0, LORA_IQ_INVERSION_ON, 3000);


  Serial.begin(115200);
  delay(100);  //Take some time to open up the Serial Monitor

  

  
  
  Serial.println("batteryVoltage");//start here
  sprintf(txpacket, "Blue");//Change this for Transmit
  delay(100);
  //memcpy(dest_buffer, packet_data, packet_length);//.....................................
  
  
  strncpy(txData.deviceId,"Blue", sizeof(txData.deviceId));//Change this for Transmit
  txData.deviceId[sizeof(txData.deviceId) - 1] = '\0'; // Ensure null-termination
  delay(100);
  txData.batteryVoltage = atof(tempString);; 
  //Radio.Send(txData);
  Radio.Send((uint8_t *)&txData, sizeof(txData));
  Serial.print(txData.batteryVoltage);
  //Serial.print(tempString);
  Serial.print("Sent -> ID: ");
  Serial.print(txData.deviceId);
  Serial.print(" | Voltage: ");
  Serial.println(txData.batteryVoltage);  
 
  
  
  
  
  
  
  lora_idle = false;
  Radio.IrqProcess();

  //Serial.printf("\r\nsending packet \"%s\" , length %d\r\n", txpacket, strlen(txpacket));
  //Radio.Send((uint8_t *)txpacket, strlen(txpacket));  //send the package out
  lora_idle = false;
  //Radio.IrqProcess();
  //Serial.println(txpacket);
    delay(100);
  //sprintf(txpacket,"BlueLED");
  //Serial.printf("\r\nsending packet \"%s\" , length %d\r\n", tempString, strlen(tempString));

  //Radio.Send((uint8_t *)tempString, strlen(tempString));  //send the package out
    lora_idle = false;
    //	}
  //Radio.IrqProcess();

    //edit
  //Serial.println(txpacket);
  delay(100);
  Serial.println("Sleep");
  esp_deep_sleep_start();
}

void loop() {
  // put your main code here, to run repeatedly:

}

