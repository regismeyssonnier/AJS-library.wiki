## 1. Class TagText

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
    
The **TagText class** is in the [**sdk.js**](https://github.com/regismeyssonnier/AJS-library/blob/main/sdk.js) files.

Like the function **tag** who gives a new background color and a new font size to the element **elem** selected.

```javascript
    addbuttexecallgroup(textb, gr, ...exe){
		var box = document.getElementsByClassName(this.classbox)[0];
		box.innerHTML += '<input type="button" class="' + this.classbox +
                '_butt_' + gr + '" value="' + textb + '" onclick="new TagText().exec_ALL(' + exe.join(',') + ');"/>';

	}
```

Or like the function `addbuttexecallgroup` who is very used , because it creates a new button on the window created by `TagText`.

## 2. Managing components

Withe TagText, you can create many **windows** like a windows application, and add them _**some components**_ like a **button** (show below), textbox, and ...

Many _**predefined windows**_ exist, to manage the debugging with a **console**, search the image, give the hour, manage the **video option**, and other functionnality include in the [**youtube.js**](https://github.com/regismeyssonnier/AJS-library/blob/main/youtube.js) files .