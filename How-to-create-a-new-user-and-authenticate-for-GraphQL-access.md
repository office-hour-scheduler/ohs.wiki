# User ID
For instructor users, we will refer to their username as user id

For student users, we will refer to their student number as user id

# Authentication
1. Obtain a JWT from the API with your user id and password by making a POST request to `/get-token` with
the JSON body of: `{"id": your user id, "password": your password}`
2. When making a GraphQL request to `/graphql`, include an `Authorization` header with the content of `Bearer TOKEN`,
where the TOKEN is the token you have obtained above

# User creation
## Instructor
Make a POST request to `/create-user`, with the JSON body of `{"id": your user id (user name), "password": your password, "firstName": your first name, "lastName": your last name}`