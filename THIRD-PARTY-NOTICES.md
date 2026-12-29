# Сторонние компоненты Persikai Monitor Desktop 1.6.4

Ведомость SBOM.json перечисляет библиотеки NuGet, лицензии по метаданным и SHA-256 файлов публикации перед добавлением ведомости и документации. Сводка имеет внутреннюю схему JSON. Контрольные суммы конечных пакетов приведены отдельно.

SSH.NET, OxyPlot Core / Wpf / Wpf.Shared, BouncyCastle.Cryptography, Microsoft.Extensions.Logging.Abstractions и DependencyInjection.Abstractions — MIT по nuspec. Тексты и сопутствующие уведомления см. Notices. Включена автономная среда .NET Windows x64. Сохранены её LICENSE и THIRD-PARTY-NOTICES из пакетов. Сборка установщика — Inno Setup © Jordan Russell, Martijn Laan, https://jrsoftware.org/ . Условия см. Notices. Python и утилиты Ubuntu используются из среды администратора и в ZIP не включаются.

Локальная база страны — [DB-IP Lite](https://db-ip.com/db/lite.php), © DB-IP.com, см. Notices/GeoIP.txt и условия CC BY 4.0. Сжатое представление для локального чтения. Уведомление о правах на собственный код и оформление приведено в [NOTICE.md](NOTICE.md).

Для сборки используются Obfuscar 3.0.6, Cython 3.3.2, заголовки CPython 3.10.11 и Zig 0.14.1. Компиляторы и интерпретатор Python устанавливать на Windows для запуска приложения не требуется. Нативные компоненты загружаются системным CPython на сервере. Сведения об инструментах доступны в каталоге Notices.

## Обзор состава и назначения компонентов

| Компонент | Назначение в поставке или сборке | Сведения о правах |
| --- | --- | --- |
| SSH.NET | SSH-соединение клиента с удалённым Linux-сервером | MIT по метаданным NuGet |
| OxyPlot Core / Wpf / Wpf.Shared | Графики мониторинга и отображение истории в WPF | MIT по метаданным NuGet |
| BouncyCastle.Cryptography | Криптографические примитивы и зависимости | MIT по метаданным NuGet |
| Microsoft.Extensions.Logging.Abstractions / DependencyInjection.Abstractions | Вспомогательные библиотечные абстракции | MIT по метаданным NuGet |
| .NET Windows x64 | Автономная среда исполнения Windows-приложения | См. вложенные LICENSE и THIRD-PARTY-NOTICES |
| Inno Setup | Создание Windows-установщика | Условия в Notices и на сайте издателя |
| DB-IP Lite | Локальные сведения о стране | © DB-IP.com, CC BY 4.0; см. Notices/GeoIP.txt |
| Obfuscar, Cython, CPython headers, Zig | Инструменты сборки и подготовки нативных компонентов | См. Notices и условия соответствующих проектов |

Таблица служит навигацией, не заменяет тексты лицензий и не изменяет предоставляемые ими права. Точные версии, зависимости и состав выпуска следует сверять с SBOM.json и вложенными уведомлениями соответствующего дистрибутива.

## Проверка состава поставки

1. Откройте [официальный выпуск 1.6.4](https://github.com/persikai/persikai-monitor/releases/tag/v1.6.4).
2. Сверьте контрольную сумму конечного архива с доверенной копией SHA256SUMS.txt.
3. Изучите [SBOM.json](https://github.com/persikai/persikai-monitor/releases/download/v1.6.4/SBOM.json), учитывая описанную выше границу ведомости.
4. Сохраните включённые NOTICE и LICENSE при работе с компонентами в рамках соответствующих лицензий.

Сторонние лицензии принадлежат их правообладателям; собственные авторские права Persikai описаны в [NOTICE.md](NOTICE.md) и [LICENSE.txt](LICENSE.txt). Для сведений о текущем результате проверки зависимостей см. [TEST-REPORT.md](TEST-REPORT.md).
