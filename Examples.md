The examples are intended to be running alongside a local instance of Brainy Kids. Brainy Kids Defaults to http://localhost:3000 but can be changed as needed. The example at http://localhost:8080. 

Both examples are simple Vue.js Apps


1. Setup a local version of Brainy Kids Platform 
2. Create a Teacher account 
    1. Visit http://localhost:3000/register > create a Teacher account 
        - A Teacher account has a 3digit id number – this will be `aaa` for the initial teacher account on localhost
    2. Sign in and visit http://localhost:3000/students > create a new student
        - A Student has a 2digit id number, you choose this when creating a student e. jk
3. Setup a local version of the Brainy Kids Example (/examples/auth-api-examples) or Picture ID Sign in Example (/examples/picture-based-login)
4. Visit http://localhost:8080 to login as a Student With the combination of the Teacher Id and student Id e.g aaajk with the previous example

## Authorization
In this example authentication is handled by Axios in the `store.js`
– post request with the ID number to `/api/session/student`
– set the returned token as an `Authorization` header for further requests `axios.defaults.headers.common['Authorization'] = Bearer ${token}`

## Example API Requests
Once the Authorization header is set it is possible to send requests to the DAP 
`Home.vue` contains the following example methods for interacting with the API

```
createProgram
createFocusItem
createAnalyticItem
getStudentInfo
getProgramInfo
```

## Picture based Login
The 5digit login system is to be represented at picture icons to help students remember their logins. The example shows one way of doing this in Vue.js. Similar implementations with the same design should be included in each Brainy Education App.

![](https://user-images.githubusercontent.com/2798285/82548321-737b2180-9b5b-11ea-9e91-40cae7b0e56e.png)