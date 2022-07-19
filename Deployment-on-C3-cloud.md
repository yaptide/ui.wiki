# Frontend

The frontend app is automatically deployed after every commit to the machine in C3 PLGRID Cloud.
For details see github actions config: https://github.com/yaptide/ui/blob/master/.github/workflows/node.js.yml

Machine details:
 - IP 149.156.182.181
 - FQDN? yaptide.c3.plgrid.pl
 - username ubuntu
 - deployment directory `/home/ubuntu`
 - only port 22 (SSH) is exposed

For security reasons deployed app is hosted only on localhost on port 8080. In order to make local tests use ssh port forwarding.
Following command opens local port 48080 (as in some circumstances your OS may prevent you from opening 8080) and makes a tunnel to port 8080 served on the localhost interface on the remote machine in C3 cloud. Also opens local port 5000 and tunnels it to 30.30.30.8:5000 in the remote network to access the backend:

```
ssh -L 48080:127.0.0.1:8080 -L 5000:30.30.30.8:5000 ubuntu@149.156.182.181
```

To test UI point your web browser to http://localhost:48080 (note http instead of https!).

# Development for branches and temporary commits

Go to `/home/ubuntu/testing`

Clone the UI repository:

```
git clone --recurse-submodules -j2 https://github.com/yaptide/ui.git
```

Switch to some branch/commit hash. If you use Visual Studio Code for these purposes, following commands will start the application and it is accessable on http://localhost:3000

```
npm install
npm run build
npm run start
```

# Testing instance for branches and temporary commits

```
ssh -L 30001:127.0.0.1:20000 -L 5000:30.30.30.8:5000 ubuntu@149.156.182.181
```

```
docker run --name yaptide-nginx-testing -p 20000:80 -v $PWD/build:/usr/share/nginx/html:ro -d nginx
```

Then navigate to http://localhost:30001