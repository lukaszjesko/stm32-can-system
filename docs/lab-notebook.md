moje notatki

## 2026-09-30

trzy rzeczy: 
- adapter usb-can - wpinam w laptopa, może podłuchiwać magistralę i sam nią nadawać 
- węzeł j1939 - własny sterownik, zasialam 24V, dostaje rozkazy np włącz wyjście 1, mierzy prąd i przy zwarciu się wyłącza się wyjście, wezeł działa dalej i głasza błąd po can, co 0,1s melduje swój stan 
- komputer z linuksem(maszyna wirtualna)

HSI 16Mhz - wewnętrzny oscylator RC, generator zegara zbudowany z rezystora i kondensatora  
PLL - 170 MHz -  pll mnoży częstotliwość zegara 170 MHz to max 
HSI - 48 osobny zegar 48 Mhz dla USB 

do can między dwoma ukłądami HSE 24MHZ - kwarc X3 na nucleo 

Kod ma trzy warstwy, jedna pod drugą:

BSP_LED_Toggle(LED_GREEN)                   ← BSP: "która dioda na płytce"
 └ HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5)    ← HAL: "który pin"
    └ GPIOA->BSRR = ...                     ← rejestry: zapis do sprzętu

BSP → HAL → rejestry; toggle przez ODR i BSRR, bo BSRR zmienia tylko wskazane bity jednym zapisem


## 2026-10-01
- printf przez UART

breakpoint - punkt zatrzymania, zatrzymanie procesora a danej lini i oglądanie wartości zmiennych 

printf("hello")

printf("hello")                        ← kod
 └ _write()                            ← syscalls.c:80, dzieli tekst na znaki
    └ __io_putchar()                   ← BSP, stm32g4xx_nucleo.c:576, gotowe od CubeMX
       └ HAL_UART_Transmit()           ← HAL wysyła 1 bajt
          └ LPUART1 → pin PA2 (TX)     ← sprzęt STM32
             └ ST-LINK → USB → COMx    ← UM2505, rozdz. 7.6.5, str. 24
                └ PuTTY na laptopie

UART - łącze szeregowe, bity idą jeden po drugim, bez osobnego sygnału zegara 

stdio.h (standard input/output) zawiera deklarację printf: informację dla kompilatora, jak wygląda ta funkcja i co przyjmuje.

uint32_t - u unsigned int 32 bity czyli 4 bajty wybieramy 32 bity o cortex-m4 procesor 32 bitowy i taki rozmiar przetwarza najszybciej 

hello %lu\r\n - tekst formatujący 
%lu - long unsigned 
\r - carriage return - cofa kursor na początek lini 
\n przenosi kursor linię niżej 


ctr- b - build 

1. preprocesor wkleja pliki z  #include 
2. komilator zamienia .c na ARM .o kod maszynowy 
3. linker skleja w jeden plik 

## 2026-10-02
projekt 02-can-loopback 

w cube mx nowy projket
Connectivity → FDCAN1  - odpowiada za komunikację CAN, domyślnie wszystkie wyłączone żeby oszczędzać prąd, activate daje procesorowi znać że używamy do komunikacji can

internal loopback - gadanie do lustra - procesor nie ma wypuszczać sygnału na zewnątrz do kabli tylko zawracać do środka 
FDCAN1_TX i FDCAN1_RX na zielono tx wysyła dane, rx odbiera, 
(PA11 , PA12) - używane do komunikacji USB w STM32 


CUBEMX prędkość 250kbit/s 
fd can 170Mhz - prędkość zegara CAN w MHz - z niego ustawia się długość jednego bity 

prescaler 17 dzieli zegar 
170 MHZ / 17  = 10 Mhz 
jeden takt to kwant czasu tq i trwa 100 ns

przy 250 kbit/s bit trwa 4 us czyli 40 kwantów

clock divider - devide by 1 - caly surowy syngnał z procesora 170 Mhz 
nominal prescaler - 17  
dlaczego? -  zegar 170 MHz trzeba zmniejszyć do 250 000 bitów na sekundę. 170 MHz / 17 = 10 MHz. Z okrągłych 10 MHz łatwo wyliczyć resztę: na jeden bit przypada dokładnie 40 taktów. 

każdy węzeł na magistal CAN musi mieć ustawioną tę samą prędkość 
prędkość CAN ustawia się dzieląc zegar kontrolera, wszystkie węzły musza mieć tą samą predkość i podobny czas próbkowania 
Punkt próbkowania to moment w trakcie bitu, w którym kontroler sprawdza, czy linia jest w stanie 0 czy 1.

ramka CAN ---------------
- ID - mówi co jest w ramce - prędkość silnika, nie jest adresem urządzenia
im mniejsze ID tym wyższy priorytet na magistrali

can ma 11 bitowe ID , J1939 29-bitowe 

- DLC liczba bajtów dancych od 0 do 8 

- dane to 0 - 8 bajtów 

C:

- FDCAN_TxHeaderTypeDef 


to struktura, czyli jakby formularz z polami. Wypełniasz go, a HAL na tej podstawie buduje ramkę. 
do środka dostajemy się przez kropkę 

- uint8_t txData[8] to tablica: 8 bajtów jeden po drugim. txData[0] to pierwszy bajt.
- 0x przed liczbą oznacza zapis szesnastkowy (hex). W CAN ID i dane zapisuje się prawie zawsze w hex.

FDCAN_TxHeaderTypeDef txHeader; to formularz ramki do wysłania,
FDCAN_RxHeaderTypeDef rxHeader; to formularz do którego HAL wpisze dane ramki 

Tx = Transmit, rx receive 

HAL - hardware abstraction layer, biblioteka gotowych funkcji od ST, zamiast samemu pisać wartości rejestrów wywołuję funkcję, 

BSP - > HAL -> rejestry 
wpisywanie wartości do formularza np. - txHeader.Identifier = 0x123;

co oznacza: 
txHeader.Identifier = 0x123; - nadaje identyfikator o wartości 123 w szesnastkowym, określa priorytet w przypadku kolizji na kablu 
txHeader.IdType = FDCAN_STANDARD_ID; - ustawia długość id na standard - 11 

txHeader.TxFrameType = FDCAN_DATA_FRAME; - definiuje jako ramkę z danymi 
txHeader.DataLength = FDCAN_DLC_BYTES_8; - określa dlc data length code na 8 bajtó ( maksymalny rozmiar danych dla klasycznego standardu CAN)

ctr shift f wyrównuje 
## 2026-10-03
putty pokazuje tekst przychodzący przez com 

nucleo wysyła znaki putty, wyświetla 
Speed:  115200. To prędkość w bitach na sekundę 

Breakpoint zatrzymuje procesor na wybranej linijce.
Wtedy przez swd (te same przewody co od wgrywania projeku) można podejrzeć pjakie wartości mają zmiennne w pamięci 

## 2026-10-04
BSP_LED_Toggle(LED_GREEN) - zmienia stan LED 
printf("hello %lu\r\n", licznik); - %lu podstawia licznik, r - carriage return kursor na początek ekranu, n line feed nowa linia 

cubemx generuje inicjalizację (zegary piny, UART) ja piszę logikę pętli głownej 
UART - kabel transmisyjny - 
tx transmit - procesor nadaje    Universal Asynchronous Receiver-Transmitter - asynchroniczny bo brak osobnego kabla z zegarem

rx receive 
ćwiczeni dioda zapala się 5 razy w ciągu sekudnyd 
HAL_DELAY() przyjmuje w ms 
1000ms / 5 = 200ms ale że BSP_LED_Toggle(LED_GREEN) gdy dioda świeci to gasi, a jak zgaszona to zapala 
200/2 = 100ms 

BSP_LED_Toggle(LED_GREEN);
HAL_Delay(100);

BSP_PB_GetState(BUTTON_USER)
Bada stan pinu przycisku i zwraca wynik jako liczbę całkowitą: 0 albo 1

02-can-loopback
cubemx skonfigurował FDCAN1 ale nie włączył, żeby włączyć - HAL_FDCAN_Start(&hfdcan1);

w while 
HAL_FDCAN_AddMessageToTxFifoQ(&hfdcan1, &txHeder, txData) - wkłada do koljeki nadawczej TxFifo i kontroler sam wysyła

 & (przed hfdcan1 i txHeader) oznacza adres zmiennej, czyli informację, gdzie leży w pamięci
 Funkcja nie dostaje kopii całego „formularza”, tylko wskazanie, gdzie go znaleźć.

  hfdcan1 to uchwyt (handle), struktura opisująca kontroler FDCAN1, którą CubeMX zadeklarował w linii 45

  Pętla while (1) obraca się miliony razy na sekundę. Kolejka nadawcza CAN (tzw. Tx FIFO) ma miejsce tylko na 3 ramki naraz
  Bez opóźnienia procesor zapycha kolejkę w ułamku milisekundy i natychmiast zaczyna sypać błędem TX error

## 2026-10-05
  w stm32 jest wbudowany konroler CAN, bity normalnie wychodzą punem tx do transceivera a stamtąd do innych urządzeń, na razie nie ma transceivera (układu który zamnienia a je na napięca na kablu CAN) i stamtąd do innych urządzeń 


while (1)

  {


	  status = HAL_FDCAN_AddMessageToTxFifoQ(&hfdcan1, &txHeader, txData);
	  if (status != HAL_OK){
		  printf("TX error\r\n");
	  }else{
		  printf("TX ok\r\n");        HAL_OK - ramka trafiła do kolejki nadawczej 
	  }
	  HAL_Delay(1000);

    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }

## 2026-10-06
txData - TxFIFO - kontroler FDCAN (osobny układ wewnątrze stm3, odbera sam ramki i odkłada do Rx FIFO0 procesor w tym czasie czeka HAL_Delay) - loopback - filtr  - rx FIFO0 - rxHeader + rxData

HAL_FDCAN_GetRxFifoFillLevel(&hfdcan1, FDCAN_RX_FIFO0) - podaje poziom zapełnienia od &hfdcan1 - stm32g432 ma tylko Fdcan1 ale większe mają jeszcze kilka, dlatego każd  funkcja dostaje handle 
FDCAN_RX_FIFo0 - mówi o którą kolejkę pytam 
są FIFO0 i FIFO1,

status = HAL_FDCAN_GetRxMessage(&hfdcan1, FDCAN_RX_FIFO0, &rxHeader, rxData);

getrxmessage - hfdcan1 - któy kontroler fcdan_rx_fifo0 która kolejka, rxheader - adres formularza do kótrego zapisze fo którego HAL zpaisze, rxData - adres tablicy 
status = HAL_FDCAN_GetRxMessage


printf("RX id=0x%lX data=%02X...%02X\r\n", rxHeader.Identifier, rxData[0], rxData[7]);
 rxHeader.Identifier: kropka oznacza „wejdź do pola struktury” To ID odebranej ramki, które HAL wpisał
   %lX wypisuje liczbę w hex, l = long, bo ID jest typu uint32_t
   %02X wypisuje bajt w hex, zawsze 2 cyfry (0 = dopełnij zerem). Bez tego 0x05 wyświetliłoby się jako 5.

    %02 mówi tylko „2 cyfry, dopełnij zerem”. Brakuje litery, która mówi, jak wypisać liczbę (X = hex)


     ID ustala też priorytet: gdy dwa urządzenia nadają naraz, wygrywa mniejsze ID. Ten mechanizm nazywa się arbitraż

Putty wyświetla identyfikator id ramki w systemie szesnastkowym oraz pierwszą i ostatnią wartość z ramki, sprawdza też czy przenoszenie ramki się udało - jeśli się udało zapala się led 

## 2026-10-07

txHeader.Identifier = 0x123;
can id - identyfikator ramki, co to za wiadomość i ustala priorytet, mniejsze ID ma dostęp do magistrali, standardowe ID 11 bitów, 

https://github.com/makerbase-mks/CANable-MKS/blob/main/Hardware/MKS%20CANable%20V2.0/MKS%20CANable%20V2.0_001%20schematic.pdf
analiza projektu
c4 połączone z vss zasialnie z zasialniem 3.3v i kondensatorem, w tym samym połączeniu CAN RX z rezystorem 
c7 podobnie zasilanie tak jak c8 do vdd, zasilanie podone na vdd vdda vret+ w połączeniu z 3 kondensatorami 100nF, 
kondensatory odsprzęglające, 

boot0 - stan niski, mikrokontroler uruchamia się w trybie norlamnym, zaczyna wykonywać kod z pamięci flash,
boot1 - stan system memory, uruchamia się program st bootlander, który pozwala wgrać nowy soft to procesora bez st lina np magistralę can 

r6 rezystor ściągający pull down trzyma boot 0 w stanie 0 


LQFP - Low-profile Quad Flat Package   7x7mm wymiar plastikowego korpusu bez nóżek 
P0.5mm to pitch, czyli rozstaw nóżek: 0,5 mm od środka do środka

## 2026-10-08
DS12589, rysunek 16
po jednym 100 nF przy każdym pinie VDD, + 1 wspólny kondenastor dla wszystkich, 

vbat zasila backup circurity w procesorze - zegar czasu rzeczywistego, kwartc rejestry zapasowe 

nrst - pin pg10 - stan 0 zatrzymyuje procesor i zerouje 

## 2026-10-12

pomiar rezystancji multimetrem, zakres 200omów
canh - canl - moduł  VP230 123omy, 
CANH - J1 moduł MCP2515 - 118 Ω
 H–L bez J1 = OL
 kwarc - 8MHz 


## 2026-10-13
nano w trybie loopback działa id200  8 bajtów w serial monitorze 
krzaczki w serial monitorze - zła prędkość
schemat: diody (PA15/PB11 jak w firmware CANable), złącze SWD, USB-C


## 2026-10-19

terminacja zmierzona - wynik 59 omów, transceivery mają wspólne GND, 
zmieniony kwarc HSI na HSE żeby oba węzły odmierzały identycznie, wewnętrzy zegar RC ma odchylenie około 1% 
ta sama prędkość 250kbit/s po obu stronach, 
dziwny zapach rozłączyłem i podłączyłem kolejno elementy, przed tym pomiar zwarć bez prądu 
STM ok, MCP ok, coś było źle podłączone 

## 2026-10-22 
odczytałem poszczególne bity z analizatora, 
nano + mcp2515 (moduł can bus ) -----  nucleo + vp 230 
nano co sekundę wysyłało 0x200 id a nucleo co sekunde 0x123 

ramka skłąda się z 
-id
-danych 
-pól kontrolnych 
0x123 < 0x200 - większy priorytet 

sof początek ramiki - pierwsze 0 po ciszy 
id 11 bitowe 
nad id jest 12 bitó bo 1 stuff bit, po 5 takich samych jest wstaiany jeden przeciwny bo przy długim ciągu nie byłoby zbocza i zegar mógły zgubić rachubę 
SOF (początek ramki) - 1 bit -  pierwsze 0 po ciszy (same 1)
 ID 11 bitów
 RTR, IDE, r0 3 bity, ide jest na 0, gdyby J1939 to byłoby 1 (0 standardowe) 
  DLC  4 bity 

rtr - ramka danych odczytanie, ideo id standardowe, r 0 zarezerwowany zawsze 0,
dlc kończy się trzema 0 
po crc-15 seqence - 1 bit crc delimiter, 0 ack slot - znaczy że ramka odberana, ack delimiter - 1, 
end of frame 7 jednynek 

## 2026-10-30 

 minimum JLCPCB to: ścieżka 0,10 mm, odstęp 0,10 mm, miedź od krawędzi 0,2 mm, pierścień wokół otworu 0,18 mm (zalecają 0,25)
 minimum clearance - najmniejszy odstęp, miedź miedź 
 copper to edge clearance - miedź tyle od krawędzi cięcia, 

  Net Classes (domyślne wartości, którymi rysuje) - tymi wartościami KiCad rysuje każdą nową ścieżkę i przelotkę
  Via 0,7 / 0,3 daje pierścień (0,7 − 0,3) / 2 = 0,2 mm, więcej niż minimum JLC 0,18

  Edge.Cuts = linia, po której fabryka frezuje (wycina) płytkę
  140 − 100 = 40 mm szerokości, 120 − 100 = 20 mm wysokości

## 2026-11-02 

zrobiony cały layout płytki, wygenerowane pliki wierceń i gerbery, przy zamówieniu przejrzałem schemat okazało się że gniazdo usb-c było o,72 mm za krawędzią płytki, poprawiłem obrys zanim płytka poszła do produkcji
płytki zamówione, DRC 0, nowe gerbery, 

## 2026-11-08
Test na 04-can-button
A: po RESET TEC/REC = 0
B: bez retransmisji CAN_H odłączony: TEC +16 na każde kliknięcie, LEC 3 (ACK), przy 128 stan error passive, TEC zatrzymuje się na 128
C: z retransmisją, przewód TX odłączony zamiast CAN_H: LEC 5 (bit0), bus-off (BO 1, TEC 248), kontroler stoi aż do RESET

brak odbiorcy to błąd ACK, TEC zatrzymuje się na 128 zepsuta własna linia TX → błąd bitu → bus-off



## 2026-11-09

jak będzie działał firmware węzła: 
teraz program to superpętla, w węźle też ale spraw jest więcej 

ramki miały 11-bitowe id np 0x300, w j1939 29 bitów bo trzy informacje w jednej liczbie,
[ priorytet ][ PGN = "o czym jest list" ][ adres nadawcy ]
priorytet - mniejsza liczba wygrywa arbitraż - 3 bity 
pgn - parametr group number - numer tematu np rozkaz dla wyjść 
adres nadawcy - kto psize np 0x80 np laptop albo węzeł
J1939 niesie ID - priorytet, PGN, adres nadawcy, 

addres claim - sprawdzenie obecności - nikt nie protesujte zostaje np 0x80, ktoś już ma, spór wygrywa ten z mniejszym NAME

węzeł dostaje rozkaz od laptopa - 
np bajt danych: 0b00000101   <--- >ostatni bit 1 to jest bit zero bo liczy się od tyłu 

ostatni bit nr 0 - wyjście 1 - on, bit 1 - wyjście 2 off, bit 3 - wyjście 1 on
co 100ms wysyła ramle, 


FreeRTOS - kilka minutników zamaiast jednej pętli
jak jedna sprawa czeka - HAL_DELAY to wszystko czeka

Watchdog - program działa - daje znać nic się nie dzieje 
Buss off revocery - recovery zauwwaza bus off - czeka chwiel ei podłączna kontroler z powrotem

Liczby z węzła: 
9 - 32 V - bo instalacje 12 i 24 V + zapas 
3 wyjścia x 2A - wyłączenie przy 2.5 A 
250kbit/s - 29 bit ID - tak działą J1939 
status co 100ms - 10 hz 

adress claim - po starcie węzeł ogłosza swój adres 
low side -  prosto z pinu MCU - między obciążeniem a masą, 
dioda gasząca flyback - chroni z cewki przy wyłączniu, 
przetwornica zamiast LDO, 
watchdog  - restartuje MCU gdy się zawiesi

## 2026-11-18
płytka adaptera pomiar rezystancji pomiędzy gnd a tp1 - vbus, tp4 + 3v3 i tp6 can_3v3, OL - brak połączenia, poprawnie 

Test ciągłości pomiędzy: 
TP4 - J1 pin 1 - pisk  - ta sama sieć +3v3 
TP2 - J1 pin 5 - J3 pin 3 - pisk - wszystko to GND 
J3 pin 2 - J4 pin 2 - pisk CAN_L idzie prosto do zworki 

## 2026-11-22

ćwiczenia na płytce Ć: R7, R10 (odlutowany i wlutowany ponownie), R11, Q2, D1, U2.
za dużo cyny na pierwszych lutach, potem lepiej. Bez dodatkowego topnika łatwiej,
topnik z drutu wystarcza; dodatkowy tylko do poprawek i mostków.
LED: tani miernik pokazuje OL przy Vf > ok.2 V, ale dioda świeci, więc czarna = katoda.

## 2026-11-27

Zrobiłem: druga płytka, J2, U2, R4/R5, C1/C2/C11/C12, R1, R9, D1, potem U3 i R2. Na Ć zerwana ścieżka
Po podłączeniu do pc, dioda nie świeciła, sprawdziłem napięcie na poszczególnych pinach LDO, pin 1 - 5V, pin 2 - 0V, pin 3 - 0,4V, dioda zapalała się przy docisku sondą - zimny lut na pinie 3 więc ldo był wyłączony.
Po przegrzaniu wszystkich nóżek z topnikiem na pinie 3 - 5V i dioda świeci. 
TP1 - 5V, TP4 - 3.3V 

Test ciągłości na U3 (ESD) - pin 2 połączony z masą,  pin 1 - z pinem 6, pin 3 z pinem 4, na wszystkich pisk - poprawnie polutowane


## 2026-12-03
Zrobiłem schemat blokowy węzła(power input, buck 3V3, MCU, CAN, Output x3 z jednego pliku)
05-j1939-status napisany od zera,
Nano wypisuje ramkę co 100ms z ID 98FF1080 i danymi 05 FF.. ostatni bajt to licznik który rośnie.

ID ramki składa się z 3 części - priorytetu - pgn (parametr group noumber) - SA(source adress)

Na id ramki przypada 29 bitów: bity 0 - 7 SA, 8 -25 PGN, 26 - 28 priorytet

przykładowo nasze ID ramki - 0x18FF1080
priorytet to 6 przesunięty w lewo << o 26 bitów: 

6 binarnie - 110 
przesunięcie o 26 w lewo - 26 zer= 11000000000000000000000000000

w czwórkach 0001 1000 0000… = 0x18000000
na skróty 6 x 4 = 24 = 0x18 potem 6 zer 

PGN 0xFF10 przesunięty o 8 to 0x00FF1000
SA = 0x80
suma: 0x18000000 + 0x00FF1000 + 0x80 = 0x18FF1080. Pola nie nachodzą na siebie, więc się sklejają w kodzie | operacja or 



## 2026-12-21
Pomiary:

GND - 5V test diody bez pisku gnd 3.3v bez pisku - brak zwarć
TX i RX (TP3 i TP5) - nie ma zwarcia 

3V3–GND = 8,72 kohm (przed C3–C9)

3V3 test diody z TP5 (BOOT0). Pisk przy wciśniętym SW1 - przycisk działa 
dolutowane 3 boki procesora, c3-c9, kwarc dolutowany zwykłą lutownicą, na końcu złącze
---------
Lutownie skończone
pomiary: 
test ciągłości:  GND - 3V3, GND - 5V, w obu przypadkach brak pisku 
To oznacza brak zwarcia 

Czerwona dioda led się świeci po podłączeniu do portu PC

Laptop widzi urządzenie ale nie może odczytać deksryptora

USB nie widzi bootloadera po wciśnieciu SW1 - szukam błędu, po kolei pomiar na U3, połaczenia się zgadzają 
USB dolny pin połaczenie z procesorem zgadza się

U3 prawa górna - prawa dolna pisk - zwarcie lini D+ i D- 

Nóżka 5 złącza J2 (D-) powinna piszczeć tylko z 4 nóżką procesora od dołu, piszczy też przy przyłożeniu do 3 (34, D+) - potwierdzonie zwarcia D- i D+ 
Luty procesora poprawione topnikiem nadmiar cyny zebrany plecionką, nadal zwarcie

Podczas oglądania pod mikroskopem płytki zauważyłem odrobinę cyny pomiędzy nóżkami J2 - pin 5 i 6 mogą być połączone

Zebrałem plecionką całą cynę i poprawiłem luty, ponowne pomiary - brak zwarcia 

Podłaczam ponownie adapter do PC - 
16:12:55: Windows widzi „DFU in FS Mode” (VID 0483, PID DF11). To fabryczny bootloader mojego STM32

## 2027-01-01
Utworzona maszyna wirtualna w virtualbox - Ubuntu
podłączony adapter po wpisaniu komendy lsusb wyświetla się jako ID 0483:df11 - to oznacza producenta ST a df11 to tryb dfu

wgrywam do adaptera firmware: make buduje plik .bin make flash wgrywa do adaptera i zapisuje się do adresu 0x08000000 bo to początek flash w STM32 
po wgrania bez sw1, lsusb pokazuje 16d0:117e, to CANable2, mój program nie bootloader

sprawdzam który port jest do adaptera:
ls /dev/ttyACM*
na samym początku pokazało ACM2, 
sudo slcand -o -c -s5 /dev/ttyACM2 can0 stowrzyłem interfejs, open, close żeby wyczyścić stary stan ustawiłem na port 2 

sudo ip link set can0 up 
-aktywowałem interfejs can0 
potem chciałem podejrzeć czy widać ramki na magistrali jako can0 

nic mi się nie wyświetlało, potem wpisałem ponownie ale po odłączeniu i ponownym wpisywaniu w terminalu wnie wpisałem -s5 więc adapter został na 125 kbit/s
a nucleo nadaje na 250 więc nic się nie wyświetlało

sprawdzłem po kolei zasilanie transceivera, tp6 miał 1.56 zamiast 3.3V,  
pc13 i dawało 3,29 V, (zmierzone) na lewym końcu rezystora r8
usterka musiała być dalej sprawdziłem tranzystor q2, na nóżce było napięcie 2,67 V a powinna być tam masa 0V, więc najpewniej był to zimny lut, poprawiłem topnikiem i cyną pin 2 Q2, po ponownym podłączeniu na multimetrze zobaczyłem 0V. 

po naprawie q2 dalej była cisza, więc zrobiłem ten sam test na windowsie, czyli winny nie był linuks tylko płyutka adaptera 

potem adapter adawał sam do siebie, tp5 spadało z 3v  do około 0,8 v więc transceiver dostawał sygnał, ale na liniach między can h a can l było prawie 0 V. więc sygnał prawie nie wychodził na linie
na rezystorze między liniami nie było sygnału, więc coś ginęło miedzy U4 a liniami, zmierzyłem nóżkę can_L i ścieżke do której miała być przylutowanna i były różne napięcia, okazało to się być zimum lutem, poprawiłem

ponownie podłaczyłem, o 23:05 candump can0 pokazał ramki 18FF1080 z Nucleo, 22 z rzedu bez żadnej zgubionej























