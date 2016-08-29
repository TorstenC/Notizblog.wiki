### STM8
* 2.95 **to 5.5 V** operating voltage

**[STM8S103F3P6](STM8S103F3P6)**  
* 15 GPIOS + SWIM, kein DMA
* Siehe Threads '[µC mit 1K SRAM für 24ct](https://www.mikrocontroller.net/topic/357076#4105933)': **"Da ist ja schon ein FlipFlop teurer"**  
und '[STM8 DevBoard für 1.30$?](https://www.mikrocontroller.net/topic/369075)'

**[STM8S103K3T6](STM8S103K3T6)**
* 27 GPIOS + SWIM, kein DMA
* [ab 49ct bei AliExpress](http://www.aliexpress.com/snapshot/6816244819.html)

### STM32
* Standard operating voltage 2.40 to 3.60 V + DMA
* Siehe dazu auch '[STM32F103C8T6 1€ China-Version](https://www.mikrocontroller.net/topic/346975)'.
* STM32F0xx und STM32F1xx haben einen Unterschied bei der GPIO-Nutzung, der sich bei DMA deutlich auswirkt. Die Sonder-Situation beim STM32F1xxx ist [hier (Link)](http://www.keil.com/forum/59767/#Msg194134) gut erklärt: Der STM32F0xx kann auf die GPIOs auch im byte-/half-word mode zugreifen, der STM32F1xx nur im 32-Bit Word-Mode.

| Bezeichnung | Pins | GPIOs | Preis | SRAM | Kommentar |
|:---|:--:|:--:|:--:|:--:|:---|
| [STM32F030F4P6](STM32F030F4P6) | 20  | 13/15 |  ab 47ct | 4K | kein MCO |
| [STM32F030C8T6](STM32FxxxC8T6) | 48  | 37/39 | ab 75ct | 8K |  |
| [STM32F103C8T6](STM32FxxxC8T6) | 48  | 35/37 | ab 130ct | 20K | CAN, USB FS |
| STM32F103R8T6 | 64  | _ | ab 147ct | 20K | _ |
| STM32F103V8T6 | 100 | _ | ab 163ct | 20K | 2xDAC, FSMC |
| STM32F103ZET6 | 144 | _ | ab 227ct | 64K | 2xDAC, FSMC |  
