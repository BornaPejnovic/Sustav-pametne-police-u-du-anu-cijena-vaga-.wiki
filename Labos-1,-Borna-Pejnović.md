# Upravljanje LED Signalizacijom putem Vanjskih i Timer Prekida te PIR Senzora na Arduino Platformi

## 1. Opis sustava

Sustav koristi Arduino mikrokontroler za upravljanje LED signalizacijom na temelju događaja koje generiraju korisnički ulazi (tipkala), senzor pokreta (PIR) i vremenski prekid (timer).  
Glavna funkcionalnost uključuje upravljanje LED diodama kao reakciju na pritisak tipke ili detekciju pokreta, pri čemu se koristi više vrsta prekida (vanjski i tajmerski) radi brze i učinkovite reakcije bez potrebe za kontinuiranim nadgledanjem ulaza unutar glavne petlje programa.

Sustav koristi tri prekida:
- Dva vanjska prekida aktivirana pritiskom na tipkala,
- Jedan prekid aktiviran senzorom pokreta (PIR),
- Te vremenski prekid pomoću Timer1 modula koji generira prekid svake sekunde.

---

## 2. Funkcionalnosti

### 2.1. Rukovanje prekidima tipkala

- Tipke su spojene na pinove **2 (INT0)** i **3 (INT1)**.
- Kada korisnik pritisne jednu od tipki, generira se prekid i postavlja odgovarajuća zastavica (`button1Pressed` ili `button2Pressed`).
- U glavnoj petlji (`loop()`), kada je zastavica aktivna, uključuje se ili isključuje pripadajuća LED dioda i ispisuje se poruka na serijskom monitoru.

### 2.2. Rukovanje PIR senzorom

- PIR senzor je spojen na digitalni pin **18** i koristi **RISING** rub za aktivaciju prekida.
- Kada se detektira kretanje, postavlja se zastavica `motionDetected`.
- U `loop()` funkciji, LED1 se pali na 5 sekundi i ispisuje se poruka u serijskom monitoru.

### 2.3. Rukovanje tajmerom

- Timer1 je konfiguriran u **CTC modu** s prescalerom 1024.
- Generira prekid **svake sekunde**.
- Prilikom svakog prekida, ispisuje se poruka „**Timer prekid - 1 sekunda prošla**“ putem serijske komunikacije.

### 2.4. Upravljanje prekidima i sinkronizacija

- Korištenjem `cli()` i `sei()` onemogućuju se prekidi tijekom pristupa dijeljenim varijablama, što osigurava stabilnost sustava.

### 2.5. Signalizacija događaja

- **LED1** reagira na tipku 1 i PIR senzor.
- **LED2** reagira na tipku 2.
- LED diode pružaju vizualni prikaz događaja.

### 2.6. Serijska komunikacija

- Sve bitne informacije ispisuju se preko **Serial Monitor-a** brzinom od **9600 bps**, što olakšava dijagnostiku.

---

## 3. Funkcionalni zahtjevi

| ID    | Opis |
|-------|------|
| FR-1  | Sustav mora reagirati na pritisak tipke 1 (INT0) i prebaciti stanje LED1. |
| FR-2  | Sustav mora reagirati na pritisak tipke 2 (INT1) i prebaciti stanje LED2. |
| FR-3  | Sustav mora reagirati na signal s PIR senzora i upaliti LED1 na 5 sekundi. |
| FR-4  | Sustav mora generirati vremenski prekid svake sekunde i ispisivati poruku na serijskom monitoru. |
| FR-5  | Sustav mora koristiti vanjske prekide za trenutno prepoznavanje korisničkih i senzorskih ulaza. |
| FR-6  | Sustav mora izbjegavati konflikte u ISR funkcijama pomoću zastavica i upravljanja prekidima (`cli()`/`sei()`). |
| FR-7  | Sustav mora koristiti serijsku komunikaciju za praćenje rada sustava u realnom vremenu. |
| FR-8  | LED diode moraju pružiti jasnu vizualnu povratnu informaciju o događajima. |

---

## 4. Zaključak

Ovaj projekt demonstrira učinkovito upravljanje višestrukim vrstama prekida na Arduino platformi za upravljanje LED signalizacijom.  
Vanjski i timer prekidi omogućuju brzu reakciju na događaje bez opterećenja glavne petlje. Sustav je stabilan, responzivan i jednostavan za proširenje s dodatnim funkcionalnostima poput sleep modova ili dodatnih senzora.
