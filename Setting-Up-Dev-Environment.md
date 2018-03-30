### Software
1. [Node JS](https://nodejs.org/en/download/)
2. [VS Code](https://code.visualstudio.com/download)
3. [MySQL Server](https://dev.mysql.com/downloads/installer/)
4. [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=en) -- Use to simulate http requests and see responses.

### Setup

In VS Code you can open up the terminal at the bottom of the screen. 
![Showing Terminal](https://i.imgur.com/4JRaf98.png)

Type `npm install` and let it finish. Now you can place breakpoints in your code by clicking on the left corner of the code screen.

![Show Breakpoints](https://i.imgur.com/sLpkuEQ.png)

Rather than using the terminal to launch it, you can use `F5` or click Debug -> Start Debugging in order to get it to pause execution when the breakpoints are hit.

![Showing Debugging](https://i.imgur.com/BTH0jsB.png)

### MySQL Setup

Run the installer and make sure you choose to download and install MySQL Server (Version I have is 5.7.21)

* Standard settings should work (Development Computer Option)
* Set your root password to something secure. (DON'T FORGET IT)
* Add a user and use the following credentials (username: dps, host: localhost, role: DB Admin, password: backend)
* Instructions for starting and stopping mysql [here](https://dev.mysql.com/doc/refman/5.7/en/windows-start-command-line.html)