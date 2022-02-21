# Valid Key Combinations

## General

KeyCombiner goes to great lengths to try and find out which key combinations are valid. It does this to be able to exclude invalid combinations from practice. Encountering combinations that cannot be typed during practice is annoying.

In the eyes of KeyCombiner, a valid key combination contains only valid key names that are separated by either `+` or ` ` (space).

For a combination to work properly during practice, it is also important that key names separated by `+` contain only a single non-modifier key. However, it is fine if non-modifier keys are separated by ` ` (space) to denote a sequence.

Key names are _not_ case sensitive, meaning that _Ctrl_ is the same as _ctrl_.

## Available Modifier Names

* <kbd>cmd</kbd>
* <kbd>ctrl</kbd>
* <kbd>alt</kbd>
* <kbd>shift</kbd>
* <kbd>meta</kbd>

## Available Non-Modifier Key Names

* <kbd>0</kbd> to <kbd>9</kbd>
* <kbd>a</kbd> to <kbd>z</kbd>
* <kbd>F1</kbd> to <kbd>F12</kbd>
* <kbd>plus</kbd>
* <kbd>backspace</kbd>
* <kbd>tab</kbd>
* <kbd>enter</kbd>
* <kbd>esc</kbd>
* <kbd>capslock</kbd>
* <kbd>space</kbd>
* <kbd>pageup</kbd> and <kbd>pagedown</kbd>
* <kbd>home</kbd> and <kbd>end</kbd>
* <kbd>up</kbd>, <kbd>down</kbd>, <kbd>left</kbd> and <kbd>right</kbd>
* <kbd>ins</kbd>
* <kbd>del</kbd>
* <kbd>numlock</kbd>
* <kbd>prtsc</kbd>
* <kbd>.</kbd>
* <kbd>-</kbd>
* <kbd>,</kbd>
* <kbd>;</kbd>
* <kbd>=</kbd>
* <kbd>`</kbd>
* <kbd>'</kbd>
* <kbd>]</kbd>
* <kbd>[</kbd>
* <kbd>/</kbd>
* <kbd>\\</kbd>
* <kbd>*</kbd>
* Numpad keys:
  - <kbd>numpad0</kbd> - <kbd>numpad9</kbd>

## Excluded Combinations

Some combinations with valid keys are excluded from practice because web browsers or operating systems intercept them.

### Web

Some web browser keyboard shortcuts cannot be overriden by websites. Hence they are excluded from practice when using KeyCombiner via a browser:

- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>n</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>t</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>w</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>Tab</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>shift</kbd>+<kbd>n</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>shift</kbd>+<kbd>t</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>shift</kbd>+<kbd>w</kbd>
- <kbd>ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>shift</kbd>+<kbd>Tab</kbd>
- <kbd>ctrl</kbd>+<kbd>f4</kbd>

These combinations are frequently used also in other software, therefore it is unfortunate that they cannot be practiced with KeyCombiner in the browser. Fortunately, KeyCombiner Desktop allows practicing these combinations.

### Desktop and Web

KeyCombiner Desktop enables practicing of any key combination that is not intercepted at an operating system level. Currently, these combinations are not included when practicing:

- <kbd>alt</kbd>+<kbd>f4</kbd>
- <kbd>alt</kbd>+<kbd>tab</kbd>
- <kbd>cmd</kbd>+<kbd>q</kbd>
