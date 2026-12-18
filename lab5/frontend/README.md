# React Sample App
# Frontend using react
## Create React Project

1. cd frontend #goto frontend (should be small case) folder
2. npm create vite@latest #y if asked to install
3. press . as project name 
4. select react as framework
5. select javascript as variant 
6. select ESlint as linter
7. select yes and continue

# React components
1. js function that must return html contents
2. file must be saved with .jsx extension
3. filename must start with capital letter
    eg <App/> <Book/> <User/> <Product/> <ProductList/>


# uSer state 
        it is function of react pacakage that will manage page state , state means update on page (html) of any thing like button click, validation error , variable change etc . 
        It returns two thing - 
1. A variable
2. A function
Ex - `const [islogin, setlogin] = useState(false);`

`const [const,setCount] = useState(0)`
`const[products, setProducts] = useState([])`
`const[error, setError] = useState();`
`const[loading, setLoading] = useState();`


# useEffect
        it is function of react pacakage that will automatically execute some codes after page load it also contents a dependency array that will till how mant times use effect will execute if it is blanck then it execute only once .