<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-cicd.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Continuous Integration and Continuous Deployment (CI/CD)

On a team, four people push to the same repository every day, and any one change can break something another person needs. CI/CD lets a robot build, test and ship the code on every change. We build the pipeline in three steps: tests, packaging, delivery.

**By the end of today you can:**

- Explain continuous integration, delivery and deployment
- Write a GitHub Actions workflow that runs your tests on every push
- Write and explain a Dockerfile
- Describe a pipeline that builds and publishes an image when changes merge

<details><summary>Speaker notes</summary>

Continuous integration means merging everyone's work often, at least daily, and running the full test suite on every push, so a breaking change shows up in minutes while its author still remembers it. Read [Continuous Integration by Martin Fowler](https://martinfowler.com/articles/continuousIntegration.html) if you want more.

</details>

## Step 1: A Workflow That Runs Your Tests

A workflow is a YAML file under `.github/workflows/`. GitHub runs it on a fresh virtual machine when its trigger fires. Nothing to install.

<pre><code>name: Python package

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.9"]
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: $&#123;&#123; matrix.python-version &#125;&#125;
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-cov
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
      - name: Test with pytest
        run: |
          pytest --cov</code></pre>

**Discuss:**

- This file lives at `.github/workflows/automatedtesting.yaml`. What event runs it? How often would that be on a four-person team?
- Read the steps from top to bottom and say what each one does. Why must `actions/checkout` come first?
- What happens to a pull request if `pytest` fails? Why is it good to know before merging?
- The workflow runs on a fresh `ubuntu-latest` machine each time. Why is it a feature that nothing is left over? Which "works on my machine" bugs does this catch?

<details><summary>Speaker notes</summary>

The trigger is every push, so a four-person team triggers it many times a day. Checkout comes first because every later step needs the code. A fresh machine catches missing dependencies and hidden files.

</details>

## Try It

**Do:**

1. Create `.github/workflows/` in your repository (note the leading dot).
2. Add `automatedtesting.yaml` with the workflow above.
3. Commit and push. Open the **Actions** tab. A green check means every step passed. A red X means a step failed, and clicking it shows the console output.
4. Push a commit that breaks a test on purpose and watch the red X appear. This is your safety net. Then fix it.

Open the [working example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FGithubWorkflowPythonTestExample.zip&title=GitHub%20Automated%20Testing%20Workflow%20Example). It holds a small Python program, a `pytest` suite and the workflow. For other languages, click **Actions**, then **New workflow**, and GitHub suggests a starter. See [About GitHub Actions Workflows](https://docs.github.com/en/actions/writing-workflows/about-workflows) and [Building and Testing](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing).

<details><summary>Speaker notes</summary>

Give teams ten minutes to get a green check. The common failure is a workflow file in the wrong folder.

</details>

## Step 2: Package with Docker

CI shows that your code works on a clean machine. Docker packages the code with the exact libraries and runtime it needs into an image, so the thing you tested is the thing you ship. A running instance of an image is a container. Think of the image as a class and the container as an object.

```
FROM node:22-slim
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

| Line | What it does |
|---|---|
| `FROM node:22-slim` | Start from a published image with Node.js 22 on a small Linux |
| `WORKDIR /app` | Run later commands inside `/app` |
| `COPY package*.json ./` | Copy only the dependency list first |
| `RUN npm install` | Install dependencies. This slow step is cached and reruns only when the list changes |
| `COPY . .` | Copy the application source |
| `EXPOSE 3000` | Document that the app listens on port 3000 |
| `CMD ["node", "server.js"]` | The command a container runs at start |

**Discuss:**

- Why copy `package*.json` and install before the rest of the code? (Hint: Docker reuses a cached layer when its inputs have not changed.)
- What is the difference between `EXPOSE 3000` and `docker run -p 3000:3000`?
- How is shipping this image different from shipping a README that says "install Node 22, then run npm install"? Which is more reproducible?

<details><summary>Speaker notes</summary>

Each line makes a layer. Copying the source last means a code change does not repeat the install. EXPOSE only documents the port, and -p actually opens it. An image is the same everywhere, but a README depends on whoever follows it. The [Containers activity](liascript-containers.md) goes deeper.

</details>

## Try It: Build and Run

```
docker build -t myapp .        # build the image from the Dockerfile
docker run -p 3000:3000 myapp  # run it, publishing container port 3000 to your machine
```

Then open `http://localhost:3000`. The app runs in an isolated container, whatever Node version your laptop has. The `DatabaseMVCExample` from the [MVC deck](liascript-mvc.md) ships with a `Dockerfile` and a `docker-compose.yml` to try. See the [Docker Getting Started Guide](https://docs.docker.com/get-started/).

**Do:** Write a `Dockerfile` for your project, build the image, and run it locally.

<details><summary>Speaker notes</summary>

Docker Desktop is a free install on Windows, macOS and Linux. Have students install it before class if they can.

</details>

## Step 3: Continuous Deployment

When a pull request merges to `main`, and only after CI passes, a second workflow builds the image and pushes it to a container registry. The GitHub Container Registry (`ghcr.io`) is free with your repository.

<pre><code>name: Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v3
      - name: Log in to the GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: $&#123;&#123; github.actor &#125;&#125;
          password: $&#123;&#123; secrets.GITHUB_TOKEN &#125;&#125;
      - name: Build and push the image
        run: |
          docker build -t ghcr.io/$&#123;&#123; github.repository &#125;&#125;:latest .
          docker push ghcr.io/$&#123;&#123; github.repository &#125;&#125;:latest
</code></pre>

Where the container then runs (a cloud provider, a department server, Kubernetes) varies by team. It pulls the newest image and restarts. Deployment is a pull of a tested artifact, never a rebuild on the production machine. See [Publishing Images to the GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) and the [Publishing and Deployment deck](liascript-deploy.md).

<details><summary>Speaker notes</summary>

The three stages form a chain of gates: a change cannot deploy unless it merged, it should not merge unless CI is green, and CI is green only if the tests pass. Your test plan gives those gates their meaning, which is why the project test plan requires a passing CI workflow.

</details>

## The Pipeline

| Stage | Trigger | What happens | Who notices a failure |
|---|---|---|---|
| 1. Continuous integration | Every push and pull request | Check out, build, run unit tests and coverage | The author, in minutes, from a red X |
| 2. Continuous delivery | Merge to the main branch | Build the image and push it to a registry | The team, since the latest image is the release candidate |
| 3. Continuous deployment | A successful image publish | The host pulls and runs the new image | The users, which is why stages 1 and 2 gate this one |

**Discuss:**

- In your own words, how do continuous integration, delivery and deployment differ?
- Why does each stage gate the next? What could go wrong if a team deployed on every push without testing?
- A bug reaches production anyway. How does this pipeline help you roll back? (Hint: every merge produced a tagged image.)

**Do (challenge):** Add the deployment workflow and confirm your image appears under **Packages** on your repository page.

<details><summary>Speaker notes</summary>

Rollback means redeploying the previous tagged image, which is fast because it was already built and tested.

</details>
