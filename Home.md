# Fingo API

### 1. 사용법
team-5 channel에 공유된 url 뒤에 해당 url을 붙여서 요청하시면 됩니다.<br>
v{x.x}은 api의 버전을 나타냅니다.
### 2. API

## <User API
#### User SignUp
> 새로운 아이디를 생성하고, token이 return 됩니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/user/signup/<br><br>
> return data form : <br>
> 
```
{
  "token": [토큰 값]
}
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
>

#### User Logout
> Logout이 성공하면, token이 삭제되고 return은 없습니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/user/login/<br><br>
> return data form : <br>
> (없음)
>

## Movie API
#### Boxoffice List
> 영화 정보를 담은 json data가 배열 형태(10개)로 return 됩니다.<br><br>
> 요청 : **GET**<br>
> url : /api/v1.0/movie/boxoffice/<br><br>
> return data form : <br>
> 
```
{
  "data": [
    {
      "rank": [영화순위],
      "movie": {
        "id": [영화 ID],
        "title": [영화 제목],
        "genre": [영화 장르],
        "img": [영화 포스터 이미지],
        "first_run_date": [개봉일],
        "score": [영화 평점],
        "nation_code": [국가]
      }
    },
...
}
>
