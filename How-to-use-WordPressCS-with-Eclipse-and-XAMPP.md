Если вы разработчик тем/плагинов WordPress и используете для разработки XAMPP, PHP, MySQL и Eclipse, это шаги по использованию стандартов кодирования WordPress вместе с PHP CodeSniffer в Eclipse.

> ## Примечание от сопровождающих WordPressCS
> 
> PEAR не является официально поддерживаемым способом установки WordPressCS. 
> `PHP_CodeSniffer` уже объявил, что прекратит поддержку установки через PEAR в версии 4.0.
>
> Мы рекомендуем локальную установку `WordPressCS` через `Composer`. 
> В следующем руководстве будет установлена ??более старая версия `PHP_CodeSniffer` и `WordPressCS`, поэтому относитесь к ней с недоверием.

### **Шаг 1. Установите последнюю версию PHP CodeSniffer в XAMPP**

Примечание: не устанавливайте PHP CodeSniffer через композитор! Через Composer это не удастся, поскольку папка XAMPP после установки уже содержит внутри себя старую подпапку CodeSniffer, поэтому в итоге вы получите две версии CodeSniffer. Вместо этого используйте следующие шаги:

**1.1. Установить PEAR:**

Чтобы убедиться, что вы используете последнюю версию PEAR, а не старую, включенную в XAMPP, загрузите [этот файл](https://pear.php.net/go-pear.phar) в `C:\xampp\php\`. затем запустите его локально через PHP:

```bash
C:\xampp\php>php go-pear.phar
```

Когда вас спросят тип установки ("system wide" или "locally") выбирете "locally". Далее используйте настройки по умолчанию, предложенные установщиком.

**1.2. Удалите старый CodeSniffer (если есть):**

```bash
C:\xampp\php>pear uninstall PHP_CodeSniffer

uninstall ok: channel://pear.php.net/PHP_CodeSniffer-1.5.5
```

**1.3. Установите последнюю версию CodeSniffer, используя PEAR:**

```bash
C:\xampp\php>pear install --alldeps PHP_CodeSniffer

Для пакета `pear.php.net/PHP_CodeSniffer` нет доступных выпусков.
установка не удалась
```

**1.4. Не получилось, значит нужно очистить кеш:**

```bash
C:\xampp\php>pear clear-cache

reading directory C:\Users\user\AppData\Local\Temp\pear\cache
10 cache entries cleared
```

**1,5. Еще раз попробуйте установить последнюю версию пакета PHP_CodeSniffer:**

```bash
C:\xampp\php>pear install --alldeps PHP_CodeSniffer

ВНИМАНИЕ: канал `pear.php.net` обновил свои протоколы, для обновления используйте `pear Channel-update pear.php.net`.
Пакет `pear.php.net/PHP_CodeSniffer`, зависимость `pear.phpunit.de/PHP_Timer`, не имеет выпусков
скачиваем PHP_CodeSniffer-1.5.5.tgz...
Начинаем скачивать PHP_CodeSniffer-1.5.5.tgz (412 025 байт)
................................................................done: 412,025 bytes
install ok: channel://pear.php.net/PHP_CodeSniffer-1.5.5
```

**1,6. Обновите канал, как указано выше:**

```bash
C:\xampp\php>pear channel-update pear.php.net

Updating channel "pear.php.net"
Update of Channel "pear.php.net" succeeded
```

**1,7. Обновите pear тоже. На случай, если какие-то вещи старые:**

```bash
C:\xampp\php>pear upgrade-all
```

**1,8. Сделайте очистку кэша еще раз:**

```bash
C:\xampp\php>pear clear-cache

reading directory C:\Users\user\AppData\Local\Temp\pear\cache
382 cache entries cleared
```

**1,9. См. список стандартов кодирования по умолчанию в PHP CodeSniffer:**

```bash
C:\xampp\php>phpcs -i

Установленные стандарты кодирования: MySource, PEAR, PHPCS, PSR1, PSR2, Squiz и Zend.
```

**1.10. Перейдите в каталог стандартов кодирования:**

```bash
C:\xampp\php>cd pear\PHP\CodeSniffer\Standards
```

**1.11. Загрузите стандарты кодирования WordPress в каталог стандартов `CodeSniffer` (если команда `git` не работает в вашей командной строке, вы можете использовать любой графический интерфейс для клонирования git)**

```bash
C:\xampp\php\pear\PHP\CodeSniffer\Standards>git clone 
https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards.git
```

**1.12. Поскольку все отдельные стандарты WordPress, а именно WordPress, WordPress-Core, WordPress-Extra и WordPress-VIP, находятся в одном каталоге, чтобы phpcs мог обнаружить стандарты, нам нужно добавить путь к установленным_путям phpcs: **
```bash
C:\xampp\php>phpcs --config-set installed_paths c:\xampp\php\pear\PHP\CodeSniffer\Standards\WordPress-Coding-Standards
```

**1.13. Проверьте, все ли установленные стандарты указаны сейчас:**

```bash
C:\xampp\php>phpcs -i

Установленные стандарты кодирования: MySource, PEAR, PHPCS, PSR1, PSR2, Squiz, Zend, WordPress, WordPress-Core, WordPress-Extra, WordPress-VIP
```

***

### **Шаг 2. Установите плагин PHP CodeSniffer для Eclipse**

Поскольку наиболее используемый плагин анализа PHP-кода для Eclipse еще не обновлен (http://phpsrc.org/), а Eclipse включает СТАРУЮ версию CodeSniffer, которая не будет работать со стандартами кодирования WordPress, вам придется установить этот плагин Eclipse. вместо этого, что очень интуитивно понятно в использовании:

[https://github.com/ramonamorea/com.hevada.eclipse.pti.tool.codesniffer/blob/master/plugins.7z](https://github.com/ramonamorea/com.hevada.eclipse.pti.tool.codesniffer/blob/master/plugins.7z)

Распакуйте пакет плагинов.7z по ссылке выше в папку dropins внутри папки установки Eclipse.

***

### **Шаг 3. Настройте параметры PHP CodeSniffer в Eclipse:**

В Затмении. перейдите в Окно -> Настройки -> Инструменты PHP -> PHP CodeSniffer и настройте его следующим образом:

![настроить плагин Eclipse](http://hevada.com/images/github_wpcs.jpg)

***

### **Шаг 4. Просмотрите результаты сниффера:**

Чтобы просмотреть выходные данные сниффера с помощью стандартов кодирования WordPress, отметьте (включите) автоматическую сборку в меню Eclipse: Проект — Построить автоматически, затем откройте представление `Проблемы` из: Меню Eclipse -> Окно -> Показать представление -> Проблемы. Дождитесь завершения сборки, и все проблемы с кодированием появятся в представлении `Проблемы`.

