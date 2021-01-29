### Создание образа
docker build -t road_mongo -f ./Dockerfile ./

### Запуск контейнера
docker run -p 5000:5000 road_mongo:latest

### Сборка и запуск с использованием docker-compose
sudo docker-compose -f ./docker-compose.yml build

sudo docker-compose -f ./docker-compose.yml up

Если приложение собирается в докере, в конфиге необходимо выставить адрес монги как mongodb://**mongo**:27017/db"