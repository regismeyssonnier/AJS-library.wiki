The `class TagText` manage all the main function who manage the DOM.

```javascript
     class TagText
        tag(elem, color, fsize){
		//console.log('hey');
		
		for(let el of getList(elem)){
			el.style.backgroundColor = color;
			el.style.fontSize = fsize;
		}

	}
        ...


```
    
Like the function **tag** who gives a new background color and a new font size to the element **elem** selected.