Docker-compose file:

testing:
 image: comicrelief/php7-slim:latest
 volumes:
   - /Users/nicolasquillet/workspace/dev/testing:/var/www/html
 ports:
   - "9001:80"
 environment:
   APPLICATION_ENV: local

slim-example-mysql:
 image: mysql:5
 ports:
   - "3306:3306"
 environment:
   MYSQL_ROOT_PASSWORD: mypassword
   MYSQL_DATABASE: slim-example


`Test de code`