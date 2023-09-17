Поведение некоторых сниффов можно изменить, установив определенные свойства сниффа в вашем наборе правил.
На этой странице вы найдете свойства, используемые в снифф-библиотеке WordPressCS, которые доступны для настройки.

Для получения дополнительной информации об изменении поведения анализа путем настройки набора правил и о том, как передавать различные типы значений через набор правил, прочтите [вики-страницу набора правил с аннотациями PHPCS](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Annotated-ruleset.xml).

Начиная с PHP_CodeSniffer 3.3.0, поддерживается новый формат для передачи свойств массива в PHPCS из пользовательского набора правил.
Этот новый формат полностью поддерживается WordPressCS.
Подробности см. в [примечаниях к выпуску PHPCS 3.3.0](https://github.com/squizlabs/PHP_CodeSniffer/releases/tag/3.3.0).
Вам рекомендуется обновить свой собственный набор правил до нового формата. Поддержка старого формата будет удалена в PHP_CodeSniffer 4.0.

Свойства массива, передаваемые из пользовательского набора правил, должны иметь атрибут `type="array"`. WordPressCS проявлял снисходительность, когда этот атрибут отсутствовал, и конвертировал массив, переданный в виде строки, разделенной запятыми, в массив. Однако такое поведение устарело в WordPressCS 1.0.0, а начиная с WordPressCS 2.0 поддержка неправильно переданных свойств массива была удалена.

WordPressCS также использует ряд восходящих сниффов.
* Список настраиваемых свойств сниффа для собственных сниффов PHP_CodeSniffer — сниффов, начинающихся с `Generic`, `PEAR`, `PSR1`, `PSR2`, `PSR12`, `Squiz` или `Zend` - см. в [ Вики-страница настраиваемых свойств PHPCS Sniff] (https://github.com/squizlabs/PHP_CodeSniffer/wiki/Customisable-Sniff-Properties).
* Список настраиваемых свойств сниффа для сниффов PHPCSExtra (начинающихся с `Modernize`, `NormalizedArrays` или `Universal`) см. в [PHPCSExtra README](https://github.com/PHPCSStandards/PHPCSExtra).

## Оглавление

- [Свойства, которые настоятельно рекомендуется установить](#properties-strongly-recommended-to-be-set)
* [WordPress.WP.I18n: настройка текстового домена](#wordpresswpi18n-setting-your-text-domain)
+ [Настройка text_domain из командной строки (WordPressCS 0.11.0+)](#setting-text_domain-from-the-command-line-wordpresscs-0110)
* [WordPress.NamingConventions.PrefixAllGlobals: префикс всего в глобальном пространстве имен](#wordpressnamingconventionsprefixallglobals-prefix-everything-in-the-global-namespace)
+ [Установка префиксов из командной строки](#setting-prefixes-from-the-command-line)
* [Различные сниффы: установите минимальную поддерживаемую версию WP](#various-sniffs-set-the-minimum-supported-wp-version)
+ [Установка минимальной поддерживаемой версии WP для всех сниффов за один раз (WordPressCS 0.14.0+)](#setting-minimum-supported-wp-version-for-all-sniffs-in-one-go-wordpresscs-0140)
+ [Установка минимально поддерживаемой версии WP из командной строки (WordPressCS 0.14.0+)](#setting-minimum-supported-wp-version-from-the-command-line-wordpresscs-0140)
* [WordPress.Files.FileName: разрешить исключения имен файлов для тем](#wordpressfilesfilename-allow-filename-exceptions-for-themes)
* [WordPress.WP.Capabilities: обеспечить распознавание пользовательских возможностей](#wordpresswpcapabilities-ensure-recognition-of-custom-capabilities)
* [Различные варианты: пользовательские классы модульных тестов](#various-sniffs-custom-unit-test-classes)
- [Дополнительные свойства](#optional-properties)
* [Различные сниффы: исключая группу проверок](#various-sniffs-excluding-a-group-of-checks)
  * [WordPress.Files.FileName: игнорировать правила имен файлов классов](#wordpressfilesfilename-disregard-class-file-name-rules)
  * [WordPress.NamingConventions.ValidHookName: пользовательские разделители слов в именах крючков](#wordpressnamingconventionsvalidhookname-custom-word-delimiters-in-hook-names)
  * [WordPress.NamingConventions.ValidVariableName: исключения имен свойств в смешанном регистре](#wordpressnamingconventionsvalidvariablename-mixed-case-property-name-exceptions)
  * [WordPress.WP.CronInterval: минимальный интервал](#wordpresswpcroninterval-minimum-interval)
  * [WordPress.WP.PostsPerPage: настройка лимита сообщений](#wordpresswppostsperpage-customizing-the-post-limit)
  * [WordPress.DB.DirectDatabaseQuery: пользовательские функции кэширования запросов к базе данных](#wordpressdbdirectdatabasequery-custom-database-query-caching-functions)
  * [WordPress.Security.NonceVerification/ValidatedSanitizedInput: пользовательские функции очистки ввода](#wordpresssecuritynonceverificationvalidatedsanitizedinput-custom-input-sanitization-functions)
  * [WordPress.Security.ValidatedSanitizedInput: область проверки ввода](#wordpresssecurityvalidatedsanitizedinput-input-validation-scope)
  * [WordPress.Security.EscapeOutput: custom output escaping functions](#wordpresssecurityescapeoutput-custom-output-escaping-functions)
  * [WordPress.Security.EscapeOutput: пользовательские функции печати](#wordpresssecurityescapeoutput-custom-printing-functions)
  * [WordPress.Security.NonceVerification: пользовательские функции проверки nonce](#wordpresssecuritynonceverification-custom-nonce-verification-functions)
  * [WordPress.WhiteSpace.ControlStructureSpacing: пустые строки в начале и конце управляющих структур](#wordpresswhitespacecontrolstructurespacing-blank-lines-at-the-start-and-end-of-control-structures)
  * [WordPress.WhiteSpace.ControlStructureSpacing: пустые строки после управляющих структур](#wordpresswhitespacecontrolstructurespacing-blank-lines-after-control-structures)
  * [WordPress.WhiteSpace.ControlStructureSpacing: пробел перед двоеточием в альтернативном синтаксисе](#wordpresswhitespacecontrolstructurespacing-space-before-colon-in-alternative-syntax)
  * [WordPress.Arrays.ArrayDeclarationSpacing: принудительное преобразование ассоциативных массивов с одним элементом в многострочный](#wordpressarraysarraydeclarationspacing-forcing-single-item-associative-arrays-to-be-multi-line)
  * [WordPress.Arrays.MultipleStatementAlignment: разрешить новые строки](#wordpressarraysmultiplestatementalignment-allow-for-new-lines)
  * [WordPress.Arrays.MultipleStatementAlignment: разрешить неточное выравнивание](#wordpressarraysmultiplestatementalignment-allow-non-exact-alignment)
  * [WordPress.Arrays.MultipleStatementAlignment: максимальный столбец](#wordpressarraysmultiplestatementalignment-maximum-column)
  * [WordPress.Arrays.MultipleStatementAlignment: работа с многострочными элементами](#wordpressarraysmultiplestatementalignment-dealing-with-multi-line-items)
  * [WordPress.PHP.NoSilencedErrors: длина фрагмента контекстного кода](#wordpressphpnosilencederrors-context-code-snippet-length)
  * [WordPress.PHP.NoSilencedErrors: используйте список встроенных функций](#wordpressphpnosilencederrors-use-build-in-functions-list)
  * [WordPress.PHP.NoSiencedErrors: список разрешенных настраиваемых функций](#wordpressphpnosilencederrors-custom-allowed-functions-list)
  * [WordPress.Utils.I18nTextDomainFixer: заменить текстовый_домен](#wordpressutilsi18ntextdomainfixer-replace-a-text_domain)
- [Optional, but discouraged properties](#optional-but-discouraged-properties)
  * [WordPress.WP.GlobalVariablesOverride: проверьте глобальное пространство имен](#wordpresswpglobalvariablesoverride-check-in-the-global-namespace)
- [Удаленные свойства](#removed-properties)
  * [WordPress.WhiteSpace.ControlStructureSpacing: whitespace checking for closures](#wordpresswhitespacecontrolstructurespacing-whitespace-checking-for-closures)
  * [WordPress.WhiteSpace.PrecisionAlignment: исключить определенные токены](#wordpresswhitespaceprecisionalignment-exempt-certain-tokens)
  * [WordPress.WP.I18n: проверьте комментарии переводчиков](#wordpresswpi18n-check-for-translators-comments)


## Свойства настоятельно рекомендуется установить

### WordPress.WP.I18n: настройка текстового домена

| Название свойства | Тип   | Доступно с: 
|-------------------|-------|------------------|
| `text_domain`     | array | 0.10.0           |

Снифф `WordPress.WP.I18n` может дополнительно проверить, содержат ли все вызовы функций I18n аргумент `$text_domain` и допустимо ли значение аргумента `$text_domain`. Чтобы выполнить эту проверку, один или несколько текстовых доменов, которые следует считать действительными, **_должны_** быть указаны в свойстве `$text_domain` в вашем пользовательском наборе правил или через командную строку.

Если это свойство не установлено, эти проверки будут пропущены..

```xml
<rule ref="WordPress.WP.I18n">
	<properties>
		<property name="text_domain" type="array">
			<element value="my-text-domain"/>
			<element value="tgmpa"/>
		</property>
	</properties>
</rule>
```

#### Установка text_domain из командной строки (WordPressCS 0.11.0+)

Это свойство также можно установить из командной строки.

Чтобы установить свойство из командной строки, используйте `--runtime-set text_domain` и передайте список, разделенный запятыми, без пробелов.
```bash
phpcs -p . --standard=WordPress --runtime-set text_domain my-slug,default
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.NamingConventions.PrefixAllGlobals: префикс всего в глобальном пространстве имен.

| Название свойства | Тип   | Доступно с: 
|-------------------|-------|------------------|
| `prefixes`        | array | 0.12.0           |

Добавление префиксов ко всем функциям, пространствам имен, классам, интерфейсам, типажам, перечислениям, переменным, константам и именам хуков, которые объявлены/определены в глобальном пространстве имен, считается лучшей практикой для предотвращения конфликтов имен, поскольку в мире существует так много плагинов и тем. более широкая арена WordPress.

Снифф `WordPress.NamingConventions.PrefixAllGlobals` может проверить, что префиксы используются во всех соответствующих местах.

Чтобы выполнить эту проверку, один или несколько префиксов, которые должны считаться действительными, **_должны_** быть указаны через свойство $prefixes` в вашем пользовательском наборе правил или через командную строку.

Если это свойство не установлено, этот анализ не будет запущен.

```xml
<rule ref="WordPress.NamingConventions.PrefixAllGlobals">
	<properties>
		<property name="prefixes" type="array">
			<element value="my_prefix"/>
			<element value="tgmpa"/>
		</property>

	</properties>
</rule>
```

#### Установка префиксов из командной строки

Это свойство также можно установить из командной строки.

Чтобы установить свойство из командной строки, используйте `--runtime-set prefixes` и передайте список, разделенный запятыми, без пробелов
```bash
phpcs -p . --standard=WordPress --runtime-set prefixes my_prefix,tgmpa
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### Различные сниффы: установите минимальную поддерживаемую версию WP

| WordPress Снифф                | Название свойства    | Тип    | Доступно с:      |
|--------------------------------|----------------------|--------|------------------|
| `DB.PreparedSQLPlaceholders`   | `minimum_wp_version` | string | 3.0.0            |
| `WP.AlternativeFunctions`      | `minimum_wp_version` | string | 1.0.0            |
| `WP.Capabilities`              | `minimum_wp_version` | string | 3.0.0            |
| `WP.DeprecatedClasses`         | `minimum_wp_version` | string | 0.12.0           |
| `WP.DeprecatedFunctions`       | `minimum_wp_version` | string | 0.11.0           |
| `WP.DeprecatedParameters`      | `minimum_wp_version` | string | 0.12.0           |
| `WP.DeprecatedParameterValues` | `minimum_wp_version` | string | 1.0.0            |

> :point_right: До WordPressCS 3.0.0 именем свойства было `minimum_supported_version`.

`WordPress.WP.DeprecatedFunctions`, `WordPress.WP.DeprecatedClasses`, `WordPress.WP.DeprecatedParameters`, `WordPress.WP.DeprecatedParameterValues` и `WordPress.WP.Capabilities` проверяют использование устаревших функций WordPress, функция параметры и возможности.

Если версия устарела до `minimum_wp_version`, это приведет к ошибке.
В случае устаревших версий между `minimum_wp_version` и текущей версией (включительно) будет выдано предупреждение.

Например: функция `add_object_page()` устарела в WP 4.5. Если обнаружено использование этой функции, анализатор выдаст ошибку, если минимальная_версия_wp равна 4.6 или выше. Он выдаст предупреждение, если `minimum_wp_version` равна 4,5 или ниже.

Аналогичным образом, анализ `WordPress.WP.AlternativeFunctions` будет рекомендовать альтернативы WordPress для собственных функций PHP и будет учитывать `minimum_wp_version`, чтобы убедиться, что альтернатива WP доступна в этой версии.

Обработчик `WordPress.DB.PreparedSQLPlaceholders` использует это свойство, чтобы проверить, можно ли использовать заполнитель `%i`.

По умолчанию значение свойства `minimum_wp_version` установлено на три версии до текущей выпущенной версии WordPress (без учета выпусков патчей).

Например: на момент написания последней выпущенной версией WP была `6.3.0`, поэтому значением по умолчанию для свойства `minimum_wp_version` в настоящее время является `6.0`.

```xml
<rule ref="WordPress.WP.DeprecatedFunctions">
	<properties>
		<property name="minimum_wp_version" value="5.2"/>
	</properties>
</rule>
```

#### Установка минимальной поддерживаемой версии WP для всех сниффов за один раз (WordPressCS 0.14.0+)

Поскольку это свойство становится доступным для все большего количества сниффов и (почти во всех случаях) для всех сниффов, использующих это свойство, должна использоваться одна и та же минимальная поддерживаемая версия WP, в параметр конфигурации была добавлена ​​возможность устанавливать минимальную версию с помощью переменной конфигурации. нюхать.

**Важно!** Значение, переданное в эту переменную конфигурации, будет иметь приоритет над значением свойства, установленным для отдельных анализов.

```xml
<config name="minimum_wp_version" value="4.5"/>
```

> :point_right: До WordPressCS 3.0.0 эта директива конфигурации называлась `minimum_supported_wp_version`.

#### Установка минимально поддерживаемой версии WP из командной строки (WordPressCS 0.14.0+)

Установить свойство за один раз для всех анализов через переменную конфигурации также можно выполнить из командной строки.

Чтобы установить свойство из командной строки, используйте --runtime-setминимальная_wp_version` и передайте номер версии.
```bash
phpcs . --standard=WordPress --runtime-set minimum_wp_version 4.5
```

> :point_right: До WordPressCS 3.0.0 имя настройки для CLI называлось `minimum_supported_wp_version`.

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Files.FileName: разрешить исключения имен файлов для тем

| Название свойства    | Тип      | Доступно с:      |
|---------------|------|----------|------------------|
| `is_theme`    | bool | `false`  | 0.11.0           |

В WordPress [Справочнике по стандартам кодирования PHP] (https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#naming-conventions) говорится:
> Файлы должны называться описательно, используя строчные буквы. Дефисы должны разделять слова.

Хотя это справедливо для большинства файлов, из этого правила есть некоторые типичные исключения в [иерархии тем](https://developer.wordpress.org/themes/basics/template-hierarchy/), например `taxonomy-{custom_taxonomy }.php` или `archive-{post_type}.php`.

По умолчанию эти исключения *не* учитываются и *вызывают* ошибку.

Если проект, над которым вы работаете, является темой, вы можете установить для свойства is_theme значение true, чтобы разрешить исключения имен файлов, специфичных для иерархии тем.

```xml
<rule ref="WordPress.Files.FileName">
	<properties>
		<property name="is_theme" value="true"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WP.Capabilities: обеспечьте распознавание пользовательских возможностей.

| Название свойства     | Тип   | Доступно с:      |
|-----------------------|-------|------------------|
| `custom_capabilities` | array | 3.0.0            |

Анализ `WordPress.WP.Capabilities` проверит правильность использования возможностей.
Следует использовать возможности пользователя, а не роли или устаревшие возможности.

По умолчанию неизвестные возможности будут отмечены при анализе.

Чтобы гарантировать, что анализ не пометит использование пользовательских возможностей, зарегистрированных вашим плагином/темой, вы можете сделать их известными WordPressCS.

```xml
<rule ref="WordPress.WP.Capabilities">
	<properties>
		<property name="custom_capabilities" type="array">
			<element value="my_post_type_read"/>
			<element value="my_post_type_admin"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### Различные варианты: пользовательские классы модульных тестов

| WordPress Снифф                      | Название свойства     | Тип   | Доступно с:      |
|--------------------------------------|-----------------------|-------|------------------|
| `Files.Filename`                     | `custom_test_classes` | array | 0.12.0           |
| `NamingConventions.PrefixAllGlobals` | `custom_test_classes` | array | 0.12.0           |
| `WP.GlobalVariablesOverride`         | `custom_test_classes` | array | 0.11.0           |

> :point_right: До версии WordPressCS 3.0.0 это свойство называлось `custom_test_class_whitelist`.

Некоторые правила могут быть сочтены чрезмерными при применении к модульным тестам, поскольку эти файлы не являются частью кода, который будет выполняться через WordPress.

С этой целью любые классы, которые расширяют `PHPUnit_Framework_TestCase`, `PHPUnit\Framework\TestCase`, `WP_UnitTestCase` или любой другой собственный тестовый пример WordPress, игнорируются для этих конкретных проверок.

В частности, на данный момент исключения сделаны для следующего:
* Переопределение глобальных переменных в тестовых классах: иногда глобальные переменные WordPress необходимо перегружать в ситуациях модульного тестирования. Нюх позволяет это сделать.
* Правила имен файлов не применяются к тестовым классам. Файлы, содержащие тестовые классы, должны соответствовать соглашениям об именах, предусмотренным используемой средой тестирования; поэтому тестовые классы освобождаются от этого правила.
* Нет необходимости добавлять префиксы к вашим тестовым классам/функциям и т. д., определенным в глобальном пространстве имен. Поскольку они не выполняются в контексте WordPress, риск конфликтов имен отсутствует.

Возможно, вы используете собственный базовый класс модульного теста в своем приложении WordPress.

Свойство `custom_test_classes` позволяет объявлять имена дополнительных тестовых классов.

Рекомендуется использовать одни и те же списки для всех сниффов, поддерживающих это свойство.

```xml
<rule ref="WordPress.WP.GlobalVariablesOverride">
	<properties>
		<property name="custom_test_classes" type="array">
			<element value="My_Unit_TestCase"/>
			<element value="My\Plugin\Integrations\TestCase"/>
		</property>
	</properties>
</rule>
```

Обратите внимание, что пользовательские классы тестовых примеров, которые не называются TestCase или которые импортированы с помощью оператора use, не учитываются. Следующие два примера _не_ будут работать:

```php
use My\Plugin\Integrations\MyTestCase;

class MySpecificTest extends MyTestCase {
```

```php
namespace Foo;
use My\Plugin\Integrations\TestCase;

class MySpecificTest extends TestCase {
```

Вместо этого вам нужно будет сделать следующее:

```php
class MySpecificTest extends My\Plugin\Integrations\TestCase {
```

**Совет**: вместо использования свойства используйте `exclude-pattern` для каталога/каталогов тестов проекта для каждого из этих анализов. Например:

```xml
<rule ref="WordPress.Files.FileName">
	<exclude-pattern>tests/</exclude-pattern>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


## Необязательные свойства

### Различные сниффы: исключение группы проверок

| WordPress Снифф                | Название свойства    | Тип    | Доступно с:      | Группы:                                                             |        
|--------------------------------|----------------------|-----------|------------------|------------------------------------------------------------------|
| `DateTime.RestrictedFunctions` | `exclude`            | array     | 2.2.0            | `timezone_change`, `date`                                        |
| `DB.RestrictedClasses`         | `exclude`            | array     | 0.10.0           | `mysql`                                                          |
| `DB.RestrictedFunctions`       | `exclude`            | array     | 0.10.0           | `mysql`                                                          |
| `DB.SlowDBQuery`               | `exclude`            | array     | 0.3.0            | `slow_db_query`                                                  |
| `PHP.DevelopmentFunctions`     | `exclude`            | array     | 0.11.0           | `error_log`, `prevent_path_disclosure`                           |
| `PHP.DiscouragedPHPFunctions`  | `exclude`            | array     | 0.11.0           | `serialize`, `urlencode`, `runtime_configuration`, `system_calls`, `obfuscation` |
| `PHP.DontExtract`              | `exclude`            | array     | 0.10.0           | `extract`                                                        |
| `PHP.POSIXFunctions`           | `exclude`            | array     | 0.10.0           | `ereg`, `ereg_replace`, `split`                                  |
| `PHP.RestrictedPHPFunctions`   | `exclude`            | array     | 0.14.0           | `create_function`                                                |
| `Security.SafeRedirect`        | `exclude`            | array     | 1.0.0            | `wp_redirect`                                                    |
| `WP.AlternativeFunctions`      | `exclude`            | array     | 0.11.0           | `curl`, `parse_url`, `json_encode`, `file_get_contents`, `unlink`, `rename`, `file_system_operations` (was called `file_system_read` prior to 3.0.0), `strip_tags` (since 1.0.0), `rand_seeding` (since 1.0.0), `rand` (since 1.0.0) |
| `WP.ClassNameCase`             | `exclude`            | array     | 3.0.0            | `wp_classes`, `wp_themes_classes`, `getid3_classes`, `phpmailer_classes`, `requests_classes`, `simplepie_classes` |
| `WP.DiscouragedFunctions`      | `exclude`            | array     | 0.11.0           | `query_posts`, `wp_reset_query`                                  |
| `WP.PostsPerPage`              | `exclude`            | array     | 1.0.0            | `posts_per_page`                                                 |
| ~~`WP.DeprecatedFunctions`~~   | ~~`exclude`~~        | ~~array~~ | ~~0.11.0~~       | ~~`deprecated_functions`~~ The deprecated function checks can be disabled for each function individually by their sniff error code. |
| ~~`WP.DeprecatedClasses`~~     | ~~`exclude`~~        | ~~array~~ | ~~0.12.0~~       | ~~`deprecated_classes`~~ The deprecated classes checks can be disabled for each class individually by their sniff error code. |
| ~~`WP.TimezoneChange`~~        | ~~`exclude`~~        | ~~array~~ | ~~0.11.0~~       | ~~`timezone_change`~~ This sniff has been removed as of WordPressCS 3.0.0 |

Существует ряд сниффов, которые используют группы функций, классов или ключей массива в качестве основы для своих проверок. Группировка обычно основана на функциональности.

Например: группа error_log в анализаторе WordPress.PHP.DevelopmentFunctions проверяет ряд функций, связанных с обработкой ошибок, таких как error_log(), var_dump(), print_r(), print. debug_backtrace()` и многое другое.

Один снифф может обрабатывать проверки неограниченного количества групп. Группы, которые в настоящее время обрабатываются каждым анализатором, перечислены в таблице выше.

Свойство exclude позволяет отключить проверки для одной или нескольких групп, не отключая полностью анализ.

Чтобы узнать, к какой группе принадлежит та или иная функция, посмотрите исходный код сниффа или запустите PHPCS с опцией `-s`, чтобы увидеть коды ошибок. Код будет выглядеть так: Standard.Category.Sniff.ErrorCode. Имя группы будет первой частью errorCode.

Группы, подлежащие исключению, должны быть представлены в виде массива.

```xml
<!-- Exclude one group. -->
<rule ref="WordPress.WP.DiscouragedFunctions">
	<properties>
		<property name="exclude" type="array">
			<element value="query_posts"/>
		</property>
	</properties>
</rule>

<!-- Exclude multiple groups. -->
<rule ref="WordPress.WP.DiscouragedFunctions">
	<properties>
		<property name="exclude" type="array">
			<element value="query_posts"/>
			<element value="wp_reset_query"/>
		</property>
	</properties>
</rule>
```

Если вы не хотите отключать всю группу, а хотите отключить сообщение только для _одной конкретной проверки из группы_, вы можете использовать синтаксис `<exclude name="Standard.Category.Sniff.ErrorCode">` в вашем набор правил.

Примечание. Если анализ, использующий это свойство, предоставляет только одну группу, исключение этой группы фактически отключит анализ. Однако использование свойства `exclude` вместо отключения полного анализа позволяет в будущем проверить ваш набор правил на случай, если в будущем к анализу будут добавлены новые группы.

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Files.FileName: игнорировать правила имени файла класса

| Название свойства         | Тип  | Доступно с:                 |
|---------------------------|------|----------|------------------|
| `strict_class_file_names` | bool | `true`   | 0.11.0           |

В WordPress [Справочнике по стандартам кодирования PHP] (https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#naming-conventions) говорится:
> Имена файлов классов должны основываться на имени класса с добавлением `class-`, а символы подчеркивания в имени класса должны быть заменены дефисами.

Это правило применимо к ядру WordPress, но вы можете отклониться от него для личных проектов.

Эта проверка включена по умолчанию. Чтобы отключить его, установите для свойства strict_class_file_names значение false.

```xml
<rule ref="WordPress.Files.FileName">
	<properties>
		<property name="strict_class_file_names" value="false"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.NamingConventions.ValidHookName: пользовательские разделители слов в именах хуков

| Название свойства          | Тип    | Доступно с:      |
|----------------------------|--------|------------------|
| `additionalWordDelimiters` | string | 0.10.0           |

В WordPress [Справочнике по стандартам кодирования PHP] (https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#naming-conventions) говорится:
> Используйте строчные буквы в названиях действий и фильтров. Разделяйте слова подчеркиванием.

Слова в именах хуков должны разделяться только подчеркиванием `_`. Однако исторически в WordPress Core также использовались тире «-». Точно так же существуют известные плагины и темы WordPress, которые используют другой разделитель слов в именах хуков.

Снифф `WordPress.NamingConventions.ValidHookName` по умолчанию разрешает только подчеркивание в качестве разделителя слов. Однако свойство «additionalWordDelimiters» позволяет вам добавить один или несколько дополнительных разрешенных разделителей слов.

Каждый символ, переданный свойству, будет рассматриваться как дополнительный разрешенный разделитель слов.

```xml
<!-- Add one extra word delimiter. -->
<rule ref="WordPress.NamingConventions.ValidHookName">
	<properties>
		<property name="additionalWordDelimiters" value="-"/>
	</properties>
</rule>

<!-- Add several extra word delimiters. -->
<rule ref="WordPress.NamingConventions.ValidHookName">
	<properties>
		<property name="additionalWordDelimiters" value="-/."/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.NamingConventions.ValidVariableName: исключения имен свойств в смешанном регистре

| Название свойства           | Тип   | Доступно с:      |
|-----------------------------|-------|------------------|
| `allowed_custom_properties` | array | 0.11.0           |

> :point_right: До версии WordPressCS 3.0.0 это свойство называлось `customPropertiesWhitelist`.

В WordPress [Справочнике по стандартам кодирования PHP] (https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#naming-conventions) говорится:
> Используйте строчные буквы в именах переменных.

Имена переменных и свойств классов должны быть строчными. Обработчик `WordPress.NamingConventions.ValidVariableName` будет учитывать известные исключения, такие как зарезервированные переменные PHP, а также основные переменные и свойства WordPress, имена которых были непоследовательными.

Тем не менее, если приложение, например, использует модули внешнего кода и расширяет класс PHP из одного из этих модулей, который не использует имена свойств змеиного регистра, может оказаться неизбежным использование определенного свойства класса со смешанным регистром.

Это свойство sniff позволяет вам объявить список известных имен свойств классов со смешанным регистром, используемых в вашем приложении. Имена свойств в смешанном регистре в этом списке впоследствии будут игнорироваться этим анализатором.

```xml
<rule ref="WordPress.NamingConventions.ValidVariableName">
	<properties>
		<property name="allowed_custom_properties" type="array">
			<element value="myMixedCasePropery"/>
			<element value="AnotherMixedCaseProperty"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WP.CronInterval: минимальный интервал

| Название свойства     | Тип      | Доступно с:      |
|----------------|------|----------|------------------|
| `min_interval` | int  | `900`    | 0.14.0           |

Снифф `WordPress.WP.CronInterval` предупреждает о добавлении расписаний cron с частотой повторения менее 15 минут (900 секунд).

Свойство min_interval позволяет установить произвольное значение минимального интервала. Значение должно передаваться в секундах.
```xml
<rule ref="WordPress.WP.CronInterval">
	<properties>
		<property name="min_interval" value="1800"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WP.PostsPerPage: настройка лимита сообщений

| Название свойства       | Тип      | Доступно с:      |
|------------------|------|----------|------------------|
| `posts_per_page` | int  | `100`    | 0.14.0           |

Снифф `WordPress.WP.PostsPerPage` предупреждает о запросах, использующих высокий предел разбиения на страницы. По умолчанию _"high"_ интерпретируется как _"более 100 сообщений"_.

Свойство posts_per_page позволяет установить произвольный лимит..

```xml
<rule ref="WordPress.WP.PostsPerPage">
	<properties>
		<property name="posts_per_page" value="200"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.DB.DirectDatabaseQuery: пользовательские функции кэширования запросов к базе данных

| Название свойства            | Тип   | Доступно с:      |
|------------------------------|-------|------------------|
| `customCacheGetFunctions`    | array | 0.6.0            |
| `customCacheSetFunctions`    | array | 0.6.0            |
| `customCacheDeleteFunctions` | array | 0.6.0            |

Анализ `WordPress.DB.DirectDatabaseQuery` проверяет любые запросы, сделанные к базе данных, с использованием кэшируемых функций WP, чтобы предотвратить ненужные запросы к базе данных несколько раз для одного и того же запроса.

Ваше приложение может иметь функции-оболочки, которые обрабатывают кэширование запросов к базе данных либо с помощью собственных функций WP, либо с помощью вашего собственного механизма кэширования.

Вышеуказанные свойства позволяют добавлять имена этих функций в список функций, которые get/set/delete и кэшируют запросы к базе данных.

```xml
<rule ref="WordPress.DB.DirectDatabaseQuery">
	<properties>
		<property name="customCacheGetFunctions" type="array">
			<element value="prefix_get_from_db_and_cache"/>
			<element value="prefix_also_get_from_db_and_cache"/>
		</property>
		<property name="customCacheSetFunctions" type="array">
			<element value="prefix_get_from_db_and_cache"/>
		</property>
		<property name="customCacheDeleteFunctions" type="array">
			<element value="prefix_remove_from_db_cache"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Security.NonceVerification/ValidatedSanitizedInput: пользовательские функции очистки ввода

| WordPress Снифф                    | Название свойства                     | Тип           | Доступно с:      |
|------------------------------------|---------------------------------------|---------------|------------------|
| `Security.ValidatedSanitizedInput` | `customSanitizingFunctions`           | array         | 0.5.0            |
| `Security.ValidatedSanitizedInput` | `customUnslashingSanitizingFunctions` | array         | 0.5.0            |
| `Security.NonceVerification`       | `customSanitizingFunctions`           | array         | 0.11.0           |
| `Security.NonceVerification`       | `customUnslashingSanitizingFunctions` | array         | 0.11.0           |

Анализ `WordPress.Security.ValidatedSanitizedInput` проверяет, что входные переменные (`$_GET` / `$_POST`) не имеют косой черты и очищаются перед использованием.
Те же проверки выполняются специально для входной переменной nonce в сниффе `WordPress.Security.NonceVerification`.

Для этого учитываются все безопасные функции удаления и очистки ядра PHP и WordPress.

В вашем приложении могут быть встроенные функции-оболочки, которые обрабатывают разделение и очистку пользовательского ввода либо с помощью собственных функций WP, либо с помощью других средств.

Вышеупомянутые свойства позволяют добавлять имена этих функций в списки известных функций, которые устраняют косую черту или очищают пользовательский ввод.

Рекомендуется использовать одни и те же списки функций для обоих свойств для всех сниффов, поддерживающих эти свойства.

```xml
<rule ref="WordPress.Security.ValidatedSanitizedInput">
	<properties>
		<property name="customSanitizingFunctions" type="array">
			<element value="prefix_sanitize_url"/>
			<element value="prefix_sanitize_postal_code"/>
		</property>
		<property name="customUnslashingSanitizingFunctions" type="array">
			<element value="prefix_sanitize_unslash_url"/>
		</property>
	</properties>
</rule>

<rule ref="WordPress.Security.NonceVerification">
	<properties>
		<property name="customSanitizingFunctions" type="array">
			<element value="prefix_sanitize_url"/>
			<element value="prefix_sanitize_postal_code"/>
		</property>
		<property name="customUnslashingSanitizingFunctions" type="array">
			<element value="prefix_sanitize_unslash_url"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Security.ValidatedSanitizedInput: область проверки ввода

| Название свойства                | Тип  | По умолчанию: | Доступно с:      |
|----------------------------------|------|---------------|------------------|
| `check_validation_in_scope_only` | bool | `false`       | 0.3.0            |

Снифф `WordPress.Security.ValidatedSanitizedInput` проверяет, что входные переменные (`$_GET` / `$_POST`) проверены перед использованием.
_"Проверено"_ в этом контексте означает, что перед использованием необходимо проверить существование входной переменной с помощью `isset()` или `empty()`.

Переменная `check_validation_in_scope_only` позволяет настроить, где анализатор ищет эту проверку.

```php
// When `check_validation_in_scope_only` is `false`, this is considered valid:
if ( ! isset( $_GET['post_id'] ) ) {
	// Do stuff, like maybe return or exit (but could be anything)
}

foo( $_GET['post_id'] );

// When `check_validation_in_scope_only` is `true`, the above would be invalid.
// In that case, the variable will only be considered validated if used within
// the scope of the validating condition, like this:
if ( isset( $var ) ) {
	foo( $var );
}
```

По умолчанию для свойства установлено значение `false`. Вы можете изменить это значение в своем наборе правил на `true`, если хотите ограничить использование входных переменных только условиями проверки области действия.

```xml
<rule ref="WordPress.Security.ValidatedSanitizedInput">
	<properties>
		<property name="check_validation_in_scope_only" value="true"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Security.EscapeOutput: пользовательские функции экранирования вывода

| Property name                | Type  | Available since: |
|------------------------------|-------|------------------|
| `customEscapingFunctions`    | array | 0.5.0 (0.3.0)    |
| `customAutoEscapedFunctions` | array | 0.3.0            |

Снифф `WordPress.Security.EscapeOutput` проверяет, что весь вывод экранирован.
Для этого учитываются все основные функции PHP и WordPress, которые безопасно экранируют данные.

В вашем приложении могут быть функции-оболочки, которые обрабатывают экранирование выходных данных либо с помощью собственных функций WordPress, либо другими способами.

Вышеупомянутые свойства позволяют вам добавлять имена этих функций в список известных функций, которые экранируют вывод (`customEscapingFunctions`), или в список известных функций, которые возвращают предварительно экранированные данные (`customAutoEscapedFunctions`).

```xml
<rule ref="WordPress.Security.EscapeOutput">
	<properties>
		<property name="customEscapingFunctions" type="array">
			<element value="prefix_escape_form_value"/>
			<element value="prefix_escape_form_id"/>
		</property>
		<property name="customAutoEscapedFunctions" type="array">
			<element value="prefix_get_escaped_value"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Security.EscapeOutput: пользовательские функции печати

| Название свойства         | Тип   | Доступно с:      |
|---------------------------|-------|------------------|
| `customPrintingFunctions` | array | 0.4.0            |

Снифф `WordPress.Security.EscapeOutput` проверяет, что весь вывод экранирован.
Для этого проверяется использование всех основных функций PHP и WordPress, а также языковых конструкций PHP, которые генерируют выходные данные, таких как `echo`, `print()`, `_e()`, `wp_die()`.

В вашем приложении могут быть специальные функции, генерирующие выходные данные. Если вы хотите применить проверку `WordPress.Security.EscapeOutput` для данных, передаваемых в эти функции, вам нужно будет добавить их в список функций, которые будут проверяться.

Для этого передайте имена ваших пользовательских функций печати в анализатор через ваш набор правил.

```xml
<rule ref="WordPress.Security.EscapeOutput">
	<properties>
		<property name="customPrintingFunctions" type="array">
			<element value="prefix_print_form_select_box"/>
			<element value="print_form_text_field"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Security.NonceVerification: пользовательские функции проверки nonce

| Property name                      | Type  | Available since: |
|------------------------------------|-------|------------------|
| `customNonceVerificationFunctions` | array | 0.5.0            |

Снифф `WordPress.Security.NonceVerification` проверяет, что вызов проверки nonce выполняется перед использованием любых входных переменных, не являющихся nonce (`$_POST`/`$_FILE`/`$_GET`/`$_REQUEST`).

Для этого анализатор ищет вызов известных основных функций WordPress, которые проверяют nonce.

Если вам неясно, почему вам следует использовать одноразовые номера, обратитесь к [блогу разработчиков] (https://developer.wordpress.org/news/2023/08/understand-and-use-wordpress-nonces-properly/).

В вашем приложении могут быть функции-оболочки, которые обрабатывают проверку nonce либо с помощью собственных функций WordPress, либо другими способами.

Вышеупомянутое свойство позволяет добавлять имена этих функций в список известных функций проверки `nonce`.

```xml
<rule ref="WordPress.Security.NonceVerification">
	<properties>
		<property name="customNonceVerificationFunctions" type="array">
			<element value="prefix_verify_nonce"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WhiteSpace.ControlStructureSpacing: пустые строки в начале и конце управляющих структур.

| Название свойства  | Тип  | Доступно с:                 |
|--------------------|------|----------|------------------|
| `blank_line_check` | bool | `false`  | 0.2.0            |

Обработчик `WordPress.WhiteSpace.ControlStructureSpacing` имеет возможность проверять наличие случайных пустых строк в начале и конце управляющих структур и удалять их с помощью средства исправления.

По умолчанию эта проверка отключена. Чтобы включить его, установите для свойства `blank_line_check` значение `true`.

```xml
<rule ref="WordPress.WhiteSpace.ControlStructureSpacing">
	<properties>
		<property name="blank_line_check" value="true"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WhiteSpace.ControlStructureSpacing: пустые строки после управляющих структур

| Property name            | Type | Default: | Available since: |
|--------------------------|------|----------|------------------|
| `blank_line_after_check` | bool | `true`   | 0.3.0            |

Обработчик `WordPress.WhiteSpace.ControlStructureSpacing` имеет возможность проверять наличие пустых строк после управляющих структур и удалять их с помощью средства исправления.

Эта проверка включена по умолчанию. Чтобы отключить его, установите для свойства `blank_line_after_check` значение `false`.

```xml
<rule ref="WordPress.WhiteSpace.ControlStructureSpacing">
	<properties>
		<property name="blank_line_after_check" value="false"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WhiteSpace.ControlStructureSpacing: пробел перед двоеточием в альтернативном синтаксисе

| Название свойства    | Тип    | Доступно с:                   |
|----------------------|--------|------------|------------------|
| `space_before_colon` | string | `required` | 0.4.0            |

Для [структур управления, использующих альтернативный синтаксис](http://php.net/manual/en/control-structures.alternative-syntax.php) – как часто используется в темах – снифф `WordPress.WhiteSpace.ControlStructureSpacing` проверяет наличие пробел между условием и двоеточием.

```php
// Good:
<php if ( isset( $foo ) ) : ?>
Foo!
<?php endif; ?>
```
```php
// Bad:
<php if ( isset( $foo ) ): ?>
Foo!
<?php endif; ?>
```

Это пространство требуется по умолчанию.

Вы можете изменить это требование, установив свойство space_before_colon. Допустимые значения: «обязательный», «запрещенный» (пробел не разрешен), «необязательный» (проверка пропускается).

```xml
<rule ref="WordPress.WhiteSpace.ControlStructureSpacing">
	<properties>
		<property name="space_before_colon" value="forbidden"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Arrays.ArrayDeclarationSpacing: принудительное преобразование ассоциативных массивов из одного элемента в многострочные.

| Название свойства                                  | Тип  | По умолчанию: | Доступно с:      |
|----------------------------------------------------|------|---------------|------------------|
| `allow_single_item_single_line_associative_arrays` | bool | `true`        | 0.14.0           |

Начиная с WordPressCS 0.11.0, снифф `WordPress.Arrays.ArrayDeclarationSpacing` содержал проверку того, что любой ассоциативный массив является многострочным.
В августе 2017 года руководство WP Core было скорректировано и теперь требует этого только для многоэлементных ассоциативных массивов, и анализ был скорректирован соответствующим образом. Это изменение включено в WordPressCS начиная с версии 0.14.0.

Установив для свойстваallow_single_item_single_line_associative_arrays значение false, анализатор вернется к исходному поведению и продолжит требовать многострочного форматирования для всех ассоциативных массивов, независимо от количества элементов массива.

```xml
<rule ref="WordPress.Arrays.ArrayDeclarationSpacing">
	<properties>
		<property name="allow_single_item_single_line_associative_arrays" value="false"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Arrays.MultipleStatementAlignment: разрешить появление новых строк

| Название свойства  | Тип  | По умолчанию: | Доступно с:      |
|--------------------|------|---------------|------------------|
| `ignoreNewlines`   | bool | `true`        | 0.14.0           |

Анализ `WordPress.Arrays.MultipleStatementAlignment` проверяет, что все операторы присваивания массива, то есть двойные стрелки - `=>` -, в многострочном массиве с несколькими операторами выровнены.

Чтобы избежать чрезмерно длинных строк, иногда оператор присваивания массива будет находиться на новой строке:
```php
$array = array(
    'really_long_array_key'
        => 'an even longer value........................................................',
);
```

По умолчанию этот стиль определения массива разрешен.

Установив для свойства `ignoreNewlines` значение `false`, вы можете заставить анализатор выдавать ошибки и автоматически исправлять их при запуске `phpcbf`.

```xml
<rule ref="WordPress.Arrays.MultipleStatementAlignment">
	<properties>
		<property name="ignoreNewlines" value="false"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Arrays.MultipleStatementAlignment: разрешить неточное выравнивание

| Название свойства  | Тип  | По умолчанию: | Доступно с:      |
|--------------------|------|---------------|------------------|
| `exact`            | bool | `true`        | 0.14.0           |

Анализ `WordPress.Arrays.MultipleStatementAlignment` проверяет, что все операторы присваивания массива, то есть двойные стрелки - `=>` -, в многострочном массиве с несколькими операторами выровнены.

Если свойство exact имеет значение true (по умолчанию), выравнивание должно быть ровно на 1 пробел от конца самого широкого индекса.

Установив для свойства `exact` значение `false`, такое поведение можно сделать более мягким.

Если установлено значение `false`, наибольший ключ индекса + 1 пробел принимается как минимум, и если преобладающее количество элементов уже выровнено по позиции, превышающей минимальное, эта преобладающая позиция выравнивания принимается как предпочтительное выравнивание.

Это позволяет получить более чистые различия, поскольку операторы массива не нужно перестраивать при удалении элемента массива с наибольшим ключом.

Пример:
```php
/*
 * Если для параметра `exact` установлено значение `true`, этот массив будет зафиксирован для выравнивания по концу.
 * of `even_longer_key` + 1 пробел.
 * Если для `exact` установлено значение `false`, приведенное ниже выравнивание будет принято как допустимое.
 *
 * И если для параметра `exact` установлено значение `false`, берется элемент массива `even_longer_key`
 * выход из массива не повлияет на выравнивание, тогда как с установленным `exact`
 * для `true`, операторы присваивания для всего массива потребуют
 * подлежит повторному выравниванию.
 */
$array = array(
    'short_key'         => 'value',
    'longer_key'        => 'value',
    'even_longer_key'   => 'value',
);
```

```xml
<rule ref="WordPress.Arrays.MultipleStatementAlignment">
	<properties>
		<property name="exact" value="false"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Arrays.MultipleStatementAlignment: максимальный столбец

| Название свойства  | Тип  | По умолчанию: | Доступно с:      |
|--------------------|------|---------------|------------------|
| `maxColumn`        | int  | `1000`        | 0.14.0           |

> **Примечание**: хотя значение по умолчанию для анализа составляет `1000`, значение параметра `WordPress-Core` для этого свойства равно `60`!
>
> Поскольку набор правил `WordPress-Core` включен в наборы правил `WordPress` и `WordPress-Extra`, значение `60` будет унаследовано этими двумя наборами правил.

Анализ `WordPress.Arrays.MultipleStatementAlignment` проверяет, что все операторы присваивания массива, то есть двойные стрелки - `=>` `-`, в многострочном массиве с несколькими операторами выровнены.

Если массив содержит очень длинные ключи или имеет много отступов/вложенности, такое выравнивание может сделать строки еще длиннее.

Чтобы избежать чрезмерно длинных строк, максимальная позиция в строке, по которой будет выровнен оператор присваивания массива, определяется свойством `maxColumn`.

Например, если для этого значения установлено значение `60`, как и для набора правил `WordPress-Core`, оно будет:
- если ожидаемый столбец `< 60`, выровнять по ожидаемому столбцу.
- если ожидаемый столбец `>= 60`, выровнять по столбцу `60`.
- для выбросов, то есть индексов массива, где конечная позиция выходит за пределы столбца `60`, стрелка не будет выравниваться, анализатор просто убедится, что между концом индекса массива и двойной стрелкой есть только один пробел.

N.B.: Значение `maxColumn` считается жестким, т.е. включает отступы, поэтому устанавливать его очень низкое значение не рекомендуется.

```xml
<rule ref="WordPress.Arrays.MultipleStatementAlignment">
	<properties>
		<property name="maxColumn" value="80"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Arrays.MultipleStatementAlignment: работа с многострочными элементами

| Название свойства     | Тип    | По умолчанию: | Доступно с:      |
|-----------------------|--------|---------------|------------------|
| `alignMultilineItems` | string | `always`      | 0.14.0           |

Анализ `WordPress.Arrays.MultipleStatementAlignment` проверяет, что все операторы присваивания массива, то есть двойные стрелки - `=>` `-`, в многострочном массиве с несколькими операторами выровнены.

Однако иногда могут существовать сложные вложенные массивы, что затрудняет выравнивание операторов присваивания массива верхнего уровня.

С помощью этого свойства вы можете включить или отключить выравнивание оператора стрелки для элементов многострочного массива, например элементов массива со значением другого массива.

**Примечание**:
Вопрос о том, считается ли элемент многострочным, зависит от **значения** элемента, а не от ключа.

#### Допустимые значения свойства:
- `всегда`: по умолчанию. Выровнять все элементы массива независимо от однострочного/многострочного.
- `никогда`: никогда не выравнивать элементы массива, занимающие несколько строк.

    Это обеспечит наличие одного пробела между индексом массива и оператором двойной стрелки для элементов многострочного массива, независимо от выравнивания остальных элементов массива.

    Однако многострочные элементы, в которых стрелка уже выровнена по «ожидаемому» выравниванию, останутся в покое.
- оператор + число: выравнивайте оператор для элементов многострочных массивов только в том случае, если процент многострочных элементов проходит сравнение.
    - Поскольку это процент, число должно быть от 0 до 100.
    - Поддерживаемые операторы: `<`, `<=`, `>`, `>=`, `==`, `=`, `!=`, `<>`
    - Процент рассчитывается для всех элементов массива (с оператором присваивания и без него).
    — (Новое) ожидаемое выравнивание будет рассчитываться только на основе выравниваемых элементов.
    - Однако многострочные элементы, в которых стрелка уже выровнена по (новому) «ожидаемому» выравниванию, останутся в покое.

    Примеры:
    * Установка значения `!=100` или `<100` означает, что выравнивание будет выполняться, если только *все* элементы массива не являются многострочными.
       Вероятно, это наиболее часто желаемая ситуация.
    * Установка значения `=100` означает, что выравнивание будет выполняться только в том случае, если *все* элементы массива многострочные.
    * Установка значения `<50` означает, что большинство элементов массива должны быть однострочными, прежде чем выравнивание будет выполняться для многострочных элементов массива.
    * Установка этого значения в `=0` бесполезна, поскольку в этом случае в массиве все равно нет многострочных элементов.

Этот параметр будет учитывать настройки `ignoreNewlines` и `maxColumnn`.

```xml
<rule ref="WordPress.Arrays.MultipleStatementAlignment">
	<properties>
		<property name="alignMultilineItems" value="!=100"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.PHP.NoSilencedErrors: длина фрагмента контекстного кода

| Название свойства   | Тип  | По умолчанию: | Доступно с:      |
|---------------------|------|---------------|------------------|
| `context_length`    | int  | `6`           | 1.1.0            |

Анализ `WordPress.PHP.NoSilencedErrors` обнаруживает использование оператора контроля ошибок PHP `@`.

Предупреждающее сообщение из этого фрагмента кода отображает короткий фрагмент кода, который дает представление о контексте, в котором было обнаружено использование оператора контроля ошибок.

Свойство context_length позволяет настроить длину (в токенах) отображаемого фрагмента кода.

```xml
<rule ref="WordPress.PHP.NoSilencedErrors">
	<properties>
		<property name="context_length" value="8"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.PHP.NoSilencedErrors: использовать список встроенных функций

| Название свойства     | Тип  | По умолчанию: | Доступно с:      |
|-----------------------|------|---------------|------------------|
| `usePHPFunctionsList` | bool | `true`        | 1.1.0            |

> :point_right: До WordPressCS 3.0.0 это свойство называлось `use_default_whitelist`.

В WordPress [Справочнике по стандартам кодирования PHP] (https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#error-control-operator) говорится:

> > PHP поддерживает один оператор контроля ошибок: знак `(@)`. При добавлении к выражению в PHP любая диагностическая ошибка, которая может быть сгенерирована этим выражением, будет подавлена.
>
> Хотя этот оператор существует в `Core`, он часто используется лениво вместо правильной проверки ошибок. Его использование крайне не рекомендуется.

Анализ `WordPress.PHP.NoSilencedErrors` обнаруживает использование оператора контроля ошибок PHP `@`.

В редких случаях никакая проверка ошибок не может предотвратить возникновение ошибок PHP, и использование оператора контроля ошибок можно считать законным.

Снифф `WordPress.PHP.NoSilencedErrors` поставляется со списком по умолчанию ограниченного набора известных встроенных функций PHP, к которым это применимо.

Хотя предупреждения, выдаваемые этими функциями, являются законными и должны быть разрешены для регистрации, также можно предположить, что их следует отключить для конечных пользователей, которые не имеют ни малейшего понятия, как обрабатывать предупреждения такого типа.

Свойство `usePHPFunctionsList` определяет, должен ли при анализе использоваться встроенный список известных функций или нет.

Для набора правил `WordPress-Core` для этого свойства установлено значение по умолчанию — true.

Для набора правил `WordPress-Extra` для этого свойства установлено значение `false`, т. е. оператор контроля ошибок вообще не должен использоваться.

```xml
<rule ref="WordPress.PHP.NoSilencedErrors">
	<properties>
		<property name="usePHPFunctionsList" value="true"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.PHP.NoSilencedErrors: список разрешенных настраиваемых функций.

| Название свойства            | Тип   | Доступно с:      |
|------------------------------|-------|------------------|
| `customAllowedFunctionsList` | array | 1.1.0            |

> :point_right: До WordPressCS 3.0.0 это свойство называлось `custom_whitelist`.

В WordPress [Справочнике по стандартам кодирования PHP] (https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#error-control-operator) говорится:

> PHP поддерживает один оператор контроля ошибок: знак `(@)`. При добавлении к выражению в PHP любая диагностическая ошибка, которая может быть сгенерирована этим выражением, будет подавлена.
>
> Хотя этот оператор существует в Core, он часто используется лениво вместо правильной проверки ошибок. Его использование крайне не рекомендуется.

Анализ `WordPress.PHP.NoSilencedErrors` обнаруживает использование оператора контроля ошибок PHP `@`.

Свойство `customAllowedFunctionsList` позволяет предоставить список имен функций, для которых - когда оператор контроля ошибок обнаруживается как используемый для этой функции - предупреждение не выдается.

```xml
<rule ref="WordPress.PHP.NoSilencedErrors">
	<properties>
		<property name="customAllowedFunctionsList" type="array">
			<element value="unlink"/>
			<element value="preg_match"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.Utils.I18nTextDomainFixer: заменить text_domain

| Название свойства     | Тип    | Доступно с:      |
|-----------------------|--------|------------------|
| `old_text_domain`     | array  | 1.2.0            |
| `new_text_domain`     | string | 1.2.0            |

Снифф `WordPress.Utils.I18nTextDomainFixer` может заменить текстовый домен, используемый в базе кода.

Снифф может исправить текстовые домены как в вызовах функций `I18n`, так и в заголовке плагина/темы.

Чтобы активировать анализ, необходимо установить оба свойства.

Задайте для `old_text_domain` массив с одним или несколькими (старыми) именами текстовых доменов, которые необходимо заменить.
Установите для `new_text_domain` правильный (новый) текстовый домен в виде строки.

```xml
<rule ref="WordPress.Utils.I18nTextDomainFixer">
	<properties>
		<property name="old_text_domain" type="array">
			<element value="old_domain_A"/>
			<element value="old_domain_B"/>
		</property>
		<property name="new_text_domain" value="new_domain"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


## Необязательные, но нежелательные свойства

### WordPress.WP.GlobalVariablesOverride: проверить глобальное пространство имен

| Название свойства       | Тип  | По умолчанию: | Доступно с: |
|-------------------------|------|----------|------------------|
| `treat_files_as_scoped` | bool | `false`  | 1.1.0            |

Снифф `WordPress.WP.GlobalVariablesOverride` проверяет, переопределяются ли переменные WordPress, объявленные в глобальном пространстве имен, плагинами или темами - что является плохой практикой, поскольку делает их ненадежными для других плагинов/тем, а также для самого WordPress.

Иногда файлы - особенно _views_ - включаются из функции в другой файл, делая все объявления переменных в файле _view_ локальными для этой функции.
В этом случае этот анализ может привести к ложным срабатываниям (начиная с WordPressCS 1.1.0).

До версии WordPressCS 1.1.0 анализатор проверял переменные только в глобальном пространстве имен файла, когда встречался `глобальный` оператор, ссылающийся на переменную.

> Хотя включение _view_ из функции может быть распространенным вариантом использования такого файла, нет _гарантии_ того, что файл _view_ всегда будет включаться из функции, поэтому использование имен переменных, которые пересекаются с глобальными переменными WordPress, все равно следует использовать. считается плохой практикой.

Чтобы вернуться к поведению анализа до версии WordPressCS 1.1.0, для свойства `treat_files_as_scoped` можно установить значение `true`.

К сожалению, в настоящее время невозможно установить это свойство только для выбранной группы файлов. Учитывая это, установка этого свойства не рекомендуется.

```xml
<rule ref="WordPress.WP.GlobalVariablesOverride">
	<properties>
		<property name="treat_files_as_scoped" value="true"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


## Удалены свойства

<details>

<summary>Историческая справка об удаленных объектах недвижимости</summary>

### WordPress.WhiteSpace.ControlStructureSpacing: проверка пробелов на замыкания

> :x: Это свойство было удалено в WordPressCS 3.0.0.
> Замыкания теперь всегда будут иметь 1 пробел между ключевым словом `function` и открывающими круглыми скобками.

| Название свойства                  | Тип  | По умолчанию: | Доступно с:      | Удаленно: |
|------------------------------------|------|---------------|------------------|-----------|
| `spaces_before_closure_open_paren` | int  | `-1`          | 0.7.0            | 3.0.0     |

Снифф `WordPress.WhiteSpace.ControlStructureSpacing` имеет возможность проверить, есть ли пробел между ключевым словом `function` и открывающей круглой скобкой для [замыканий] (http://php.net/manual/en/functions.anonymous. php).

По умолчанию эта проверка отключена.

Чтобы включить его, установите для свойства `spaces_before_closure_open_paren` значение либо `0` (пробел запрещен: `function() {}` ), либо `1` (требуется пробел: `function () {}`).

```xml
<rule ref="WordPress.WhiteSpace.ControlStructureSpacing">
	<properties>
		<property name="spaces_before_closure_open_paren" value="0"/>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WhiteSpace.PrecisionAlignment: исключить определенные токены

> :x: Этот фрагмент был заменен в WordPressCS 3.0.0 на фрагмент [`Universal.Whitespace.PrecisionAlignment`](https://github.com/PHPCSStandards/PHPCSExtra#universalwhitespaceprecisionalignment-wrench-books).

| Название свойства       | Тип   | Доступно с:      | Удаленно:|
|-------------------------|-------|------------------|----------|
| `ignoreAlignmentTokens` | array | 0.14.0           | 3.0.0    |

Обработчик `WordPress.WhiteSpace.PrecisionAlignment` обнаруживает точное выравнивание, то есть отступ до позиции, не равной позиции табуляции.

Точное выравнивание редко требуется и не рекомендуется для WordPress Core.

Свойство `ignoreAlignmentTokens` позволяет предоставить список токенов, для которых (предыдущее) точное выравнивание должно игнорироваться.

```xml
<rule ref="WordPress.WhiteSpace.PrecisionAlignment">
	<properties>
		<property name="ignoreAlignmentTokens" type="array">
			<element value="T_COMMENT"/>
			<element value="T_INLINE_HTML"/>
		</property>
	</properties>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>


### WordPress.WP.I18n: проверьте комментарии переводчиков

> :x: This property has been removed in WordPressCS 3.0.0.

| Название свойства           | Тип  | По умолчанию: |Доступно с:       | Удаленно:|
|-----------------------------|------|---------------|------------------|----------|
| `check_translator_comments` | bool | `true`        | 0.11.0           | 3.0.0    |

Позволяет отключить проверку комментариев переводчиков для текстовых строк, содержащих заполнители.

```xml
<rule ref="WordPress.WP.I18n">
	<properties>
		<property name="check_translator_comments" value="false"/>
	</properties>
</rule>
```

Примечание. Альтернативно вы можете добиться того же эффекта, используя следующий синтаксис в своем собственном наборе правил:
```xml
<rule ref="WordPress">
	<exclude name="WordPress.WP.I18n.TranslatorsCommentWrongStyle"/>
	<exclude name="WordPress.WP.I18n.MissingTranslatorsComment"/>
</rule>
```

<p align="right"><a href="#table-of-contents">вернуться</a></p>

</details>
