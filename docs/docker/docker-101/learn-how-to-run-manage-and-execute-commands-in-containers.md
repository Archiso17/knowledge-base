# 1.0 Run a Container in Background, Read Logs, and Attach
## **docker run command**
![Pasted image 20260516102309](../../assets/pasted-image-20260516102309.png)

## **docker attach command**

![Pasted image 20260516102325](../../assets/pasted-image-20260516102325.png)

# 1.1 Run a Container Overriding its Default Command

Some container images include more than one executable file, and you may want to run a container using other than the default command and/or pass some arguments to it. In this challenge, you'll practice running an _alternative_ executable in an off-the-shelf container image.

When invoked without extra arguments, the `docker run redis` command will start a `redis-server` binary in a container. However, the `redis` image also includes the `redis-cli` executable, which can be used to interact with _any_ Redis server instance (not necessarily the one running in the same container). This makes a `redis` container a handy way to run `redis-cli` without installing it on your machine. But only if you know how to override its default command 😉

In this challenge, you'll practice using the **docker run** command with arguments overrides.

Using the `--rm` flag of the `docker run` command in this challenge **should be avoided**. It's a completely valid approach, but it makes the container removed almost immediately after it exits, which may cause the solution checks to not notice the correct container (hence, never pass).
