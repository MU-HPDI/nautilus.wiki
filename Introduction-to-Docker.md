# What is Docker?
From Wikipedia:
>Docker is a set of platform as a service products that use OS-level virtualization to deliver software in packages called containers.  

# Why Docker?
Docker enabled predictable and reliable deployment of software

By packaging software into Docker containers, we can portably move our software to any place where docker is installed, including local development computers, compute clusters, internal compute servers, cloud infrastructure, and more!

# Getting Started 
1. Download Docker desktop: https://www.docker.com/get-started/
2. Start the getting started container:
```
docker run -dp 80:80 docker/getting-started
```
3. Go to http://localhost
