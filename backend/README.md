this is not deployed . This file contains logic of mern project
only backend is created for now 
the user can open postman and select post
then paste: localhost:3000/api/auth/register
then go to : body>raw>json
then paste : 
{
    "username":"test_username",
    "email":"test5@gmail.com",
    "password":"test"
}
user is registered in postman is displayed on postman
and nothing will show on console log

then user can again open postman and select post
then paste : localhost:3000/api/posts/create
then paste : 
{
    "image":"kuch image8",
    "caption":"test_caption"
}

post created successfully will show in postman 
and console.log will show username email and password