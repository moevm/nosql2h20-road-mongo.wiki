### Создание образа
docker build -t road_mongo -f ./Dockerfile ./

### Запуск контейнера
docker run -p 5000:5000 road_mongo:latest
