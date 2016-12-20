## User Activity API

### User Detail
>- user의 detail 정보가 return 됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/activity/user/detail/<br><br>
>- return data form : <br>
>
 
```python
{
  "user_profile": {
    "id":        [user ID],
    "nickname":  [user 닉네임],
    "level":     [user 레벨],
    "user_img":  [user 프로필 이미지 url],
    "cover_img": [user 커버 이미지 url]
  },
  "comment_cnt":       [user comment 개수],
  "wish_movie_cnt":    [user '보고싶어요' 개수],
  "watched_movie_cnt": [user '봤어요' 개수]
}
```



### User Comments
>- user의 모든 comments와 그에 대한 영화 정보가 배열로 return 됩니다.
>- page는 10개 단위로 구분됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/activity/user/comments/<br><br>
>- return data form : <br>
> 

```python
{
  "next":     [다음 페이지 url],
  "previous": [이전 페이지 url],
  "results": [
    {
      "user": {
         "id":        [user ID],
         "nickname":  [user 닉네임],
         "level":     [user 레벨],
         "user_img":  [user 프로필 이미지 url],
         "cover_img": [user 커버 이미지 url]
      },
      "comment":       [user 댓글],
      "score":         [user 점수],
      "activity_time": [마지막 댓글, 점수 수정 시간],
      "movie": {
        "id":      [영화 ID],
        "title":   [영화 제목],
        "img":     [영화 포스터 url],
        "stillcut": [
          { "img": [스틸컷 이미지 url], },
          ... (5개)
        ]
      }
    },
    ...
    ]
}
```


### Watched Movies
>- user가 '봤어요'한 영화들의 정보가 배열로 return 됩니다.
>- page는 30개 단위로 구분됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/activity/user/watched/movies/<br><br>
>- return data form : <br>
> 

```python
{
  "next":     [다음 페이지 url],
  "previous": [이전 페이지 url],
  "results": [
    {
      "activity_time": [user의 activity 수정 시간],
      "movie": {
        "id":             [영화 ID],
        "title":          [영화 제목],
        "img":            [영화 포스터 이미지],
        "score":          [영화 평균 점수],
        "first_run_date": [영화 개봉일]
      }
    }
  ...
  ]
}
```

### Wish Movies
>- user가 '보고싶어요'한 영화들의 정보가 배열로 return 됩니다.
>- page는 30개 단위로 구분됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/activity/user/wish/movies/<br><br>
>- return data form : <br>
> 

```python
{
  "next":     [다음 페이지 url],
  "previous": [이전 페이지 url],
  "results": [
    {
      "activity_time": [user의 activity 수정 시간],
      "movie": {
        "id":             [영화 ID],
        "title":          [영화 제목],
        "img":            [영화 포스터 이미지],
        "score":          [영화 평균 점수],
        "first_run_date": [영화 개봉일]
      }
    }
  ...
  ]
}
```
>