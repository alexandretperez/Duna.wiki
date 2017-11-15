# NumericBox <!-- markdownlint-disable MD033 MD024 -->

Sintax:

```javascript
// by element
new duna.ui.NumericBox( elementInstance, options );

// by css selector
duna.ui.NumericBox.from( selector, options );
```

## Options

All available options:

```ts
{
    scale?: number;
    decimalSeparator?: string;
    groupingSeparator?: string;
    format?: string | string[];
    placeholder?: string;
    nullable?: boolean;
    min?: number;
    max?: number;

    // callbacks
    onChange?: (sender, args) => void;
    onFormat?: (sender, args) => void;
}
```

### scale

Optional; Default: <span style='color: teal'>***0***</span>

Enables decimal separator and represents the number of digits.

When value is greater than 0 the user can add decimal separator pressing [. point] or [, comma].

e.g.:

|value||
|---: | ---:
|0    | 175
|2    | 175.00

### decimalSeparator

Optional; Default: <span style='color: teal;'>**.**</span> <span style="color: grey;">*(point)*</span>

The character used to represent the decimal point.

e.g.:

|value|typed value|result|
| ---:| ---:      | ---:
| ,   | 45.50     | 45,50
| ~   | 45.50     | 45~50

### groupingSeparator

Optional; Default: <span style='color: teal'>**,**</span> <span style="color: grey;">*(comma)*</span>

The character used to represent the number groups.

e.g.:

|value|typed value||
|---: | ---:      | ---:
|.    | 1500100   | 1.500.100
|_    | 102030    | 102_030

### format

Optional; Default: <span style='color: teal'>['-n', 'n', 'n']</span>

The array represents the [ <span style='color: red'>negative</span>, <span style='color: blue'>positive</span>, zero ] formats.

The 'zero format' is not required and when not defined it assumes the 'positive format'.

The 'n' is the default placeholder and it will be replaced by the typed number.

When string, it represents all three formats and in case of negative values the minus sign is added on the first position of the format.

e.g.:

|value              |negative   |positive|zero
|---                |---:       |---:       |---:
|n                  |-10        |10         |0
|$n                 |-$12.34    |$12.34     |$0.00
|[(R$ n), R$ n]     |(R$ 5,00)  |R$ 5,00    |R$ 0,00
|[-n, n, empty]     |-4         |4          |empty

### placeholder

Optional, Default: <span style='color: teal'>n</span>

The placeholder represents the character that should be replaced on the format by the typed number.

e.g.:

|value|format         |input value|result
|---  |---            |---:       |---:
|n    |$n             |150.75     |$150.75
|@    |my number is: @|20         |my number is: 20

### nullable

Optional, Default: <span style='color: teal'>false</span>

By default the NumericBox does not allow empty values. It fills the value with 0 when it is empty.

But in some cases we want distinguish zero values of (empty/null) values.

When this option is **true** the field can be empty.

e.g.:

|value| input value|result
|---|---:|---:
|false||0
|true||

### min

Optional, Default: <span style='color: teal'>undefined</span>

Determines the minimum value allowed. If the typed value is less than minimum it assumes the minimum.

e.g.:

|value|input value|result
|---  |---:|---:
|0    |-50 |0
|-10  |-20 |-10

### max

Optional, Default: <span style='color: teal'>undefined</span>

Determines the maximum value allowed. If the typed value is greater than maximum it assumes the maximum.

e.g.:

|value|input value|result
|---  |---:       |---:
|50   |100        |50
|10   |20         |10

## Callbacks

### onChange

*sender*, *args*

Called when the value is changed it pass two arguments:

#### sender

The instance of NumericBox.

#### args

The follow object:

```javascript
{
    value: number,
    inputValue: number
}
```

<span style='color: teal'>*value*</span> represents the raw numeric value of the input field.

<span style='color: teal'>*inputValue*</span> represents the number that the user actually typed in.

In almost all cases these two properties will have the same value.

The only exception can occur when the min/max options are defined.

e.g.:

|options.max|typed value|args.value|args.inputValue
|---:       |---:       |---:      |---:
|10         |20         |10        |20

You can use this to give a feedback to the user about the accepted range.

### onFormat

*sender*, *args*

Called when the number gets formatted

#### sender

The instance of NumericBox.

#### args

The follow object:

```javascript
{
    value: number,
    text: string
}
```

<span style='color: teal'>*value*</span> represents the raw numeric value of the input field.

<span style='color: teal'>*text*</span> represents the current value of the input field.