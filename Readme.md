Backend start today.... 

Backend basically need two things : 
    1. Language 
    2. Database 
here for language we use js , for database we will use Mongodb.

for backend we have to deal with three things : Data -> Files -> Third party API.

# How to deploy backend in production : 
for this we need to install package.json 
    npm init (in terminal)
    give the required information and press enter . 
    then we will create a file named index.js to write our backend code . 
    then we need a frame work of node js which is (Express.js)

# Install express js : 
npm install express

# Basic syntax of express js : 
                    const express = require('express');
                    const app = express()
                    const port = 3000

                    app.get('/', (req, res) => {
                    res.send('Hello World!')
                    })

                    app.listen(port, () => {
                    console.log(`Example app listening on port ${port}`)
                    })

for output : node index.js (in terminal)
server is running on port 4000 (output) {server is created now go to the browser and hit -> hhtp://localhost4000}

# Now if you have multiple pages to show ?
                require('dotenv').config()
                const express = require ('express');
                const app = express()
                const port = 4000

                app.get('/', (req, res)=>{
                    res.send('Hello world')
                })
                app.get('/login', (req, res)=>{
                    res.send('Log inot the app ')
                })

                app.listen(process.env.PORT, ()=>{
                    console.log(`server is running on port ${port}`)
                })

in browser (http://localhost:4000/login)

# DotENV : 

dotenv হলো Node.js-এর একটি জনপ্রিয় package, যার কাজ হলো .env ফাইলের environment variables লোড করে process.env-এ উপলব্ধ করা।
    **অনেক sensitive তথ্য কোডে সরাসরি লেখা উচিত নয়, যেমন:
            Database Password
            API Keys
            JWT Secret
            Email Password
            Port Number
those data are stored in .env file . never share this file in you github . 

# Install .env to my project : 
npm install dotenv

        require('dotenv').config()
        const express = require ('express');
        const app = express()
        const port = 4000

        app.get('/', (req, res)=>{
            res.send('Hello world')
        })
        app.get('/login', (req, res)=>{
            res.send('Log inot the app ')
        })

        app.listen(process.env.PORT, ()=>{
            console.log(`server is running on port ${port}`)
        })


                                *** NOW THIS PROJECT IS PRODUCTION READY ***

For intial deployment i'm using render .


