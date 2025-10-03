# 인터페이스, 프로토콜 & 통신 기술

임베디드 시스템에서 **통신**은 필수적입니다. 다양한 센서, 액추에이터, 다른 디바이스들과 데이터를 주고받기 위해 표준화된 통신 프로토콜이 사용됩니다.

## 📋 통신 프로토콜 분류

### 거리 기준
- **On-Board** - 같은 PCB 위 (UART, SPI, I2C)
- **Short-Range** - 수 m 이내 (USB, Bluetooth, Wi-Fi)
- **Long-Range** - 수 km (LoRa, 셀룰러)

### 속도 기준
- **Low-Speed** - kbps (I2C, UART)
- **Medium-Speed** - Mbps (CAN, SPI)
- **High-Speed** - Gbps (Ethernet, USB 3.0, PCIe)

### 동기/비동기
- **Synchronous** - 클럭 신호 있음 (SPI, I2C)
- **Asynchronous** - 클럭 신호 없음 (UART, CAN)

---

## 🔵 기본 프로토콜

### 🔶 UART (Universal Asynchronous Receiver/Transmitter)

#### 개념
UART는 **비동기 시리얼 통신** 프로토콜로, 가장 간단하고 널리 사용됩니다.

#### 특징
- **2-wire**: TX (전송), RX (수신)
- **비동기**: 별도 클럭 신호 불필요
- **Point-to-Point**: 1:1 통신
- **전이중 (Full Duplex)**: 동시 송수신 가능

#### 주요 파라미터
- **Baud Rate**: 9600, 115200, 460800 등
- **Data Bits**: 7, 8 (일반적으로 8)
- **Parity**: None, Even, Odd
- **Stop Bits**: 1, 1.5, 2

#### 전기적 레벨
- **TTL/CMOS**: 0V (LOW), 3.3V/5V (HIGH)
- **RS-232**: -12V (HIGH), +12V (LOW) - 레벨 컨버터 필요

#### 용도
- 디버깅 메시지 출력
- PC와 MCU 통신
- GPS, GSM 모듈
- Bluetooth 모듈

#### 예제 코드 (STM32 HAL)
```c
// 데이터 전송
char msg[] = "Hello UART!\r\n";
HAL_UART_Transmit(&huart1, (uint8_t*)msg, strlen(msg), 100);

// 데이터 수신 (블로킹)
uint8_t rx_data[10];
HAL_UART_Receive(&huart1, rx_data, 10, 1000);

// 인터럽트 수신
HAL_UART_Receive_IT(&huart1, rx_data, 1);

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    // 1바이트 수신 완료
    process_data(rx_data[0]);
    HAL_UART_Receive_IT(&huart1, rx_data, 1);  // 다음 수신
}
```

#### 학습 자료
- [UART 기초 설명](https://www.circuitbasics.com/basics-uart-communication/)
- [Serial Communication 가이드](https://learn.sparkfun.com/tutorials/serial-communication)

---

### 🔶 I2C (Inter-Integrated Circuit)

#### 개념
I2C는 **동기식** 2선 **멀티 마스터** 시리얼 버스입니다.

#### 특징
- **2-wire**: SDA (데이터), SCL (클럭)
- **Multi-Master/Multi-Slave**: 여러 디바이스 연결 가능
- **주소 기반**: 7-bit 또는 10-bit 주소
- **반이중 (Half Duplex)**: 한 번에 한 방향

#### 속도
- **Standard Mode**: 100 kbps
- **Fast Mode**: 400 kbps
- **Fast Mode Plus**: 1 Mbps
- **High Speed**: 3.4 Mbps

#### Pull-up 저항
- SDA, SCL 라인에 **필수** (보통 4.7kΩ)
- Open-drain 구조

#### 주소 충돌
- 같은 버스에 동일 주소 디바이스 불가
- 일부 센서는 주소 핀으로 변경 가능

#### 용도
- 센서 (온습도, 가속도계, 자이로스코프)
- EEPROM, RTC
- LCD, OLED 디스플레이
- I/O 확장기

#### 예제 코드 (STM32 HAL)
```c
// I2C 주소 스캔
for (uint8_t addr = 0; addr < 128; addr++) {
    if (HAL_I2C_IsDeviceReady(&hi2c1, addr << 1, 1, 10) == HAL_OK) {
        printf("Device found at 0x%02X\r\n", addr);
    }
}

// 데이터 쓰기
uint8_t data[] = {0x01, 0x02, 0x03};
HAL_I2C_Master_Transmit(&hi2c1, DEVICE_ADDR << 1, data, 3, 100);

// 데이터 읽기
uint8_t rx_buffer[10];
HAL_I2C_Master_Receive(&hi2c1, DEVICE_ADDR << 1, rx_buffer, 10, 100);

// 레지스터 읽기 (일반적 패턴)
uint8_t reg_addr = 0x75;  // WHO_AM_I 레지스터
uint8_t reg_data;
HAL_I2C_Mem_Read(&hi2c1, DEVICE_ADDR << 1, reg_addr, 1, &reg_data, 1, 100);
```

#### 학습 자료
- [I2C 프로토콜 가이드](https://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/)
- [I2C Specification](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)

---

### 🔶 SPI (Serial Peripheral Interface)

#### 개념
SPI는 **동기식 전이중 통신** 프로토콜로, **가장 빠른** 기본 프로토콜입니다.

#### 특징
- **4-wire**: MOSI, MISO, SCK, CS/SS
  - **MOSI** (Master Out Slave In): 마스터 → 슬레이브
  - **MISO** (Master In Slave Out): 슬레이브 → 마스터
  - **SCK** (Serial Clock): 클럭 신호
  - **CS/SS** (Chip Select): 슬레이브 선택 (Active LOW)
- **Full Duplex**: 동시 송수신
- **Master-Slave**: 마스터가 클럭 제어
- **No Addressing**: CS로 디바이스 선택

#### 속도
- 수십 MHz까지 가능 (MCU, 디바이스에 따라 다름)
- I2C보다 훨씬 빠름

#### SPI 모드
| Mode | CPOL | CPHA | 설명 |
|------|------|------|------|
| 0 | 0 | 0 | Idle LOW, 상승 엣지 샘플 |
| 1 | 0 | 1 | Idle LOW, 하강 엣지 샘플 |
| 2 | 1 | 0 | Idle HIGH, 하강 엣지 샘플 |
| 3 | 1 | 1 | Idle HIGH, 상승 엣지 샘플 |

#### 용도
- Flash 메모리, SD 카드
- LCD, TFT 디스플레이
- 무선 모듈 (nRF24L01)
- 센서 (고속 ADC, IMU)

#### 예제 코드 (STM32 HAL)
```c
// CS 핀 수동 제어
HAL_GPIO_WritePin(CS_GPIO_Port, CS_Pin, GPIO_PIN_RESET);  // CS LOW

// 데이터 송수신
uint8_t tx_data[] = {0x01, 0x02, 0x03};
uint8_t rx_data[3];
HAL_SPI_TransmitReceive(&hspi1, tx_data, rx_data, 3, 100);

HAL_GPIO_WritePin(CS_GPIO_Port, CS_Pin, GPIO_PIN_SET);    // CS HIGH

// 전송만 (수신 무시)
HAL_SPI_Transmit(&hspi1, tx_data, 3, 100);

// 수신만 (0xFF 전송)
HAL_SPI_Receive(&hspi1, rx_data, 3, 100);
```

#### 학습 자료
- [SPI 통신 가이드](https://www.circuitbasics.com/basics-of-the-spi-communication-protocol/)
- [SPI Tutorial - SparkFun](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)

---

### 🔶 SDIO (Secure Digital Input/Output)

#### 개념
SDIO는 SD 카드와 통신하기 위한 **고속 인터페이스**입니다.

#### 특징
- **1-bit 또는 4-bit** 데이터 라인
- SPI 모드로도 사용 가능 (느림)
- 최대 208 MB/s (UHS-II)

#### 용도
- SD/SDHC/SDXC 카드
- eMMC 메모리
- Wi-Fi 모듈 (일부)

---

### 🔶 I3C (Improved Inter-Integrated Circuit)

#### 개념
I3C는 I2C의 **차세대** 버전으로, 속도와 기능이 크게 향상되었습니다.

#### I2C 대비 개선점
- **속도**: 최대 12.5 Mbps (HDR 모드)
- **전력 효율**: 더 낮은 전력
- **Hot-Join**: 디바이스 런타임 추가
- **In-Band Interrupt**: 별도 인터럽트 라인 불필요

#### 호환성
- I2C 디바이스와 호환 가능

---

### 🔶 1-Wire

#### 개념
1-Wire는 **단 하나의 데이터 라인**으로 통신하는 프로토콜입니다.

#### 특징
- **1-wire**: 데이터 + 전원 (GND 공통)
- **Unique 64-bit ID**: 각 디바이스 고유 ID
- **Multi-drop**: 여러 디바이스 연결 가능

#### 용도
- 온도 센서 (DS18B20)
- 메모리 (iButton)
- 인증 칩

#### 예제 (DS18B20 온도 센서)
```c
// 1-Wire 라이브러리 사용
OneWire_Init();
float temperature = DS18B20_ReadTemperature();
printf("Temperature: %.2f°C\r\n", temperature);
```

---

## 🔵 디지털 오디오 프로토콜

### 🔶 I2S (Inter-IC Sound)

#### 개념
I2S는 **디지털 오디오 데이터** 전송을 위한 프로토콜입니다.

#### 특징
- **3-wire**: BCLK (비트 클럭), LRCK (좌/우 선택), SD (시리얼 데이터)
- **스테레오** 지원

#### 용도
- DAC, 오디오 코덱
- 디지털 마이크 (MEMS)
- 오디오 처리

---

### 🔶 PCM (Pulse Code Modulation)

#### 개념
PCM은 **아날로그 신호를 디지털로 변환**한 오디오 데이터 형식입니다.

#### 용도
- 음성 통신
- Bluetooth 오디오

---

## 🔵 무선 프로토콜

### 🔶 Bluetooth / BLE

#### Bluetooth Classic
- **속도**: 최대 3 Mbps
- **범위**: ~10m (Class 2)
- **용도**: 오디오 스트리밍, 파일 전송

#### BLE (Bluetooth Low Energy)
- **저전력**: 배터리로 수년 동작 가능
- **속도**: 1-2 Mbps
- **용도**: 센서 데이터, IoT, 웨어러블

#### 학습 자료
- [BLE 기초 가이드](https://learn.adafruit.com/introduction-to-bluetooth-low-energy)
- [Nordic BLE 튜토리얼](https://devzone.nordicsemi.com/)

---

### 🔶 Wi-Fi

#### 개념
Wi-Fi는 **무선 로컬 네트워크** 기술입니다.

#### 주요 표준
- **802.11b/g/n**: 2.4 GHz
- **802.11a/n/ac**: 5 GHz
- **802.11ax (Wi-Fi 6)**: 더 빠르고 효율적

#### 임베디드 Wi-Fi 모듈
- **ESP32 / ESP8266**: 저렴, Arduino 지원
- **CC3200**: TI
- **CYW43xxx**: Cypress

#### 용도
- IoT 클라우드 연결
- 웹 서버
- OTA 펌웨어 업데이트

---

### 🔶 LoRa / LoRaWAN

#### 개념
LoRa는 **장거리 저전력** 무선 통신 기술입니다.

#### 특징
- **범위**: 최대 10-15 km (개활지)
- **속도**: 0.3 - 50 kbps (낮음)
- **전력**: 매우 낮음

#### LoRa vs LoRaWAN
- **LoRa**: 물리 계층 (PHY)
- **LoRaWAN**: 네트워크 프로토콜

#### 용도
- 스마트 농업
- 스마트 시티
- 원격 센서

---

### 🔶 Zigbee

#### 개념
Zigbee는 **저전력 메시 네트워크** 프로토콜입니다.

#### 특징
- **IEEE 802.15.4** 기반
- **메시 토폴로지**: 자가 치유
- **범위**: 10-100m

#### 용도
- 스마트 홈
- 산업 자동화

---

### 🔶 Thread

#### 개념
Thread는 IPv6 기반 **저전력 메시 네트워크** 프로토콜입니다.

#### 특징
- **IPv6**: 인터넷 직접 연결
- **메시 네트워크**
- **보안**: 엔드투엔드 암호화

---

### 🔶 Matter

#### 개념
Matter는 스마트 홈 기기를 위한 **통합 표준**입니다.

#### 특징
- **상호운용성**: 여러 제조사 기기 호환
- **기반**: Thread, Wi-Fi, Ethernet

---

## 🔵 산업 프로토콜

### 🔶 Modbus

#### 개념
Modbus는 **산업 자동화**를 위한 시리얼 통신 프로토콜입니다.

#### 종류
- **Modbus RTU**: 시리얼 (RS-485)
- **Modbus TCP**: 이더넷

#### 용도
- PLC
- SCADA 시스템
- 산업 센서/액추에이터

---

### 🔶 RS-485

#### 개념
RS-485는 **장거리 멀티포인트** 시리얼 통신 표준입니다.

#### 특징
- **차동 신호**: 노이즈 강함
- **거리**: 최대 1200m
- **Multi-drop**: 최대 32개 (256개도 가능)

#### 용도
- 산업 네트워크
- 빌딩 자동화

---

## 🔵 고속 프로토콜

### 🔶 Ethernet

#### 개념
Ethernet은 **유선 네트워크** 표준입니다.

#### 속도
- **10/100 Mbps**: Fast Ethernet
- **1 Gbps**: Gigabit Ethernet

#### 임베디드 Ethernet
- **ENC28J60**: SPI 기반 (저속)
- **W5500**: 하드웨어 TCP/IP 스택
- **STM32 ETH**: 내장 MAC

---

### 🔶 USB (Universal Serial Bus)

#### USB 클래스
- **CDC (Virtual COM)**: 시리얼 포트
- **HID (Human Interface Device)**: 키보드, 마우스
- **MSC (Mass Storage)**: USB 드라이브
- **Audio**: 오디오 장치

#### 속도
- **USB 1.1**: 12 Mbps
- **USB 2.0**: 480 Mbps
- **USB 3.0**: 5 Gbps

---

### 🔶 PCIe (PCI Express)

#### 개념
PCIe는 **고속 직렬 컴퓨터 확장 버스**입니다.

#### 속도
- **PCIe 3.0 x1**: 8 Gbps
- **PCIe 4.0 x16**: 256 Gbps

---

## 🔵 자동차 프로토콜

### 🔶 CAN (Controller Area Network)

#### 개념
CAN은 **차량 내 통신**을 위한 멀티마스터 시리얼 버스입니다.

#### 특징
- **2-wire**: CAN_H, CAN_L (차동)
- **Multi-Master**: 우선순위 기반 중재
- **속도**: 최대 1 Mbps
- **신뢰성**: CRC, 에러 검출

#### CAN 프레임
```
[SOF] [ID(11/29-bit)] [RTR] [DLC] [Data 0-8 bytes] [CRC] [ACK] [EOF]
```

#### 용도
- 자동차 ECU 통신
- 산업 기계

#### 학습 자료
- [CAN Bus 설명](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)

---

## 🔵 셀룰러 통신

### 🔶 GSM / LTE

#### 개념
셀룰러 네트워크를 통한 **장거리 통신**입니다.

#### 모듈
- **SIM800/900**: GSM/GPRS
- **Quectel EC25**: LTE Cat 4

#### 용도
- 원격 모니터링
- 차량 추적 (GPS + GSM)

---

### 🔶 LTE-M & NB-IoT

#### 개념
IoT를 위한 **저전력 셀룰러** 기술입니다.

#### 특징
- **LTE-M**: 중간 속도, 이동성
- **NB-IoT**: 낮은 속도, 고정

---

## 프로토콜 선택 가이드

| 프로토콜 | 속도 | 거리 | 복잡도 | 용도 |
|---------|------|------|--------|------|
| **UART** | 낮음 | 짧음 | 간단 | 디버깅, 간단한 통신 |
| **I2C** | 낮음 | 짧음 | 중간 | 센서, 주변장치 |
| **SPI** | 높음 | 짧음 | 중간 | 고속 주변장치 |
| **CAN** | 중간 | 중간 | 높음 | 자동차, 산업 |
| **Ethernet** | 매우 높음 | 긴 | 높음 | 네트워크 |
| **Wi-Fi** | 높음 | 중간 | 높음 | IoT, 인터넷 |
| **BLE** | 낮음 | 짧음 | 중간 | 센서, 웨어러블 |
| **LoRa** | 매우 낮음 | 매우 긴 | 중간 | 원격 센서 |

---

**다음 단계**: [메모리 기술](Memory-Technologies) | [RTOS](Real-Time-Operating-Systems) | [디버깅](Debugging)
