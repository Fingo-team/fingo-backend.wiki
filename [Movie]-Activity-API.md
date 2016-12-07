## Activitiy API

### Movie Score
> return값은 없습니다..<br>
> 해당 영화의 평균 점수가 저장되고, User가 준 개인 점수도 따로 저장됩니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/movie/score/[영화 ID]/<br>
> Parameter : /{score}/
> return data form : <br>
> (없음)
>

### Movie Wish
> 해당 영화의 보고싶어요가 저장됩니다.<br>
> url : /api/v1.0/movie/wish/[영화 ID]/<br>
> parameter : /{wish_true}/<br>
> 요청 : **GET**<br>
> return data form : <br>
> 
> ```
{
  "wish_movie": [보고싶어요 값]
}
>```

> 요청 : **POST**<br>
> return data form : <br>
> 
>```
{
  "info": [메세지]
}
>```
>성공하지 못하면 오류메세지가 반환됩니다.
>```
{
  "error": [에러 메세지]
}
>```
