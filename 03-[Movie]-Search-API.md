## Search API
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
