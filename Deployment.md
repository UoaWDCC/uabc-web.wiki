## Issues with deployment

Fly is pretty bad and often has issues. One of the common issues are:

```
fly instance stuck on [1/2] Waiting for xxxxxxxxxxxxxx [app] to have state: started
```

To fix this:

```bash
fly machine start xxxxxxxxxxxxxx
```

## Staging:

The staging URL is: https://wdcc-uabc-staging.fly.dev/

Our staging is automatically deployed with Actions whenever a pull request is merged to `master`, via our [CD pipeline](https://github.com/UoaWDCC/uabc-web/blob/master/.github/workflows/cd-pipeline.yml). 

Alternatively, you may manually deploy it in the [Actions tab](https://github.com/UoaWDCC/uabc-web/actions) and run the workflow:

> [!NOTE] 
> Make sure you're running it on the `staging` environment

<img width="300" alt="Screenshot 2025-04-12 at 8 33 48 PM" src="https://github.com/user-attachments/assets/c6d4ed84-aa65-4ef1-8679-143ea8f78d12" />

## Production

The production URL is: https://uabc.wdcc.co.nz/

Our production is manually deployed within Actions, you can run a manual workflow (remember to change the environment to `production`):

<img width="300" alt="Screenshot 2025-04-12 at 8 35 30 PM" src="https://github.com/user-attachments/assets/122b01e6-b09e-4083-8cff-78d322e7d42f" />

## Storybook

The storybook URL is: https://uoawdcc.github.io/uabc-web/

Our storybook is automatically deployed with Actions whenever a pull request that changes `package.json` or `packages/**`.

### Configuration

* Contact WDCC for information about DNS config for the domain

## Older reference deployments

Old UABC-Portal staging (use as reference): https://wdcc-uabc.fly.dev/

Old documentation from UABC-Portal (use as reference): https://uoawdcc.github.io/uabc-portal/#introduction