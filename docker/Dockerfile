FROM postgres:15

ENV POSTGRES_DB=postgres
ENV POSTGRES_USER=users
ENV POSTGRES_PASSWORD=1234@Vishakha

COPY init.sql /docker-entrypoint-initdb.d/

## PostgreSQL database is deployed inside a Docker container.
## -- The container exposes port 5432, allowing applications running on the host machine to connect using localhost:5432.
## -- Database credentials are configured using environment variables during container startup.

#-- Dockerfile → Image
#--Image → Container
#--Container → PostgreSQL
#--PostgreSQL → init.sql
#--init.sql → Database + Tables