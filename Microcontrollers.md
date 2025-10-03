# 마이크로컨트롤러 (MCU)

마이크로컨트롤러는 임베디드 시스템의 핵심입니다. 단일 칩에 CPU, 메모리, 주변장치를 통합한 완전한 컴퓨터 시스템입니다.

## 마이크로컨트롤러란?

**마이크로컨트롤러(MCU)**는 하나의 집적회로(IC)에 다음을 포함합니다:
- **프로세서 코어** (CPU)
- **메모리** (Flash, RAM)
- **주변장치** (GPIO, 타이머, ADC, 통신 인터페이스 등)
- **클럭 시스템**
- **전원 관리**

### 마이크로프로세서 vs 마이크로컨트롤러

| 특성 | 마이크로프로세서 (MPU) | 마이크로컨트롤러 (MCU) |
|------|---------------------|---------------------|
| 통합도 | CPU만 | CPU + 메모리 + 주변장치 |
| 외부 부품 | 많음 (RAM, ROM, 주변장치) | 최소 |
| 용도 | 범용 컴퓨팅 | 특수 목적 제어 |
| 예시 | Intel Core, ARM Cortex-A | STM32, AVR, PIC, ESP32 |
| 비용 | 높음 | 낮음 |
| 전력 | 높음 | 낮음 |

## 주요 MCU 제조사 & 아키텍처

### ARM Cortex-M 시리즈 (가장 인기)
- **STMicroelectronics** - STM32 시리즈
- **NXP** - LPC, Kinetis, i.MX RT
- **Texas Instruments** - TM4C, MSP432
- **Nordic Semiconductor** - nRF52, nRF53
- **Microchip** - SAM 시리즈

### 기타 아키텍처
- **Microchip** - AVR (Arduino), PIC
- **Espressif** - ESP32, ESP8266 (Xtensa/RISC-V)
- **Renesas** - RL78, RX
- **Infineon** - XMC, AURIX

## 마이크로컨트롤러 주요 구성요소

---

## 🔵 GPIO (General Purpose Input/Output)

### 개념
GPIO는 마이크로컨트롤러의 가장 기본적인 입출력 핀으로, 디지털 신호(HIGH/LOW)를 읽거나 출력합니다.

### 모드
- **Output (출력)** - LED, 릴레이 제어
- **Input (입력)** - 버튼, 스위치 읽기
  - Pull-up: 기본 HIGH
  - Pull-down: 기본 LOW
  - Floating: 불안정 (사용 지양)
- **Alternate Function** - UART, SPI, I2C 등

### 예제 (STM32 HAL)
```c
// GPIO 출력 설정 (LED)
GPIO_InitTypeDef GPIO_InitStruct = {0};
GPIO_InitStruct.Pin = GPIO_PIN_5;
GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
GPIO_InitStruct.Pull = GPIO_NOPULL;
GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

// LED 제어
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);    // ON
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);  // OFF
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);                 // Toggle

// GPIO 입력 읽기 (버튼)
if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET) {
    // 버튼이 눌림
}
```

---

## 🔵 ADC (Analog-to-Digital Converter)

### 개념
ADC는 **아날로그 전압**을 **디지털 값**으로 변환합니다.

### 주요 특성
- **해상도** - 8bit, 10bit, 12bit, 16bit (높을수록 정밀)
  - 12bit ADC: 0~4096 (0V~3.3V)
- **샘플링 속도** - SPS (Samples Per Second)
- **채널 수** - 동시에 읽을 수 있는 입력 수
- **레퍼런스 전압** - 측정 범위의 기준

### 용도
- 온도 센서 읽기
- 조도 센서
- 가변 저항 (포텐셔미터)
- 배터리 전압 모니터링
- 아날로그 신호 측정

### 예제 (STM32 HAL)
```c
// ADC 시작
HAL_ADC_Start(&hadc1);

// 변환 대기
if (HAL_ADC_PollForConversion(&hadc1, 100) == HAL_OK) {
    // 값 읽기 (0-4095 for 12-bit)
    uint32_t adc_value = HAL_ADC_GetValue(&hadc1);

    // 전압 계산 (3.3V 기준)
    float voltage = (adc_value / 4095.0) * 3.3;
}

HAL_ADC_Stop(&hadc1);
```

---

## 🔵 DAC (Digital-to-Analog Converter)

### 개념
DAC는 **디지털 값**을 **아날로그 전압**으로 변환합니다 (ADC의 반대).

### 용도
- 아날로그 신호 생성
- 오디오 출력
- 파형 생성 (사인파, 삼각파)
- 아날로그 제어 신호

### 예제 (STM32 HAL)
```c
// DAC 시작
HAL_DAC_Start(&hdac1, DAC_CHANNEL_1);

// 전압 출력 (0-4095 = 0-3.3V)
HAL_DAC_SetValue(&hdac1, DAC_CHANNEL_1, DAC_ALIGN_12B_R, 2048);  // 1.65V
```

---

## 🔵 Timers / Counters

### 개념
타이머는 정확한 **시간 측정**과 **이벤트 카운팅**을 위한 하드웨어 모듈입니다.

### 타이머 종류
1. **Basic Timer** - 기본 카운팅, 인터럽트
2. **General Purpose Timer** - 범용, PWM, 입력 캡처
3. **Advanced Timer** - 모터 제어, 복잡한 PWM

### 용도
- 정밀한 딜레이
- 주기적 인터럽트 (1ms tick)
- 주파수 측정
- 이벤트 카운팅
- PWM 생성
- 입력 캡처 (신호 측정)

### 예제 (STM32 HAL)
```c
// 1ms 주기 타이머 인터럽트
HAL_TIM_Base_Start_IT(&htim2);

// 타이머 인터럽트 콜백
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim) {
    if (htim == &htim2) {
        // 1ms마다 실행
        static uint32_t counter = 0;
        counter++;

        if (counter >= 1000) {  // 1초
            HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
            counter = 0;
        }
    }
}
```

---

## 🔵 PWM (Pulse Width Modulation)

### 개념
PWM은 디지털 신호의 **듀티 사이클**을 조절하여 아날로그 효과를 만듭니다.

### 주요 파라미터
- **주파수 (Frequency)** - 신호의 반복 속도
- **듀티 사이클 (Duty Cycle)** - HIGH 상태 비율 (0-100%)
  - 0% = 항상 LOW
  - 50% = 절반 HIGH, 절반 LOW
  - 100% = 항상 HIGH

### 용도
- **LED 밝기 조절**
- **모터 속도 제어**
- **서보 모터 각도 제어**
- **부저 음정 생성**
- **스위칭 전원 (SMPS)**

### 예제 (STM32 HAL)
```c
// PWM 시작 (TIM2, Channel 1)
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);

// 듀티 사이클 설정 (0-999 for ARR=1000)
__HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, 500);  // 50% 듀티

// LED 밝기 서서히 증가
for (uint32_t duty = 0; duty <= 1000; duty += 10) {
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, duty);
    HAL_Delay(10);
}
```

---

## 🔵 RTC (Real Time Clock)

### 개념
RTC는 **실시간**으로 날짜와 시간을 추적하는 저전력 타이머입니다.

### 특징
- 백업 배터리로 전원 꺼져도 동작
- 낮은 전력 소비
- 캘린더 기능 (년, 월, 일, 요일, 시, 분, 초)
- 알람 기능

### 용도
- 타임스탬프
- 스케줄링
- 데이터 로깅
- 알람/타이머

### 예제
```c
RTC_TimeTypeDef sTime;
RTC_DateTypeDef sDate;

// 시간 설정
sTime.Hours = 12;
sTime.Minutes = 30;
sTime.Seconds = 0;
HAL_RTC_SetTime(&hrtc, &sTime, RTC_FORMAT_BIN);

// 날짜 설정
sDate.Year = 24;
sDate.Month = RTC_MONTH_OCTOBER;
sDate.Date = 3;
HAL_RTC_SetDate(&hrtc, &sDate, RTC_FORMAT_BIN);

// 시간 읽기
HAL_RTC_GetTime(&hrtc, &sTime, RTC_FORMAT_BIN);
HAL_RTC_GetDate(&hrtc, &sDate, RTC_FORMAT_BIN);
```

---

## 🔵 Watchdog (워치독)

### 개념
Watchdog은 시스템이 **무한 루프**나 **먹통 상태**에 빠졌을 때 자동으로 **리셋**하는 안전 장치입니다.

### 동작 원리
1. Watchdog 타이머 시작
2. 주기적으로 "kick" (리프레시) 필요
3. Kick하지 않으면 타이머 만료
4. 만료 시 MCU 자동 리셋

### 종류
- **IWDG (Independent Watchdog)** - 독립적, 내부 RC 오실레이터
- **WWDG (Window Watchdog)** - 윈도우 기반, 너무 빨리 리프레시해도 리셋

### 용도
- 시스템 안정성 향상
- 프로그램 멈춤 방지
- 자동 복구

### 예제 (STM32 HAL)
```c
// Watchdog 시작
HAL_IWDG_Init(&hiwdg);

while (1) {
    // 정상 동작
    do_work();

    // Watchdog 리프레시 (kick)
    HAL_IWDG_Refresh(&hiwdg);

    HAL_Delay(100);
}
```

---

## 🔵 Interrupts (인터럽트)

### 개념
인터럽트는 하드웨어 이벤트가 발생했을 때 CPU가 현재 작업을 **중단**하고 **즉시 처리**하는 메커니즘입니다.

### 인터럽트 종류
- **외부 인터럽트 (EXTI)** - GPIO 핀 상태 변화
- **타이머 인터럽트** - 타이머 오버플로우
- **통신 인터럽트** - UART, SPI, I2C 데이터 수신
- **ADC 완료 인터럽트**
- **DMA 완료 인터럽트**

### 인터럽트 우선순위
- **Preemptive Priority** - 높을수록 먼저 실행
- **Sub Priority** - 동일 우선순위 내 순서

### 인터럽트 Best Practices
✅ **DO**
- ISR은 짧고 빠르게 (몇 μs 이내)
- 플래그 설정 후 메인 루프에서 처리
- Volatile 변수 사용

❌ **DON'T**
- ISR에서 긴 작업 수행
- ISR에서 printf 사용
- ISR에서 딜레이 함수 호출
- ISR에서 블로킹 함수 호출

### 예제 (STM32 HAL)
```c
// 외부 인터럽트 활성화 (버튼)
HAL_NVIC_SetPriority(EXTI15_10_IRQn, 0, 0);
HAL_NVIC_EnableIRQ(EXTI15_10_IRQn);

// 인터럽트 핸들러
void EXTI15_10_IRQHandler(void) {
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_13);
}

// 콜백 함수
volatile uint8_t button_pressed = 0;

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    if (GPIO_Pin == GPIO_PIN_13) {
        button_pressed = 1;  // 플래그 설정
    }
}

// 메인 루프
while (1) {
    if (button_pressed) {
        button_pressed = 0;
        // 버튼 처리 (긴 작업 가능)
        process_button();
    }
}
```

---

## 🔵 DMA (Direct Memory Access)

### 개념
DMA는 **CPU 개입 없이** 메모리 간 또는 주변장치와 메모리 간 **데이터 전송**을 수행하는 하드웨어입니다.

### 장점
- **CPU 부하 감소** - CPU는 다른 작업 가능
- **빠른 전송 속도** - 직접 메모리 접근
- **효율적인 대용량 전송**

### 용도
- ADC 연속 변환 → 메모리
- UART 대용량 데이터 송수신
- SPI/I2C 빠른 통신
- 메모리 복사

### DMA 모드
- **Normal** - 한 번 전송 후 종료
- **Circular** - 반복 전송 (버퍼 순환)

### 예제 (STM32 HAL)
```c
uint16_t adc_buffer[100];

// ADC + DMA 시작 (순환 모드)
HAL_ADC_Start_DMA(&hadc1, (uint32_t*)adc_buffer, 100);

// DMA 완료 콜백
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef* hadc) {
    // 버퍼에 100개 샘플 준비됨
    process_adc_data(adc_buffer, 100);
}
```

---

## 🔵 Clock Management (클럭 관리)

### 개념
클럭은 MCU의 **심장**입니다. 모든 동작은 클럭 신호에 동기화됩니다.

### 클럭 소스
- **HSI (High Speed Internal)** - 내부 RC 오실레이터 (부정확)
- **HSE (High Speed External)** - 외부 크리스탈 (정확)
- **LSI (Low Speed Internal)** - 내부 저속 (Watchdog용)
- **LSE (Low Speed External)** - 32.768kHz 크리스탈 (RTC용)
- **PLL (Phase Locked Loop)** - 클럭 배수기

### 클럭 트리
```
HSE (8MHz) → PLL (x9) → SYSCLK (72MHz)
                       → AHB (72MHz)
                           → APB1 (36MHz) - UART, I2C, TIM2-7
                           → APB2 (72MHz) - SPI, TIM1, ADC
```

### 전력 최적화
- 사용하지 않는 주변장치 클럭 비활성화
- 저전력 모드에서 클럭 감속

---

## 🔵 Power Management (전력 관리)

### 개념
배터리 구동 장치에서 **전력 소비 최소화**는 필수입니다.

### 전력 모드 (STM32 예시)
1. **Run Mode** - 정상 동작
2. **Sleep Mode** - CPU 정지, 주변장치 동작
3. **Stop Mode** - 대부분 클럭 정지, SRAM/레지스터 유지
4. **Standby Mode** - 최소 전력, RTC만 동작

### 절전 기법
- **클럭 게이팅** - 미사용 주변장치 클럭 OFF
- **동적 주파수 조절** - 필요 시 클럭 속도 변경
- **주변장치 전원 차단**
- **저전력 타이머 사용**

### 예제 (STM32 HAL)
```c
// Sleep Mode 진입
HAL_PWR_EnterSLEEPMode(PWR_MAINREGULATOR_ON, PWR_SLEEPENTRY_WFI);

// Stop Mode 진입
HAL_PWR_EnterSTOPMode(PWR_LOWPOWERREGULATOR_ON, PWR_STOPENTRY_WFI);

// Standby Mode 진입
HAL_PWR_EnterSTANDBYMode();
```

---

## 🔵 Bootloader / DFU (Device Firmware Update)

### 개념
Bootloader는 **펌웨어를 업데이트**하고 **애플리케이션을 시작**하는 작은 프로그램입니다.

### 부팅 프로세스
1. **Reset** → Bootloader 시작
2. **업데이트 확인** - 새 펌웨어 있는지 체크
3. **플래싱** - 있으면 Flash 메모리에 쓰기
4. **점프** - 애플리케이션으로 이동

### Bootloader 종류
- **Factory Bootloader** - MCU 내장 (UART, USB 등)
- **Custom Bootloader** - 사용자 작성 (OTA, CAN, Ethernet 등)

### DFU 방법
- **UART** - 시리얼 통신
- **USB** - USB DFU 프로토콜
- **SD Card** - 파일에서 로드
- **OTA (Over-The-Air)** - 무선 업데이트 (Wi-Fi, BLE)
- **CAN** - 차량용

### 메모리 레이아웃 예시
```
0x08000000 - 0x08007FFF : Bootloader (32KB)
0x08008000 - 0x0807FFFF : Application (480KB)
0x08080000 - 0x080FFFFF : Update Storage (512KB)
```

---

## 학습 자료

### 초보자용 📘👶
- [Arduino 공식 튜토리얼](https://www.arduino.cc/en/Tutorial/HomePage)
- [STM32 Step-by-Step 가이드](https://wiki.st.com/stm32mcu/wiki/STM32StepByStep:Getting_started_with_STM32_:_STM32_step_by_step)

### 데이터시트 읽기 💎
- MCU 데이터시트
- 레퍼런스 매뉴얼
- 프로그래밍 매뉴얼
- 애플리케이션 노트

### 온라인 리소스 🔗
- [STM32 CubeMX 및 HAL 문서](https://www.st.com/en/development-tools/stm32cubemx.html)
- [Microchip University](https://mu.microchip.com/)
- [Embedded.com - MCU 기초](https://www.embedded.com/)

---

## 실습 프로젝트 아이디어

### 초급
1. LED 깜빡이기 (GPIO)
2. 버튼으로 LED 제어 (GPIO Input)
3. PWM으로 LED 밝기 조절
4. 온도 센서 읽기 (ADC)

### 중급
5. UART 통신으로 데이터 송수신
6. 타이머 인터럽트로 정확한 타이밍
7. RTC로 디지털 시계 만들기
8. DMA를 이용한 고속 ADC 샘플링

### 고급
9. 커스텀 Bootloader 구현
10. 저전력 모드 최적화
11. 멀티 채널 PWM 모터 제어
12. Watchdog을 이용한 안전 시스템

---

**다음 단계**: [인터페이스 & 프로토콜](Interfaces-and-Protocols) | [RTOS](Real-Time-Operating-Systems) | [디버깅](Debugging)
