# CineMax Movie Booking

A responsive movie ticket booking demo built with HTML, CSS, and vanilla JavaScript. Includes movie search, showtime selection, interactive seating, total calculation, and booking history in browser localStorage.

**Demo only:** Movie titles and ratings are fictional; bookings are browser-local, not shared between users. No real payment, authentication, or server-side seat locking.

## Run locally
Open `index.html` in a browser, or use a static web server.

## Docker
```bash
docker build -t cinemax:v1 .
docker run -d --name cinemax -p 8080:80 cinemax:v1
```
Open http://localhost:8080

## Docker Hub
```bash
docker tag cinemax:v1 YOUR_DOCKERHUB_USERNAME/cinemax:v1
docker login
docker push YOUR_DOCKERHUB_USERNAME/cinemax:v1
```

## GitHub
Create an empty GitHub repository named `cinemax-movie-booking`, then:
```bash
git init
git add .
git commit -m "Initial CineMax movie booking application"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/cinemax-movie-booking.git
git push -u origin main
```

## Jenkins
A basic pipeline is included. It checks out the repo, builds the Nginx image, and pushes to Docker Hub. Configure Jenkins credential `dockerhub-creds` (username/password or token), and set `DOCKERHUB_USER` in the Jenkinsfile. Jenkins agent must have Docker CLI and daemon access.
