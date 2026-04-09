# Changelog

## 3.7.262-unsi9ned.1

### Added
- Добавлен скрипт сборки пакета (create_pack.bat)

### Changed
- Исправлены все `#include` вида `#include "pio/%1.h"` на `#include "pio/%1_pio.h"`
- Файлы в каталогах `pio` переименованы — добавлен суффикс `_pio`

### Initial
- Оригинальная версия Microchip.SAMD21_DFP.3.7.262