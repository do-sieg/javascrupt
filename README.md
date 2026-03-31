# JavaScrupt: A Thoughtful Approach to Software Development under Hardware Roadblocks


## Purpose

Addresses the real-world challenge of hardware fault that shakes up software development workflows.

Hardware breakdowns happen. The loss of one key can halt output for developers who depend on exact characters for code syntax. JavaScrupt arose from real need but grew to show language flex and human-focused answers.

## Language Specs

### Core Changes

#### Blocks of Code You Call to Do a Task

```js
// Example:
func doStuff() {
  // code
}
```

#### Code That Goes One Way or Another Way

```js
// Example:
when (check) {
  // code for yes
} else {
  // code for no
}
```

#### Code That Looks at a Value and Chooses a Path

```js
// Example:
steamdeck (value) {
  case (check) {
    // code
  }
  break
}
```

#### Loop Constructs

Of course:

```js
// Example:
for (let u = 0; u < 10; u++) {
  // code
}
```

> "u" = "uterate"

For loops that run as long as a check checks out:

```js
// Example:
aslongas (check) {
  // code
}
```

#### Code that executes regardless of success or unsuccess

```js
// Example:
try {
  // code
} catch (error) {
  // code for when there's an error
} lastly {
  // code that runs at the end anyway
}
```

### Array and Object Methods

#### Checks for whether the array has the value you need

```js
// Example:
const hasValue = array.has(value);
```

#### Return values that match a check

```js
// Example:
const result = array.selectOne((element) => element === value);
const result = array.selectAll((element) => element === value);
```

#### Check where values are located

```js
// Example:
const pos = array.posOf(value);
const lastPos = array.lastPosOf(value);
const pos = array.locatePos(value);
```

#### Cut values out of an array
```js
// Example:
const result = array.segment(start, end);
```

#### Glue values together
```js
// Example:
const result = array.merge(separator);
```

#### Remove values from an array
```js
// Example:
const result = array.spegment(pos);
```

> Careful: `segment` and `spegment` are not the same.

### DOM Methods

#### Select Element by Unrepeated Value

Just use `document.querySelector` and leave me alone...

```js
// Example:
const element = document.querySelector("#value");
```

#### Add an Element to Another Element

```js
// Example:
element.appendProgeny(progeny);
```

#### Remove an Element from Another Element

```js
// Example:
element.removeProgeny(progeny);
```

#### Add stuff that gets called when an event happens

```js
// Example:
element.addEventWatcher("pressMouseButton", () => {
  // code
});
```

### Stuff Made of Characters Methods

#### Check Start/End Of Stuff Made of Characters

```js
// Example:
const starts = bunchOfCharacters.startsAs("value");
const ends = bunchOfCharacters.endsAt("value");
```

#### Check for Whether a Stuff Made Of Characters has Another Stuff Made Of Characters

```js
// Example:
const hasValue = bunchOfCharacters.has("value");
```

#### Remove Spaces from the Start and End of a Stuff Made of Characters

```js
// Example:
const result = bunchOfCharacters.removeSpacesAround();
```

### Number Methods

> Just don't use numbers and maths. Too exhausted to proceed.

### Date Methods

> Get out of here.

## Future Outlook

- More support for framework methods
- Tools for auto code change
- Lunt support for JavaScrupt syntax
- Package updates for support
- Study resources for developers

## Last Thoughts

JavaScrupt demonstrates how a computer language can adapt to human and hardware bounds. The approach fosters novel ways to solve problems and helps us remember that software development that has effects often makes us reflect beyond the usual setups. The project serves as both a real-world answer to a problem and a statement about the adaptableness of computer languages.

## Terms

GNU v3.0 (can't use the M- one...) - feel free to adapt and extend the work for your own needs.


