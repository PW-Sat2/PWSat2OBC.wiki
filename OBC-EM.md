This document is containing requirements for OBC EM board.

# Usage
* As substitute of OBC FM, which can be used in PC-104 stack
* ...
* ???
* (Non-)Profit!

# Requirements
* Same format and connector layout as on OBC FM board (PC-104, piggyback, UART dbg, ?)


# Design
* Processor: EFM32GG280F1024
* 48 MHz + 32.768 kHz crystal oscillators
* TPS3824-33 hardware watchdog
* EBI:
	* 1 MB SDRAM - R1LV1616RSA-5SI
	* 4 MB FLASH - S29JL032J
	* 32 kB EEPROM - AT28BV256
* 2x LCL for [TBD] SDRAM latchup protection 

# FPGA mock
* 3 GPIO as Errors[0:2] signals


# Other ICs  -> to check connections to proc
* 2x LCL - probably connected only to FPGA
* 2x current sensors
* I2C buffers
* opamp
* 


# Connectors with the same layout as on FM board
* PC-104
* Piggyback
* UART dbg

# Other connectors
* JTAG debug (probably less than 20 pins)
* watchdog select
* I2C breakout

# MCU peripherials as on FM
* UART0 - PiggyBack header
* UART1 - UART debug connector
* I2C0 - PC104 bus (41, 43)
* I2C1 - PC104 pld (21, 23)
* EBI - multiplexed, 8-bit Data, 24-bit address mode
* ADC pins TBD, on piggyback
* ACMP0 (channel 2), ACMP1 (channel 0) - SRAM1, SRAM2 currents
* GPIO:
	* TBD for power SRAM1, active high
	* TBD for power SRAM2, active high
	* PC14 enable SRAM1, active low
	* PC15 enable SRAM2, active low	
	* PF9 - watchdog kick
	* PE2, PE3 - FPGA control pins
	* PB0, PB1, PB2 - FPGA error pins
	


# (yet) random notes
* 10k pullups on I2C
* TBD x N25Q128A13ESE40x flash memories with chip selects connected to dmux
   * Removable
   * Ability to disconnect chip selected and use memories from connected PLD board

# Memory & FPGA
* `BSP_EBI_SramXPowOn` -> włączenie zasilania pamięci (PD7, PD8), na pałę do LCLa
* `BSP_EBI_SramXBufOn` -> włączenie bufora pamięci (PC14, PC15)
* `BSP_EBI_SramXFPGAOff` -> kontrola FPGA 
* EFM <-> FPGA - 8 linii danych, 24 linie adresu
* FPGA rozszerza 8 bitów w 16 i zapisuje do obu pamięci
* dostęp do zmiennej większej niż 8 bitów wymaga kilu cykli
* Jakiś task musi chodzić cały czas i sprawdzać pamięć (domyślnie: cała pamięć na jeden raz) - tak zrobimy
* ISR -> multiple errors -> reboot, bo zbyt niebezpiecznie jest kontynuować
* Wyprowadzimy wszystkie piny związane z FPGA + sygnały sterujące z RAMu na jakiś header (najlepiej kątowy na skraju płytki + zasilanie w pobliżu)
* Masa co kawałek
* Jeden jednomegowy SRAM
* Tak, żeby dało się wylutować FLASH z programem
* Przed ostatecznym wyprodukowaniem chcemy zobaczyć projekt
* LCLe do pamięci wyprowadzone na header, linie kontrolujące z OBC LCLa też na header, jak będziemy chcieli, żeby OBC kontrolował pamięć to wsadzimy zworkę
* Bez buforów
* Pomiar prądu (latchup w pamięciach) na header, tak żeby można było symulować - 2 kanały


# Złącza
## PC-104
* ważne miejsce
* 2x I2C
* 3.3V

## UART
* ważne miejsce

## Piggyback
* ważne miejsce
* V_BAT
* 3.3V
* UART
* SPI
* 13xGPIO
* Backup power domain

## Debug Header
* JTAG + SWO
* 2xI2C
* UART
* ACMP0, ACMP1 (GPIO, pomiar prądu pamięci)
* 9xGPIO (2x zasilanie pamięci, 2x enable pamięci, 2xFPGA controla, 2x FPGA errors)
* 1x GPIO (Watchdog)
* Linia resetu

## Inne
* Przycisk reset + może jeszcze jakieś
* Diody LED
* Przypięte do linii, które nie są używane


# Schemat blokowy
![block](img/OBC-EM.png)