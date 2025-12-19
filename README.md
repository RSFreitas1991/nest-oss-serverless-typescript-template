# NestJS OSS Serverless TypeScript Template

Built for the OSS Serverless Framework. This template provides a production-ready NestJS application that runs on AWS Lambda with API Gateway.

A comprehensive NestJS template for AWS Lambda functions with SWC compilation, ESLint, Prettier, and best practices configured out of the box.

## Features

- ✅ **NestJS Framework** - Progressive Node.js framework with dependency injection and modular architecture
- ✅ **TypeScript** - Type-safe development with modern ES2021 features
- ✅ **SWC Compiler** - Ultra-fast TypeScript compilation with minification
- ✅ **Serverless Express** - NestJS running on AWS Lambda via @vendia/serverless-express
- ✅ **ESLint** - Code linting with TypeScript-specific rules
- ✅ **Prettier** - Consistent code formatting
- ✅ **Jest Testing** - Unit and e2e testing configured
- ✅ **VS Code Integration** - Pre-configured workspace settings
- ✅ **OSS Serverless Ready** - Pre-wired deploy/remove scripts using OSS Serverless

## Quick Start

### Prerequisites

- Node.js (v18 or later)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd nest-oss-serverless-typescript-template

# Install dependencies
npm install

# Install OSS Serverless CLI (required)
npm install -g osls
```

### Development

```bash
# Build the project with NestJS CLI (default tsc)
npm run build

# Build with SWC (faster)
npm run build:swc

# Start in development mode with watch
npm start:dev

# Start in debug mode
npm start:debug

# Start in production mode
npm start:prod

# Linting
npm run lint

# Code formatting
npm run format

# Run tests
npm test
npm run test:watch
npm run test:cov
npm run test:e2e
```

## Project Structure

```
├── src/                    # Source code
│   ├── app.controller.ts  # Main application controller
│   ├── app.service.ts     # Main application service
│   ├── app.module.ts      # Root application module
│   └── main.ts            # Lambda handler with NestJS bootstrap
├── test/                  # E2E tests
│   └── app.e2e-spec.ts    # End-to-end tests
├── dist/                  # Compiled output
│   ├── app.controller.js
│   ├── app.service.js
│   ├── app.module.js
│   └── main.js            # Lambda entry point
├── serverless/            # Serverless configuration
│   ├── custom/
│   │   └── variables.yml  # Custom variables
│   └── provider/
│       ├── environment.yml
│       └── iam.yml
├── .vscode/               # VS Code workspace settings
│   └── settings.json      # Editor configuration
├── eslint.config.mjs      # ESLint configuration
├── tsconfig.json          # TypeScript configuration
├── tsconfig.build.json    # Build-specific TypeScript config
├── .swcrc                 # SWC configuration with minification
├── nest-cli.json          # NestJS CLI configuration
├── serverless.yml         # Serverless Framework configuration
└── package.json           # Project dependencies and scripts
```

> Note: The `dist/`, `coverage/`, `.serverless/`, and `.webpack/` folders are hidden in VS Code by default. This is configured in `.vscode/settings.json` under `files.exclude` and `search.exclude`.

## Configuration

### NestJS

The `nest-cli.json` is configured for SWC compilation:

- **Builder**: SWC for fast compilation
- **Type Check**: Enabled for development safety
- **Source Root**: `src/` directory

### TypeScript

The `tsconfig.json` is configured for NestJS with:

- **Target**: ES2023 for modern Node.js runtime
- **Module**: CommonJS for Lambda compatibility
- **Decorators**: Experimental decorators enabled
- **Decorator Metadata**: Emit decorator metadata enabled
- **Excludes**: Test files and spec files excluded from build

### SWC

The `.swcrc` is configured with:

- **Syntax**: TypeScript with decorators
- **Target**: ES2021 for modern runtime
- **Decorators**: Legacy decorator and metadata support
- **Minification**: Enabled for production builds
- **Source Maps**: Enabled for debugging

### ESLint

- TypeScript-specific rules
- Prettier integration
- Node.js environment settings

### Serverless

Package configuration excl

### VS Code

Workspace settings include:

- **Format on save** enabled
- **Auto-fix ESLint issues** on save
- **Organize imports** on save
- **Prettier** as default formatter for TS/JS/JSON
- **TypeScript** preferences: relative imports, auto-imports enabled
- **File exclusions** for build artifacts and dependencies (node_modules, dist, .serverless, coverage)udes:

- Test files (`*.spec.js`)
- Source files (TypeScript originals)
- Development dependencies

## Available Scripts

| Script               | Description                                   |
| -------------------- | --------------------------------------------- |
| `npm run build`      | Build with NestJS CLI (default tsc)           |
| `npm run build:swc`  | Build with SWC (fast compilation with minify) |
| `npm start`          | Start application                             |
| `npm start:dev`      | Start in watch mode for development           |
| `npm start:debug`    | Start in debug mode                           |
| `npm start:prod`     | Start production build                        |
| `npm run format`     | Format code with Prettier                     |
| `npm run lint`       | Run ESLint and auto-fix                       |
| `npm test`           | Run unit tests                                |
| `npm run test:watch` | Run tests in watch mode                       |
| `npm run test:cov`   | Run tests with coverage                       |
| `npm run test:e2e`   | Run end-to-end tests                          |
| `npm run deploy:dev` | Install, build with SWC, and deploy to dev    |
| `npm run remove:dev` | Remove the deployed stack from dev            |

## Deployment (OSS Serverless)

This template is built for OSS Serverless. Install the CLI and use the provided scripts:

- OSS Serverless repo: https://github.com/oss-serverless/serverless
- Install CLI: `npm install -g osls`

```bash
# Build and deploy to dev using the "personal" AWS profile
npm run deploy:dev

# Remove the deployed stack
npm run remove:dev
```

### Lambda Handler

The NestJS application is bootstrapped in `src/main.ts` using `@vendia/serverless-express`:

- **Handler**: `dist/main.handler`
- **Events**: HTTP API (API Gateway v2) with `/{proxy+}` routing
- **Caching**: Lambda container reuse with cached server instance
- **Runtime**: Node.js 22.x

## Best Practices

1. **Modular Architecture**: Organize code into modules, controllers, and services
2. **Dependency Injection**: Leverage NestJS DI for testable, maintainable code
3. **Type Safety**: Use proper TypeScript types and decorators
4. **Validation**: Use class-validator and class-transformer with ValidationPipe
5. **Error Handling**: Implement exception filters for consistent error responses
6. **Environment Variables**: Use NestJS ConfigModule for configuration
7. **Logging**: Use NestJS built-in logger for CloudWatch integration
8. **Testing**: Write unit tests for services and e2e tests for controllers
9. **Cold Starts**: Keep dependencies minimal and use SWC with minification
10. **Security**: Follow AWS Lambda and NestJS security best practices

## Contributing

1. Fork the repository
2. Create your feature branch
3. Run `npm run check` to ensure code quality
4. Commit your changes
5. Push to the branch
6. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
