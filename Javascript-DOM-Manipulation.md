## console.dir

The Console method dir() displays an interactive list of the properties of the specified JavaScript object.

```js
console.dir(document)
```

Reference: https://developer.mozilla.org/en-US/docs/Web/API/Console/

```js
console.log(document.domain)
console.log(document.URL)
console.log(document.title)
console.log(document.doctype)
console.log(document.head)
console.log(document.body)
console.log(document.all)
console.log(document.all[10])
console.log(document.forms)
console.log(document.links)
console.log(document.images)

//get element by ID
console.log(document.getElementById("headerTitle"));
var headerTitle = document.getElementById("headerTitle")
headerTitle.textContent = "Hello"
headerTitle.innerContent = "Hello"
```
## textContent & innerContent  

innerContent will pay attention to the style in the innerContent of the element.

```js
headerTitle.innerHTML = "<h3>Hello</h3>"
headerTitle.style.borderBottom = 'solid 3px #000'

//Get Element By ClassName
var items = document.getElementByClassName("list-group-item");
items[1].style.backgroundColor = 'yellow';

//Gives Error
//items.style.backgroundColor = 'yellow';

for(let i=0; i < items.length; i++) {
    items[i].style.backgroundColor = 'gray';
}

//Get ElementByTagName
var items = document.getElementByTagName("li");
```

## querySelector
```js
let header = document.querySelector('#header')
header.style.borderBottom = "4px solid blue";

let input = document.querySelector("input")
input.value = "muni"

let submit = document.querySelector("input[type='submit']")
submit.value = 'SEND'

let item = document.querySelector('.list-group-item')
item.style.color = 'red'

let lastItem = document.querySelector('.list-group-item:last-child');
lastItem.style.color = 'blue'


let secondItem = document.querySelector('.list-group-item:nth-child(2)');
secondItem.style.color = 'grey'
```

Reference : https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector

## QuerySelectorAll

```js
let titles = document.querySelectorAll('.titles');

let odds = document.querySelectorAll('li:nth-child(odd)');
let evens = document.querySelectorAll('li:nth-child(even)');

for(let i=0; i<odds.length; i++) {
    odds[i].style.backgroundColor = '#f4f4f4'
    evens[i].style.backgroundColor = '#ccc'
}
```

## Traversing the DOM

- Reference:  https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll

```js
let itemLsit = document.querySelector("#items")

#parentNode
console.log(itemLsit.parentNode);
itemLsit.parentNode.style.backgroundColor = "#f4f4f4"
console.log(itemLsit.parentNode.parentNode.parentNode);

#parentElement
console.log(itemLsit.parentElement);
itemLsit.parentElement.style.backgroundColor = "#f4f4f4"
console.log(itemLsit.parentElement.parentElement.parentElement);
```
### ChildNodes
```js
console.log(itemLsit.childNodes);
console.log(itemLsit.children);

//FirstChild
console.log(itemLsit.firstChild);

//FirstElementChild
console.log(itemLsit.firstElementChild);


//lastChild
console.log(itemLsit.lastChild);

//LastElementChild
console.log(itemLsit.lastElementChild);
```

Where childNodes - outputs linesbreaks and spaces as on object property.


### nextSibling
```js
//nextSibling
console.log(itemLsit.nextSibling);

//nextElementSibling
console.log(itemLsit.nextElementSibling)
```

### previousSibling
```js
//previousSibling
console.log(itemLsit.previousSibling);

//previousElementSibling
console.log(itemLsit.previousElementSibling)
```

## Create Element

```js
let div = document.createElement('div');

div.className = "hello"
div.id = "hello"

div.setAttribute('title', "Hello Muni")

let textNode = document.createTextNode("Hello Muni");

//Add text to div
div.appendChild(textNode)

var container = document.querySelector("header .container");
var h1 = document.querySelector("header h1");

container.insertBefore(div, h1)
````

## Events

```js

var button = document.querySelector("#button");
button.addEventListener("click", handleButtonClick);

function handleButtonClick(e){
    console.log(e);
    console.log(e.target);
    console.log(e.target.id);
    console.log(e.target.className);
    console.log(e.target.classList);
     
    console.log(e.clientX);
    console.log(e.clientY);

    console.log(e.offsetX);
    console.log(e.offsetY);


    console.log(e.altKey);
    console.log(e.shiftKey);
    console.log(e.ctrlKey);


    console.log(e.type);
}

```
