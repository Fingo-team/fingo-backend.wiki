## Search API
#### Movie Boxoffice List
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

#### Movie Detail
> 배우와 감독, comment가 다수일 경우, 해당 data가 배열 형태로 return 됩니다.<br><br>
> 요청 : **GET**<br>
> url : /api/v1.0/movie/detail/[영화 ID]/<br><br>
> return data form : <br>
> ```
{
  "title": [영화 제목],
  "actor": [
    {
      "name": [배우 이름],
      "img": [배우 이미지]
    },
    {
      "name": [배우 이름],
      "img": [배우 이미지]
    },
    {
      "name": [배우 이름],
      "img": [배우 이미지]
    },
    {
      "name": [배우 이름],
      "img": [배우 이미지]
    },
    {
      "name": [배우 이름],
      "img": [배우 이미지]
    },
    {
      "name": [배우 이름],
      "img": [배우 이미지]
    }
  ],
  "director": [
    {
      "name": [감독 이름],
      "img": [감독 이미지]
    }
  ],
  "genre": [장르],
  "story": [줄거리],
  "img": [영화 포스터 이미지],
  "stillcut": [
    {
      "img": [스틸컷 1]
    },
    {
      "img": [스틸컷 2]
    },
    {
      "img": [스틸컷 3]
    },
    {
      "img": [스틸컷 4]
    },
    {
      "img": [스틸컷 5]
    }
  ],
  "first_run_date": [영화 개봉일],
  "score": [영화 평점],
  "nation_code": [국가]
}
>

#### Movie Search
> return되는 형태는 위의 Movie Detail과 같습니다.<br>
> 현재는 영화 제목만 검색합니다.해당 이름이 포함된 영화가 여러 개일 경우 배열로 반환됩니다.<br><br>
> 요청 : **GET**<br>
> url : /api/v1.0/movie/search/?q=[검색어]<br>
> return data form : <br>
> (없음)
> ```
[
  {
    "id": [영화 ID],
    "title": [영화 제목],
    "genre": [장르],
    "img": [영화 포스터 이미지],
    "first_run_date": [영화 개봉일],
    "score": [영화 평점],
    "nation_code": [국가]
  },
  {
    "id": [영화 ID],
    "title": [영화 제목],
    "genre": [장르],
    "img": [영화 포스터 이미지],
    "first_run_date": [영화 개봉일],
    "score": [영화 평점],
    "nation_code": [국가]
  }

]
>

#### Movie Score
> return값은 없습니다..<br>
> 해당 영화의 평균 점수가 저장되고, User가 준 개인 점수도 따로 저장됩니다. 점수를 주면 보고싶어요는 False로 봤어요는 True가 됩니다.<br><br>
> 요청 : **POST**<br>
> url : /api/v1.0/movie/score/[영화 ID]/<br>
> return data form : <br>
> (없음)
>
