# 09 — Node.js Development

> **Level:** Intermediate | **Termux**

## Node.js Installation

```bash
# Node.js install
pkg install nodejs

# Version ကြည့်ရန်
node --version
npm --version
```

### Node.js LTS vs Current
```bash
# LTS (recommended)
pkg install nodejs-lts

# Current (latest features)
pkg install nodejs
```

## npm (Node Package Manager)

### Basic Commands
```bash
npm init                      # Initialize project
npm init -y                   # Quick init
npm install package_name      # Install
npm install -g package_name   # Global install
npm install --save-dev pkg    # Dev dependency
npm uninstall package_name    # Uninstall
npm list                      # List packages
npm list -g                   # Global packages
npm update                    # Update packages
npm outdated                  # Check outdated
```

### package.json
```json
{
  "name": "my-termux-app",
  "version": "1.0.0",
  "description": "Termux Node.js app",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

### npm Scripts
```bash
npm start                     # Run "start" script
npm run dev                   # Run "dev" script
npm test                      # Run "test" script
npm run build                 # Run "build" script
```

## yarn

Alternative package manager:
```bash
npm install -g yarn
yarn init
yarn add package_name
yarn add -D package_name      # Dev dependency
yarn remove package_name
yarn install                  # Install all
```

## pnpm

Fast, disk-efficient package manager:
```bash
npm install -g pnpm
pnpm init
pnpm add package_name
pnpm install
```

## Node.js Basics

### Running Node.js
```bash
node                          # REPL
node script.js                # Run script
node -e "console.log('hi')"  # One-liner
```

### ES Modules vs CommonJS
```javascript
// CommonJS (traditional)
const express = require('express');

// ES Modules (modern)
import express from 'express';
// package.json ထဲမှာ "type": "module" ထည့်ပါ
```

## Express.js

```bash
npm install express
```

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello from Termux!');
});

app.listen(port, '0.0.0.0', () => {
  console.log(`Server running at http://0.0.0.0:${port}`);
});
```

## Common Packages

### Web Frameworks
```bash
npm install express           # Minimal web framework
npm install fastify           # Fast web framework
npm install koa               # Express alternative
npm install next              # React framework
```

### Utilities
```bash
npm install lodash            # Utility library
npm install axios             # HTTP client
npm install dotenv            # Environment variables
npm install chalk             # Terminal colors
npm install commander         # CLI framework
```

### Database
```bash
npm install mongoose          # MongoDB
npm install sequelize         # SQL ORM
npm install prisma            # Modern ORM
npm install better-sqlite3    # SQLite
```

### Development
```bash
npm install -g nodemon        # Auto-restart
npm install -g ts-node        # TypeScript runner
npm install -g typescript     # TypeScript compiler
```

## TypeScript

```bash
npm install -g typescript
tsc --init                    # Create tsconfig.json
tsc script.ts                 # Compile
ts-node script.ts             # Run directly
```

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
```

## Building CLI Tools

### Example CLI
```javascript
#!/usr/bin/env node
const { program } = require('commander');

program
  .version('1.0.0')
  .description('My Termux CLI')
  .option('-n, --name <name>', 'Your name')
  .action((options) => {
    console.log(`Hello ${options.name || 'World'}!`);
  });

program.parse();
```

### Make Executable
```bash
chmod +x cli.js
npm link                      # Global symlink
```

## Process Management

### PM2
```bash
npm install -g pm2
pm2 start app.js              # Start app
pm2 list                      # List processes
pm2 stop app                  # Stop
pm2 restart app               # Restart
pm2 logs                      # View logs
pm2 startup                   # Auto-start on boot
```

### nohup
```bash
nohup node app.js &           # Background run
```

## Database Setup

### SQLite
```bash
npm install better-sqlite3
```

### MongoDB (Remote)
```bash
npm install mongoose
# Remote MongoDB Atlas connection
```

### PostgreSQL (Termux)
```bash
pkg install postgresql
# Start server
pg_ctl -D $PREFIX/var/lib/postgresql start
```

## Development Workflow

### Project Structure
```
myproject/
├── src/
│   ├── index.js
│   ├── routes/
│   └── models/
├── package.json
├── .env
├── .gitignore
└── README.md
```

### .gitignore
```
node_modules/
.env
dist/
*.log
```

### Nodemon
```bash
npm install -g nodemon
nodemon src/index.js          # Auto-restart on changes
```

## Termux-Specific

### Termux API from Node.js
```javascript
const { exec } = require('child_process');

// Get battery status
exec('termux-battery-status', (err, stdout) => {
  console.log(JSON.parse(stdout));
});

// Send notification
exec('termux-notification --title "Hello" --content "From Node.js"');
```

## Tips

1. **npx** — Global install မလိုပဲ run: `npx create-react-app`
2. **.env** — Sensitive data အတွက် dotenv သုံးပါ
3. **node_modules** — `.gitignore` ထဲ ထည့်ပါ
4. **Nodemon** — Development မှာ auto-restart
5. **PM2** — Production မှာ process management

## Next
→ [10 — C/C++ Development](10-development-c-cpp.md)
