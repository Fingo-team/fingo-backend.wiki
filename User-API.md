## User API
#### User SignUp
> 새로운 아이디를 생성하고, 해당 email로 메일이 전송됩니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/user/signup/<br><br>
> return data form : <br>
> (없음)
>

#### User Login
> Login이 성공하면, token이 return 됩니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/user/login/<br><br>
> return data form : <br>
> 
```
{
  "token": [토큰 값]
}
```
>

#### User Logout
> Logout이 성공하면, token이 삭제되고 return은 없습니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/user/logout/<br><br>
> return data form : <br>
> (없음)
>

#### User Facebook Login
> access_token이 주어지고 체크 후에 확인이 되면 토근을 반환합니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/user/fb_login/<br>
> :heavy_check_mark:<br>
> Parameter : /{access_token}/<br><br>
> return data form : <br>
```
status = 200
{
  "token": [토큰 값]
}
```
성공하지 못하면 오류메세지가 반환됩니다.
```
status = 400
{
  "error": [에러 메세지]
}
```
>