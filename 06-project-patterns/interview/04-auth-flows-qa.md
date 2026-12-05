# Auth Flows Q&A

<details><summary>1. Why hash passwords with Argon2id before checking if the email exists on signup/login?</summary>
Running Argon2id unconditionally keeps latency uniform (~200 ms) whether the account exists or not, preventing timing-based user enumeration.
</details>

<details><summary>2. How do you prevent pre-hijacking during OAuth auto-linking?</summary>
Require `email_verified == true` from a trusted OIDC provider, link permanently on `(provider, sub)`, and clear any unverified local password before linking.
</details>
