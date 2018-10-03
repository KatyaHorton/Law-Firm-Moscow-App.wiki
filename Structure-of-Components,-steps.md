## Structure of Components: 

Build a React app with a Node backed to send emails when a user submits a contact form.

## **App.js** component 

 1. Header.js
 2. NavBar.js
 3. Main.js
 4. Footer.js
 5. ContactForm.js
 6. ConsultationForm.js
 7. AddressDetails.js


## Steps of completing the project:

###  1. Create "main components", which will render a main content:

1) **Header.js**
2) **NavBar.js**
3) **MainSlide.js**
4) **Footer.js**
5) **ContactForm.js**
6) **MessageForm.js**

### 2. Install ReactRouter, for easy manipulation between UIs:

```
npm install --save react-router
```

### 3. Create underclass components in a separate folders to make the structure clean and understandable. 

### 4. Create Yandex Link for displaying the location of the company 

### 5. Create a popup Component (**MessageForm.js**) with 3 input fields (Name, Surname, Message) and a button (Submit).

Name, Surname fields and submit button should be the same classes as elements from the **ContactForm.js**.

### 6. Add email sending functionality using ReactJs.

For detailed description of how to implement that feature, please visit [Send emails with React and Node](https://github.com/KatyaHorton/Law-Firm-Moscow-App/wiki/Send-emails-with-React-and-Node).

### 7. Adjust form options depending on the UI

Set the view of the form to the MessageForm depending on which button is clicked. 

For that matter create a state 'messageView' in **App.js**, which is a boolean.

That boolean will equal to true or false depending which button is pressed to open the form.


### 8. Pass ServiceItemsList and PracticeItemsList to the MainPage to render it there as well.

1. Render ```ServiceItemsList``` without text on the ```MainPage``` (pass props ```showText``` equal to ```true``` or ```false``` to ```ServiceItemsList``` from ```MainPage``` and ```Services``` accordingly)

2. Render only 3 first items of ```PracticeItemsList``` on the ```MainPage``` by:
- using same logic as in the ```ServiceItemsList```
- using ```slice``` method


### 9. Style the web-page using CSS(mobile first)

### 10. Make design responsive using CSS breakpoints and CSS grid.

### 11. Add Accessibility Standards to the website in accordance with ARIA: 

#### 1. Implement a skip link.

Allow user who uses tap to navigate through the website to 'jump' directly to the main content skipping the navigation bar:

HTML (XML) 
```HTML
//before the Nav Bar 
<a href='#main-slide-title' className='skip-link'>
Перейти к основной части сайта</a>
```
CSS
```CSS
.skip-link {
	position: absolute;
	top: -40px;
	left: 0;
	background: black;
	color: white;
	padding: 8px;
	z-index: 111;
}

.skip-link:focus {
	top: 0;
}
```
#### 2. Remove offscreen content from tab-order (nav bar in our case)

Find 'disappearing' elements (if unknown) using in console: 

```
document.activeElement
```

Change the visibility of the content in the tab-order in accordance with it's actual visibility:
```CSS
element {
  visibility: hidden/visible;
}
```
or alternatively (when appropriate):
```CSS
element {
  display: none/block;
}
```

#### . Run A11y Audit in Dev Tools and correct the webpage accordingly

--------

## Third parties data used in the project: 

1. [Font awesome icons ](https://fontawesome.com/)
2. [Unspalsh](https://unsplash.com/)
3. [Yandex Maps](https://tech.yandex.com/maps/)
4. [Google Fonts](https://fonts.google.com/)
5. [Flat Icons](https://www.flaticon.com/)
6. [Patterns Toptal](https://www.toptal.com/designers/)
7. [A11y Checklist](https://a11yproject.com/checklist)


--------
## Notes during building the app:

### 1. Opacity

To set the opacity only of the background, without effecting the text of the div, use the [Alpha Channel Colour Nota](https://www.designcise.com/web/tutorial/how-to-apply-css-opacity-to-background-color-only)

### 2. Access outer folder

```../``` takes you one folder up the directory tree. Then, select the appropriate folder and its contents.

Example: 

```Javascript
import  logo  from '../images/law.jpg'
```

### 3. React state content 

React state content should not contain components

### 4. CORS

To use APIs CORS should be enabled (class origin scripting)


### 5. Conditional rendering 

[Conditional rendering](https://reactjs.org/docs/conditional-rendering.html) allows to prevent component from rendering using ```null```.

[Example from codepen](https://codepen.io/bastianalbers/pen/PWBYvz)


### 6. To keep your changes associated with the detached HEAD

Run ```git log -n 1;``` this will display the most recent commit on the detached HEAD. 

Copy-and-paste the commit hash.

Run ```git checkout master```

Run ```git branch tmp <commit-hash>```. 

This will save your changes in a new branch called tmp.

If you would like to incorporate the changes you made into master, run ```git merge tmp``` from the ```master``` branch. You should be on the ```master``` branch after running ```git checkout master```.

### 7. Control form submit

[Control form submit](https://goshakkk.name/submit-time-validation-react/)
