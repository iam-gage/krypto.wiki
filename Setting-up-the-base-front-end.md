# File and Folder Structure
We create a components folder inside the client folder of the  project.  
This folder will contain all the components we need to code for the applications.
* Navbar
* Welcome
* Loader
* Footer
* Services
* Transactions

App.jsx file will need to be modified to import these components.

# New files and folders 
```
from the client folder :
create  src/components
create  src/components/Navbar.jsx
create  src/components/Footer.jsx
create  src/components/Loader.jsx
create  src/components/Services.jsx
create  src/components/Transactions.jsx
create  src/components/Welcome.jsx
create  src/components/index.js
```


creates a basic functional component called Navbar that returns an h1 that says Navbar
```
const Navbar = () => {
return (
<h1>NavBar</h1>
);
}

export default Navbar
```

repeat this code in all the components but replace the name from 'Navbar' to the new component.

all these are then imported within the src/app.jsx with this line below

`
import { Navbar, Welcome, Footer, Services, Transactions } from './components';
`
Replace the h1 element within app.jsx with new divs and components as shown below 

```
<div className="main-h-screen">
<div className="gradient-bg-welcome">
<navbar />
<welcome />
</div>
<services />
<transactions />
<footer />

</div>
```

This  is the final step to setup the file and folder structure.

![](https://github.com/iam-gage/krypto/blob/main/screenshots/success.png)


