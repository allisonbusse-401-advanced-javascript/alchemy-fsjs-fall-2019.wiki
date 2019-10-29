In React, components are made up of elements. To make an element, use ReactDom.render() and pass in both the element (including the HTML tag and any content) and the existing DOM element to append it to (usually a div with the id of "root"). 

React elements cannot be updated once they're rendered, and instead it is best practice to just render a new element to update anything on the page. When you do create a new element in order to update something, React knows to only update that which has changed. Instead of thinking of elements as things that need updating, it's helpful to think of them as a representation of the UI at a certain point in time. 



