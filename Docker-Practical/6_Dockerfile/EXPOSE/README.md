# Docker-EXPOSE Advanced

This example follows up on the basic EXPOSE example from PR #39 and
addresses https://github.com/NishkarshRaj/Docker-Kubernetes/issues/40.
That example had only two lines:

```
FROM ubuntu
EXPOSE 80
```

It declared port 80 in the image metadata, but no program inside the
image was listening on port 80, so the port served nothing. This
advanced example fixes that gap: a real file is executed on port 80
and can be opened from the host.

## Files in this folder

- `Dockerfile` runs a Python HTTP server on container port 80 and
  declares that port with `EXPOSE 80`. It replaces the two line
  `Dokerfile` from PR #39, keeping the same `EXPOSE 80` idea and
  adding the missing server.
- `index.html` is the file that gets executed. The server returns
  this exact file for every request to `/`.
- `img/1_port80_execution.png` and `img/2_published_port_curl.png`
  are the screenshots explained at the end of this file.

## How the working goes

The `Dockerfile` is short, so each line is worth reading:

```
FROM python:3-alpine
WORKDIR /app
COPY index.html .
EXPOSE 80
CMD ["python3", "-m", "http.server", "80", "--bind", "0.0.0.0"]
```

`FROM python:3-alpine` uses a small image that already contains
Python 3. The built in `http.server` module is enough for this
example, so nothing needs to be installed with pip.

`WORKDIR /app` sets the working directory inside the image, and
`COPY index.html .` copies the file being served into it. The HTTP
server serves files from its working directory, so `/app/index.html`
is what answers a request for `/`.

`EXPOSE 80` records that the container listens on port 80. This is
documentation in the image metadata. It does not open a port on the
host by itself, and it does not start any server.

`CMD [...]` is the part that actually executes the file. When the
container starts, Python runs its HTTP server bound to `0.0.0.0`
port 80, which means it accepts connections from outside the
container process. A container process may use port 80 without the
root or sudo handling that a port below 1024 needs on a normal
host, because containers do not apply that host rule inside them.

## Build and run

Run these commands from this `EXPOSE` folder:

```
$ docker build -t expose-advanced .
$ docker run -d --name expose-demo -p 8080:80 expose-advanced
$ docker ps
```

The `PORTS` column in the `docker ps` output should show a mapping
like `0.0.0.0:8080->80/tcp`. Read it as host port `8080` on the left
of the arrow pointing to container port `80` on the right. That
mapping comes from `-p 8080:80` at run time, not from `EXPOSE`.
`EXPOSE` only declares the container side. Publishing with `-p` is
what makes the page reachable from the host:

```
$ curl -s -I http://localhost:8080/
$ curl -s http://localhost:8080/
```

The first command prints the response headers, where you should see
`HTTP/1.0 200 OK` and `Content-type: text/html`. The second prints
the HTML of `index.html`. Opening `http://localhost:8080` in a
browser shows the same page, starting with the heading "It works:
this file is served on port 80".

If port 8080 on your host is already in use, pick another host port
such as `-p 8000:80` and use that port in the curl and browser
commands. The host port is your choice; the container port stays 80
because that is where the server listens and what `EXPOSE 80`
declares. Using `-p 80:80` also works on hosts where port 80 is
free and you may bind it.

To see the server side of the exchange and then clean up:

```
$ docker logs expose-demo
$ docker stop expose-demo
$ docker rm expose-demo
```

The log lines look like
`127.0.0.1 - - [...] "GET / HTTP/1.1" 200 -`, one line per request.

## Try your own file

Replace the contents of `index.html` with any static HTML you like,
rebuild with `docker build -t expose-advanced .`, and run the
container again with `-p 8080:80`. The server serves whatever static
files are copied into `/app`, so extra files can be added with more
`COPY` lines in the same way. Rebuilding is needed because `COPY`
runs at build time; editing `index.html` on the host alone does not
change an image that was already built.

## Screenshots

The screenshots attached to this example were rendered from terminal
output captured by running the Dockerfile `CMD` directly
(`python3 -m http.server`) in an environment with no Docker daemon.
That is why they show `curl` against a local server instead of
`docker build` output. The commands above produce the same responses
when Docker is available, because the container only ever runs that
same server command on port 80.

![Server executing index.html on port 80 and answering curl](img/1_port80_execution.png)

The first screenshot runs the server on port 80 and checks it with
`curl -s -I`. The `200 OK` status, the `text/html` content type, and
the server log lines for the `HEAD` and `GET` requests show that the
file was executed and served on port 80.

![Curl against the published host port 8080 returning index.html](img/2_published_port_curl.png)

The second screenshot mimics the published endpoint (`-p 8080:80`)
by serving on host port 8080 locally. Fetching `/index.html` and
diffing it against the file in this folder prints `IDENTICAL`, which
shows the bytes served over HTTP are exactly the bytes of
`index.html`.

## Common mistakes

If `curl` reports "Connection refused", the usual cause is that the
container is not running or the port was not published with `-p`.
`EXPOSE 80` alone publishes nothing, so do not rely on it for host
access. If the browser cannot connect while `docker ps` shows the
container running, check that the `PORTS` column really shows the
host port mapped to `80`, and check for a typo in the host port you
typed. If `docker run` fails because the host port is taken, choose
a different host port in `-p` as described above; nothing in the
image needs to change.
