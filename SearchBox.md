# SearchBox <!-- markdownlint-disable MD033 MD024 MD036 -->

Sintax:

```javascript
// by element
new duna.ui.SearchBox( elementInstance, options );

// by css selector
duna.ui.SearchBox.from( selector, options );
```

## Options

All available options:

```ts
{
    source            : string | any[] | { (value: string): PromiseLike<T> },
    template          : string;
    activeItemClass?  : string;
    delay?            : number,
    matchesTemplate?  : string,
    fieldTemplate?    : string,
    maxResults?       : number,
    minLength?        : number,
    offsetX?          : number,
    offsetY?          : number,
    dataRoot?         : string,
    noRecordsTemplate?: string;
    searchFields?     : string[],

    // callbacks
    onBeforeRequest?: (sender) => void,
    onAfterRequest? : (sender, args) => void,
    onResultsRender?: (sender, args) => void,
    onItemSelected? : (sender, args) => void,
    onActiveItem?   : (sender, args) => void
}
```

### source

<span style='color: brown'>Required</span>

Can be a string, an array of a function that should return Promise.

- When *string*, it represents be URL to be requested. The *${query}* pattern is replaced by what the user is typing.

    e.g.:

    ```javascript
    "/api/countries/search/${query}"
    ```
    Then you can use the it to filter you data on the server side.
- When *array*, the source is considered static and performed only in the client side.
- When *function* (which need returns an object like *Promise*), allows you to use your own XMLHttpRequest implementation or use one of your favorite libraries such as *axios*, *jQuery.ajax*, *angular.http*, etc. 

    The function receives the *value* argument which is the user typing.

    e.g.:
    ```javascript
    source: (value) => {
        return axios.get("/api/countries/search/" + value)
    }
    ```

### template

<span style='color: brown'>Required</span>

The HTML representation of the result container and its items.

The item template is detected by the special attribute "dn-item".

The template should also have the fields of data source that you want to show on the container. This fields is represented by the pattern *${fieldName}*.

e.g.:

```html
<div class="myContainer">
    <div dn-item> ${name} </div>
</div>
```

In the example above, a data source with values:

```javascript
[
    {id: 1, name: 'Argentina'},
    {id: 2, name: 'Brazil'},
    {id: 3, name: 'Canada'},
    ...
]
```

Will be rendered as:

```html
<div class="myContainer">
    <div>Argentina</div>
    <div>Brazil</div>
    <div>Canada</div>
    ...
</div>
```

If you want put images in your template such as the picture of an employee or a product, use the img tag with "dn-src" attribute. This will avoid the browser try resolve the src attribute with your pattern.

e.g.:

```html
<div class="myContainer">
    <div>
        <img dn-src="${pictureUrl}" />
        <span>${productName}</span>
    </div>
</div>
```

### activeItemClass

Optional, Default: <span style="color: teal">active</span>

The class name to be set in the item template when the mouse is over it or when it is selected by the keyboard narrow keys.

### delay

Optional, Default: <span style="color: teal">500</span>

The time to wait since the last character typed by the user till request the source.

> *It's not applied when the source is a static array.*

### matchesTemplate

Optional, Default: <span style="color: teal">&lt;mark&gt;${0}&lt;/mark&gt;</span>

The matches template is applied in all occurrences found by the searched term.

e.g.:

Let's say that user is seaching for a country and typed *"ang"* and in your options.template you have:

```html
<div class="myContainer">
    <div dn-item>${countryName}</div>
</div>
```

The **matchesTemplate** will be applied in all *"ang"* occurrences found in ${countryName}:

```html
<div class="myContainer">
    <div><mark>Ang</mark>ola</div>      <!-- Angola -->
    <div><mark>Ang</mark>uilla</div>    <!-- Anguilla -->
    <div>B<mark>ang</mark>ladesh</div>  <!-- Bangladesh -->
    ...
</div>
```

### fieldsTemplate

Optional, Default: <span style="color: teal">${0}</span>

The format that should be written on the input field when the user selects an item.

e.g.:

Let's say that you have a template that shows a table with two columns, one for the customer name and one for its e-mail.

```html
...
<tr dn-item>
    <td>${name}<td><td>${email}</td>
</tr>
...
```

When the user select the item, the input field should receive the name and email formated like: **John Connor &lt;john.connor@terminator.com&gt;**.

To do so, set "*${name} &lt;${email}&gt;*" to the **fieldsTemplate**.

### maxResults

Optional, Default: <span style="color: teal">10</span>

The maximum items that should be rendered on the results container.

### minLength

Optional, Default: <span style="color: teal">10</span>

The minimum text length required to search be performed.

### offsetX

Optional, Default: <span style="color: teal">0</span>

Allows make small adjustments in pixels on the *x position* of the results container.

Negative values moves the container to the left, and positive values to the right.

### offsetY

Optional, Default: <span style="color: teal">0</span>

Allows make small adjustments in pixels on the *y position* of the results container.

Negative values moves the container to the top, and positive values to the bottom.

### noRecordsTemplate

Optional, Default: <span style="color: teal">&lt;div&gt;No records found&lt;/div&gt;</span>

The item template that should be render into the results container when no records be found in the data source.

### searchFields

Optional, Default: <span style="color: teal">[]</span> *(all fields)*

Determines which properties (fields) in the object should be tested agaist the searched term.

This also determines where the **options.matchesTemplate** will be applied.

e.g.:

```javascript
// datasource
[
    { id: 1, name: "Superman", ability: "Strong", picture: "/assets/superman.jpg" },
    { id: 2, name: "Batman", ability: "Rich", picture: "/assets/batman.jpg" },
    { id: 2, name: "Saitama", ability: "Stronger", picture: "/assets/saitama.jpg" }
]
```

```html
<div class="myContainer">
    <div>
        <img dn-src="${picture}" />
        <span>${name}</span>
        <em>(${ability})</em>
    </div>
</div>
```

When the **searchFields** is not specified and a search by "sait" is performed, this value will be tested against "picture", "name" and "ability" fields resulting in:

```html
    <img src="/assets/<mark>sait</mark>ama.jpg" /> <!-- matchesTemplate breaks the picture url -->
    <span><mark>Sait</mark>ama</span>
    <em>(Stronger)</em>
```

To avoid that you can specify:

```javascript
searchFields: ["name", "ability"]
```

Now your picture url is safe.

## Callbacks

### onBeforeRequest

*sender*

Called before request the source.

> *It's not applied for static sources.*

#### sender

The SearchBox instance.

### onAfterRequest

*sender*, *args*

Called after the request to the source completes.

> *It's not applied for static sources.*

#### sender

The SearchBox instance.

#### args

The follow object:

```ts
{
    container: HTMLElement,
    data: any[]
}
```

<span style="color: teal">*container*</span> is the container results element generated by the SearchBox.options.template.

<span style="color: teal">*data*</span> is the data source results. This is the perfect moment to do any changes on the data source before it's rendering on the results container.

### onResultsRender

*sender*, *args*

Called after the container results gets render.

#### sender

The SearchBox instance.

#### args

The follow object:

```ts
{
    container: HTMLElement
}
```

<span style="color: teal">*container*</span> is the container results element generated by the SearchBox.options.template.

### onItemSelected

*sender*, *args*

Called when some item in container results is selected.

#### sender

The SearchBox instance.

#### args

The follow object:

```ts
{
    data: any,
    text: string
}
```

<span style="color: teal">*data*</span> represents the object of the data source item.

e.g.: ```{ id:5, name:'Dog' }```

<span style="color: teal">*text*</span> is the ```.innerText``` of the item template.

### onActiveItem

*sender*, *args*

Called when an item is active (mouseover)

#### sender

The SearchBox instance.

#### args

The same as the _options._**onItemSelected** callback *args.*