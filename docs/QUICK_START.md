# Quick Start Guide

Get started building the calculator application in minutes.

## Overview

This calculator application uses a modular architecture with:
- **React 18** + **TypeScript** for the frontend
- **Vite** for fast development and building
- **Vitest** for testing
- **CSS Modules** for styling

## Prerequisites

- **Node.js**: 18.x or higher
- **npm**: 9.x or higher (or yarn/pnpm)
- **Git**: For version control
- **Code Editor**: VS Code recommended

## Project Setup

### 1. Initialize Project

```bash
# Create Vite project with React + TypeScript
npm create vite@latest calculator-app -- --template react-ts

# Navigate to project directory
cd calculator-app

# Install dependencies
npm install
```

### 2. Install Development Tools

```bash
# Install testing libraries
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom

# Install code quality tools
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install -D prettier eslint-config-prettier eslint-plugin-react
npm install -D husky lint-staged

# Install PostCSS for CSS processing (optional)
npm install -D postcss autoprefixer
```

### 3. Configure Package Scripts

Add to `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "format": "prettier --write \"src/**/*.{ts,tsx,css}\"",
    "prepare": "husky install"
  }
}
```

### 4. Create Project Structure

```bash
# Create directory structure
mkdir -p src/components/{Button,Display,Keypad,Calculator}
mkdir -p src/engine/operations
mkdir -p src/state
mkdir -p src/utils
mkdir -p src/styles
mkdir -p tests

# Create test setup file
touch src/test-setup.ts
```

### 5. Configure Vitest

Create `vitest.config.ts`:

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test-setup.ts',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/test-setup.ts',
      ],
    },
  },
});
```

Create `src/test-setup.ts`:

```typescript
import '@testing-library/jest-dom';
```

### 6. Configure TypeScript

Update `tsconfig.json` to enable strict mode:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "types": ["vitest/globals", "@testing-library/jest-dom"]
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### 7. Configure ESLint

Create `.eslintrc.json`:

```json
{
  "env": {
    "browser": true,
    "es2020": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react/jsx-runtime",
    "plugin:react-hooks/recommended",
    "prettier"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["react", "@typescript-eslint"],
  "rules": {
    "react/prop-types": "off",
    "@typescript-eslint/no-unused-vars": ["error", { "argsIgnorePattern": "^_" }]
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  }
}
```

### 8. Configure Prettier

Create `.prettierrc`:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false
}
```

### 9. Set Up Git Hooks

```bash
# Initialize husky
npx husky install

# Add pre-commit hook
npx husky add .husky/pre-commit "npx lint-staged"
```

Create `.lintstagedrc.json`:

```json
{
  "*.{ts,tsx}": [
    "eslint --fix",
    "prettier --write"
  ],
  "*.{css,md}": [
    "prettier --write"
  ]
}
```

## Development Workflow

### Start Development Server

```bash
npm run dev
```

Open http://localhost:5173 in your browser.

### Run Tests

```bash
# Run tests once
npm run test

# Run tests in watch mode
npm run test -- --watch

# Run tests with coverage
npm run test:coverage

# Run tests with UI
npm run test:ui
```

### Code Quality Checks

```bash
# Lint code
npm run lint

# Format code
npm run format
```

### Build for Production

```bash
npm run build

# Preview production build
npm run preview
```

## Implementation Order

Follow this order for best results:

### Phase 1: Core Engine (Days 1-2)

1. **Define Types** (`src/state/types.ts`)
   ```typescript
   export interface CalculatorState {
     displayValue: string;
     previousValue: number | null;
     currentOperator: string | null;
     waitingForOperand: boolean;
     mode: CalculatorMode;
     error: string | null;
   }

   export enum CalculatorMode {
     INITIAL = 'INITIAL',
     DIGIT_INPUT = 'DIGIT_INPUT',
     OPERATOR_INPUT = 'OPERATOR_INPUT',
     RESULT = 'RESULT',
     ERROR = 'ERROR',
   }
   ```

2. **Create Operations** (`src/engine/operations/`)
   - Start with `Operation.interface.ts`
   - Implement `AddOperation.ts`
   - Add tests `operations.test.ts`
   - Repeat for subtract, multiply, divide

3. **Build Operation Registry** (`src/engine/OperationRegistry.ts`)
   - Implement registry class
   - Add tests

4. **Build Calculator Engine** (`src/engine/CalculatorEngine.ts`)
   - Implement core logic
   - Add comprehensive tests
   - Ensure >95% coverage

### Phase 2: UI Components (Days 3-4)

1. **Set Up Styles** (`src/styles/`)
   - Create `variables.css` with design tokens
   - Create `global.css` with resets

2. **Build Button Component** (`src/components/Button/`)
   - Create `Button.tsx`
   - Create `Button.module.css`
   - Add tests `Button.test.tsx`

3. **Build Display Component** (`src/components/Display/`)
   - Create `Display.tsx`
   - Create `Display.module.css`
   - Add tests

4. **Build Keypad Component** (`src/components/Keypad/`)
   - Create `Keypad.tsx`
   - Define button layout
   - Create `Keypad.module.css`
   - Add tests

### Phase 3: Integration (Days 5-6)

1. **Create State Management** (`src/state/`)
   - Create `calculatorReducer.ts`
   - Create `actions.ts`
   - Create `CalculatorContext.tsx`
   - Add tests for reducer

2. **Build Main Calculator** (`src/components/Calculator/`)
   - Create `Calculator.tsx`
   - Wire up all components
   - Connect to state
   - Add integration tests

3. **Add Keyboard Support**
   - Create `useKeyboard` hook
   - Wire up keyboard events

### Phase 4: Polish (Day 7)

1. **Handle Edge Cases**
   - Test and fix all edge cases
   - Improve error messages

2. **Add Accessibility**
   - ARIA labels
   - Keyboard navigation
   - Screen reader testing

3. **Optimize Performance**
   - Add React.memo where needed
   - Check bundle size

4. **Documentation**
   - Add code comments
   - Update README

## File Templates

### Operation Template

```typescript
// src/engine/operations/AddOperation.ts
import { Operation } from './Operation.interface';

export class AddOperation implements Operation {
  symbol = '+';

  execute(a: number, b: number): number {
    return a + b;
  }

  validate(a: number, b: number): boolean {
    return isFinite(a) && isFinite(b);
  }
}
```

### Component Template

```typescript
// src/components/Button/Button.tsx
import { ButtonHTMLAttributes } from 'react';
import styles from './Button.module.css';

export enum ButtonType {
  DIGIT = 'digit',
  OPERATOR = 'operator',
  FUNCTION = 'function',
  EQUALS = 'equals',
  CLEAR = 'clear',
}

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  label: string;
  value: string;
  buttonType: ButtonType;
  onClick: (value: string) => void;
}

export const Button: React.FC<ButtonProps> = ({
  label,
  value,
  buttonType,
  onClick,
  ...props
}) => {
  return (
    <button
      className={`${styles.button} ${styles[buttonType]}`}
      onClick={() => onClick(value)}
      aria-label={label}
      {...props}
    >
      {label}
    </button>
  );
};
```

### Test Template

```typescript
// src/components/Button/Button.test.tsx
import { describe, test, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { Button, ButtonType } from './Button';

describe('Button', () => {
  test('renders button with label', () => {
    const handleClick = vi.fn();
    render(
      <Button
        label="5"
        value="5"
        buttonType={ButtonType.DIGIT}
        onClick={handleClick}
      />
    );

    expect(screen.getByText('5')).toBeInTheDocument();
  });

  test('calls onClick with value when clicked', () => {
    const handleClick = vi.fn();
    render(
      <Button
        label="5"
        value="5"
        buttonType={ButtonType.DIGIT}
        onClick={handleClick}
      />
    );

    fireEvent.click(screen.getByText('5'));
    expect(handleClick).toHaveBeenCalledWith('5');
  });

  test('does not call onClick when disabled', () => {
    const handleClick = vi.fn();
    render(
      <Button
        label="5"
        value="5"
        buttonType={ButtonType.DIGIT}
        onClick={handleClick}
        disabled
      />
    );

    fireEvent.click(screen.getByText('5'));
    expect(handleClick).not.toHaveBeenCalled();
  });
});
```

## Common Issues & Solutions

### Issue: Tests fail with "Cannot find module"
**Solution**: Add type definitions to `tsconfig.json`:
```json
"types": ["vitest/globals", "@testing-library/jest-dom"]
```

### Issue: CSS Modules not working
**Solution**: Ensure files end with `.module.css` and import as:
```typescript
import styles from './Button.module.css';
```

### Issue: ESLint errors on unused variables
**Solution**: Prefix with underscore for intentionally unused:
```typescript
const handleClick = (_event: MouseEvent) => { ... };
```

### Issue: Husky hooks not running
**Solution**: Make hook files executable:
```bash
chmod +x .husky/pre-commit
```

## VS Code Setup (Recommended)

### Install Extensions
- ESLint
- Prettier - Code formatter
- TypeScript + JavaScript Language Features (built-in)
- React Developer Tools

### Settings (`.vscode/settings.json`)

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true
}
```

## Useful Commands

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Run specific test file
npm run test src/engine/CalculatorEngine.test.ts

# Watch specific test file
npm run test src/engine/CalculatorEngine.test.ts -- --watch

# Check TypeScript types
npx tsc --noEmit

# Build and analyze bundle size
npm run build
npx vite-bundle-visualizer

# Clean install (fix dependency issues)
rm -rf node_modules package-lock.json
npm install
```

## Resources

- **Architecture**: [Full Architecture Document](design/calculator-architecture.md)
- **Checklist**: [Implementation Checklist](IMPLEMENTATION_CHECKLIST.md)
- **Visual Guide**: [Architecture Overview](ARCHITECTURE_OVERVIEW.md)
- **React Docs**: https://react.dev/
- **TypeScript Docs**: https://www.typescriptlang.org/docs/
- **Vitest Docs**: https://vitest.dev/
- **Testing Library**: https://testing-library.com/

## Next Steps

1. ✓ Set up project (you are here)
2. → Start with Phase 1: Build the calculator engine
3. → Follow the [Implementation Checklist](IMPLEMENTATION_CHECKLIST.md)
4. → Refer to [Architecture Document](design/calculator-architecture.md) for details

## Getting Help

If you get stuck:
1. Check the [Architecture Document](design/calculator-architecture.md) for detailed specifications
2. Review the [Implementation Checklist](IMPLEMENTATION_CHECKLIST.md) for step-by-step guidance
3. Look at the [Architecture Overview](ARCHITECTURE_OVERVIEW.md) for visual diagrams
4. Check existing tests for examples of how to test components

---

**Happy coding!** Follow the implementation plan and you'll have a working calculator in no time.
