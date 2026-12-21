# Пакет расширений для платформы 1С

[![OpenYellow](https://openyellow.openintegrations.dev/data/badges/1155465357.png)](https://openyellow.org/grid?filter=top&repo=1155465357)
[![telegram chat](resources/badges/telegram-chat.png)](https://t.me/wonder_yellow)
[![Ask DeepWiki](resources/badges/deepwiki-badge.png)](https://deepwiki.com/yellow-hammer/vscode-1c-platform-extension-pack)

Набор расширений для разработки на 1С:Предприятии в VS Code (Cursor, Windsurf, VSCodium): проекты конфигуратора, 1С:EDT и OneScript, MCP для AI-агентов и язык 1С (BSL).

## Включённые расширения

Пакет содержит следующие расширения (в порядке приоритета):

### 1. [1C: Platform tools](https://github.com/yellow-hammer/vscode-1c-platform-tools)

- **Издатель:** yellow-hammer
- **ID расширения:** `yellow-hammer.1c-platform-tools`
- **Marketplace:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=yellow-hammer.1c-platform-tools)
- **Open VSX:** [Open VSX Registry](https://open-vsx.org/extension/yellow-hammer/1c-platform-tools)

Инструменты разработки для экосистемы 1С: дерево команд, панель проектов, запуск конфигуратора и отладка, список дел, инициализация структуры проекта и работа с vrunner.

### 2. [1C: Platform Tools MCP](https://github.com/yellow-hammer/mcp-1c-platform-tools)

- **Издатель:** yellow-hammer
- **ID расширения:** `yellow-hammer.mcp-1c-platform-tools`
- **Marketplace:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=yellow-hammer.mcp-1c-platform-tools)
- **Open VSX:** [Open VSX Registry](https://open-vsx.org/extension/yellow-hammer/mcp-1c-platform-tools)

MCP-сервер для запуска команд 1C Platform Tools через агентов Cursor/VS Code. Требует установленного расширения 1C Platform Tools.

### 3. [Language 1C (BSL)](https://github.com/1c-syntax/vsc-language-1c-bsl)

- **Издатель:** 1c-syntax
- **ID расширения:** `1c-syntax.language-1c-bsl`
- **Marketplace:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=1c-syntax.language-1c-bsl)
- **Open VSX:** [Open VSX Registry](https://open-vsx.org/extension/1c-syntax/language-1c-bsl)

Подсветка синтаксиса, автодополнение и поддержка языка 1С BSL (BSL Language Server): диагностика, навигация, форматирование.

### 4. [Cucumber (Gherkin) Full Support](https://github.com/alexkrechik/VSCucumberAutoComplete)

- **Издатель:** alexkrechik
- **ID расширения:** `alexkrechik.cucumberautocomplete`
- **Marketplace:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=alexkrechik.cucumberautocomplete)
- **Open VSX:** [Open VSX Registry](https://open-vsx.org/extension/alexkrechik/cucumberautocomplete)

Подсветка, форматирование и автодополнение шагов в файлах сценариев `.feature` (Vanessa Automation, 1bdd).

### 5. [OneScript Debug (BSL)](https://github.com/EvilBeaver/OneScript)

- **Издатель:** EvilBeaver
- **ID расширения:** `EvilBeaver.oscript-debug`
- **Marketplace:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=EvilBeaver.oscript-debug)
- **Open VSX:** [Open VSX Registry](https://open-vsx.org/extension/EvilBeaver/oscript-debug)

Отладка скриптов OneScript: точки останова, стек вызовов и запуск по F5.

### 6. [DebugMCP](https://github.com/microsoft/DebugMCP)

- **Издатель:** ozzafar
- **ID расширения:** `ozzafar.debugmcpextension`
- **Marketplace:** [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ozzafar.debugmcpextension)
- **Open VSX:** [Open VSX Registry](https://open-vsx.org/extension/ozzafar/debugmcpextension)

С [DebugMCP](https://yellow-hammer.github.io/vscode-1c-platform-tools/ai-mcp#debugmcp) можно попросить агента остановиться в модуле 1С и показать значения переменных. Для подключения откройте **1С: Служебные файлы → Навыки и AI → Настроить MCP для DebugMCP**.

## Установка

1. Установите пакет расширений из [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=yellow-hammer.1c-platform-extension-pack) или [Open VSX Registry](https://open-vsx.org/extension/yellow-hammer/1c-platform-extension-pack).
2. Все включённые расширения будут установлены автоматически.

## Требования

- Visual Studio Code версии 1.60.0 или выше

## Возможности

- **1C Platform Tools:** панель проектов 1С, дерево инструментов и избранное, команды запуска конфигуратора и отладки, список дел (TODO/FIXME), инициализация структуры проекта, интеграция с vrunner и onec-debug-adapter.
- **MCP:** вызов команд 1C Platform Tools из агентов (Cursor/VS Code) по протоколу MCP.
- **Язык 1С (BSL):** подсветка синтаксиса, BSL Language Server (диагностика, переход к определению, форматирование, автодополнение).
- **Сценарии Gherkin:** подсветка, форматирование и автодополнение шагов в `.feature`.
- **Отладка OneScript:** точки останова и запуск скриптов `.os`.
- **DebugMCP** даёт агенту доступ к точкам останова, стеку вызовов и переменным.

## Участие в развитии

Для сообщений об ошибках или предложений по этому пакету расширений:

- [Репозиторий пакета расширений](https://github.com/yellow-hammer/vscode-1c-platform-extension-pack)

Для проблем с отдельными расширениями:

- [1C Platform Tools](https://github.com/yellow-hammer/vscode-1c-platform-tools/issues)
- [1C Platform Tools MCP](https://github.com/yellow-hammer/mcp-1c-platform-tools/issues)
- [Language 1C (BSL)](https://github.com/1c-syntax/vsc-language-1c-bsl/issues)
- [Cucumber (Gherkin) Full Support](https://github.com/alexkrechik/VSCucumberAutoComplete/issues)
- [OneScript Debug (BSL)](https://github.com/EvilBeaver/OneScript/issues)
- [DebugMCP](https://github.com/microsoft/DebugMCP/issues)

## Лицензия

MIT License. Подробности см. в файле [LICENSE](LICENSE).
