# Next.js Starter with Bun Runtime

A modern Next.js starter template optimized for the [Bun](https://bun.sh) runtime. This project includes the latest Next.js features, React 19, Tailwind CSS v4, TypeScript, and is configured for optimal performance with Bun's fast JavaScript runtime.

## Tech Stack

- **Framework**: [Next.js 15.2.4](https://nextjs.org) with App Router
- **Runtime**: [Bun](https://bun.sh) - Fast all-in-one JavaScript runtime
- **UI Library**: React 19
- **Styling**: Tailwind CSS v4 with PostCSS
- **Language**: TypeScript 5
- **Code Quality**: ESLint 9 + Prettier with auto-formatting
- **Build Tool**: Turbopack (enabled in dev mode)

## Features

- ⚡ **Bun Runtime** - Optimized for Bun's fast JavaScript runtime
- 🚀 **Turbopack** - Next-generation bundler for faster development
- 🎨 **Tailwind CSS v4** - Latest version with modern CSS features
- 📝 **TypeScript** - Full type safety out of the box
- ✨ **Code Formatting** - Prettier configured with ESLint integration
- 🔤 **Geist Font** - Optimized font loading with `next/font`

## Getting Started

### Prerequisites

Make sure you have [Bun](https://bun.sh) installed:

```bash
curl -fsSL https://bun.sh/install | bash
```

### Installation

Install dependencies:

```bash
bun install
```

### Development

Start the development server:

```bash
bun dev
```

The app will be available at [http://localhost:3000](http://localhost:3000). The page auto-updates as you edit files.

### Available Scripts

- `bun dev` - Start development server with Turbopack
- `bun build` - Build for production
- `bun start` - Start production server
- `bun lint` - Run ESLint
- `bun format` - Format code with Prettier
- `bun type-check` - Run TypeScript type checking

### Project Structure

```
├── src/
│   └── app/          # Next.js App Router pages
├── public/           # Static assets
├── next.config.ts    # Next.js configuration
├── tsconfig.json     # TypeScript configuration
├── tailwind.config   # Tailwind CSS configuration (v4)
└── package.json      # Dependencies and scripts
```

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
