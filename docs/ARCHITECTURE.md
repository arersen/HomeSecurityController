# Архітектура — Home Security Controller (Raspberry Pi 5)

Блок-схеми всього проєкту: залізо → ядро → демон → потоки → автомат → завантаження → збірка.
Діаграми — Mermaid (рендеряться в Obsidian і на GitHub).

---

## 1. Залізо й інтерфейси

```mermaid
flowchart LR
    subgraph PI["Raspberry Pi 5"]
        SOC["BCM2712<br/>4× Cortex-A76<br/>watchdog (PM)"]
        RP1["RP1 (через PCIe)<br/>GPIO · SPI0 · I2C1 · UART"]
        SOC <-- PCIe --> RP1
    end

    RC522["RFID RC522<br/>MIFARE 13.56 МГц"]
    SHT["SHT3x<br/>T / RH"]
    RADAR["Радар RCWL-0516"]
    BUZ["Зумер (активний)<br/>через транзистор"]
    TL["Світлофор R / Y / G"]

    RP1 -- "SPI0: SCK 23, MOSI 19, MISO 21, CE0 24" --> RC522
    RP1 -- "GPIO25 (пін 22): RST, active-low" --> RC522
    RP1 -- "I2C1: SDA 3, SCL 5 · адреса 0x44" --> SHT
    RADAR -- "GPIO27 (пін 13): OUT, вхід" --> RP1
    RP1 -- "GPIO17 (пін 11): вихід" --> BUZ
    RP1 -- "GPIO22 / 26 / 23 (піни 15 / 37 / 16)" --> TL
```

---

## 2. Шари ПЗ: від `main.c` до заліза

```mermaid
flowchart TB
    subgraph USER["userspace: security_daemon"]
        MAIN["main.c<br/>CLI + автомат доступу"]
        subgraph CORE["core/"]
            EV["events.c<br/>черга подій"]
            LOG["logger.c<br/>потік-логер"]
            CS["card_store.c<br/>cards.db"]
            WD["watchdog.c"]
        end
        subgraph DRV["драйвери периферії"]
            RC["spi/rc522.c"]
            SH["i2c/sht3x.c + i2c.c"]
            GP["gpio/gpio.c"]
            RA["gpio/radar.c"]
            BU["gpio/buzzer.c (FSM)"]
            TLc["gpio/traffic_light.c"]
        end
        GPIOD["libgpiod v1"]
    end

    subgraph KERNEL["ядро Linux (Buildroot)"]
        SPIDEV["spidev → /dev/spidev0.0"]
        I2CDEV["i2c-dev → /dev/i2c-1"]
        GPIOCH["gpiochip (RP1) → /dev/gpiochip0"]
        WDT["bcm2835-wdt → /dev/watchdog"]
        FS["ext4 → /etc, /var/lib"]
    end

    HW["Залізо: RP1, BCM2712, SD-картка"]

    MAIN --> EV --> LOG
    MAIN --> CS
    MAIN --> WD
    MAIN --> RC & SH & RA & BU & TLc
    RA & BU & TLc --> GP --> GPIOD
    RC -- "ioctl SPI_IOC_MESSAGE" --> SPIDEV
    RC -- "RST" --> GP
    SH -- "read / write, ioctl I2C_SLAVE" --> I2CDEV
    GPIOD -- "ioctl" --> GPIOCH
    WD -- "ioctl WDIOC_KEEPALIVE, write 'V'" --> WDT
    LOG -- "fprintf + fflush" --> FS
    CS -- "tmp + rename" --> FS
    SPIDEV & I2CDEV & GPIOCH & WDT & FS --> HW
```

---

## 3. Потоки, черга, сигнали

```mermaid
flowchart LR
    subgraph PROC["процес security_daemon"]
        subgraph T1["головний потік (кожні 20 мс)"]
            LOOP["access_control()<br/>опитує периферію,<br/>автомат станів"]
        end
        Q[("event_queue<br/>кільцевий буфер 256<br/>mutex + condvar")]
        subgraph T2["потік-логер"]
            LG["logger_main()<br/>pop (таймаут 500 мс)<br/>→ запис рядка"]
        end
        LOOP -- "emit/push<br/>неблокуючий,<br/>повно → dropped++" --> Q
        Q -- "pop<br/>копія події під mutex" --> LG
    end

    FILE[("/var/lib/security_daemon/<br/>security.log")]
    LG -- "fprintf + fflush<br/>(поза mutex)" --> FILE

    SIGTERM(["SIGTERM / SIGINT<br/>S99 stop"]) -. "g_running = 0" .-> LOOP
    SIGHUP(["SIGHUP<br/>S99 reload"]) -. "g_reload = 1<br/>→ перечитати cards.db" .-> LOOP
    LOOP -- "kick раз на 1 с" --> WDOG["/dev/watchdog<br/>10 с без kick → reboot"]
```

---

## 4. Один оберт головного циклу

```mermaid
flowchart TB
    A(["while g_running"]) --> B{"минула 1 с<br/>з останнього kick?"}
    B -- так --> B1["watchdog_kick()"] --> C
    B -- ні --> C{"g_reload?"}
    C -- так --> C1["card_store_load()<br/>emit DB_RELOAD"] --> D
    C -- ні --> D["buzzer_ctl_tick(now)"]
    D --> E{"минула 60 с?"}
    E -- так --> E1["sht3x read<br/>emit SENSOR"] --> F
    E -- ні --> F["switch(state)<br/>LOCKED / UNLOCKED / PASSING"]
    F --> G["sleep_ms(20)"] --> A
```

---

## 5. Автомат станів контролю доступу

```mermaid
stateDiagram-v2
    [*] --> LOCKED
    LOCKED --> UNLOCKED: своя картка · GRANTED · зелений · 1 біп
    LOCKED --> LOCKED: чужа картка · DENIED · 10 біпів
    UNLOCKED --> PASSING: радар = 1 · PASSAGE_START · жовтий
    UNLOCKED --> LOCKED: 15 с без руху · UNLOCK_TIMEOUT · червоний · біп
    PASSING --> PASSING: радар = 1 → оновити last_motion
    PASSING --> LOCKED: рух відсутній ≥ 1.2 с · PASSAGE_END · червоний · біп
    LOCKED --> ALARM: рух без картки > 2 с · INTRUSION
    ALARM --> ALARM: чужа картка · DENIED
    ALARM --> LOCKED: дозволена картка · ALARM_OFF · 2 біпи
    UNLOCKED --> ALARM: T > 50 °C · OVERHEAT
    PASSING --> ALARM: T > 50 °C · OVERHEAT
```

Опитування у `LOCKED`: RC522 — раз на 120 мс (кожне опитування без картки ≈ SPI + до 25 мс таймауту чипа), радар — щотіка.

---

## 6. Зумер — неблокуючий автомат

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> ON: buzzer_ctl_start(count, on, off) · лінія = 1, next = now + on
    ON --> OFF: tick, now ≥ next, remaining > 0 · лінія = 0, next = now + off
    ON --> IDLE: tick, now ≥ next, remaining = 0 · лінія = 0
    OFF --> ON: tick, now ≥ next · remaining--, лінія = 1
```

Точність перемикань = період циклу (20 мс).

---

## 7. Читання картки RC522 (ISO 14443A)

```mermaid
sequenceDiagram
    participant D as security_daemon
    participant R as RC522 (SPI)
    participant C as Картка
    D->>R: reg_write: FIFO + Transceive
    R->>C: REQA (0x26, 7 біт)
    C-->>R: ATQA (2 байти)
    D->>R: ANTICOLLISION 0x93 0x20 (+ відомі біти, NVB)
    R->>C: передає в ефір
    C-->>R: UID (4 байти) + BCC
    Note over D,R: колізія → REG_COLL дає позицію,<br/>дописуємо біт, повтор (≤ 33 ітерацій)
    D->>R: SELECT 0x93 0x70 + UID + BCC + CRC_A
    R->>C: передає в ефір
    C-->>R: SAK
    Note over D: UID → card_store_find() → GRANTED / DENIED
    D->>R: HLTA 0x50 0x00 + CRC
    R->>C: передає в ефір
    Note over C: HALT: не відповідає на REQA,<br/>доки не вийде з поля
```

Кожен `reg_read`: `tx = [адреса|0x80, 0x00]`, відповідь у `rx[1]` — одна транзакція `ioctl(SPI_IOC_MESSAGE)` під одним CE0.

---

## 8. Завантаження: від живлення до демона

```mermaid
flowchart TB
    P(["живлення"]) --> EE["EEPROM-bootloader Pi 5<br/>(на платі)"]
    EE --> FAT["SD p1 (FAT 32 МБ)<br/>config.txt"]
    FAT --> K["kernel=Image (Buildroot)<br/>+ bcm2712-rpi-5-b.dtb<br/>+ dtparam spi=on, i2c_arm=on"]
    K --> CMD["cmdline.txt<br/>root=/dev/mmcblk0p2"]
    CMD --> KR["ядро: драйвери з DT<br/>spidev, i2c-dev, RP1 gpio, bcm2835-wdt"]
    KR --> ROOT["монтує p2 (ext4 120 МБ)<br/>rootfs Buildroot"]
    ROOT --> INIT["/sbin/init = BusyBox (PID 1)<br/>/etc/inittab"]
    INIT --> SYS["::sysinit: mount, rcS"]
    SYS --> RCS["rcS: /etc/init.d/S??* start<br/>за алфавітом"]
    RCS --> S99["S99security-daemon<br/>hwclock -s, env,<br/>start-stop-daemon -b -m"]
    S99 --> DMN["security_daemon<br/>черга + логер → RC522 → STARTUP"]
```

---

## 9. Життєвий цикл сервісу і watchdog

```mermaid
flowchart LR
    RUN["security_daemon<br/>працює, kick раз на 1 с"]
    RUN -- "S99 stop → SIGTERM" --> CLEAN["гасить GPIO,<br/>SHUTDOWN у журнал,<br/>magic close 'V'"] --> STOPPED["зупинено,<br/>reboot немає"]
    RUN -- "S99 reload → SIGHUP" --> RELOAD["перечитати cards.db<br/>DB_RELOAD"] --> RUN
    RUN -- "kill -9 / падіння /<br/>зависання циклу" --> NOKICK["kick припинились"]
    NOKICK -- "10 с" --> RESET["апаратний таймер SoC<br/>→ reset плати"]
    RESET --> BOOT["завантаження<br/>(схема 8)"] --> RUN
```

---

## 10. Збірка й розгортання

```mermaid
flowchart LR
    subgraph HOST["ПК (WSL)"]
        BR["Buildroot<br/>make"]
        BR --> IMG["output/images/<br/>Image, *.dtb, rootfs.ext4, sdcard.img"]
        BR --> TC["output/host/<br/>aarch64-linux-gcc + toolchainfile.cmake"]
        SRC["HomeSecurityController<br/>CMake"] --> BIN["security_daemon<br/>ELF aarch64"]
        TC --> BIN
        BIN --> DEP["scripts/deploy.sh<br/>(target deploy)"]
    end
    subgraph BOARD["Raspberry Pi 5"]
        UB["/usr/bin/security_daemon"]
        INITD["/etc/init.d/S99security-daemon"]
        LIB["/usr/lib/libgpiod.so"]
        DB["/etc/security_daemon/cards.db (0600)"]
        RTC["час → RTC (hwclock -w)"]
    end
    IMG -- "SD-картка" --> BOARD
    DEP -- "ssh / scp" --> UB & INITD & LIB & DB & RTC
```
