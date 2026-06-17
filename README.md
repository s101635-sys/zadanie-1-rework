# zadanie-1-rework


Zadanie nie zawiera node modules ze wzgledu na ograniczenia githuba



## Opis aplikacji

Aplikacja webowa została wykonana w technologii **Node.js** z wykorzystaniem frameworka **Express**.

Użytkownik może wybrać kraj oraz miasto z dostępnej listy, a następnie pobrać aktualne dane pogodowe dla wybranej lokalizacji. Dane pogodowe pobierane są z zewnętrznego API **Open-Meteo**.

Podczas uruchamiania aplikacji w logach kontenera wyświetlane są:

* data i czas uruchomienia,
* imię i nazwisko autora,
* numer portu, na którym nasłuchuje aplikacja.

Dodatkowo zaimplementowano endpoint `/health`, wykorzystywany przez mechanizm HEALTHCHECK w Dockerze.
<img width="463" height="323" alt="image" src="https://github.com/user-attachments/assets/4b814d8f-9624-495e-b796-5a8af1ca7652" />



## Wykorzystane technologie

* Node.js
* Express
* EJS
* Axios
* Docker
* Docker Buildx



## Budowanie obrazu

```bash
docker build -t weather-app:3.0 .
```

## Uruchamianie kontenera

```bash
docker run -d --name weather-container -p 8080:8080 weather-app:3.0
```
```
C:\Users\kemot\pawcho zad1 rework\weather-app>docker run -d --name weather-container -p 8080:8080 weather-app:3.0
59dc1f66d15eb338f85c755a17f028893680ddd423630d5dce513e40b7417a88
```
## Sprawdzenie logów

```bash
docker logs weather-container
```
```
C:\Users\kemot\pawcho zad1 rework\weather-app>docker logs weather-container

> weather-app@1.0.0 start
> node app.js

Start apki: 2026-06-17T05:01:25.697Z
Autor: Tomasz Nowak
Nasluchiwanie na porcie: 8080
```
## Informacje o warstwach obrazu

```bash
docker history weather-app:3.0
```
```
C:\Users\kemot\pawcho zad1 rework\weather-app>docker history weather-app:3.0
IMAGE          CREATED             CREATED BY                                      SIZE      COMMENT
949e3a761157   About an hour ago   CMD ["npm" "start"]                             0B        buildkit.dockerfile.v0
<missing>      About an hour ago   HEALTHCHECK &{["CMD-SHELL" "wget -qO- http:/…   0B        buildkit.dockerfile.v0
<missing>      About an hour ago   EXPOSE map[8080/tcp:{}]                         0B        buildkit.dockerfile.v0
<missing>      About an hour ago   COPY . . # buildkit                             77.8kB    buildkit.dockerfile.v0
<missing>      About an hour ago   COPY /app/node_modules ./node_modules # buil…   7.67MB    buildkit.dockerfile.v0
<missing>      5 hours ago         WORKDIR /app                                    8.19kB    buildkit.dockerfile.v0
<missing>      5 hours ago         LABEL org.opencontainers.image.description=A…   0B        buildkit.dockerfile.v0
<missing>      5 hours ago         LABEL org.opencontainers.image.title=Aplikac…   0B        buildkit.dockerfile.v0
<missing>      5 hours ago         LABEL org.opencontainers.image.authors=Tomas…   0B        buildkit.dockerfile.v0
<missing>      30 hours ago        CMD ["node"]                                    0B        buildkit.dockerfile.v0
<missing>      30 hours ago        ENTRYPOINT ["docker-entrypoint.sh"]             0B        buildkit.dockerfile.v0
<missing>      30 hours ago        COPY docker-entrypoint.sh /usr/local/bin/ # …   20.5kB    buildkit.dockerfile.v0
<missing>      30 hours ago        RUN /bin/sh -c apk add --no-cache --virtual …   5.48MB    buildkit.dockerfile.v0
<missing>      30 hours ago        ENV YARN_VERSION=1.22.22                        0B        buildkit.dockerfile.v0
<missing>      30 hours ago        RUN /bin/sh -c addgroup -g 1000 node     && …   158MB     buildkit.dockerfile.v0
<missing>      30 hours ago        ENV NODE_VERSION=22.22.3                        0B        buildkit.dockerfile.v0
<missing>      30 hours ago        CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      30 hours ago        ADD alpine-minirootfs-3.24.1-x86_64.tar.gz /…   9.07MB    buildkit.dockerfile.v0
```
## Informacje o rozmiarze obrazu

```bash
docker images weather-app:3.0
```
```
C:\Users\kemot\pawcho zad1 rework\weather-app>docker images weather-app:3.0
                                                                                                                                              i Info →   U  In Use
IMAGE             ID             DISK USAGE   CONTENT SIZE   EXTRA
weather-app:3.0   949e3a761157        239MB         58.8MB    U
```
## Zastosowane rozwiązania Docker

W projekcie wykorzystano:

* wieloetapowe budowanie obrazu (Multi-stage Build),
* OCI Labels,
* HEALTHCHECK,
* BuildKit Frontend,
* optymalizację warstw obrazu,



## Zrzuty ekranu

### Działająca aplikacja

<img width="850" height="871" alt="image" src="https://github.com/user-attachments/assets/849a74ac-53cc-43a6-9f2c-d0966f8b1f73" />


# Część nieobowiązkowa

## Budowanie obrazu wieloarchitekturowego
```
docker buildx build --platform linux/amd64,linux/arm64 -t tomegg21/weather-app:3.0 --cache-from type=registry,ref=tomegg21/weather-app-cache:buildcache --cache-to type=registry,ref=tomegg21/weather-app-cache:buildcache,mode=max --push .
```
## Potwierdzenie wieloarchitekturowości 
```
C:\Users\kemot\pawcho zad1 rework\weather-app>docker buildx imagetools inspect tomegg21/weather-app:3.0
Name:      docker.io/tomegg21/weather-app:3.0
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:164cdaa59ef70ae23f89b9a5d3bad06f6777d02034ce87c49cafed40288ea94b

Manifests:
  Name:        docker.io/tomegg21/weather-app:3.0@sha256:e5352ed3b5baa1a48976b73955a381f7d15466710e948bf71833fc106635b536
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/amd64

  Name:        docker.io/tomegg21/weather-app:3.0@sha256:6933f3d1d18a00dd46ff350735ae544d94d75f64487fbbf9fba7d8c9026b33b7
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/arm64

  Name:        docker.io/tomegg21/weather-app:3.0@sha256:1ae26807ddb59c382b4141e2cf41e88dd194c86c4676e9e00f564f6e23deca7e
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    unknown/unknown
  Annotations:
    vnd.docker.reference.digest: sha256:e5352ed3b5baa1a48976b73955a381f7d15466710e948bf71833fc106635b536
    vnd.docker.reference.type:   attestation-manifest

  Name:        docker.io/tomegg21/weather-app:3.0@sha256:7132edab3e62ad1a2fd185360d56733c3af578bd232709f1093fb8a1d401bf84
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    unknown/unknown
  Annotations:
    vnd.docker.reference.digest: sha256:6933f3d1d18a00dd46ff350735ae544d94d75f64487fbbf9fba7d8c9026b33b7
    vnd.docker.reference.type:   attestation-manifest
```
