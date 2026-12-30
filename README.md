docker build -t api .

docker run --name api -p 8080:3000 -v ${PWD}:/app -v /app/node_modules api
