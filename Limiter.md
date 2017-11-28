# Limiter <!-- markdownlint-disable MD033 MD024 -->

Sintax:

```javascript
// by element
new duna.ui.Limiter( elementInstance, options );

// by css selector
duna.ui.Limiter.from( selector, options );
```

## Options

All available options:

```ts
{
    template?: string;
    position?: string;
    timeout?: number;
    preserve?: boolean;
    offsetX?: number;
    offsetY?: number;
    showOnFocus?: boolean;

    // callbacks
    onCreate?: CallbackArgs<Limiter, { tooltip: HTMLElement }>;
    onShow?: CallbackArgs<Limiter, { tooltip: HTMLElement }>;
    onHide?: CallbackArgs<Limiter, { tooltip: HTMLElement }>;
    onChange?: CallbackArgs<Limiter, { tooltip: HTMLElement }>;
}
```

### template

Optional, Default: ```<small><em>${len} / ${max}</em></small>```

The HTML template that will be used to generated the *tooltip element* with the information about the current length, maximum length and the remaining characters.

Use one or a combination of the follow patterns in your template:

- ```${len}``` represents the current characters in the input field.

- ```${max}``` represents the maxlength of the input field.

- ```${rem}``` represents the remaining characters to reach the limit.

### position

Optional, Default: ```bottom right```

Indicates where the template should be positioned.

Use the combination of "bottom and top" with "right and left".

### timeout

Optional, Default: ```1.5``` (seconds)

Is the time in seconds to the tooltip to wait till it be hidden/destroyed.

### preserve

Optional, Default: ```false```

Determines if the tooltip should be hidden instead of destroyed (default behavior) when timeout is complete.

Preserving it enables to create an animation to hide the tooltip on the _options._**onHide** callback.

### offsetX

Optional, Default: ```0```

Allows make small adjustments in pixels on the *x position* of the tooltip.

Negative values moves the container to the left, and positive values to the right.

### offsetY

Optional, Default: ```0```

Allows make small adjustments in pixels on the *y position* of tooltip.

Negative values moves the container to the top, and positive values to the bottom.

### showOnFocus

Optional, Default: ```false```

Indicates whether the tooltip should be created/displayed as soon as the element get focused.

### root

Optional, Default: ```undefined```

A selector to the element that should be used as a base element to calculate the position of the *tooltip element*.

## Callbacks

### onCreate

*sender*, *args*

Occurs when the tooltip is created.

#### sender

The Limiter instance.

#### args

The follow object:

```ts
{
    tooltip: HTMLElement
}
```

```tooltip``` is the element created by the HTML in _options._**template**.

### onShow

*sender*, *args*

Occurs when the tooltip is shown.

*sender* and *args* are the same of _options._**onCreate** callback.

### onHide

*sender*, *args*

Occurs when the tooltip is hidden or destroyed. See _options_.**preserve**.

*sender* and *args* are the same of _options._**onCreate** callback.

### onChange

*sender*, *args*

Occurs on each template update.

*sender* and *args* are the same of _options._**onCreate** callback.