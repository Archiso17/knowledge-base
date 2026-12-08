# Docker

## *Objective:*

Gitlab Repository - [https://gitlab.com/ojush.pathak/devops.git]

 Your task is to:

1. Configure Docker to run the Laravel application with all necessary services (e.g., Nginx, PHP-FPM, Redis, MySQL).
2. Set up a CI/CD pipeline in GitLab CI to automate testing, building, and pushing the Docker image.
3. Manage environment variables securely using GitLab CI/CD variables.

---

## System Requirements Specification

1. *Docker Configuration:*
    - Write a `Dockerfile` for the Laravel application (PHP-FPM).
    - Create a `docker-compose.yml` file to include the following services:
        - *Nginx:* As the web server.
        - *PHP-FPM:* For running the Laravel application.
        - *MySQL:* As the database.
        - *Redis:* For caching.
    - Ensure the application can be built and run locally using `docker-compose up`.
2. *CI/CD Pipeline:*
    - Set up a GitLab CI/CD pipeline to:
        - Run tests (php artisan test)
        - Build the Docker image for the Laravel application.
        - Push the Docker image to a container registry (GitLab Container Registry).
    - Use GitLab CI/CD variables to securely manage environment variables (e.g., database credentials, app keys).
    - 
    
    !image.png
    
3. *Environment Variables:*
    - Use the `.env.example` file from the Laravel repository as a template.
    - Replace the placeholders in `.env.example` with GitLab CI/CD variables.
    - Ensure the `.env` file is dynamically generated during the CI/CD process.
4. *Dependency Installation:*
    - Ensure Composer dependencies are installed during the Docker build process or CI/CD pipeline.
    - Example: Include `RUN composer install --no-dev --optimize-autoloader` in the `Dockerfile` or as part of the CI/CD pipeline.
5. *Documentation:*
    - Write a `README.md` file that includes:
        - Steps to build and run the application locally using Docker.
        - How the CI/CD pipeline works.
        - Instructions for manually deploying the application (e.g., pulling the Docker image and running it).

---

## Deliverables

1. *Forked GitLab Repository:*
    - Fork the original repository to your GitLab account.
    - Make all necessary changes in your forked repository.
2. *Updated Files in Forked Repository:*
    - A `Dockerfile` for the Laravel application.
    - A `docker-compose.yml` file with all necessary services.
    - A `.gitlab-ci.yml` file for the CI/CD pipeline.
    - A `README.md` file with clear instructions.
3. *Functional CI/CD Pipeline:*
    - A pipeline that builds and pushes the Docker image to the GitLab Container Registry.
    - Proper handling of environment variables using GitLab CI/CD variables.

---

## *Evaluation Criteria*

- *Docker Configuration:* Correctly configured `Dockerfile` and `docker-compose.yml` with all required services.
- *CI/CD Pipeline:* Functional pipeline that builds and pushes the Docker image.
- *Environment Variables:* Proper use of GitLab CI/CD variables to manage `.env` values.
- *Documentation:* Clear and concise instructions in the `README.md`.
- *Attention to Detail:* Clean and well-organized code and configuration.

---

### *Note on Debugging:*

- If you encounter any issues during the task, document them in the `README.md` along with the steps you took to resolve them.
- Example:
    
    *Issue:* The Laravel application fails to connect to MySQL.
    
    *Resolution:* Verified MySQL credentials in `.env` and ensured the MySQL service was running in Docker.\
