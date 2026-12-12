# STM32 ile ultrasonik mesafe ölçer

NUCLEO-G071RB üzerinde çalışan uygulama, HC-SR04 sensöründen aldığı yankı süresini santimetreye çevirir ve sonucu iki haneli 5621AS göstergede gösterir. Rev C kartı Nucleo üzerindeki CN7 ve CN10 başlıklarına takılır.

## Ölçüm

Her 60 ms'de bir tetikleme yapılır. TIM2 kanal 1, ECHO darbesinin yükselen ve düşen kenarlarını kesmeyle yakalar. İki zaman damgasının mikrosaniye cinsinden farkı 58'e bölünür. Gösterge 99 cm üzerindeki değerleri de 99 olarak gösterir. Yeni bir ölçüm tamamlanmazsa önceki değer ekranda kalabilir.

| İşlev | STM32 pini |
| --- | --- |
| TRIG | PA1 |
| ECHO / TIM2_CH1 | PA0 |
| Hane seçim hatları (DIGIT_1, DIGIT_2) | PC0, PC1 |
| A, B, C, D | PB2, PB3, PB4, PB6 |
| E, F, G, DP | PB10, PB13, PB14, PB15 |

## Yazılımı kullanma

[Firmware/Core](Firmware/Core) uygulama kaynaklarını içerir. Tam STM32CubeIDE projesi, .ioc dosyası ve HAL sürücüleri dahil değildir.

1. STM32CubeIDE'de NUCLEO-G071RB için bir HAL projesi oluşturun. HSI saatini 16 MHz, TIM2 ön bölücüsünü 15 ve sayaç üst sınırını 4294967295 olarak ayarlayın.
2. PA0 için TIM2_CH1 Input Capture ve TIM2 kesmesini etkinleştirin. USART2 için PA2 ve PA3'ü seçin. Tablodaki diğer gösterge ve tetikleme pinlerini GPIO çıkışı yapın.
3. Kod üretildikten sonra Core altındaki dört dosyayı karşılık gelen dizinlere kopyalayın. Oluşturulan diğer başlıkları, başlangıç dosyalarını ve sürücüleri koruyun. Tekrar kod üretmeden önce değişiklikleri yedekleyin.

## Donanım

[KiCad 10 projesi](Hardware/RevC/stm32odev.kicad_pro) şemayı, iki katmanlı kartı ve özel gösterge kütüphanesini içerir. [Montaj notları](Hardware/RevC/Montaj.txt) parça değerlerini ve soket yönlerini gösterir. Sensörün ECHO hattı için şemadaki gerilim bölücüyü kullanın.

[ERC](Hardware/RevC/ERC.txt) ve [DRC](Hardware/RevC/DRC.txt) raporları tasarım kontrollerini gösterir. Fiziksel uyum ve ölçüm doğruluğu için kart üzerinde ayrıca test gerekir.
