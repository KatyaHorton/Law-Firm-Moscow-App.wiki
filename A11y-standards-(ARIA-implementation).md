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
#### 3. Check for keyboard traps

************** 
### Forms

#### 4. Add Keyboard Trap to the Popup-Form 

Step 1. Create state in App.js 'focusedElementBeforePopUp'

Step 2. Set state in 'openPopup' function
so it will be 'passed' to all three buttons:
1) 'main-button'
2) 'Phone'
3) 'open-form'

Step 3. Restore focus after Popup window closed.

Step 4. Trap focus inside the modal window.

Trap focus with react with the help of [focus-trap-react](https://www.npmjs.com/package/focus-trap-react)

Step 5. Add Close button to Modal FocusTrap.

************** 

#### 5. Add appropriate ```alt``` text attribute. 

Use an empty alt attribute for any image that is decorative or not necessary for understanding the content of the page.

```HTML
alt=""
```

### 6. Add accessible names to buttons.
```
aria-label= 'name of the button'
```

#### 7. Run A11y Audit in Dev Tools and correct the webpage accordingly.

Additional items to manually check.
