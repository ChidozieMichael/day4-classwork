FROM postgres:15-alphine
#copy initiallation script
COPY init-database.sql /docker-entrypoint-initdb.d/
#set enviroment variables
ENV POSTGRES_DB=nimc_db
ENV POSTGRES_USER=nimc_user
ENV POSTGRES_PASSWORD=nimc_password

#port
EXPOSE 5432