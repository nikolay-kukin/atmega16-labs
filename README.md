# ATmega16 Labs

Учебный embedded-репозиторий с лабораторными работами по ATmega16 и тремя демонстрационными калькуляторами для Proteus.

## Инструменты

- ATmega16
- Proteus для схем и симуляции
- Atmel Studio / AVR toolchain для исходников на C

## Структура

```text
LaboratoryWork/         исходники лабораторных работ
LaboratoryWork/LabsDocs PDF-отчёты с пояснениями к лабораторным
Calculators/            Proteus-проекты калькуляторов
```

## Лабораторные

В `LaboratoryWork/` лежат C-файлы лабораторных работ:

- `Laba-2.c`
- `Laba-3-1.c`
- `Laba-3-2.c`
- `Laba-5.c`

PDF-отчёты оставлены в `LaboratoryWork/LabsDocs/`, потому что содержат учебные пояснения к работам.

## Калькуляторы

Три Proteus-проекта принимают два 4-битных числа с порта микроконтроллера и выполняют одну из операций: сложение, вычитание, умножение или деление.

- `Calculators/LCD display/` — вывод результата на LCD-дисплей.
- `Calculators/LED output/` — вывод результата на 8 светодиодов.
- `Calculators/Seven-segment indicator/` — вывод результата на семисегментные индикаторы.

## Как открыть

1. Откройте нужный `.pdsprj` в Proteus.
2. Проверьте подключение портов и входов операции на схеме.
3. Запустите симуляцию.
4. Для изменения логики используйте C-исходники лабораторных или проектные файлы Atmel Studio внутри папок калькуляторов.

## Скриншоты

### LCD Calculator

![LCD](Calculators/LCD%20display/Proteus.png)

### LED Calculator

![LED](Calculators/LED%20output/Proteus.png)

### 7-Segment Calculator

![7-Segment](Calculators/Seven-segment%20indicator/Proteus.png)
