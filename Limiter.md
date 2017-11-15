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

Optional, Default: <span style="color: teal">&lt;small>&lt;em>${len} / ${max}&lt;/em>&lt;/small></span>

The HTML template that will be used to generated the *tooltip element* with the information about the current length, maximum length and the remaining characters.

Use one or a combination of the follow patterns in your template:

- <span style="color: teal">${len}</span> represents the current characters in the input field.

- <span style="color: teal">${max}</span> represents the maxlength of the input field.

- <span style="color: teal">${rem}</span> represents the remaining characters to reach the limit.

### position

Optional, Default: <span style="color: teal">bottom right</span>

Indicates where the template should be positioned.

Use the combination of "bottom and top" with "right and left".

### timeout

Optional, Default: <span style="color: teal">1.5</span> (seconds)

Is the time in seconds to the tooltip to wait till it be hidden/destroyed.

### preserve

Optional, Default: <span style="color: teal">false</span>

Determines if the tooltip should be hidden instead of destroyed (default behavior) when timeout is complete.

Preserving it enables to create an animation to hide the tooltip on the _options._**onHide** callback.

### offsetX

Optional, Default: <span style="color: teal">0</span>

Allows make small adjustments in pixels on the *x position* of the tooltip.

Negative values moves the container to the left, and positive values to the right.

### offsetY

Optional, Default: <span style="color: teal">0</span>

Allows make small adjustments in pixels on the *y position* of tooltip.

Negative values moves the container to the top, and positive values to the bottom.

### showOnFocus

Optional, Default: <span style="color: teal">false</span>

Indicates whether the tooltip should be created/displayed as soon as the element get focused.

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

<span style="color: teal">tooltip</span> is the element created by the HTML in _options._**template**.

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