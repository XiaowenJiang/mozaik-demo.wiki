## Jenkins personal access token
1. Log in to the Jenkins account and click `Configure` in the user's settings.
2. Click `Add new Token` in the `API Token` section, name the token and click `generate`.
3. Copy the generated token string and configure it in the .env file as:
```bash
JENKINS_PASS='your_token_string'
```

## Jira base64 Encoded token string
1. Generate the encoded string as the documentation [Basic authentication](https://developer.atlassian.com/server/jira/platform/basic-authentication/).
2. Copy the generated token string and configure it in the .env file as:
```bash
JIRA_KEY='your_token_string'
```

## Bitbucket personal access token
1. Go to `Manage account` setting.
2. From the left side bar, choose `Personal access tokens` and click `Create a token`.
3. Copy the generated token string and configure it in the .env file as:
```bash
BITBUCKET_KEY='your_token_string'
```