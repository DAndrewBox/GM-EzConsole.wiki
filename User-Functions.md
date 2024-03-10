## Functions that you can use on EzConsole

### `ezConsole_log(message: string)`

> Log a message to the console as if it was an user input (includes timestamp).

| Argument  | Type   | Description         |
| --------- | ------ | ------------------- |
| message | string | The message to log. |

---

### `ezConsole_error(message: string)`
> Log an error message to the console.

| Argument  | Type   | Description         |
| --------- | ------ | ------------------- |
| message | string | The message to log. |

---

### `ezConsole_warn(message: string)`
> Log a warning message to the console.

| Argument  | Type   | Description         |
| --------- | ------ | ------------------- |
| message | string | The message to log. |

---

### `ezConsole_info(message: string)`
> Log an informational message to the console.

| Argument  | Type   | Description         |
| --------- | ------ | ------------------- |
| message | string | The message to log. |

---

### `ezConsole_is_open()`
> Check if the console is open on console window mode. Returns a boolean.

> [!NOTE]
> This function will always return `true` if the console is not in window mode and is visible. If your console is not in window mode, use `ezConsole_is_visible()` instead.

---

### `ezConsole_is_visible()`
> Check if the console is visible. Returns a boolean.

---

### `ezConsole_set_visible()`
> Set the console to be visible.

---

### `ezConsole_set_invisible()`
> Set the console to be invisible. Any console command will not be executed while the console is invisible.
