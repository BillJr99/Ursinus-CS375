<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-deploy.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Publishing and Deployment

Building software is half the job. The other half is putting it where people can use it. The right place depends on what you built: a library goes to a package registry, a service goes to a host, a container image goes to a container registry, and a static site goes to static hosting.

**By the end of today you can:**

- Choose a deployment target for a given artifact
- Publish a versioned package to npm
- Deploy a serverless function to Cloudflare Workers with Wrangler
- Name container registries and GitHub Pages as targets, and keep deployment credentials safe

<details><summary>Speaker notes</summary>

Two rules apply to every target: version everything, and never put secrets in your source code. We return to both at the end. Teams choose one target for their final demo.

</details>

## Choosing a Target

| Target | Best for | How a consumer uses it | Always running? |
|---|---|---|---|
| npm registry | A reusable library or command-line tool | `npm install your-package` | No, it is downloaded into their project |
| Cloudflare Workers | A serverless HTTP API or endpoint | An HTTPS URL | Yes, on the edge, scaling on its own |
| ghcr or Docker Hub | A whole containerized application | `docker pull`, then run | Wherever the image runs |
| GitHub Pages | A static site, documentation or frontend | An HTTPS URL | Yes, as static hosting |

**Discuss:**

- For your project, which target fits the piece you want to ship: a utility, an API endpoint, the whole app, or a documentation site?
- Which have you used already? (ghcr in the [CI/CD deck](liascript-cicd.md), GitHub Pages in the [git assignment](https://www.billmongan.com/Ursinus-CS375/Assignments/git) and the [User Manual deliverable](https://www.billmongan.com/Ursinus-CS375/Project/DocumentationFinalReport).)
- Why might one project use two targets at once, such as a package on npm and a docs site on Pages?

<details><summary>Speaker notes</summary>

Pages is the simplest and cheapest target: free static hosting from your repository. Use it for documentation, a project site or a front end with no server code. See the [GitHub Pages Quickstart](https://docs.github.com/en/pages/quickstart).

</details>

## Publish a Package to npm

npm is where `npm install` gets its code. Publishing lets a teammate install your code with one command.

1. Create an account at [npmjs.com](https://www.npmjs.com/) and turn on two-factor authentication. Everyone who installs your package runs what you publish, so protect the account.
2. In your project folder, run `npm init` (or `npm init -y`). It creates the `package.json` below.
3. Version it with [semver](https://semver.org/).
4. Log in and publish.
5. From a different folder, run `npm install @myteam/course-utils` and check that it works.

<pre><code>{
  "name": "@myteam/course-utils",
  "version": "1.0.0",
  "description": "Shared helpers for our CS375 project",
  "main": "index.js",
  "files": ["index.js", "README.md"],
  "license": "MIT"
}</code></pre>

**Discuss:**

- The name is scoped (`@myteam/...`). Why might a team publish under a scope and not a bare name?
- The `files` field lists what ships. Why would you not publish your tests, `.git` or `node_modules`?
- A published version is immutable. Why is that a feature for the people who depend on you?

<details><summary>Speaker notes</summary>

A scope avoids collisions with the millions of existing names. Shipping tests and node_modules adds weight and may leak things. Immutability means that 1.0.0 means the same thing to everyone, forever. See [Creating and Publishing Packages](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages).

</details>

## Versions and Updates

npm versions are `MAJOR.MINOR.PATCH`. A version is a contract with the people who depend on you.

| Change you made | Bump | Example | Command |
|---|---|---|---|
| Backward-compatible bug fix | PATCH | `1.4.2` to `1.4.3` | `npm version patch` |
| New feature, still compatible | MINOR | `1.4.3` to `1.5.0` | `npm version minor` |
| Breaking change | MAJOR | `1.5.0` to `2.0.0` | `npm version major` |

```
npm login                      # authenticate this machine
npm publish --access public    # scoped packages are private by default; this makes it public
```

To publish an update, change the code, bump the version and publish again. You can never overwrite a version.

```
npm version patch    # updates package.json and creates a git tag
npm publish
```

**Do:** Take one small reusable module from your project and publish it with a proper `version`. Have a teammate install it into a scratch folder and use it.

<details><summary>Speaker notes</summary>

Users can accept patches and minors safely. A major version warns them that something changed under them.

</details>

## Deploy to the Edge with Cloudflare Workers

A Cloudflare Worker is a serverless function. You write a small piece of code, and Cloudflare runs it on its global network, near your users, with no server for you to rent, patch or scale. Wrangler is its command-line tool.

<pre><code># wrangler.toml
name = "myteam-api"
main = "src/worker.js"
compatibility_date = "2024-01-01"

// src/worker.js
export default {
  async fetch(request, env) {
    return new Response("Hello from the edge!");
  }
};</code></pre>

`wrangler.toml` names the Worker, points to the entry file and pins a `compatibility_date`. The Worker exports a `fetch` handler that takes each request and returns a response.

```
npm install -g wrangler    # or use: npx wrangler <command>
npm create cloudflare@latest myteam-api
wrangler dev       # develop and test at http://localhost:8787
wrangler login     # authenticate with your Cloudflare account
wrangler deploy    # publish -- your Worker is now live at https://myteam-api.<your-subdomain>.workers.dev
```

**Discuss:**

- Where does this code run: on a server you rent, or on Cloudflare's network?
- What is the difference between `wrangler dev` and `wrangler deploy`?

**Do:** Deploy one endpoint of your project, or a health check, as a Worker.

<details><summary>Speaker notes</summary>

Create a free [Cloudflare](https://dash.cloudflare.com/sign-up) account first. See [Cloudflare Workers: Get Started](https://developers.cloudflare.com/workers/get-started/guide/) and the [Wrangler commands](https://developers.cloudflare.com/workers/wrangler/commands/).

</details>

## Keep Credentials Safe

Never commit a key. Store it with Wrangler and read it from `env` inside the Worker:

```
wrangler secret put API_KEY    # prompts for the value; stored encrypted, not in your repo
wrangler tail                  # stream live logs from the deployed Worker
```

Every target authenticates with a token, and the same rules apply to all of them:

- Use a least-privilege credential: an npm automation token, a scoped Cloudflare API token, a fine-grained GitHub token, or a registry token that can push only what it needs.
- Store it as a repository or environment secret and read it from the environment at deploy time.
- If a secret leaks, revoke and reissue it right away. A scoped token keeps the damage small.

In CI, store the npm automation token as a secret such as `NPM_TOKEN`. The workflow gives it to npm through the `NODE_AUTH_TOKEN` environment variable, with the `.npmrc` line `//registry.npmjs.org/:_authToken=${NODE_AUTH_TOKEN}`. For Cloudflare, store a scoped `CLOUDFLARE_API_TOKEN` the same way.

**Discuss:** Why should a secret never appear in `src/worker.js` or `wrangler.toml`?

<details><summary>Speaker notes</summary>

Attackers scan public repositories for committed tokens, and finding one is trivial. This repeats the point of the [Secure Software Engineering deck](liascript-softwaresecurity.md) and the [security assignment](https://www.billmongan.com/Ursinus-CS375/Assignments/Security).

</details>

## Container Registries

You already used ghcr in the [CI/CD deck](liascript-cicd.md) and pulled an image in the [Containers deck](liascript-containers.md). Docker Hub (`docker.io`) is the other common registry, with the same three moves and a different host:

```
docker login                                  # log in to Docker Hub
docker tag myapp <dockerhub-user>/myapp:1.0.0 # name it for the registry, with a version tag
docker push <dockerhub-user>/myapp:1.0.0      # upload it
```

In GitHub Actions, use `docker/login-action` with `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets, a revocable token and never a password. Choose a registry when you ship the whole running application. See the [Docker Hub documentation](https://docs.docker.com/docker-hub/).

## Your Turn

**Do:**

1. In your [technical documentation](https://www.billmongan.com/Ursinus-CS375/Project/DocumentationFinalReport), state which deployment targets your team will use for the final demo, and justify them with the table in "Choosing a Target".
2. Put one deploy credential in your repository's Actions secrets and use it in a workflow step. Check that it works and that the token appears nowhere in your source.
