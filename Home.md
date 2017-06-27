Welcome to the Lab3 wiki!

For this lab, i've created a simple registration page and a login page using **Bootstrap**. When a user fills out the details in the `register `page, they are redirected to `login` page where they can enter their credentials. Once hitting the submit button on `login `page, they are redirected to `github` page which is also designed using **Bootstrap**. 

The user is asked to enter any `github user name`. Once the user enters the username and hits `Enter`, an **ajax call** is made to the **GitHub API**. Upon success of the API call, the data returned from the API is checked and if the followers count is less than 5, an warning message is prompted saying the followers count must be greater than 5. If the followers count is greater than 5, the details are listed including basic user details and 5 followers and 5 repos og the user are also listed. 

Every `html `file has corresponding `js` of the same name. 

_Note: The actual authentication feature using `database `has not been implemented.