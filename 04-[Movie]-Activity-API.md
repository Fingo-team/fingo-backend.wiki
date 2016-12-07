## Activitiy API

### Comment


### Movie Score
>- 유저가 준 영화 점수가 반환됩니다.<br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/score/[영화 ID]/<br>
>- return data form : <br>
>
> ```
{
  "score": [유저가 준 영화 점수]
}
>```
>- 요청 : **POST**<br>
>- 해당 영화의 평균 점수가 저장되고, User가 준 개인 점수도 따로 저장됩니다.<br>
>- Parameter
>>- score
>  
>- return data form : <br>
> 200 OK
>

### Movie Wish
>- 해당 영화의 보고싶어요가 저장됩니다.<br>
>- url : /api/v1.0/movie/wish/[영화 ID]/<br>
>- 요청 : **GET**<br>
>- return data form : <br>
> 
> ```
{
  "wish_movie": [보고싶어요 값]
}
>```

>- 요청 : **POST**<br>
>- Parameter
>>- wish_true  
>
>- return data form : <br>
> 200 OK  
>성공하지 못하면 오류메세지가 반환됩니다.
