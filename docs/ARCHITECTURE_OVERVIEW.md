# Calculator Architecture - Visual Overview

Quick visual guide to the calculator application architecture.

## System Architecture Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER INTERFACE (Browser)                     │
└─────────────────────────────────────────────────────────────────┘
                              ↕ ↕ ↕
┌─────────────────────────────────────────────────────────────────┐
│                      PRESENTATION LAYER                          │
│                                                                  │
│  ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓  │
│  ┃              Calculator Component (Main)              ┃  │
│  ┃                                                        ┃  │
│  ┃  ┌──────────────────────────────────────────────┐    ┃  │
│  ┃  │         Display Component                    │    ┃  │
│  ┃  │  ┌────────────────────────────────────┐     │    ┃  │
│  ┃  │  │    Previous: 5 +                   │     │    ┃  │
│  ┃  │  │    Current:  3                     │     │    ┃  │
│  ┃  │  └────────────────────────────────────┘     │    ┃  │
│  ┃  └──────────────────────────────────────────────┘    ┃  │
│  ┃                                                        ┃  │
│  ┃  ┌──────────────────────────────────────────────┐    ┃  │
│  ┃  │         Keypad Component                     │    ┃  │
│  ┃  │  ┌───┐ ┌───┐ ┌───┐ ┌───┐                   │    ┃  │
│  ┃  │  │ 7 │ │ 8 │ │ 9 │ │ ÷ │  ← Button         │    ┃  │
│  ┃  │  └───┘ └───┘ └───┘ └───┘    Components     │    ┃  │
│  ┃  │  ┌───┐ ┌───┐ ┌───┐ ┌───┐                   │    ┃  │
│  ┃  │  │ 4 │ │ 5 │ │ 6 │ │ × │                   │    ┃  │
│  ┃  │  └───┘ └───┘ └───┘ └───┘                   │    ┃  │
│  ┃  └──────────────────────────────────────────────┘    ┃  │
│  ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ ↕ ↕
┌─────────────────────────────────────────────────────────────────┐
│                   STATE MANAGEMENT LAYER                         │
│                                                                  │
│            ┌────────────────────────────────┐                   │
│            │   Calculator Context           │                   │
│            │  ┌──────────────────────────┐  │                   │
│            │  │  State:                  │  │                   │
│            │  │  - displayValue: "3"     │  │                   │
│            │  │  - previousValue: 5      │  │                   │
│            │  │  - operator: "+"         │  │                   │
│            │  │  - mode: DIGIT_INPUT     │  │                   │
│            │  └──────────────────────────┘  │                   │
│            │  ┌──────────────────────────┐  │                   │
│            │  │  Reducer:                │  │                   │
│            │  │  - INPUT_DIGIT           │  │                   │
│            │  │  - INPUT_OPERATOR        │  │                   │
│            │  │  - CALCULATE             │  │                   │
│            │  │  - CLEAR                 │  │                   │
│            │  └──────────────────────────┘  │                   │
│            └────────────────────────────────┘                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ ↕ ↕
┌─────────────────────────────────────────────────────────────────┐
│                    BUSINESS LOGIC LAYER                          │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │              Calculator Engine                         │    │
│  │                                                         │    │
│  │  ┌──────────────────┐    ┌────────────────────────┐   │    │
│  │  │  State Machine   │    │  Operation Registry    │   │    │
│  │  │  ─────────────   │    │  ─────────────────     │   │    │
│  │  │  • INITIAL       │    │  ┌──────────────────┐  │   │    │
│  │  │  • DIGIT_INPUT   │    │  │  AddOperation    │  │   │    │
│  │  │  • OPERATOR_INPUT│    │  │  symbol: "+"     │  │   │    │
│  │  │  • RESULT        │    │  │  execute(a, b)   │  │   │    │
│  │  │  • ERROR         │    │  └──────────────────┘  │   │    │
│  │  │                  │    │  ┌──────────────────┐  │   │    │
│  │  │  validate()      │    │  │ SubtractOperation│  │   │    │
│  │  │  transition()    │    │  │  symbol: "-"     │  │   │    │
│  │  └──────────────────┘    │  │  execute(a, b)   │  │   │    │
│  │                           │  └──────────────────┘  │   │    │
│  │  ┌──────────────────┐    │  ┌──────────────────┐  │   │    │
│  │  │  Methods:        │    │  │MultiplyOperation │  │   │    │
│  │  │  ─────────────   │    │  │  symbol: "×"     │  │   │    │
│  │  │  • processInput()│    │  │  execute(a, b)   │  │   │    │
│  │  │  • calculate()   │    │  └──────────────────┘  │   │    │
│  │  │  • reset()       │    │  ┌──────────────────┐  │   │    │
│  │  │  • getState()    │    │  │ DivideOperation  │  │   │    │
│  │  └──────────────────┘    │  │  symbol: "÷"     │  │   │    │
│  │                           │  │  validate(b≠0)   │  │   │    │
│  └───────────────────────────┴──│  execute(a, b)   │──┴───┘    │
│                                 └──────────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                              ↕ ↕ ↕
┌─────────────────────────────────────────────────────────────────┐
│                        UTILITY LAYER                             │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐           │
│  │  Formatter  │  │  Validator  │  │   Parser     │           │
│  │  ─────────  │  │  ─────────  │  │   ──────     │           │
│  │  • format   │  │  • isValid  │  │  • parse     │           │
│  │    Number   │  │    Number   │  │    Input     │           │
│  │  • format   │  │  • isValid  │  │  • sanitize  │           │
│  │    Scientific│ │    Operation│  │    Input     │           │
│  └─────────────┘  └─────────────┘  └──────────────┘           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow

### User Input Flow

```
User clicks "5"
     │
     ▼
Button Component
     │ onClick("5")
     ▼
Keypad Component
     │ onButtonClick("5", DIGIT)
     ▼
Calculator Component
     │ dispatch({ type: INPUT_DIGIT, payload: "5" })
     ▼
Calculator Reducer
     │ Updates state: displayValue = "5"
     ▼
Calculator Context
     │ Provides new state
     ▼
Display Component
     │ Renders "5"
     ▼
User sees "5"
```

### Calculation Flow

```
User sequence: "5" "+" "3" "="

Step 1: Input "5"
  State: { displayValue: "5", previousValue: null, operator: null, mode: DIGIT_INPUT }

Step 2: Input "+"
  State: { displayValue: "5", previousValue: 5, operator: "+", mode: OPERATOR_INPUT }

Step 3: Input "3"
  State: { displayValue: "3", previousValue: 5, operator: "+", mode: DIGIT_INPUT }

Step 4: Input "="
  │
  ▼
Calculator Engine.calculate()
  │
  ▼
Operation Registry.execute("+", 5, 3)
  │
  ▼
AddOperation.execute(5, 3)
  │
  ▼
Returns: 8
  │
  ▼
State: { displayValue: "8", previousValue: null, operator: null, mode: RESULT }
  │
  ▼
Display shows: "8"
```

## State Machine Transitions

```
                    ┌─────────────┐
                    │   INITIAL   │ (state.displayValue = "0")
                    └─────┬───────┘
                          │
                   [digit input]
                          │
                          ▼
                  ┌───────────────┐
          ┌───────┤  DIGIT_INPUT  │◄─────────┐
          │       │  (building #) │          │
          │       └───────┬───────┘          │
          │               │                   │
          │      [operator input]       [digit input]
          │               │                   │
          │               ▼                   │
          │       ┌───────────────┐          │
          │       │OPERATOR_INPUT │──────────┘
          │       │ (waiting for  │
          │       │  2nd operand) │
          │       └───────┬───────┘
          │               │
          │      [digit input]
          │               │
          │               ▼
          │       ┌───────────────┐
          │       │  DIGIT_INPUT  │
          │       │ (2nd operand) │
          │       └───────┬───────┘
          │               │
          │         [equals "="]
          │               │
          │               ▼
          │       ┌───────────────┐
          └──────►│    RESULT     │
         [AC]     │ (calculation  │
                  │   complete)   │
                  └───────┬───────┘
                          │
                    [clear all]
                          │
                          ▼
                    ┌─────────────┐
                    │   INITIAL   │
                    └─────────────┘

[Error conditions from any state]
                          │
                          ▼
                  ┌───────────────┐
                  │     ERROR     │
                  │ (show error)  │
                  └───────┬───────┘
                          │
                    [clear all]
                          │
                          ▼
                    ┌─────────────┐
                    │   INITIAL   │
                    └─────────────┘
```

## Component Hierarchy

```
App
└── Calculator
    ├── Display
    │   ├── PreviousOperation
    │   └── CurrentValue
    └── Keypad
        └── Button (×20)
            ├── Button[0-9] (10 digit buttons)
            ├── Button[+,-,×,÷] (4 operator buttons)
            ├── Button[=] (equals)
            ├── Button[.] (decimal)
            ├── Button[AC] (all clear)
            ├── Button[C] (clear)
            ├── Button[±] (toggle sign)
            └── Button[%] (percent)
```

## File Dependencies Graph

```
main.tsx
  │
  └─> App.tsx
       │
       └─> Calculator.tsx
            │
            ├─> CalculatorContext.tsx
            │    │
            │    ├─> calculatorReducer.ts
            │    │    │
            │    │    └─> types.ts
            │    │
            │    └─> actions.ts
            │
            ├─> Display.tsx
            │    │
            │    └─> formatter.ts
            │
            └─> Keypad.tsx
                 │
                 └─> Button.tsx
                      │
                      └─> CalculatorEngine.ts
                           │
                           ├─> OperationRegistry.ts
                           │    │
                           │    └─> operations/
                           │         ├─> Operation.interface.ts
                           │         ├─> AddOperation.ts
                           │         ├─> SubtractOperation.ts
                           │         ├─> MultiplyOperation.ts
                           │         └─> DivideOperation.ts
                           │
                           ├─> validator.ts
                           └─> parser.ts
```

## Key Design Patterns

### 1. Strategy Pattern (Operations)

```typescript
// Strategy Interface
interface Operation {
  execute(a: number, b: number): number;
}

// Concrete Strategies
class AddOperation implements Operation {
  execute(a: number, b: number): number { return a + b; }
}

class MultiplyOperation implements Operation {
  execute(a: number, b: number): number { return a * b; }
}

// Context
class OperationRegistry {
  private operations: Map<string, Operation>;

  execute(operator: string, a: number, b: number): number {
    return this.operations.get(operator).execute(a, b);
  }
}
```

**Benefits**: Easy to add new operations without modifying existing code.

### 2. State Pattern (Calculator States)

```typescript
enum CalculatorMode {
  INITIAL,
  DIGIT_INPUT,
  OPERATOR_INPUT,
  RESULT,
  ERROR
}

// State transitions based on actions
function transition(state: CalculatorState, action: Action): CalculatorState {
  switch (state.mode) {
    case CalculatorMode.INITIAL:
      if (action.type === 'INPUT_DIGIT') {
        return { ...state, mode: CalculatorMode.DIGIT_INPUT };
      }
      // ... other transitions
  }
}
```

**Benefits**: Clear, predictable state transitions. Easy to debug.

### 3. Reducer Pattern (State Management)

```typescript
function calculatorReducer(
  state: CalculatorState,
  action: Action
): CalculatorState {
  switch (action.type) {
    case 'INPUT_DIGIT':
      return handleDigitInput(state, action.payload);
    case 'INPUT_OPERATOR':
      return handleOperatorInput(state, action.payload);
    // ... other cases
  }
}
```

**Benefits**: Immutable state updates, predictable changes, easy testing.

### 4. Container/Presentation Pattern (React Components)

```
Calculator (Container)
  - Manages state
  - Contains business logic
  - Passes data/callbacks to presentational components

Display (Presentational)
Keypad (Presentational)
Button (Presentational)
  - Receive data via props
  - Trigger callbacks
  - No business logic
  - Reusable
```

**Benefits**: Separation of concerns, reusable components, easier testing.

## Extension Points

### Adding a New Operation

```typescript
// 1. Create new operation class
class PowerOperation implements Operation {
  symbol = '^';

  execute(a: number, b: number): number {
    return Math.pow(a, b);
  }

  validate(a: number, b: number): boolean {
    return isFinite(a) && isFinite(b);
  }
}

// 2. Register in OperationRegistry
registry.register(new PowerOperation());

// 3. Add button to Keypad layout
const buttonLayout = [
  // ...existing buttons
  { label: '^', type: ButtonType.OPERATOR, value: 'power' }
];

// No changes to existing operations or core logic!
```

### Adding History Feature

```typescript
// 1. Extend state
interface CalculatorState {
  // ...existing fields
  history: CalculationEntry[];
}

// 2. Add action
type Action =
  | ExistingActions
  | { type: 'VIEW_HISTORY' }
  | { type: 'CLEAR_HISTORY' };

// 3. Update reducer
case 'CALCULATE':
  const result = engine.calculate();
  return {
    ...state,
    displayValue: result.toString(),
    history: [
      ...state.history,
      {
        expression: `${state.previousValue} ${state.operator} ${state.displayValue}`,
        result,
        timestamp: new Date()
      }
    ]
  };

// 4. Create History component
const History: React.FC = () => {
  const { history } = useCalculatorState();
  return (
    <div>
      {history.map(entry => (
        <div key={entry.id}>
          {entry.expression} = {entry.result}
        </div>
      ))}
    </div>
  );
};
```

## Performance Considerations

### Optimizations Applied

1. **React.memo**: Memoize Button components (they don't change often)
2. **useCallback**: Memoize event handlers in Calculator component
3. **CSS Modules**: No runtime CSS-in-JS overhead
4. **Code Splitting**: Lazy load future features (history, scientific mode)
5. **Immutable State**: Predictable re-renders with React Context

### Bundle Size Strategy

```
Core bundle (MVP):
  - React + React-DOM: ~130KB (gzipped)
  - Application code: ~30KB
  - CSS: ~10KB
  Total: ~170KB ✓ (well under 500KB target)

Future enhancements (lazy loaded):
  - History feature: +15KB
  - Scientific mode: +25KB
  - Themes: +5KB
```

## Testing Strategy Summary

```
Unit Tests (60-75%)
  ├── Operations (100%)
  ├── Calculator Engine (>95%)
  ├── Utilities (>90%)
  └── Reducer (>90%)

Integration Tests (20-30%)
  ├── Calculator flow
  ├── Chained operations
  ├── Error scenarios
  └── Keyboard input

E2E Tests (5-10%) [Optional]
  ├── Complete user workflows
  └── Cross-browser testing
```

## Accessibility Features

```
Keyboard Navigation
  ├── Tab order: Display → Buttons (left-to-right, top-to-bottom)
  ├── Arrow keys: Navigate between buttons
  ├── Enter/Space: Activate button
  └── Escape: Clear/reset

Screen Reader Support
  ├── ARIA labels on all buttons ("Add", "Seven", "Equals")
  ├── ARIA live region for display (announces changes)
  ├── Button roles properly set
  └── Focus management

Visual
  ├── High contrast mode support
  ├── Focus indicators (2px outline)
  ├── Color not sole differentiator
  └── Minimum touch target size: 44×44px
```

---

## Quick Reference: Key Files

| File | Purpose |
|------|---------|
| `src/engine/CalculatorEngine.ts` | Core calculation logic |
| `src/engine/OperationRegistry.ts` | Manages arithmetic operations |
| `src/state/calculatorReducer.ts` | State management logic |
| `src/components/Calculator/Calculator.tsx` | Main container component |
| `src/components/Display/Display.tsx` | Display component |
| `src/components/Keypad/Keypad.tsx` | Button layout container |
| `src/components/Button/Button.tsx` | Individual button |
| `docs/design/calculator-architecture.md` | Full architecture specification |

---

**Next Steps**: Follow the [Implementation Checklist](IMPLEMENTATION_CHECKLIST.md) to build the calculator step by step.
