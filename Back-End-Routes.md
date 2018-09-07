Backend Routes
------------------

HTML
-------
-	``` GET / ``` ``` StaticPagesController#root```

API Endpoints
--------------

``` Users```

-	``` GET /api/users``` - returns the user information of displayed 

```Session```

-	``` POST /api/session``` - login
-	``` DELETE /api/session``` - logout

``` Photos```

- 	``` GET /api/photos``` - returns index of photos
- ``` GET /api/photos/:id``` - returns photo
- ``` POST /api/photos``` -uploads photo
- ``` PATCH /api/photos/:id``` -edit photo
- ``` DELETE /api/photos/:id``` -remove photo

```Albums```

- 	``` GET /api/albums``` - returns index of albums that contains photos
- ``` GET /api/albums/:id``` - returns album
- ``` POST /api/albums``` - uploads album
- ``` PATCH /api/albums/:id ``` - edit album
- ``` DELETE /api/albums/:id ``` -remove album

```Comments```

-	``` GET /api/photos/:id/comments``` -returns index of comments on picture
- ``` POST /api/photos/:id/comments/:id``` -post comment
- ``` PATCH /api/photos/:id/comments/:id``` -edit comment
- ``` DELETE /api/photos/:id/comments/:id``` -delete comment

```Tags```

-	``` GET /api/photos/:id/tags``` -returns index of tags on picture