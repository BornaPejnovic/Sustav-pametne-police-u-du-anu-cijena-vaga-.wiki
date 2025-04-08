# Upravljanje potrošnjom energije uz buđenje iz sleep moda

## 1. Opis sustava

Sustav koristi funkcionalnosti mikrokontrolera za prelazak u niskopotrošni način rada (sleep mode) te se budi putem eksternog prekida (tipkalo) ili putem watchdog timera. Vizualni indikator (LED) signalizira aktivnost sustava.

## 2. Funkcionalnosti

### 2.1. Upravljanje LED indikatorom

- Sustav inicijalno signalizira aktivnost tako što LED dioda trepće 5 sekundi.
- LED se pali i gasi svakih 500 ms u petlji.

### 2.2. Upravljanje potrošnjom energije

- Nakon inicijalne aktivnosti, mikrokontroler prelazi u sleep mode koristeći `LowPower` biblioteku.
- Tijekom sleep moda isključeni su ADC i BOD moduli radi dodatne uštede energije.

### 2.3. Rukovanje eksternim prekidom (tipkalo)

- Na pin 2 (INT0) spojeno je tipkalo s internim pull-up otpornikom.
- Pritiskom na tipkalo generira se eksterni prekid koji budi mikrokontroler iz sleep moda.
- ISR rutinu `wakeUp()` koristi se za postavljanje zastavice za nastavak izvođenja glavne petlje.

### 2.4. Rukovanje watchdog timerom

- Watchdog timer koristi se za periodično buđenje svakih 8 sekundi.
- `LowPower.powerDown(SLEEP_8S, ...)` koristi interni WDT za buđenje bez definiranja vlastitog ISR-a.
- Ako se tipkalo ne pritisne, sustav se automatski budi svakih 8 sekundi kako bi provjerio stanje.

## 3. Funkcionalni zahtjevi

| ID    | Opis                                                                                     |
|-------|-------------------------------------------------------------------------------------------|
| FR-1  | Sustav mora signalizirati aktivnost treptanjem LED diode tijekom 5 sekundi.              |
| FR-2  | Nakon inicijalne aktivnosti, mikrokontroler mora prijeći u sleep mode.                   |
| FR-3  | Sleep mode mora biti realiziran s isključenim ADC i BOD modulima.                        |
| FR-4  | Tipkalo spojeno na INT0 mora generirati eksterni prekid za buđenje mikrokontrolera.      |
| FR-5  | Mikrokontroler se mora moći probuditi automatski svakih 8 sekundi putem watchdog timera. |
| FR-6  | `LowPower` biblioteka mora biti korištena za upravljanje sleep modom i buđenjem.         |
| FR-7  | ISR rutine ne smiju biti redefinirane ako su već definirane u bibliotekama.              |

## 4. Oprema i alati

- Arduino Uno ili kompatibilna pločica
- Tipkalo spojeno na pin 2 (INT0)
- LED dioda na pinu 13
- LowPower biblioteka: [https://github.com/rocketscream/Low-Power](https://github.com/rocketscream/Low-Power)
- Arduino IDE ili PlatformIO

## 5. Primjena

Ovaj primjer može se koristiti kao osnova za:
- IoT uređaje na bateriju
- Senzorske sustave s povremenim buđenjem
- Aplikacije gdje je bitna štednja energije

---

