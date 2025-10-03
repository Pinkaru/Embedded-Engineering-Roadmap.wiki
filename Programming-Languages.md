# 프로그래밍 언어

임베디드 시스템 개발에는 다양한 프로그래밍 언어가 사용됩니다. 각 언어는 특정 용도와 장단점을 가지고 있습니다.

## 개요

저수준 언어인 **C**와 **Assembly**는 하드웨어에 직접 접근할 수 있어 리소스가 제한된 임베디드 시스템에서 효율적인 코드 최적화를 가능하게 합니다. **C++**과 **Rust** 같은 시스템 레벨 언어는 복잡한 임베디드 애플리케이션을 위한 더 높은 수준의 추상화를 제공합니다. **Python**은 주로 임베디드 시스템 테스트와 일부 마이크로컨트롤러(MicroPython, CircuitPython)에서 사용됩니다.

## 🔵 C 언어

### 왜 C인가?

C는 **임베디드 시스템 개발의 표준 언어**입니다:

1. **하드웨어 접근성** - 레지스터와 메모리에 직접 접근
2. **효율성** - 최소한의 오버헤드, 작은 코드 크기
3. **이식성** - 거의 모든 플랫폼에서 사용 가능
4. **예측 가능성** - 동작이 명확하고 결정적
5. **광범위한 지원** - 모든 마이크로컨트롤러가 C 컴파일러 지원

### 주요 특징
- 포인터를 통한 직접 메모리 관리
- 비트 조작 연산자
- 구조체를 통한 데이터 구조화
- 인라인 어셈블리 지원
- 매크로와 전처리기

### 학습 자료

#### 초보자용 📘👶
- **책**: "The C Programming Language" - Brian W. Kernighan, Dennis M. Ritchie
- **책**: "C How to Program" - Paul Deitel, Harvey Deitel
- **책**: "Effective C" - Robert C. Seacord
- **비디오**: [C Programming for Beginners | Full Course](https://www.youtube.com/watch?v=ssJY5MDLjlo)

#### 임베디드 C 특화 🎞️💎
- [Microchip University - Syntax And Structure of C - Simply C](https://mu.microchip.com/syntax-and-structure-of-c)
- [Microchip University - Advanced C Programming](https://mu.microchip.com/advanced-c-programming)
- [Microchip University - Advanced Embedded C Tips, Tricks, and Cautions](https://mu.microchip.com/advanced-embedded-c-tips-tricks-and-cautions)
- [C Programming: Linked List Data Structures](https://mu.microchip.com/c-programming-linked-list-data-structures)
- [C Programming Callbacks](https://mu.microchip.com/c-programming-callbacks)

#### 코딩 표준 🔗
- [Embedded C Coding Standard - Barr Group](https://barrgroup.com/embedded-systems/books/embedded-c-coding-standard)
- [newlib C Library Documentation](https://sourceware.org/newlib/docs.html)

### 임베디드 C 핵심 개념

```c
// 레지스터 직접 접근
#define LED_PORT (*(volatile uint32_t *)0x40020014)

// 비트 조작
LED_PORT |= (1 << 5);   // 비트 5 설정
LED_PORT &= ~(1 << 5);  // 비트 5 클리어
LED_PORT ^= (1 << 5);   // 비트 5 토글

// volatile 키워드 (하드웨어 접근 시 필수)
volatile uint32_t* reg = (volatile uint32_t*)0x40021000;

// 구조체를 이용한 레지스터 매핑
typedef struct {
    volatile uint32_t CR;
    volatile uint32_t SR;
    volatile uint32_t DR;
} UART_TypeDef;

#define UART1 ((UART_TypeDef *)0x40011000)
```

---

## 🔵 C++

### 임베디드 C++

C++은 객체 지향 프로그래밍, 템플릿, RAII 등 강력한 추상화 기능을 제공하면서도 C만큼 효율적일 수 있습니다.

### 장점
- **추상화** - 복잡한 시스템을 모듈화
- **타입 안정성** - 컴파일 타임 에러 검출
- **재사용성** - 클래스와 템플릿
- **RAII** - 자동 리소스 관리

### 주의사항
- **예외 처리** - 종종 임베디드에서 비활성화
- **동적 메모리** - 조심히 사용 (또는 피함)
- **코드 크기** - C보다 클 수 있음

### 학습 자료

#### 초보자용 📘
- **책**: "Programming: Principles and Practice Using C++" - Bjarne Stroustrup
- **책**: "C++ Primer" - Stanley Lippman

#### 임베디드 C++ 🔗
- [Embedded C++ Documentation](https://www.feabhas.com/embedded-c/)
- [Embedded Artistry - C++ for Embedded](https://embeddedartistry.com/fieldatlas/tag/c/)

### 모던 C++ in Embedded

```cpp
// RAII를 이용한 자동 리소스 관리
class GPIOPin {
    uint8_t pin_;
public:
    GPIOPin(uint8_t pin) : pin_(pin) {
        gpio_enable(pin_);
    }
    ~GPIOPin() {
        gpio_disable(pin_);
    }
    void set() { gpio_set(pin_); }
};

// 템플릿을 이용한 제네릭 프로그래밍
template<typename T>
class CircularBuffer {
    T buffer_[SIZE];
    size_t head_, tail_;
    // ...
};
```

---

## 🔵 Assembly (어셈블리)

### 왜 Assembly를 배우나?

1. **최적화** - 크리티컬한 코드 섹션
2. **하드웨어 이해** - 프로세서 동작 원리
3. **부팅 코드** - 시작 루틴
4. **특수 명령어** - C에서 접근 불가능한 명령

### 사용 케이스
- 스타트업 코드
- 인터럽트 벡터 테이블
- 컨텍스트 스위칭 (RTOS)
- 특수 CPU 명령어 (DSP, SIMD)

### 학습 자료 📘

- **책**: "ARM Assembly Language: Fundamentals and Techniques" - William Hohl, Christopher Hinds
- **온라인**: [ARM Assembly Basics](https://azeria-labs.com/writing-arm-assembly-part-1/)

### ARM Assembly 예제

```asm
; LED 토글 함수 (ARM Cortex-M)
    AREA    |.text|, CODE, READONLY
    EXPORT  toggle_led

toggle_led
    LDR     r0, =0x40020014  ; GPIO 포트 주소
    LDR     r1, [r0]         ; 현재 값 읽기
    EOR     r1, r1, #0x20    ; 비트 5 토글
    STR     r1, [r0]         ; 값 쓰기
    BX      lr               ; 리턴

    END
```

---

## 🔵 Python

### 임베디드에서의 Python

Python은 주로:
1. **테스트 자동화** - pytest, unittest
2. **스크립팅** - 빌드, 플래싱, 로깅
3. **데이터 분석** - 센서 데이터 처리
4. **프로토타이핑** - 빠른 개념 검증

### 마이크로컨트롤러용 Python

#### MicroPython 🔶
리소스가 제한된 마이크로컨트롤러에서 실행되는 Python 구현

**지원 플랫폼:**
- ESP32 / ESP8266
- STM32
- Raspberry Pi Pico
- PyBoard

#### CircuitPython 🔶
Adafruit에서 만든 MicroPython 파생 버전 (교육 및 메이커 친화적)

### 학습 자료

#### Python 기초 📘
- **책**: "Python Crash Course" - Eric Matthes
- **책**: "Automate the Boring Stuff with Python" - Al Sweigart

#### MicroPython 🔗👶
- [MicroPython Official Documentation](https://docs.micropython.org/)
- [CircuitPython Documentation](https://circuitpython.org/)
- [Awesome MicroPython](https://awesome-micropython.com/)

### MicroPython 예제

```python
# ESP32에서 LED 깜빡이기
from machine import Pin
from time import sleep

led = Pin(2, Pin.OUT)

while True:
    led.on()
    sleep(1)
    led.off()
    sleep(1)
```

---

## 🔵 Rust

### 왜 Rust인가?

Rust는 **메모리 안전성**과 **제로 코스트 추상화**를 제공하는 현대적 시스템 프로그래밍 언어입니다.

### 장점
- **메모리 안전성** - 버퍼 오버플로우, 댕글링 포인터 방지
- **동시성 안전성** - 데이터 레이스 컴파일 타임 방지
- **제로 코스트 추상화** - 높은 수준의 추상화, C만큼 빠름
- **강력한 타입 시스템**

### 임베디드 Rust 생태계

- **`embedded-hal`** - 하드웨어 추상화 레이어
- **`cortex-m`** - ARM Cortex-M 지원
- **`rtic`** - Real-Time Interrupt-driven Concurrency
- **`embassy`** - 비동기 임베디드 프레임워크

### 학습 자료

#### Rust 기초 📘
- **책**: "The Rust Programming Language" (The Book)
- **온라인**: [Rust by Example](https://doc.rust-lang.org/rust-by-example/)

#### 임베디드 Rust 🔗💎
- [The Embedded Rust Book](https://docs.rust-embedded.org/book/)
- [Awesome Embedded Rust](https://github.com/rust-embedded/awesome-embedded-rust)
- [Discovery Book - STM32F3](https://docs.rust-embedded.org/discovery/)

### Rust 예제

```rust
// STM32에서 LED 깜빡이기
#![no_std]
#![no_main]

use cortex_m_rt::entry;
use stm32f4xx_hal::{pac, prelude::*};

#[entry]
fn main() -> ! {
    let dp = pac::Peripherals::take().unwrap();
    let gpioa = dp.GPIOA.split();
    let mut led = gpioa.pa5.into_push_pull_output();

    loop {
        led.set_high();
        cortex_m::asm::delay(8_000_000);
        led.set_low();
        cortex_m::asm::delay(8_000_000);
    }
}
```

---

## 🔵 Zig

### Zig란?

Zig는 C를 대체하기 위해 설계된 **현대적**, **간단한** 시스템 프로그래밍 언어입니다.

### 특징
- **명시적 메모리 관리** - 숨겨진 할당 없음
- **컴파일 타임 코드 실행**
- **C와의 상호운용성** - C 코드를 직접 import
- **크로스 컴파일** - 쉬운 타겟 전환

### 학습 자료 🔗

- [Zig Official Documentation](https://ziglang.org/documentation/master/)
- [MicroZig - Embedded Zig](https://github.com/ZigEmbeddedGroup/microzig)
- [Zig Embedded Group](https://github.com/ZigEmbeddedGroup)

### Zig 예제

```zig
// STM32에서 LED 깜빡이기
const microzig = @import("microzig");
const led_pin = microzig.Pin("PA5");

pub fn main() void {
    led_pin.setDirection(.output);

    while (true) {
        led_pin.write(.high);
        microzig.delay(1000);
        led_pin.write(.low);
        microzig.delay(1000);
    }
}
```

---

## 언어 선택 가이드

| 언어 | 사용 케이스 | 학습 곡선 | 산업 채택 |
|------|-----------|---------|---------|
| **C** | 범용, 임베디드 표준 | 중간 | ⭐⭐⭐⭐⭐ |
| **C++** | 복잡한 시스템, OOP | 가파름 | ⭐⭐⭐⭐ |
| **Assembly** | 부팅 코드, 최적화 | 매우 가파름 | ⭐⭐ |
| **Python** | 테스트, 스크립팅, 프로토타입 | 쉬움 | ⭐⭐⭐ |
| **Rust** | 안전 중시 시스템 | 가파름 | ⭐⭐ (증가 중) |
| **Zig** | 모던 시스템 프로그래밍 | 중간 | ⭐ (신생) |

## 추천 학습 순서

### 초보자
1. **C 언어 마스터** - 모든 것의 기초
2. **Assembly 기초** - 하드웨어 이해
3. **Python** - 테스트 자동화

### 중급자
4. **C++** (필요 시) - 대규모 프로젝트
5. **Rust** (선택) - 최신 기술

### 실용적 조언

1. **C는 필수** - 임베디드의 공통 언어
2. **한 번에 하나씩** - 깊이 있게 학습
3. **프로젝트로 학습** - 이론만으로는 부족
4. **읽기 vs 쓰기** - 다른 사람의 코드를 많이 읽으세요
5. **표준 준수** - MISRA C, CERT C 등의 코딩 표준

---

**다음 단계**: [프로그래밍 기본](Programming-Fundamentals) | [마이크로컨트롤러](Microcontrollers) | [디버깅](Debugging)
