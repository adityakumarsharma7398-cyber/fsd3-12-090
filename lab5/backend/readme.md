# Express
> Fast , unopinionated , minimalist web framework for node.js

## Steps 

 1. create folder lab5
 2. create two folder  ( frontend and backend) in root ( lab5)
 3. open terminal and reach to backend by 
        ``` cd ..
        cd lab 5
        cd backend 
        
          ```
4. type ` npm init -y `
5. install nodemon ` npm i nodemon -d`
6. install backend / package.json
7. update backend/ package.json
 - change type ` type : " module" `
 - change  script
 ``` 
  script :{
    "start": "node app.js",
    "dev" : "nodemon prg1.js"
  }
 ```
8. add ` lab5/backend/node_modules` to .gitignore
9.  create `prg1.js` in backend
10. write the script below to start express server 

```
app.get("/", (req, res) => {
  res.send("Hello Express");
});

// this line must be last line
app.listen(4444, () => console.log("prg1 is running at 4444"));

```
# Static Import 
* in express we can add any static html pages with the help of express.static method 
* express support middle where, when we have to execute some functions before server execution then we use middlewhere , app.use always applied to insert any middlewhere 


## useState 
* it is a function of react package that will manage page state , satate means update on page (HTML) of any thing like button click , validation error , variable value change etc 
it returns 2 things 1) a variable 2) a function 
`const [isLogin ,setLogin] = useState (false);`
`const [count , setCount] = useState(0)`
`const[products, setProducts] = useState([])`
`const [error,setError]=useState();`
`const[loading,setloading] = useState(false)`

# useEffect 
* it is a function in react package that will automaticaly execute some code after page load it also contains a dependency array that will tell how many times  use effect will execute if it is blank then it execute only ones 