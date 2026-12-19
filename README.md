
# AAHA CAFE - Dockerized Web Application

A responsive cafe website built using HTML and CSS, containerized
using Docker and served through the Nginx web server.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Git and GitHub

## Features

- Responsive website design
- Home and About sections
- Food and beverage menu
- Cafe highlights
- Contact information
- Docker containerization
- Nginx web server

## Project Structure

dockerized-web-application/
- index.html
- style.css
- Dockerfile
- README.md

## Run Locally

Open index.html in your browser.

## Run Using Docker

Build the Docker image:

docker build -t aaha-cafe .

Run the Docker container:

docker run -d -p 8080:80 --name aaha-cafe aaha-cafe

Open in your browser:

http://localhost:8081

## Stop the Container

docker stop aaha-cafe

## Remove the Container

docker rm aaha-cafe
