# Overview

This is a full-stack digital solutions sales website built with React, Express, and TypeScript. The application serves as a lead generation platform for a digital development agency, featuring a modern marketing website with service showcases, portfolio sections, and a contact form for collecting qualified leads. The system is designed to convert visitors into potential clients by highlighting development services like landing pages, custom software, SaaS platforms, and AI solutions.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The client-side is built as a single-page React application using modern development practices:

- **React 18** with TypeScript for type-safe component development
- **Vite** as the build tool and development server for fast hot module replacement
- **Tailwind CSS** for utility-first styling with a custom dark theme configuration
- **Shadcn/ui** component library providing pre-built, accessible UI components
- **Framer Motion** for smooth animations and interactive elements
- **React Hook Form** with Zod validation for form handling and data validation
- **TanStack Query** for server state management and API communication
- **Wouter** as a lightweight routing solution

The frontend follows a component-based architecture with clear separation between:
- Page components (`client/src/pages/`)
- Reusable UI components (`client/src/components/`)
- Business logic hooks and utilities (`client/src/hooks/`, `client/src/lib/`)

## Backend Architecture

The server-side uses a minimalist Express.js setup:

- **Express.js** HTTP server with TypeScript
- **RESTful API** design with `/api` prefix for all endpoints
- **In-memory storage** using a simple Map-based implementation for development
- **Zod validation** for request/response data validation
- **Shared schema** between frontend and backend for type consistency

The backend currently implements:
- Lead creation endpoint (`POST /api/leads`)
- Lead retrieval endpoint (`GET /api/leads`)
- Request logging middleware
- Error handling middleware

## Data Storage Solutions

Currently uses an in-memory storage system (`MemStorage`) for development purposes. The system is designed to be easily migrated to a PostgreSQL database using:

- **Drizzle ORM** configured for PostgreSQL dialect
- **Database schema** defined in shared directory for consistency
- **Neon Database** serverless PostgreSQL as the production database
- **Migration support** through Drizzle Kit

Database tables include:
- `users` - User authentication (prepared for future auth implementation)
- `leads` - Contact form submissions with service selection

## Authentication and Authorization

Authentication system is prepared but not currently implemented:
- User schema exists in the database design
- No active authentication middleware
- Public access to all current endpoints
- Prepared for future implementation of user sessions

## Design System

The application uses a comprehensive design system built on:
- **Dark theme** as the primary aesthetic with blue accent colors
- **Responsive design** with mobile-first approach
- **Consistent spacing** and typography using CSS custom properties
- **Accessibility features** through Radix UI primitives
- **Modern visual effects** including gradients, blur effects, and smooth animations

## Build and Deployment

The application uses a monorepo structure with shared code:
- **Client build** outputs to `dist/public` for static serving
- **Server build** bundles to `dist/index.js` using esbuild
- **Development mode** uses Vite dev server with Express API proxy
- **Production mode** serves static files from Express server
- **Type checking** across all packages with shared TypeScript configuration