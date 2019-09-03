1. DOM? 
Document Object Model is an object-based representation of an HTML document and an interface to manipulating that object.

There are two parts to the DOM:
- the object-based representation of the HTML document
- the API to manipulating that object
When need to update DOM, original DOM calls DOM APIs to get the element and update DOM.

2. Virtual DOM
A virtual DOM is just a regular Javascript object.
It is a Javascript object representation of the DOM,

A virtual DOM can be thought of as a copy of the original DOM.
This copy can be frequently manipulated and updated, without using the DOM APIs.
Virtual DOM finish and finally update original DOM by optimizing way

