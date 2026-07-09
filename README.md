# Wang's Piano Website

Built with Nuxt 3

## Setup

Make sure to install the dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm run dev

# yarn
yarn dev

# bun
bun run dev
```

To let another device on the same local network review the site, bind the
development server to all network interfaces:

```bash
npm run dev -- --host 0.0.0.0
```

Open the **Network** URL printed by Nuxt (for example,
`http://192.168.1.42:3000`) on the other device. Both devices must be on the
same network, and macOS may ask you to allow incoming connections for Node.

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm run build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm run preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.
