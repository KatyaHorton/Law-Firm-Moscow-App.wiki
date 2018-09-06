
Used tutorial by [Send Emails with React.JS](https://www.youtube.com/watch?v=HZOXPta21PI&t=30s) by [Shakhor Smith
](https://github.com/smithmanny).

1) Install [Reactstrap](https://reactstrap.github.io/)

```
npm install bootstrap --save
npm install --save reactstrap react react-dom
```

2) Go to [Components](https://reactstrap.github.io/components/alerts/), then to [Form](https://reactstrap.github.io/components/form/)

3) In the form containing file add: 

```Javascript
import { Form, FormGroup, Input, Label, Button } from 'reactstrap'
```
and then render: 

```Javascript
<Form>
<FormGroup>
<Label for='name'>Name</Label>
<Input
type='text'
name='name'
onChange={ this.handleChange } 
/>
</FormGroup>
<FormGroup>
<Label for='phone'>Phone</Label>
<Input
type='tel'
name='phone'
onChange={ this.handleChange } 
/>
</FormGroup>
<FormGroup>
<Label for='message'>Message</Label>
<Input
type='textarea'
name='message'
onChange={ this.handleChange } 
/>
</FormGroup>
<Button>
Submit
</Button>
</Form>
```

4)  Import Bootstrap CSS in the **src/index.js** file: 

```
import 'bootstrap/dist/css/bootstrap.min.css';
```

5) Add states and ```handleChange``` function: 

```Javascript
  constructor(){
	  super();
	  
	  this.state = {
		  name: '',
		  phone: '', 
		  message: ''
	  }
	  
// sets the state of the component depending on the change of the input field	  
	  this.handleChange = this.handleChange.bind(this)	
  } 

//change state everytime input is entered in the field
 handleChange = e => {
	 this.setState({ [e.target.name]: e.target.value }) 
 }	
```

6) Install **AXIOS** (Promise based HTTP client for the browser and node.js)

```
$ npm install axios
```

then add it to form-containing component:

```Javascript
import axios from 'axios'
```

7) Add ```handleSubmit``` function:

```Javascript
 async handleSubmit(e) {
	 e.preventDefault()
	 
	 const { name, email, message } = this.state;
	 
	 const form = await axios.post('/api/form', {
		  name, 
		  email,
		  message 
	 })
 }
```

8) Add ```handleSubmit``` to the constructor:

```Javascript
this.handleSubmit = this.handleSubmit.bind(this)
```