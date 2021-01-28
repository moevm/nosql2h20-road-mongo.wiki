### Создание образа
docker build -t road_mongo -f ./Dockerfile ./

### Запуск контейнера
docker run -d road_mongo:latest
