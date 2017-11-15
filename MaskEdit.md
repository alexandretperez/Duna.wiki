# MaskEdit <!-- markdownlint-disable MD033 MD024 -->

Sintax:

```javascript
// by element
new duna.ui.MaskEdit( elementInstance, options );

// by css selector
duna.ui.MaskEdit.from( selector, options );
```

## Options

All available options:

```ts
{
    format: string;
    translation?: { [key: string]: MaskEditTranslation };
    placeholder?: string;
    allowPartial?: boolean;
    shifter?: string,

    // callbacks
    onUpdate?: CallbackArgs<MaskEdit, { value: string, rawValue: string }>
}
```

### format

<span style="color: brown">Required</span>

The format to be applied on the input field based on the MaskEdit.options.translation.

For examples, see _options_.**translation**.

### placeholder

Optional; Default: <span style='color: teal'>undefined</span> *(the placeholder will be what is specified in format option)*.

When the MaskEdit is initialized the HTML placeholder attribute is replaced by the format provided.

This behavior can be overrided be setting a value to this property.

### translation

Optional; Default: <span style='color: teal;'>```{ [key: string]: MaskEditTranslation }```</span>

```ts
{
    translation: {
        '9': { test: /[0-9]/ },
        'a': { test: /[A-Za-z]/ },
        'A': { test: /[A-Za-z]/, transform: n => n.toUpperCase() }
    }
}
```

Translation is what determines which character is accepted on the specified position of the format.

<span style='color: teal'>test</span> is the regular expression or function that will test the input character.

<span style='color: teal'>transform</span> is an optional function that will by applied to the character after it's be accepted.

e.g.:

|format     |input value|result
|:---:      |:---:      |:---:
|99/99      |0124       |01/24
|AAA-9999   |abc9876    |ABC-9876
|aaa.999-AA |xyZ001bc   |xyZ.001-BC

You can safely add more translations on the MaskEdit initialization. New translations will be merged with the default one. However, if you use one of the existing keys '9', 'a' or 'A' it will replace de default.

To add new translations use the sintax:

```ts
type MaskEditTranslation = {
    test: RegExp | { (value: string): boolean },
    transform?: (value: string) => string
}
```

e.g:

```javascript
duna.ui.MaskEdit.from("#elem", {
    translation: {
        '*': { test: (v) => true }
    },

    // '*' will accepts any character
    format: "**** 9999"
})
```

### allowPartial

Optional, Default: <span style="color: teal">false</span>

By default, when the user does not completes the typing of the required format, the input field is cleaned on the blur event. The **allowPartial** option does not clean the input.

### shifter

Optional, Default: <span style="color: teal">_</span>

The shifter is a character that replaces the one that is being deleted by the user.

This is not applied when the deleted characters are actually those in the end of the format.

e.g.:

|shifter|value          |deleted characters                                                                             |result on input field
|---    |---            |---                                                                                            |---
|_      |(555) 765-4321 |(555) <span style='color: darkred'>**765**</span>-4321                                         |(555) ___-4321
|*      |(555) 765-4321 |(555) <span style='color: darkred'>**765**</span>-<span style='color: darkred'>**43**</span>21 |(555) ***-**21
|_      |(555) 765-4321 |(555) 765-4<span style='color: darkred'>**321**</span>                                         |(555) 765-4

## Callbacks

### onUpdate

*sender*, *args*

Occurs on every change on the input field.

#### sender

The MaskEdit instance.

#### args

The follow object:

```ts
{
    value: string;
    rawValue: string;
}
```

<span style="color: teal">value</span> is the current value in the input field.

<span style="color: teal">rawValue</span> is the current value without the format.

e.g.:

|input value    |args.value     |args.rawValue
|:---:          |:---:          |---:
|(555) 765-4321 |(555) 765-4321 |5557654321