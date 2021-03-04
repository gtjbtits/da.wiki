# Настройка CodeStyle в Idea
1. Устновить плагин [CheckStyle](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)
2. Импортировать из корня проекта файл `config_ide/default_checks.xml` с конфигурацией CheckStyle для IDE:<details><summary>Скриншот</summary>![CheckStyle #1](https://github.com/gtjbtits/da/raw/master/static/idea_checkstyle_1.jpg)</details>
3. Добавить эту же конфигурацию для Checkstyle из Tools.  
Обратите внимание, что версия выбранная _Checkstyle version_ из списка должна быть самой последней!<details><summary>Скриншот</summary>![CheckStyle #2](https://github.com/gtjbtits/da/raw/master/static/idea_checkstyle_2.jpg)</details>

## Как проверить конкретный файл?
![CheckStyle #3](https://github.com/gtjbtits/da/raw/master/static/idea_checkstyle_3.jpg)

## Как конфигурировать CheckStyle?
* https://checkstyle.sourceforge.io/ - домашняя страница
* https://checkstyle.org/config.html - описание структуры конфигурации и основных модулей
* https://checkstyle.org/checks.html - перечень всех проверок, которые можно подключить

## Как заигнорить проверку, если исправить ее не представляется возможным?
```//CHECKSTYLE.OFF:FileLength``` над методом или классом  
  
*FileLength* здесь имя игнорируемой проверки. Список проверок можно посмотреть [здесь](https://checkstyle.org/checks.html)

# Как настроить Optimize Imports так, чтобы не было '*'?
Просто выставляем настройки в значения **9999**

![Настройка количества классов при импорте для wildcard](https://github.com/gtjbtits/da/raw/master/static/idea_no_wildcard_imports.png)


# Проверяем значения отступов
![CheckStyle #4](https://github.com/gtjbtits/da/raw/master/static/idea_checkstyle_4.png)