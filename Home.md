
#Fingo API Documents

### 1. 사용법
- team-5 channel에 공유된 url 뒤에 해당 url을 붙여서 요청하시면 됩니다.<br>
    - __v{x.x}__은 api의 버전을 나타냅니다.<br>
    - __요청주소__ http://{domain}/api/v{x.x}/

### 2. ERD
- [ERD](https://github.com/Fingo-team/fingo-backend/wiki/00-%5BERD%5D-Fingo-Service-ERD) 
<br>

### 3. API
- UserAPI
    - [Authorization](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API)
        - [SignUp](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API#signup)
        - [Activate](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API#user-activate)
        - [Login](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API#login)
        - [Logout](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API#logout)
        - [Facebook_Login](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API#facebook_login)
        - [Upload_Profile](https://github.com/Fingo-team/fingo-backend/wiki/01-%5BUser%5D-Authorization-API#upload_profile)
<br><br>
- ActivityAPI
    - [Activity](https://github.com/Fingo-team/fingo-backend/wiki/02-%5BAcitivity%5D-Activity-API)
        - [Detail](https://github.com/Fingo-team/fingo-backend/wiki/02-%5BAcitivity%5D-Activity-API#user-detail)
        - [Comments](https://github.com/Fingo-team/fingo-backend/wiki/02-%5BAcitivity%5D-Activity-API#user-comments)
        - [Watched Movies](https://github.com/Fingo-team/fingo-backend/wiki/02-%5BAcitivity%5D-Activity-API#watched-movies)
        - [Wish Movies](https://github.com/Fingo-team/fingo-backend/wiki/02-%5BAcitivity%5D-Activity-API#wish-movies)
<br><br>
- MovieAPI
    - [Search](https://github.com/Fingo-team/fingo-backend/wiki/03-%5BMovie%5D-Search-API)
        - [Search](https://github.com/Fingo-team/fingo-backend/wiki/03-%5BMovie%5D-Search-API#movie-search)
<br><br>
    - [Activity](https://github.com/Fingo-team/fingo-backend/wiki/04-%5BMovie%5D-Activity-API)
        - [Comment](https://github.com/Fingo-team/fingo-backend/wiki/04-%5BMovie%5D-Activity-API#comment)
        - [Score](https://github.com/Fingo-team/fingo-backend/wiki/04-%5BMovie%5D-Activity-API#movie-score)
        - [Wish](https://github.com/Fingo-team/fingo-backend/wiki/04-%5BMovie%5D-Activity-API#movie-wish)
<br><br>
    - [Main View](https://github.com/Fingo-team/fingo-backend/wiki/05-%5BMovie%5D-Main-View-API)
        - [Main Page](https://github.com/Fingo-team/fingo-backend/wiki/05-%5BMovie%5D-Main-View-API#main-page)
           - [BoxOffice](https://github.com/Fingo-team/fingo-backend/wiki/05-%5BMovie%5D-Main-View-API#movie-boxoffice-list)
               - [BoxOffice Detail](https://github.com/Fingo-team/fingo-backend/wiki/03-%5BMovie%5D-Search-API#movie-boxoffice-detail-list)
           - [Month Movies](https://github.com/Fingo-team/fingo-backend/wiki/05-%5BMovie%5D-Main-View-API#month-movies)
           - [Genre Movies](https://github.com/Fingo-team/fingo-backend/wiki/05-%5BMovie%5D-Main-View-API#genre-movies)
        - [Random Page](https://github.com/Fingo-team/fingo-backend/wiki/05-%5BMovie%5D-Main-View-API#movie-random)
<br><br>
    - [Detail View](https://github.com/Fingo-team/fingo-backend/wiki/06-%5BMovie%5D-Detail-View-API)
        - [Detail](https://github.com/Fingo-team/fingo-backend/wiki/06-%5BMovie%5D-Detail-View-API#movie-detail)
            - [Comments](https://github.com/Fingo-team/fingo-backend/wiki/06-%5BMovie%5D-Detail-View-API#movie-comments)
<br><br>
- StatisticsAPI
    - [Statistics](https://github.com/Fingo-team/fingo-backend/wiki/07-%5BStatisitcs%5D-Statistics-API#statistics-api)
        - [All](https://github.com/Fingo-team/fingo-backend/wiki/07-%5BStatisitcs%5D-Statistics-API#all)
