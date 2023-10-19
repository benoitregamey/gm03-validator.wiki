### Build Docker Image
Make sure to build a docker image based on the same os/platform as AWS ECS (i.e. linux/amd64). You need to specify that when you have a different local OS (e.g. apple arm chip m1/m2)
```
docker build --platform linux/amd64 -t gm03-validator-web:latest .
``` 
We actually need only one image since the web and worker (celery) service uses the same image.

### Push the image to AWS ECR
Go to AWS ECR, create a new repository if needed and follow the procedure to push a local docker image.

### Update the docker-compose.yml
Since AWS ECS will pull a docker image from ECR, we need to replace the statements in the `docker-compose.yml` file that build the image from a `Dockerfile.yml` by giving the name of the image stored in ECR.

Replace 
```yml
build:
  context: "."
```
By
```yml
image: name-of-image-on-aws-ecr
```

### Build the entire stack on aws ecs with docker cli
1. Set up default aws region to be sure to build the stack on the desired region
```
aws configure set default.region eu-central-1 
```
2. Create an ecs docker context and select it
```
docker context create ecs myecscontext
docker context use myecscontext
```
Check all contexts
```
docker context ls
```
Delete a context
```
docker context rm myecscontext
```
3. Build and run the stack on aws ecs. You can specify a `docker-compose.yml` file with the `-f` tag if you have 2 different files (e.g. one for local development and one for deploying on aws)

⚠️ If you have a private container in ECR, you need to retrieve an authentication token and authenticate your Docker client to your registry first. Go to AWS ECR and follow push instricution to know how to authenticate. ⚠️ 
```
docker compose -f docker-compose-aws.yml up
```
Check all running services
```
docker compose -f docker-compose-aws.yml ps
```
Stop and delete the entire stack
```
docker compose -f docker-compose-aws.yml down
```
