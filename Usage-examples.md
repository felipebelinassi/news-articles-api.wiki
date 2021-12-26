The examples below considers that you are running the application locally in the `8080` port. If that's not the case, you need to adapt the base URL before running the following cURL's.

### Create a new article
```
curl -X 'POST' \
  'http://localhost:8080/articles' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "title": "My new article #1",
  "text": "This is just a sample text for your first article."
}'
```
* _`text` is optional._ If not informed, the article `text` will be created as an empty string, to keep consistency with the PATCH method.

### Fetch list of all created articles
```
curl -X 'GET' \
  'http://localhost:8080/articles' \
  -H 'accept: application/json'
```

### Fetch specific article by its id
```
curl -X 'GET' \
  'http://localhost:8080/articles/045f8f7e-447c-4295-8cdd-f9c5f1466d46' \
  -H 'accept: application/json'
```

### Update a specific article by its id
```
curl -X 'PATCH' \
  'http://localhost:8080/articles/a7d99597-2c41-41f1-a75c-f1b3f1505a1b' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "title": "This my new title!",
  "text": "This text was updated according to the new specifications."
}'
```

* _`text` is optional._ If not informed it will keep the old value. If you want to clear this field, you can inform an empty string (`""`).