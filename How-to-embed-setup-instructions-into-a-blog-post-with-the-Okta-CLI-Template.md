# Introduction

In order to save our team time when writing blog posts, [@mraible](https://twitter.com/mraible) created a dynamic template that can be used to embed instructions into any blog post. 

This page describes how to use this template.

# Getting Started

To get started, try putting this into your blog post:

```
{% include setup/cli.md type="web" %}
```

When that template is rendered, it will expand to look like this:

> Before you begin, you’ll need a free Okta developer account. Install the [Okta CLI](https://cli.okta.com/) and run `okta register` to sign up for a new account. If you already have an account, run `okta login`.
>
> Then, run `okta apps create`. Select the default app name, or change it as you see fit. Choose **Web** and press **Enter**.
>
> Select **Other**. Accept the default Redirect URI values provided for you.
>
> The Okta CLI will create an OIDC Web App in your Okta Org. It will add the redirect URIs you specified and grant access to the Everyone group. You will see output like the following when it’s finished:
>
> ```
> Okta application configuration has been written to: /path/to/app/.okta.env
> ```
>
> Run cat `.okta.env` (or `type .okta.env` on Windows) to see the issuer and credentials for your app.
>
> ```
> export OKTA_OAUTH2_ISSUER="https://dev-133337.okta.com/oauth2/default"
> export OKTA_OAUTH2_CLIENT_ID="0oab8eb55Kb9jdMIr5d6"
> export OKTA_OAUTH2_CLIENT_SECRET="NEVER-SHOW-SECRETS"
> ```
>
> Your Okta domain is the first part of your issuer, before `/oauth2/default`.
>
> **NOTE:** You can also use the Okta Admin Console to create your app. See [Create a Web App](https://developer.okta.com/docs/guides/sign-into-web-app/-/create-okta-application/) for more information.

# Examples

Here are some real world examples of how to use the CLI template:

```
{% include setup/cli.md type="spa" framework="Angular" loginRedirectUri="http://localhost:4200/callback" %}
```

```
{% include setup/cli.md type="web" framework="Okta Spring Boot Starter" %}
```

```
{% include setup/cli.md type="web" loginRedirectUri="http://localhost:8080/authorization-code/callback" %}
```

```
{% include setup/cli.md type="native" loginRedirectUri="com.okta.dev-133337:/callback" logoutRedirectUri="com.okta.dev-133337:/callback" %}
```


# Details

The CLI template is located in [_source/_includes/setup/cli.md](https://github.com/oktadeveloper/okta-blog/blob/main/_source/_includes/setup/cli.md)

The best way to learn how to use the CLI template is to read the source directly, since this document will likely go out of date. However, here are the basics to get you started.

The CLI template is implemented as a [Jekyll Include](https://jekyllrb.com/docs/includes/) and the output of the CLI template is controlled using the following include variables:

| Name | Purpose | Values |
|------|---------|--------|
| `adoc` | If set to any value, HTML links will be rendered in the AsciiDoc syntax. | _string_ |
| `framework` | Which framework should be selected in the CLI | _string_ |
| `loginRedirectUri` | The URI where Okta will send users after a successful login | _string_ |
| `logoutRedirectUri` | The URI where Okta will send users after they have logged out | _string_ |
| `note` | Additional instructions to include at the end. Use Markdown or AsciiDoc as approprate  | _string_ |
| `signup` | Will suppress the signup instructions if set to `false` | `false`, _string_  |
| `type` | What type of OIDC application to include instructions for | `jhipster`, `native`, `service`, `spa`, `web` | *None* |
