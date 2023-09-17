- Установите PHP_CodeSniffer и стандарты кодирования WordPress согласно [инструкции по установке для глобальной установки в файле readme](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/blob/develop/README.md#installation).
- Установите [linter-phps](https://atom.io/packages/linter-phpcs) via Atom's package manager.
- Запустите `what phpcs`, чтобы получить путь к исполняемому файлу `phpcs`.
- Откройте настройки пакета linter-phpcs; введите путь к исполняемому файлу `phpcs` и один из стандартов кодирования, указанных выше (например, `WordPress` и т. д.).
- Ниже этих настроек найдите настройку «Ширина вкладки» и измените ее на `4`.(https://cloud.githubusercontent.com/assets/224636/12740504/ce4e97b8-c941-11e5-8d83-c77a2470d58e.png)

![Atom Linter в действии с использованием стандартов кодирования WordPress](https://cloud.githubusercontent.com/assets/224636/12740542/131c5894-c942-11e5-9e31-5e020c993224.png)

- Обратите внимание, что некоторые элементы в файле конфигурации PHPCS могут привести к сбою линтинга, см. [linter-phpcs #95].(https://github.com/AtomLinter/linter-phpcs/issues/95#issuecomment-316133107) больше подробностей.
