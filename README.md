# Calculator Application

A modular, extensible calculator application built with React and TypeScript.

## Overview

This project implements a basic calculator with support for arithmetic operations (addition, subtraction, multiplication, division) using a clean, modular architecture that allows for easy extension with advanced features.

## Architecture

The application follows a **layered architecture** pattern with clear separation of concerns:

- **Presentation Layer**: React components (Display, Keypad, Button)
- **State Management Layer**: React Context + useReducer
- **Business Logic Layer**: Calculator Engine with pluggable operations
- **Utility Layer**: Formatters, validators, parsers

## Technology Stack

- **Framework**: React 18+ with TypeScript
- **Build Tool**: Vite
- **Styling**: CSS Modules + PostCSS
- **Testing**: Vitest + React Testing Library
- **Code Quality**: ESLint + Prettier + Husky

## Key Features

### MVP (Phase 1-4)
- Basic arithmetic operations (+, -, ×, ÷)
- Decimal number support
- Clear and All Clear functions
- Error handling (division by zero, overflow)
- Keyboard support
- Responsive design (mobile, tablet, desktop)
- WCAG 2.1 Level AA accessibility

### Future Enhancements
- Calculation history
- Memory functions (M+, M-, MR, MC)
- Scientific mode (trigonometric, logarithmic functions)
- Dark mode / themes
- Expression parsing

## Project Structure

```
calculator-app/
├── src/
│   ├── components/       # React UI components
│   ├── engine/          # Calculator logic
│   ├── state/           # State management
│   ├── utils/           # Helper functions
│   └── styles/          # Global styles
├── docs/
│   └── design/          # Architecture documentation
└── tests/               # Test files
```

## Documentation

- **[Architecture Design](docs/design/calculator-architecture.md)**: Complete technical specification
- **User Guide**: Coming soon
- **Developer Guide**: Coming soon

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation
```bash
npm install
```

### Development
```bash
npm run dev
```

### Testing
```bash
npm run test
npm run test:coverage
```

### Build
```bash
npm run build
```

## Design Principles

1. **Modularity**: Each component has a single, well-defined responsibility
2. **Extensibility**: New operations can be added without modifying existing code
3. **Testability**: All layers are independently testable with >80% coverage
4. **Accessibility**: Full keyboard navigation and screen reader support
5. **User Experience**: Intuitive interface matching physical calculator behavior

## Contributing

See the implementation plan in the [architecture document](docs/design/calculator-architecture.md#implementation-plan) for development phases and milestones.

## License

MIT

## Related Issues

- Issue #1: Initial calculator architecture design
