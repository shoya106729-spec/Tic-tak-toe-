# 2048 Puzzle Game

## Overview

A modern React Native/Expo implementation of the classic 2048 puzzle game. The app features a playful, toy-like aesthetic with soft pastel colors, bouncy animations, and satisfying micro-interactions. Built as a cross-platform mobile app with web support, it includes swipe gesture controls, multiple color themes, local leaderboards, and persistent game state.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

- **Framework**: React Native with Expo SDK 54
- **Navigation**: React Navigation v7 with native stack navigators
- **State Management**: React hooks with TanStack Query for server state
- **Animations**: React Native Reanimated for spring physics and smooth tile movements
- **Gestures**: React Native Gesture Handler for swipe detection
- **Styling**: StyleSheet with theme constants, LinearGradient for tile effects

### Key Design Patterns

- **Component Structure**: Functional components with hooks, separated into screens, components, and utilities
- **Path Aliasing**: `@/` maps to `./client`, `@shared/` maps to `./shared` for clean imports
- **Game Logic**: Pure functions in `gameLogic.ts` for tile operations, moves, and win/lose detection
- **Storage**: AsyncStorage for persisting game state, settings, and leaderboard locally

### Backend Architecture

- **Server**: Express.js with TypeScript
- **API Pattern**: REST endpoints prefixed with `/api`
- **Database**: PostgreSQL with Drizzle ORM (schema in `shared/schema.ts`)
- **Storage Layer**: Abstracted via `IStorage` interface with in-memory fallback

### Build System

- **Development**: Separate processes for Expo Metro bundler and Express server
- **Production**: Static web build via custom script in `scripts/build.js`, server bundled with esbuild
- **TypeScript**: Strict mode enabled, shared types between client and server

## External Dependencies

### Core Services
- **Database**: PostgreSQL via `DATABASE_URL` environment variable
- **ORM**: Drizzle with PostgreSQL dialect

### Key Packages
- **expo-audio**: Sound effects for moves and merges
- **expo-haptics**: Tactile feedback on mobile
- **expo-blur**: Modal and UI blur effects
- **expo-linear-gradient**: Gradient tile backgrounds
- **@react-native-async-storage/async-storage**: Local persistence

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `EXPO_PUBLIC_DOMAIN`: API server domain for client requests
- `REPLIT_DEV_DOMAIN`: Development domain for CORS configuration