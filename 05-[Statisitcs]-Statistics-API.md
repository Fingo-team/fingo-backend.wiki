## Statistics API
### All
:o: 내가 본 영화, 별점, 국가, 장르, 배우, 감독이 높은 순으로 출력됩니다.<br><br>
:o: 요청 : **GET**<br>
:o: url : /api/v1.0/statistics/all/<br>
:o: prameter : 없음

:heavy_check_mark: 출력방식 <br>

|출력변수                      |설명                         |
|----------------------------|----------------------------|
|actors                      |                            |
|ㄴ actor                     |                            |
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ name  |          |
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ img   |          |  
|ㄴ count   |          |
|directors||
|ㄴ director||
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ name||
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ img||
|ㄴ count||
|nations||
|ㄴ nation||
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ name||
|ㄴ count||
|genres||
|ㄴ genre||
|&nbsp;&nbsp;&nbsp;&nbsp; name||
|ㄴ count||
|scores||
|ㄴ user_statistics||
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ user||
|&nbsp;&nbsp;&nbsp;&nbsp; ㄴ movie_count||
|ㄴ point_five||
|ㄴ one||
|ㄴ one_point_five||
|ㄴ two||
|ㄴ two_point_five||
|ㄴ three||
|ㄴ three_point_five||
|ㄴ four||
|ㄴ four_point_five||
|ㄴ five||

return data form : <br>

```python
{
  "actors": [
    {
      "actor": {
        "name": [배우 이름],
        "img":  [배우 이미지]
      },
      "count":  [배우 카운트]
    },
    ... (10명)
  ],
  "directors": [
    {
      "director": {
        "name": [감독 이름],
        "img":  [감독 이미지]
      },
      "count":  [감독 카운트]
    },
    ... (10명)
  ],
  "nations" : [
    {
      "nation": {
        "name": [국가 이름]
      },
      "count":  [국가 카운트]
    },
    ... (6개)
  ],
  "genres": [
    {
      "genre": {
        "name": [장르]
      },
      "count":  [장르 카운트]
    },
    ... (7개)
  ],
  "scores": {
    "user_statistics": {
      "user":        [유저 ID],
      "movie_count": [본 영화 개수] 
    },
    "point_five":       [0.5 개수],
    "one":              [1.0 개수],
    "one_point_five":   [1.5 개수],
    "two":              [2.0 개수],
    "two_point_five":   [2.5 개수],
    "three":            [3,0 개수],
    "three_point_five": [3.5 개수],
    "four":             [4.0 개수],
    "four_point_five":  [4.5 개수],
    "five":             [5.0 개수]
  }
}
```