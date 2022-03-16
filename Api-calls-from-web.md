# Table of Contents

- [Call from website to BFF](#clipboard-Call-from-Website-to-BFF)
1. [Login](#Login)
2. [Signup](#Signup)
3. [Get Videos](#Get-Videos)
4. [Get user videos](#Get-user-videos)
5. [Create video](#Create-video)
6. [Update video](#Update-video)
7. [Delete video](#Delete-video)

## :clipboard: Call from website to BFF

### Login

 - METHOD & URL :
<br>**POST** http://localhost:5069/api/users/login

 - HEADER:
```json
sample
```
 - BODY:
```json
{
    "email":"email",
    "password":"password"
}
```
 - SAMPLE RESPONSE BODY:
```json
{
    "message": "logged in",
    "user": {
        "_id": "62299989ca8da97c670fbcf3",
        "username": "Tony",
        "email": "hyhy123@gmail.com",
        "password": "test12345",
        "userImage": "https://media.istockphoto.com/vectors/user-icon-flat-style-isolated-on-white-background-vector-id1084418050?k=20&m=1084418050&s=612x612&w=0&h=pm3Ov7GL8rnKKqe98FEfoya6A6UK-z4Iv60LPbj38GE=",
        "videos": [
            "622aa84907a8529fe0e431c6"
        ],
        "__v": 7,
        "id": "62299989ca8da97c670fbcf3"
    }
}
```
 -