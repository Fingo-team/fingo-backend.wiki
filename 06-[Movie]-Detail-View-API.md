### Movie Detail
>- 배우와 감독, comment가 다수일 경우, 해당 data가 배열 형태로 return 됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/detail/[영화 ID]/<br><br>
>- return data form : <br>

```python
{
  "title": [영화 제목],
  "actors" : [
    {
      "actor": {
        "name": [배우 이름],
        "img":  [배우 이미지]
      },
      "role" :  [배우 역할]
    },
    ...
  ],
  "director": [
    {
      "name": [감독 이름],
      "img":  [감독 이미지]
    },
    ...
  ],
  "genre": [
    { "name": [장르] },
    ...
  ],
  "nation_code": [
    { "name": [국가] },
    ...
  ],
  "story": [줄거리],
  "img":   [영화 포스터 이미지],
  "stillcut": [
    { "img": [스틸컷 1] },
    { "img": [스틸컷 2] },
    { "img": [스틸컷 3] },
    { "img": [스틸컷 4] },
    { "img": [스틸컷 5] }
  ],
  "first_run_date": [영화 개봉일],
  "score":          [영화 평점],
}
```

### Movie Comments
>- 해당 Movie에 대한 Comments가 배열 형태로 return됩니다.  
>- Page는 10개의 Comments마다 나눠집니다. <br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/detail/[영화 ID]/comments/<br><br>
>- return data form : <br>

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
        "cover_img": [user 커버 이미지 url],
      },
      "comment":     [댓글],
      "score":       [점수]
    }
  ]
}
```
