<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-cloud4-restclient.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# RESTful Service Clients and OAuth

Many services let you sign in with an account you already have. Today we use OAuth to sign in with GitHub, then ask how our own service can trust the result.

**By the end of today you can:**

- Explain what OAuth login gives a service
- Write a small web service that receives the OAuth callback and its token
- Say how to tie a token to one user of your service

<details><summary>Speaker notes</summary>

This is a short hands-on activity. Students follow one tutorial and then think about the security question at the end.

</details>

## Sign In with GitHub

Read [GitHub OAuth Login with Node.js](http://thecodebarbarian.com/github-oauth-login-with-node-js.html).

**Do:** Following the tutorial, write a program that supports OAuth login to GitHub. Use `express` to capture the callback with the user's token. Enter your Repl.it URL in a new browser tab to load the page. Set the same URL as the callback URL on the GitHub application page, with `/oauth-callback` added to the end.

<details><summary>Speaker notes</summary>

The common mistake is a callback URL that does not match exactly. Check that first when a team is stuck. Remind students never to commit the client secret.

</details>

## Trusting the Token

**Discuss:**

- How could we use this token in place of a user account when we build our own web services?
- How could we tie a user to a token, and make sure later tokens for the same person map to the same user?
- How do we make sure that not just any valid GitHub user can pass as a user on our service?

<details><summary>Speaker notes</summary>

Look for the idea that our service stores its own user record, keyed by the stable GitHub user ID, and issues its own session. The GitHub token proves who signed in. It does not say what that person may do on our service.

</details>

## Wrap-Up

**After class:** Continue with [Databases](liascript-cloud5-databases.md).
