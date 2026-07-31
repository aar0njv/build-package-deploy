# Java Application Maven Build and Deploy Using GitLab CI/CD (Shell and Docker Executor)

## Pipeline Overview

This GitLab CI/CD pipeline first builds the Java application with Maven and stores the generated `.jar` file as a job artifact. The next job uses the Docker executor with Docker-in-Docker to build a Docker image from the `Dockerfile`, tags it with the GitLab Container Registry path and pushes it to the registry. The final deploy job runs on a shell executor, logs in to the GitLab Container Registry, pulls the newly pushed image, removes the old running container if it exists and starts a new container from that image.



## Phase - 1

To begin with, I created a simple Maven Java build with a simple print statement using Maven build automation.

```
mvn archetype:generate \
-DgroupId=com.app \
-DartifactId=my-app \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
```
Then I edited the `pom.xml` file to configure the `.jar` file creation.

## Phase - 2

Then I wrote the base `Dockerfile`, tested the Docker image build, and ran the container locally.

```bash
docker build -t <image-name> .
docker run --name <container-name> <image-name>
```

## Phase - 3

Then I wrote the base pipeline using GitLab CI/CD and used a Maven image to run the first job for build, test, and package.

```yaml
java-compile:
  stage: build
  image: maven:3.9.9-eclipse-temurin-17
  script:
    - mvn clean package
```

This job creates the `.jar` file inside the `target/` directory.

## Phase - 4

After the Java build was working, I configured GitLab CI artifacts so the generated `.jar` file can be passed from the Maven build job to the Docker image build job.

```yaml
artifacts:
  paths:
    - target/*.jar
  expire_in: 1 hour
```

This is important because the Dockerfile copies the packaged application into the container image:

```dockerfile
COPY target/my-app-1.0-SNAPSHOT.jar app.jar
```

## Phase - 5

Next, I added a Docker image build stage using the GitLab Docker executor. For this phase, I used the Docker image and Docker-in-Docker service so the pipeline can build and push the application image.

```yaml
docker-build-image:
  stage: package
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
```

I also added GitLab Container Registry login in the `before_script` using GitLab CI/CD predefined variables.

```bash
echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin $CI_REGISTRY
```

The image tag is generated dynamically using the branch name and commit SHA:

```yaml
IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG-$CI_COMMIT_SHORT_SHA
```

## Phase - 6

Finally, I added a deployment stage using a shell executor. In this stage, the runner logs in to the GitLab Container Registry, removes any existing container with the same name, pulls the newly built image, and runs it.

```yaml
docker-deploy:
  stage: deploy
  tags:
    - shell-executor
  script:
    - docker rm -f $CONTAINER_NAME || true
    - docker pull $IMAGE_TAG
    - docker run --name $CONTAINER_NAME $IMAGE_TAG
```

This completes the flow from Java source code to Maven package, Docker image creation, image push to GitLab Container Registry, and container deployment.
