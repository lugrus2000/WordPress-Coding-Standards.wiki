## Functioning in 2023

На момент написания этой статьи единственным работающим подходом был [this](https://github.com/WordPress/WordPress-Coding-Standards/issues/2001), в котором используется `sublime-phpcs`. В связанной статье есть полная пошаговая инструкция с возможными решениями проблем.

## пакет sublime-phpcs
Установите пакет [_sublime-phpcs_](https://github.com/benmatselby/sublime-phpcs), затем используйте команду `Переключить стандарт кодирования` в палитре команд для переключения между стандартами кодирования.

## SublimeLinter-phpcs
_sublime-phpcs_ невероятно мощный инструмент, но если вы предпочитаете автоматический анализ, [_SublimeLinter-phpcs_](https://github.com/SublimeLinter/SublimeLinter-phpcs/) can do that.

- Установите PHP Sniffer и стандарты кодирования WordPress в соответствии с [инструкциями по установке в файле readme](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/blob/develop/README.md#installation).
- Используйте [Package Control](https://packagecontrol.io/) to search for and install [SublimeLinter](http://www.sublimelinter.com) then [SublimeLinter-phpcs](https://github.com/SublimeLinter/SublimeLinter-phpcs/).
- В палитре команд выберите `Настройки`: `Настройки SublimeLinter` — `Пользователь` и измените `user.linters.phpcs.standard` на стандарт php по вашему выбору (например, `WordPress` и т. д.).
- Если настройка `standard` не работает, попробуйте установить `user.linters.phpcs.args` в `"--standard=WordPress-Core"`
- Вы также можете указать стандарт: `"standard": "$folder/phpcs.xml.dist"`. 
  Таким образом, линтер проверит корневую папку вашего проекта на наличие файла `phpcs.xml.dist` и прочитает местоположение и использование стандарта из файла. 
  Это полезно, если вы используете собственный набор правил.

![SublimeLinter-phpcs user settings](https://cloud.githubusercontent.com/assets/224636/12946250/068776ba-cfc1-11e5-816b-109e4e32d21b.png)

- Вы можете указать несколько стандартов, показать коды нарушений, включить аргументы времени выполнения для чего-то вроде PHPCompatibility и выбрать, какие каталоги игнорировать:

```json
// SublimeLinter Settings - User
{
    "linters": {
        "phpcs": {
            "args": "--standard=WordPress-Extra,WordPress-Docs,PHPCompatibilityWP --runtime-set testVersion 7.2- -s",
            "excludes": "vendor/"
        }
    }
}
```

- Возможно, вам придется перезапустить Sublime, чтобы эти настройки вступили в силу. Сообщения об ошибках появляются в нижней части редактора.

![Линтинг SublimeLinter-phpcs](https://cloud.githubusercontent.com/assets/224636/12946326/75986c3a-cfc1-11e5-8537-1243554bbab6.png)

![Ошибка SublimeLinter-phpcs](https://cloud.githubusercontent.com/assets/224636/12946335/8bee5a30-cfc1-11e5-8b5f-b10e8e4a4909.png)

Вы также можете выбрать «Показать все ошибки» (из палитры команд) — при выборе строки список прокручивается до нужной строки:

![Снимок экрана, показывающий все ошибки в Sublime Text 3](https://user-images.githubusercontent.com/88371/63786688-6aba2f80-c8ea-11e9-84b6-44ba7655f57e.png)
