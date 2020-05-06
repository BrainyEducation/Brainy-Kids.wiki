The example is Intended to be running alongside a local instance of Brainy Kids. Brainy Kids Defaults to http://localhost:3000 but can be changed as needed. The example at http://localhost:8080. 

The example is a simple Vue App.

1. Setup a local version of Brainy Kids Platform 
2. Create a Teacher account 
    1. Visit http://localhost:3000/register > create a Teacher account 
        - A Teacher account has a 3digit id number – this will be 001 for the initial teacher account on localhost
    2. Sign in and visit http://localhost:3000/students > create a new student
        - A Student also has a 3digit id number, you choose this when creating a student e. 123
3. Setup a local version of the Brainy Kids Example (/examples/auth-api-examples) 
4. Visit http://localhost:8080 to login as a Student With the combination of the Teacher Id and student Id e.g 001123 with the previous example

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