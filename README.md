# React Native Expo Project
A React Native code base built with Expo, featuring Clean Architecture, modern state management, and powerful styling solutions.

## 🚀 Technologies & Libraries
- Expo - React Native framework

- TypeScript - Type safety

- NativeWind - Tailwind CSS for React Native

- Redux Toolkit - State management

- TanStack Query (React Query) - Server state management

- InversifyJS - Dependency injection

- Axios - HTTP client

- Expo router - Navigation solution

- i18next - Internationalization

## 📁 Project Structure
```text
src/
├── app/                       # App entry point and routing with Expo router
├── core/                      # Core business logic (Clean Architecture)
│   ├── data/                  # Data layer implementation
│   │   ├── errors/            # Custom error classes
│   │   ├── repositories_impl/ # Repository implementations
│   │   ├── requests/          # API request models
│   │   ├── responses/         # API response models
│   │   ├── result/            # Result pattern implementation
│   │   └── services/          # External services
│   ├── domain/                # Domain layer (business rules)
│   │   ├── entities/          # Business entities
│   │   ├── repositories/      # Repository interfaces
│   │   └── usecases/          # Business use cases
│   ├── infrastructure/        # Infrastructure services
│   │   ├── axios/             # HTTP client configuration
│   │   ├── di/                # Dependency injection setup
│   │   ├── query/             # TanStack Query configuration
│   │   └── storage/           # Storage solutions
│   └── shared/                # Shared utilities
│       ├── constants/         # App constants
│       └── utils/             # Utility functions
├── i18n/                      # Internationalization
│   └── locales/               # Translation files
└── presentation/              # Presentation layer (UI)
    ├── components/            # Reusable components
    ├── context/               # React contexts
    ├── hook/                  # Custom hooks
    └── redux/                 # Redux store and slices
```

## 🛠 Setup Instructions
### Prerequisites
- Node.js (v18 or higher)

- npm, yarn, or pnpm (The project uses yarn but feel free to use your favorite package manager)

- Expo SDK 53 or higher

### Installation
```bash
# Clone the repository
git clone https://github.com/hoangvu0310/rn-expo-base.git
cd rn-expo-base

# Install dependencies
yarn install
```

## 📄 Note
This is a personal project, so it may not be the best way to implement certain features. Feel free to check it out, use it as a reference for your own projects and adjust it to your needs.