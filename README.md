# Result

Result is a language for defining and wiring together the parts of applications. Each element gets a name, a type, and a plain-language description. The same building blocks can be used for productivity tools, utilities, games, and other kinds of apps.

## Run a program

Install Node.js, then run a `.result` file from this folder:

```powershell
node src/cli.js example.result
```

Generate and open a browser preview from the elements printed by a program:

```powershell
node src/cli.js --preview --open example.result
```

The preview runs on a persistent local server with a stable URL for that `.result` file and preview runtime; it is separate from the VS Code launch/debug session, so resetting VS Code or refreshing the browser will not disconnect it. The server rereads the `.result` file whenever the page reloads. No HTML file is added to your project. Run without `--open` to print the preview URL instead.

The page title, colors, layout, cards, controls, and event rules are declared in the `.result` program. Style settings are optional and can be combined:

```result
pagecolor="gradient of pink and light blue"
pagetextcolor="#202033"
headertextcolor="#312e81"
textfont="Nunito, sans-serif"
layout="grid"
layoutcolumns=2
layoutgap=20
pagewidth=960
cardcolor="#ffffff"
cardtextcolor="#202033"
cardborderwidth=0
cardpadding=24
cardradius=0
cardshadow="none"
buttoncolor="pink"
buttontextcolor="#ffffff"
buttonradius=8
```

`pagecolor` also accepts gradients with more colors, separated by commas and an optional `and`, such as `pagecolor="gradient of navy, blue, and lightblue"`. Layouts are `stack` (the default), `grid`, or `row`. Grid columns can be set from 1 to 4; grids collapse to one column on small screens. Sizes and spacing are pixel values. `cardshadow` can be `none`, `soft`, or `strong`. Colors accept standard CSS color names or hex values.

The existing `roundCorner` setting remains supported as a shared corner-radius setting. `cardradius` and `buttonradius` override it independently; set either to `0` for square corners. With no style settings, the preview keeps its built-in appearance.

Run the Result-authored checks with:

```powershell
node src/cli.js --test test/app.result
```

Result tests use `assert(condition, message)`, element properties such as `taskInput.type`, and plain-language preview checks, for example `assert(check that preview shows app screen, "The screen renders")`.
Lexer tests can use a named block:

```result
test lexer {
    test that a word becomes a word token
    test that a number becomes a number token
}
```

## Define an application

```result
taskInput = input where you write a task.
addTaskButton = button you press to add the task.
taskList = list that displays your tasks.
removeTaskButton = button you press to remove a finished task.

if addTaskButton is pressed then add task taskInput to taskList
if removeTaskButton is pressed then delete one task from taskList

print taskInput
print addTaskButton
```

Every application element is declared with a unique name, its type, and what it does. Element types currently include `button`, `input`, `list`, `screen`, `text`, `number`, `arrow`, and `box`.

The first rule adds the input's task to the list. The second removes one checked task when the remove button is pressed. A button can also open a screen:

```result
startButton = button you press to start the app.
mainMenu = screen that shows the main menu.

if startButton is pressed then open mainMenu

print startButton
print mainMenu
```

Screens targeted by an `open` rule start hidden. Pressing the button opens the target screen and hides any other screens.

## Language reference

- Element declarations: `name = type description`
- Website styling: `pagecolor`, `pagetextcolor`, `headertextcolor`, `textfont`, `layout`, and the `card...` and `button...` settings shown above
- Button rules: `if buttonName is pressed then add task inputName to listName`, `if buttonName is pressed then delete one task from listName`, or `if buttonName is pressed then open screenName`
- Animated text: `animate text "Hello!" (left to right)` displays text that slides into view.
- Element animation: `if startButton is pressed then animate mainMenu (top to bottom)` animates a declared element when the button is pressed. The animated element must be printed, and the trigger must be a button. Directions can be `left to right`, `right to left`, `top to bottom`, `bottom to top`, or `spin`.
- Coupon wheel: `if wheelButton is pressed then animate couponWheel (spin) and display a random coupon from couponWheelList` draws a segmented wheel from comma- or `or`-separated choices in the source text element's description, spins it, and displays a random coupon. Declare an `arrow` and a `box`, then connect them with `if pointerArrow points to a coupon then display coupon on textBox`; the selected coupon appears in that box.
- Event checks: `check if buttonName adds task`, `check if buttonName deletes task`, `check if buttonName opens screen`, or `check if inputName is the source of the add rule`
- Variables: `let name = expression`; assign later with `name = expression`
- Output: `print expression`
- Values: numbers, strings, booleans (`true`, `false`), and `null`
- Math: `+`, `-`, `*`, `/`, `%`
- Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`
- Logic: `and`, `or`, `not`
- Branching: `if condition { ... } else { ... }`
- Repetition: `while condition { ... }`
- Functions: `fn name(parameter) { ... }`, `return expression`
- Comments: `// comment`
- Interpreter helpers: `array()`, `append(list, value)`, `length(value)`, `at(value, index)`, `setAt(list, index, value)`, `slice(text, start, end)`, `toNumber(text)`, and `fail(message, line)`

Each statement goes on its own line. Braces group blocks. Parentheses can group expressions or call functions.

The self-hosted interpreter work starts in `src/interpreter.result`. Its `tokenize(source)` function turns source text into a list of `[type, value, line]` entries and ends with an `eof` entry.

## VS Code support

Open `result-language` as a VS Code extension project and open `example.result`. The workspace associates `.result` files with the **Result** language mode. Choose **Run → Start Debugging** and select **Preview current Result file in browser** to run the active `.result` file and open its styled app preview. Choose **Run Result Language Extension Host** to test the language extension itself.

## Project status

This is an early language implementation. Result source declares app elements, theme values, and event rules; the preview runtime renders those declarations as a browser app. Result-authored checks live in `.result` files under `test`.

## Known limitations and needs fixing

- Result is still an early language. Syntax and features may change as the language develops.
- The set of built-in interface elements is small. More widgets and ways to customize individual components are needed.
- Preview layout and page structure are still limited. More flexible ways to arrange app content and build different kinds of pages are planned.
