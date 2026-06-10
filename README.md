# OBSW-Power Supply

Power Supply Module zaprojektowany na potrzeby zasilania FlatSat’a. Projekt umo¿liwia niezale¿ne sterowanie i monitorowanie 16 wyjœæ zasilaj¹cych 5V z zabezpieczeniami nadpr¹dowymi i zwarciowymi.

## Opis projektu

G³ównym zadaniem jest rozdzielenie g³ównego zasilania na wiele mniejszych, kontrolowanych kana³ów. Uk³ad oparty jest na mikrokontrolerze **STM32F401**, który zarz¹dza poszczególnymi liniami zasilania oraz umo¿liwia komunikacjê przez **USB-C**. Za zabezpieczenie ka¿dej linii odpowiadaj¹ eFuse’y **TPS259570**.

### G³ówne cechy:
* **Wejœcie zasilania:** zasilacz 5V/60A. P³ytka zabezpieczona jest bezpiecznikiem wejœciowym **20A**.
* **Iloœæ wyjœæ:** 16 niezale¿nych kana³ów:
  * 14x wyjœcie 5V / **1A** 
  * 2x wyjœcie 5V / **3A** 
* **Zabezpieczenia (eFuse):** Ka¿dy kana³ chroniony przed zwarciem i przeci¹¿eniem.
* **Sterowanie:** * Rêczne: Dedykowany przycisk dla ka¿dego wyjœcia.
  * Zdalne: Poprzez port USB-C.
* **Wymiary PCB:** 86 mm x 260 mm.

## Hardware 

PCB sk³ada siê z 4 warstw:

* **F.Cu (Top):** Sygna³y, monta¿ komponentów, lokalne wylewki masy/zasilania (odprowadzanie ciep³a).
* **In1.Cu:** Wewnêtrzna warstwa przeznaczona na p³aszczyznê masy (GND).
* **In2.Cu:** Wewnêtrzna warstwa przeznaczona na g³ówn¹ sieæ dystrybucji zasilania (`5V_IN`).
* **B.Cu (Bottom):** Prowadzenie œcie¿ek sygna³owych niemieszcz¹cych siê na warstwie górnej.


