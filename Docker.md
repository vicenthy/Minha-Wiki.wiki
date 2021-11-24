exemplo comando para criar uma rede

`docker network create --driver bridge postgres-network`

listando as redes

`docker network ls`

exemplo comando executar o postgres usando essa mesma rede

`docker run --name postgresql --network=postgres-network -e "POSTGRES_PASSWORD=postgres" -p 5432:5432 -v /home/atila/postres-data:/var/lib/postgresql/data -d postgres`

exemplo backup

`cat /home/atila/Documentos/projetos/BACKUP.backup | docker exec -i postgresql pg_restore -U postgres`


