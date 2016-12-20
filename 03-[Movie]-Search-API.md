## Search API
### Movie Boxoffice List
>- Boxoffice 영화 정보를 담은 json data가 배열 형태(10개)로 return 됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/boxoffice/<br><br>
>- return data form : <br>
> 

```python
{
  "data": [
    {
      "rank": [영화순위],
      "movie": {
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
    },
    ...
  ]
}
```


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


### Movie Search
>- return되는 형태는 위의 Movie Detail과 같습니다.<br>
>- 현재는 영화 제목만 검색합니다. 해당 이름이 포함된 영화가 여러 개일 경우 배열로 반환됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/search/?q=[검색어]<br><br>
>- return data form : <br>
```python
{
  "count":    [개수],
  "next":     [다음 페이지 url],
  "previous": [이전 페이지 url],
  "results": [
    {
      "id":    [영화 ID],
      "title": [영화 제목],
      "genre": [
        { "name": [장르] },
        ...
      ],
      "img":            [영화 포스터 이미지]
      "first_run_date": [영화 개봉일],
      "score":          [영화 평균 점수],
      "nation_code": [
        { "name": "한국" },
        ...
      ]
    }
  ]
}
```


### Movie Random
>- 평가하지 않은 영화가 무작위로 30개가 반환됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/random/<br><br>
>- return data form : <br>

```python
{
  "data": [
    {
      "id":    [영화 ID]
      "title": [영화 제목],
      "genre": [
        { "name": [장르] },
	...
      ],
      "img":            [영화 포스터 이미지],
      "first_run_date": [영화 개봉일],
      "score":          [영화 평점],
      "nation_code": [
        { "name": [국가] },
        ...
      ]
    },
    ...
  ]
}
```

### Main Page
>- 박스오피스, 이달의 영화, 장르별 영화에 대한 스틸컷과 url이 제공 됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/main/<br><br>
>- return data form : <br>

```python
{
  "data": {
    "boxoffice_stillcut":   [boxoffice 이미지],
    "boxoffice_url":        [boxoffcie url],
    "month":                [이번 달],
    "month_movie":          [이달의 영화 이미지],    
    "month_movie_url":      [이달의 영화 url],
    "genre":                [장르],
    "genre_movie_stillcut": [장르 영화 이미지],
    "genre_movie_url":      [장르 영화 url],  
  }
}
```

### Month Movies
>- 이달의 영화 10개가 반환됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/random/<br><br>
>- return data form : <br>

```python
{
  "data": [
    {
      "id":       [영화 ID]
      "title":    [영화 제목],
      "genre": [
        { "name": [장르] },
        ...
      ],
      "img":            [영화 이미지],
      "first_run_date": [영화 개봉일],
      "score":          [영화 점수],
      "nation_code": [
        { "name": [국가] },
        ...
      ]
    },
  ]
}
```

### Genre Movies
>- 장르별 영화10개가 반환됩니다.<br><br>
>- 요청 : **GET**<br>
>- url : /api/v1.0/movie/genre/<br><br>
>- parameter
>>- genre
>
>- return data form : <br>

```python
{
  "data": [
    {
      "id":       [영화 ID]
      "title":    [영화 제목],
      "genre": [
        { "name": [장르] },
        ...
      ],
      "img":            [영화 이미지],
      "first_run_date": [영화 개봉일],
      "score":          [영화 점수],
      "nation_code": [
        { "name": [국가] },
        ...
      ]
    },
  ]
}
```
