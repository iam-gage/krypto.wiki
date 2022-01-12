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

```
from the client folder :
create  src/components
create  src/components/navbar.jsx
create  src/components/footer.jsx
create  src/components/loader.jsx
create  src/components/services.jsx
create  src/components/transactions.jsx
create  src/components/welcome.jsx
create  src/components/index.js
```


creates a basic functional component called navbar that returns and h1 that says navbar
```
const Navbar = () => {
return (
<h1>NavBar</h1>
);
}

export default navbar
```

repeat this code in all the components but replace the name from 'Navbar' to the new component.

all these are then imported to src/app.jsx with this line

`
import { Navbar, Welcome, Footer, Services, Transactions } from './components';
`
Replace the h1  with new divs and components.  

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


