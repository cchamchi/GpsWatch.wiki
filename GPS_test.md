
1.  GPS의 Vcc,GND, Tx를 D1 mini의 (3.3v, GND, D4)에 연결
선의 색깔말고 GPS의 보드에 프린트된 핀 설명을 보고 연결할것..

2. 출력 테스트 

    #include <SoftwareSerial.h>

    #define RX_PIN D4

    //SoftwareSerial garmin18x = SoftwareSerial(RX_PIN, TX_PIN);
    SoftwareSerial garmin18x(RX_PIN, -1);
    void setup() {
      // put your setup code here, to run once:
      Serial.begin(115200);
      garmin18x.begin(9600);  
      pinMode(RX_PIN, INPUT); 
      Serial.println("start");

    }

    void loop() {
      // put your main code here, to run repeatedly:
       char a;
       while(garmin18x.available()){
        a=garmin18x.read();
        Serial.write(a);
        
       }

    }

2. TinyGPS 라이브러리를 설치 ... TinyGPS.cpp를 수정

  맨 위줄의

    #define _GPRMC_TERM   "GNRMC"
    #define _GPGGA_TERM   "GNGGA"

