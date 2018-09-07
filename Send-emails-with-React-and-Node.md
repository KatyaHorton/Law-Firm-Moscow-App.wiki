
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

9) Restructure your folders:

- pack all the FE code to the **client** folder (apart from node_modules)
- create a new index.js

10) Run

```
$ npm init -y
```

then install necessary packages:

```
npm i --save express body-parser nodemailer nodemon concurrently
```

11) In **package.json**:

- delete ```test``` from ```scripts```:
```
"test": "echo \"Error: no test specified\" && exit 1"
```

- add:

```Javascript
  "scripts": {
	  "start": "node index.js",
	  "server": "nodemon index.js",
	  "client": "npm run start --prefix client",
	  "dev": "concurrently \"npm run server\" \"npm run client \""
}
```

12) In **index.js** (the empty one):
```Javascript
const express = require('express') 
const bodyParser = require('body-parser')
const nodemailer = require('nodemailer')
const app = express()

app.use(bodyParser.json())
app.use(bodyParser.urlencoded({ extend: false }))

app.post('/api/form', (req, res) => {
	console.log(req.body)
})

const PORT = process.env.PORT || 3001
app.listen(PORT, () => {
	console.log(`Server listening on PORT ${PORT}`)
})
```

13) Run
```
npm dev start
```
**Note:** If that does not work in different tabs in the git run:

```npm run server``` and ```npm run client```

14) Use [Nodemailer](https://nodemailer.com/about/)

- create account at [Ethereal](https://ethereal.email/)
- for Gmail change given code to:
```
host: 'smtp.google.com',
port: 487
```

15) **Note:** when you submit the info and have in displayed in terminal is because of: 

```
app.post('/api/form', (req, res) => {
	console.log(req.body)
})
```

That is where we will program **Nodemailer** to send emails for us.

16) Nodemailer configuration:
```
const transporter = nodemailer.createTransport({
    host: 'smtp.ethereal.email',
    port: 587,
    auth: {
        user: 'l7dgnhad7rppr53q@ethereal.email',
        pass: 'E2cBQPHZWBNHmjwRdB'
    }
});
```



	/* nodemailer.createTestAccount((err, account) => {
		const htmlEmail = `
			<h3>Contact Details</h3>
			<ul>
				<li>Name: ${ req.body.name }</li>
				<li>Email: ${ req.body.email }</li>email
			</ul>
			<h3>Message</h3>
			<p>${ req.body.message }</p>
		`		
		 
		let transporter = nodemailer.createTransport({
			host: 'smtp.ethereal.email',
			port: 587,
			auth: {
				user: 'l7dgnhad7rppr53q@ethereal.email',
				pass: 'E2cBQPHZWBNHmjwRdB'
			}
		})
		
		let mailOptions = {
			from: 'test@testaccount.com',
			to: 'l7dgnhad7rppr53q@ethereal.email',
			replyTo: 'test@testaccount.com',
			subject: 'New Message',
			text: req.body.message,
			html: htmlEmail
		}
		
		transporter.sendMail(mailOptions, (err, info) => {
			if (err) {
				return console.log(err)
			} 
			
			console.log('Message sent: %s', info.message)
			console.log('Message URL: %s', nodemailer.getTestMessageUrl(info))
		})
	}) */

