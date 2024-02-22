## `EzConsoleCommand`
> Creates a new command for the console.


| Parameter | Description                                                                       | Required | Default value  |
| --------- | --------------------------------------------------------------------------------- | -------- | -------------- |
| name      | The name of the command.                                                          | Yes      |                |
| short     | The short name of the command.                                                    | No       | _empty string_ |
| desc      | The description of the command.                                                   | No       | _empty string_ |
| callback  | The function to call when the command is executed.                                | Yes      | -1             |
| args      | An array of `EzConsoleCommandArgument` or `EzConsoleArgumentWithOptions` objects. | No       | _empty array_  |

---

## `EzConsoleCommandArgument`
> Used to define an argument for a command. Arguments are used to pass data to the command callback.

| Parameter | Description                                            | Required | Default value  |
| --------- | ------------------------------------------------------ | -------- | -------------- |
| name      | The name of the argument.                              | Yes      |                |
| desc      | The description of the argument.                       | No       | _empty string_ |
| required  | True if the argument is required, false otherwise.     | No       | `true`         |
| type      | The type of the argument. (For type-ahead suggestions) | No       | `noone`        |

---

## `EzConsoleCommandArgumentWithOptions`
> Used to define an argument for a command with pre-defined options to choose. Arguments are used to pass data to the command callback.

| Parameter | Description                                                       | Required | Default value  |
| --------- | ----------------------------------------------------------------- | -------- | -------------- |
| name      | The name of the argument.                                         | Yes      |                |
| desc      | The description of the argument.                                  | No       | _empty string_ |
| required  | True if the argument is required, false otherwise.                | No       | `true`         |
| options   | An array with the options available. (For type-ahead suggestions) | No       | `[]`           |

---

## Asset types for arguments
> The asset types are used to define the type of the argument for type-ahead suggestions. The following table shows the ezConsole types supported and their respective values.

| Type on code              | Type on json        |
| ------------------------- | ------------------- |
| `noone`                   | "" (_empty string_) |
| `ezConsole_type_sprite`   | "sprite"            |
| `ezConsole_type_object`   | "object"            |
| `ezConsole_type_sound`    | "sound"             |
| `ezConsole_type_font`     | "font"              |
| `ezConsole_type_script`   | "script"            |
| `ezConsole_type_room`     | "room"              |
| `ezConsole_type_instance` | "instance"          |