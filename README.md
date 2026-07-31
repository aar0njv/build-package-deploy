# Java Application Maven Build and Deploy Using GitLab CI/CD (Shell and Docker Executor)



## Phase - 1

To begin with, I created a simple maven-java build with a simple print statement using maven build automation script

```
mvn archetype:generate \
-DgroupId=com.app \
-DartifactId=my-app \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
```
and then edited the `pom.xml` file to configure the `.jar` file creation

## Phase - 2

The I wrote the base `DockerFile` and tested the docker image build and ran the container locally.

```bash
docker build -t <image-name> .
docker run --name <container-name> <image-name>
```

## Phase - 3

Wrote the base pipeline using GitLab inbuilt runner and used a `maven-image` by default to run the jobs `build-test-package`