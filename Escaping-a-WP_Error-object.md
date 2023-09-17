Скажем, у вас есть такой код:

```php
if ( is_wp_error( $foo ) ) {
    wp_die( $foo );
}
```

WordPressCS выдаст вам ошибку типа:

> Ожидается, что следующей вещью будет экранирующая функция, а не `$foo`.

Если вы абсолютно уверены, что все данные в объекте `WP_Error` экранированы, вы можете использовать комментарий `phpcs:ignore`, чтобы WordPressCS проигнорировал его, например:

```php
wp_die( $foo ); // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped -- $foo is escaped before being passed in.
		// phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped — $foo экранируется перед передачей.
```

Однако обычно вам нужно избежать объекта `WP_Error` вместо того, чтобы игнорировать эту проблему. К сожалению, WordPress не включает никаких функций для экранирования объектов WP_Error. Поэтому вам придется создать свою собственную функцию, например:

```php
/**
* Экранируйте объект `WP_Error` для прямой передачи в `wp_die()`.
 *
 * Функция `wp_die()` принимает объект `WP_Error` в качестве первого параметра, но
 * не экранирует свое содержимое перед распечаткой его пользователю. Проходя мимо
 * объект через эту функцию, прежде чем передать его в `wp_die()`, вероятность
 * Следует избегать `XSS`.
 *
 * Пример:
 *
 * wp_die( my_prefix_escape_wp_error( $error ) );
 *
 * @param WP_Error $error The error to escape.
 *
 * @return WP_Error The escaped error.
 */
function my_prefix_escape_wp_error( $error ) {

	$code = $error->get_error_code();

	$error_data = $error->error_data;

	if ( isset( $error_data[ $code ]['title'] ) ) {
		$error_data[ $code ]['title'] = wp_kses(
			$error->error_data[ $code ]['title']
			, 'escape_wp_error_title'
		);
		$error->error_data = $error_data;
	}

	$all_errors = $error->errors;

	foreach ( $all_errors as $code => $errors ) {
		foreach ( $errors as $key => $message ) {
			$all_errors[ $code ][ $key ] = wp_kses(
				$message
				, 'escape_wp_error_message'
			);
		}
	}

	$error->errors = $all_errors;
	return $error;
}
```

Тогда вы можете избежать объекта `WP_Error` следующим образом:

```php
    wp_die( my_prefix_escape_wp_error( $foo ) );
```

Конечно, WordPressCS не распознает это как экранирующую функцию, если вы не измените свой собственный набор правил PHPCS следующим образом:

```xml
	<rule ref="WordPress.Security.EscapeOutput">
		<properties>
			<property name="customEscapingFunctions" type="array">
				<element value="my_prefix_escape_wp_error"/>
			</property>
		</properties>
	</rule>
```