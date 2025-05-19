The place to start.

# Getting Started

## Cloning the Repository

You'll need to have [git installed](https://git-scm.com). You can check this by running:

```bash
git --version
```

To clone this project:

**HTTP:**

```bash
git clone https://github.com/UoaWDCC/uabc-web.git
```

**SSH:**

```bash
git clone git@github.com:UoaWDCC/uabc-web.git
```

## Installing Node.js and PNPM

**We are using Node version `v22.14.0` LTS**

It is recommended to use Volta or NVM to manage your Node version. You can install it here:

- [Volta](https://docs.volta.sh/guide/getting-started#windows-installation)
- [NVM](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)

To install the pinned version of Node.js, we use a `.nvmrc` file and `package.json` to keep track of it. Run the following commands to install the version of Node:

**NVM:**

```bash
nvm install
nvm use
```

**Volta:**

```bash
volta install node
```

To install the pinned engine versions:

```bash
corepack enable
```

## Running the Development Server

Ensure you have the correct secrets set.

```bash
pnpm dev
```

Or to run specific applications:

```bash
# Run only the frontend
pnpm dev --filter=frontend

# Run only the backend
pnpm dev --filter=backend
```

The development servers will be running at:

- Frontend: `http://localhost:3001`

- Backend: `http://localhost:3000`
