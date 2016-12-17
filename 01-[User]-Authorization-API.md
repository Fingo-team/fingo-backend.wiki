## User API
### SignUp
>- 새로운 아이디를 생성하고, 해당 email로 메일이 전송됩니다.<br><br>
>- 요청 : **POST**<br>
>- url : /api/v1.0/user/signup/<br>
>- Parameter
>>- email  
>>- password  
>>- nickname  
>
>- return data form : <br>
> 200 OK
>


### User Activate
>- User Account Activation에 사용합니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/user/activate/[hash value]/<br><br>
>- return data form : <br>
> 200 OK
>


### Login
>- Login이 성공하면, token이 return 됩니다.<br><br>
>- 요청 : **POST**<br>
>- url : /api/v1.0/user/login/
>- Parameter
>>- email  
>>- password  
>
>- return data form : <br>
>   
```
{
  "token": [토큰 값]
}
```
>

### Logout
>- Logout이 성공하면, token이 삭제되고 return은 없습니다.<br><br>
>- 요청 : **POST**<br>
>- url : /api/v1.0/user/logout/<br><br>
>- return data form : <br>
> 200 OK
>

### Facebook_Login
>- access_token이 주어지고 체크 후에 확인이 되면 토근을 반환합니다.<br><br>
>- 요청 : **POST**<br>
>- url : /api/v1.0/user/fb_login/<br>
> :heavy_check_mark:<br>
>- Parameter
>>- access_token      
>
>- return data form : <br>
```
{
  "token": [토큰 값]
}
```

### Upload_Profile
>- 유저의 프로필 사진을 등록합니다.<br><br>
>- 요청 : **POST**<br>
>- url : /api/v1.0/user/upload_profile/<br>
>- Parameter
>>- user_img
>
>- return data form : <br>
> 200 OK
>
성공하지 못하면 오류메세지가 반환됩니다.
