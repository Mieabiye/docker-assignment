# Docker Assignment Report

---

## Question 1: Show Docker version

### Command(s) Used
docker -v
### Explanation
This command displays the installed Docker version.

### Screenshot
![Q1](images/q1.png)

---

## Question 2: Log in to Docker Hub

### Command(s) Used
docker login
### Explanation
This command authenticates the user to Docker Hub.

### Screenshot
![Q2](images/q2.png)

---

## Question 3: Search for Debian images

### Command(s) Used
docker search debian
### Explanation
Searches Docker Hub for Debian-related images.

### Screenshot
![Q3](images/q3.png)

---

## Question 4: List Docker images

### Command(s) Used
docker images
### Explanation
Displays all locally available Docker images.

### Screenshot
![Q4](images/q4.png)

---

## Question 5: List all containers

### Command(s) Used
docker ps -a
### Explanation
Shows all containers (running and stopped).

### Screenshot
![Q5](images/q5.png)

---

## Question 6: List running containers

### Command(s) Used
docker ps
### Explanation
Displays only active containers.

### Screenshot
![Q6](images/q6.png)

---

## Question 7: Pull Debian (trixie)

### Command(s) Used
docker pull debian:trixie
### Explanation
Downloads the Debian trixie image.

### Screenshot
![Q7](images/q7.png)

---

## Question 8: Pull Debian (latest)

### Command(s) Used
docker pull debian:latest
### Explanation
Downloads the latest Debian image.

### Screenshot
![Q8](images/q8.png)

---

## Question 9: Show all containers

### Command(s) Used
docker ps -a
### Explanation
Displays all containers again.

### Screenshot
![Q9](images/q9.png)

---

## Question 10: Show running containers

### Command(s) Used
docker ps
### Explanation
Displays running containers.

### Screenshot
![Q10](images/q10.png)

---

## Question 11: Show images

### Command(s) Used
docker images
### Explanation
Lists all images.

### Screenshot
![Q11](images/q11.png)

---

## Question 12: Run container using image name

### Command(s) Used
docker run debian:latest
### Explanation
Creates and runs a container from the image.

### Screenshot
![Q12](images/q12.png)

---

## Question 13: Run container using image ID

### Command(s) Used
docker run --name cont-no1 <IMAGE_ID>
### Explanation
Runs a container using its image ID.

### Screenshot
![Q13](images/q13.png)

---

## Question 14: Run container in interactive mode

### Command(s) Used
winpty docker run -it --name cont-no2 <IMAGE_ID>
### Explanation
Runs container with terminal access.

### Screenshot
![Q14](images/q14.png)

---

## Question 15: List all containers

### Command(s) Used
docker ps -a
### Explanation
Displays all containers.

### Screenshot
![Q15](images/q15.png)

---

## Question 16: List running containers

### Command(s) Used
docker ps
### Explanation
Displays active containers.

### Screenshot
![Q16](images/q16.png)

---

## Question 17: Install cowsay and fortune

### Command(s) Used
apt-get update
apt-get install -y cowsay fortune-mod
/usr/games/cowsay "$(/usr/games/fortune)"
### Explanation
Installs cowsay and fortune and displays a random message.

### Screenshot
![Q17](images/q17.png)

---

## Question 18: Save container as image

### Command(s) Used
docker commit cont-no3 sfedu/lab
### Explanation
Saves the modified container as a new image.

### Screenshot
![Q18](images/q18.png)

---

## Question 19: Run cowsay from new image

### Command(s) Used
MSYS_NO_PATHCONV=1 docker run sfedu/lab /usr/games/cowsay "The task no. 19 is done."
### Explanation
Runs cowsay from the saved image.

### Screenshot
![Q19](images/q19.png)

---

## Question 20: Create Dockerfile

### Dockerfile Content
FROM debian:trixie

RUN apt-get update && \
    apt-get install -y cowsay fortune-mod && \
    apt-get clean

ENTRYPOINT ["/usr/games/cowsay"]
### Explanation
Creates a custom image with cowsay installed.

### Screenshot
![Q20](images/q20.png)

---

## Question 21: Build Docker image

### Command(s) Used
docker build -t std/sfedu .
docker images
### Explanation
Builds the Docker image and verifies it.

### Screenshot
![Q21](images/q21.png)
