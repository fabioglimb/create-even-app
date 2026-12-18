# {{DISPLAY_NAME}}

A G2 smart glasses app built with [even-toolkit](https://www.npmjs.com/package/even-toolkit).

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Test with Simulator

```bash
npx @evenrealities/evenhub-simulator@latest http://localhost:5173
```

## Test on the glasses

```bash
npm run dev:lan
```

`npm run dev` is only reachable from your computer. `npm run dev:lan` opens the dev server to every device on your network, so use it only on a network you trust and stop it when you finish.

## Build for Even Hub

```bash
npm run build
npx @evenrealities/evenhub-cli pack app.json dist
```

Upload the generated `.ehpk` file to the Even Hub.
