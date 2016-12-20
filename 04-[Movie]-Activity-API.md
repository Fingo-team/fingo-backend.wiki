## Activitiy API

### Comment
>- 유저가 해당 영화에 남긴 댓글을 return합니다.<br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/[영화 ID]/comment/<br>
>- return data form : <br>
>

```python
{
  "user": {
    "id":        [user ID],
    "nickname":  [user 닉네임],
    "level":     [user 레벨],
    "user_img":  [user 프로필 이미지 url],
    "cover_img": [user 커버 이미지 url]
  },
  "comment": [댓글],
  "score":   [user 점수]
}
```
  
>- 요청 : **POST**<br>
>- 해당 영화에 대한 유저의 댓글이 저장됩니다.<br>
>- Parameter
>>- comment
>
>- return data form : <br>
> 201 CREATED<br><br>
>- 요청 : **PATCH**<br>
>- 해당 영화에 대한 유저의 댓글이 수정됩니다.<br>
>- Parameter
>>- comment
>
>- return data form : <br>
> 200 OK<br><br>
>- 요청 : **DELETE**<br>
>- 해당 영화에 대한 유저의 댓글이 삭제됩니다.<br>
>- return data form : <br>
> 200 OK
>


### Movie Score
>- 유저가 준 영화 점수가 반환됩니다.<br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/score/[영화 ID]/<br>
>- return data form : <br>
>

```python
{
  "score": [유저가 준 영화 점수]
}
```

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

```python
{
  "wish_movie": [보고싶어요 값]
}
```

>- 요청 : **POST**<br>
>- Parameter
>>- wish_movie ('True' or 'False'로 인자 전달)  
>
>- return data form : <br>
> 200 OK  
>성공하지 못하면 오류메세지가 반환됩니다.
