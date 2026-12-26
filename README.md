# Lab 8 — Lab d’introduction à Docker : création, exécution et gestion des conteneurs

Travail préparé à partir des consignes originales du Lab 8 : découverte de Docker Hub, cycle de vie des conteneurs et des images, mapping de ports (`-p`), persistance par volume nommé et bind mount (`index.html`, `site/index.html`), variables d'environnement, `inspect`, `logs` et `exec`.

## Contenu du projet

- `index.html` — page HTML destinée au volume nommé (`mon-volume`) sur Nginx (`8081:80`).
- `site/index.html` — page HTML destinée au bind mount sur Nginx (`8082:80`).
- `captures/` — captures d'écran réelles.

## Commandes principales

```bash
docker --version
docker search nginx
docker pull nginx:latest
docker run -d --name web-nginx -p 8080:80 nginx:latest
docker ps -a
docker stop web-nginx && docker start web-nginx && docker rm -f web-nginx
docker volume create mon-volume
docker run -d --name nginx-perso -p 8081:80 -v mon-volume:/usr/share/nginx/html nginx:latest
docker cp index.html nginx-perso:/usr/share/nginx/html/
docker run -d --name nginx-dev -p 8082:80 -v ${PWD}/site:/usr/share/nginx/html nginx:latest
docker run -d --name nginx-env -p 8083:80 -e NGINX_HOST=example.com -e NGINX_PORT=80 nginx:latest
docker inspect nginx-env
docker logs nginx-env
docker exec -it nginx-env /bin/bash
```

## Captures

**Figure 01 — Version de Docker CLI et structure des fichiers.**

![Docker CLI et structure](captures/01-docker-version-et-fichiers.png)

> **Remarque :** Docker Desktop n'était pas démarré sur ce poste lors de la génération. Les commandes d'exécution (`docker run`, `docker ps`, `docker logs`, `http://localhost:8080`–`8083`) doivent être exécutées une fois Docker Desktop démarré.

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/02-github-repo.png)
