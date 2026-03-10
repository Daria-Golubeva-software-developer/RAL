# RAL(Read And Learn)

The project uses Vite as a bundler.

All CSS files are authored in the `src/styles` directory:

- main.css
- layout.css
- button.css

These files are imported inside `main.js`:
```
import './styles/main.css'
import './styles/layout.css'
import './styles/button.css'
```

During the build process Vite:

1. Resolves all CSS imports
2. Bundles them into a single CSS file
3. Generates a minified production CSS file
4. Generates CSS source maps

This means the final CSS used by the browser does not directly correspond to the original source files.

The generated files are located in dist/assets/

## Setup instructions
npm install

### Run development server

npm run dev

### Build project

npm run build

