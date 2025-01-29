### Useful commands:
```
# Run build in your project directory
docker build --no-cache -t user/project-name .
 
# I recommend keeping your real env file one level above in the folder hierarchy just in case.
docker run --network=host --env-file ../.env user/project-name

# In other terminal tab you can
docker container ls # Find the newly created container id/name.
docker exec -it fancy_name bash # You can check if the "clients" folder exists inside the db folder for sure.
docker logs -f fancy_name # Before you do that make sure you set DEBUG_MODE or DEBUG_UNIFI to TRUE.

# If the image meets your expectations, there is nothing more than just...
docker push user/project-name
```