We are using [Payload CMS](https://payloadcms.com) for the backend. 

## Google OAuth Authentication

1. To create a Google OAuth App, you'll need to head over to [Google Cloud Console](https://console.cloud.google.com/).

2. Create a new project or use an existing project.

3. Navigate to `APIs & Services` -> `Credentials` -> `+ Create Credentials` -> `OAuth Client ID`.

4. You'll want to add the following Authorised JavaScript origins:

```
http://localhost:3000
https://your-website.fly.dev
```

5. You'll want to add the following Authorised redirect URIs:
```
http://localhost:3000/api/auth/callback/google
https://your-website.fly.dev/api/auth/callback/google
```

5. Copy the `Client ID` and `Client Secret`.