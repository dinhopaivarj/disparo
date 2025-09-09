# WhatsApp Web Automation System

## Overview

This is a full-stack WhatsApp Web automation system built with React and Express. The application allows users to send WhatsApp messages programmatically through a web interface, monitor connection status, view system logs, and configure settings. It uses WhatsApp Web's browser automation capabilities to establish connections and send messages.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript and Vite for development
- **UI Library**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom dark theme configuration
- **State Management**: TanStack Query for server state management
- **Real-time Communication**: WebSocket connection for live updates
- **Routing**: Wouter for lightweight client-side routing

### Backend Architecture
- **Runtime**: Node.js with Express.js server
- **Language**: TypeScript with ESM modules
- **WebSocket**: Native WebSocket server for real-time communication
- **WhatsApp Integration**: whatsapp-web.js library for browser automation
- **Session Management**: Local authentication with session persistence
- **Middleware**: Custom logging and error handling middleware

### Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Management**: Drizzle Kit for migrations and schema management
- **In-Memory Fallback**: MemStorage class for development/testing
- **Session Storage**: PostgreSQL tables for WhatsApp session persistence

The system uses three main data models:
- **Messages**: Store sent messages with status tracking
- **WhatsApp Sessions**: Manage browser session data and connection state
- **System Settings**: Configure auto-reconnect, debug mode, and timeouts

### Authentication and Authorization
- **Session-based Authentication**: Uses connect-pg-simple for PostgreSQL session storage
- **No User Management**: Single-instance application without user registration
- **Environment-based Security**: Database credentials via environment variables

### Real-time Features
- **WebSocket Integration**: Live connection status updates
- **Console Logging**: Real-time system logs broadcasted to clients
- **Status Broadcasting**: Connection state changes pushed to all connected clients
- **QR Code Sharing**: Real-time QR code updates for WhatsApp Web authentication

## External Dependencies

### Core Services
- **Neon Database**: PostgreSQL serverless database hosting (@neondatabase/serverless)
- **WhatsApp Web**: Browser automation via whatsapp-web.js library
- **Puppeteer**: Headless browser control for WhatsApp Web interface

### Development Tools
- **Replit Integration**: Custom Vite plugins for Replit environment support
- **Drizzle Studio**: Database management and visualization
- **TypeScript**: Full type safety across frontend and backend

### Third-party Libraries
- **UI Components**: Comprehensive Radix UI component library
- **Form Handling**: React Hook Form with Zod validation
- **Date Management**: date-fns for timestamp formatting
- **QR Code Generation**: qrcode-terminal and qrcode libraries
- **WebSocket**: Native WebSocket API for real-time communication

### Build and Deployment
- **Build Tool**: Vite for frontend bundling with React plugin
- **Server Bundling**: esbuild for Node.js server compilation
- **CSS Processing**: PostCSS with Tailwind CSS and Autoprefixer
- **Type Checking**: TypeScript compiler with strict configuration