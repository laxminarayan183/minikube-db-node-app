# Deploying Multi Container app in Kubernetes Minikube single POD
## App Details
- index.js file
  - route / for homepage
  - route for /exit to stop server
  - database connection
  - server runs at port 3000

## Dockerfile
```
FROM node

WORKDIR /app/

COPY . . 

RUN npm install

CMD ["node", "index.js"]
```
## step 1 - create a docker image & create a container with network to test its working
```
docker build -t node-app:v1 .
docker run -p 3000:3000 -d --network my-net node-app:v1

```
## step 2 - push image on docker hub existing image
```
 docker tag node-app:v1 username/node-app-v1:latest
 docker push username/node-app-v1:latest
```

## step 3 - create a container using mongo image for database with network
```
docker run -p 27017:27017 --network my-net -d --name mongodb mongo
```
## step 4 - create Deployment and Service file then run it
```
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```
- To check
```
kubectl get deployments
kubectl get svc
```
- To result
```
minikube service service_name
```
