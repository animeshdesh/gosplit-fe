# Splitwise Clone Frontend ✨

_Making bill splitting as painless as possible (which isn't saying much)_

## What We're Building

A clean, responsive web app where friends can track shared expenses without the awkward "hey, you still owe me $23.47 from three months ago" conversations.

## Tech Stack

- **React 18**: Because class components are dead and we're not grave robbers
- **TypeScript**: Catch bugs before your users do (revolutionary concept)
- **Tailwind CSS**: Utility-first styling (goodbye CSS files that nobody understands)
- **React Router**: Client-side routing that actually works
- **Axios**: HTTP requests that don't make you cry

## Our Design Philosophy 🎨

### UI/UX Decisions We Made

1. **Mobile-First Design**: Most bill splitting happens on phones (usually while standing awkwardly at restaurant exits)
2. **Progressive Disclosure**: Show simple view first, details on demand
3. **Immediate Feedback**: Loading states, success messages, error handling that doesn't suck
4. **Accessibility First**: Keyboard navigation and screen reader support because we're decent humans

### Architecture Choices

- **Component Composition**: Small, reusable components (Button, Input, Card)
- **Custom Hooks**: Business logic lives in hooks (`useAuth`, `useExpenses`)
- **Context API**: Global state for auth (Redux is overkill for this)
- **Services Layer**: API calls separated from components

## User Journey

1. **Landing Page**: "Split bills like a pro" (with some fancy animations)
2. **Sign Up/Login**: Social login + email/password options
3. **Dashboard**: Your groups, recent expenses, balance summary
4. **Group View**: Members, expenses list, who owes what
5. **Add Expense**: Smart form with split calculation preview
6. **Settlement**: Mark debts as paid, celebrate friendship survival

## Component Architecture

```
App/
├── Layout (Header, Navigation, Footer)
├── Pages/
│   ├── Landing (Hero, Features, CTA)
│   ├── Dashboard (Groups grid, Balance summary)
│   ├── GroupDetail (Members, Expenses, Balances)
│   └── AddExpense (Form with live preview)
├── Components/
│   ├── Common/ (Button, Input, Modal, Toast)
│   ├── Auth/ (LoginForm, SignupForm, ProtectedRoute)
│   ├── Groups/ (GroupCard, MemberList, InviteForm)
│   └── Expenses/ (ExpenseCard, ExpenseForm, SplitPreview)
└── Hooks/
    ├── useAuth (login, logout, current user)
    ├── useGroups (CRUD operations)
    └── useExpenses (add, edit, calculate balances)
```

## State Management Strategy

### What Goes Where

- **Component State**: Form inputs, loading states, UI toggles
- **Context (Auth)**: Current user, login status, permissions
- **Custom Hooks**: Data fetching, business logic, API integration
- **URL State**: Pagination, filters, active group/expense

### Data Flow

```
Component → Custom Hook → Service → API → Backend
                ↓
Component ← Hook State ← Response ← API ← Backend
```

## Getting Started

1. **Clone and Install**

```bash
git clone <your-repo>
cd splitwise-frontend
npm install
```

2. **Environment Setup**

```bash
cp .env.example .env
# Set REACT_APP_API_URL to your backend URL
```

3. **Development**

```bash
npm start  # Starts on http://localhost:3000
```

4. **Other Commands**

```bash
npm run build     # Production build
npm test          # Run test suite
npm run lint      # ESLint check
npm run format    # Prettier formatting
```

## Styling Approach

### Tailwind + Component Pattern

```jsx
// Base components with Tailwind
const Button = ({ variant, size, children, ...props }) => {
  const baseClasses = "font-medium rounded-lg transition-colors";
  const variants = {
    primary: "bg-green-500 hover:bg-green-600 text-white",
    secondary: "bg-gray-200 hover:bg-gray-300 text-gray-900",
  };

  return (
    <button className={`${baseClasses} ${variants[variant]}`} {...props}>
      {children}
    </button>
  );
};
```

### Responsive Design

- **Mobile**: Single column, bottom navigation
- **Tablet**: Two columns, side navigation
- **Desktop**: Three columns, full navigation

### Color Palette

```css
Primary: #10b981 (green-500) - Money/success color
Secondary: #6b7280 (gray-500) - Neutral actions
Error: #ef4444 (red-500) - Debt/error states
Warning: #f59e0b (yellow-500) - Pending settlements
```

## Key Features

### 🏠 Dashboard

- Quick balance overview (green = owed money, red = owes money)
- Recent expenses feed
- Group quick actions

### 👥 Group Management

- Create groups with friends
- Invite via email or share link
- Member management (add/remove)

### 💰 Expense Tracking

- Add expenses with photo receipts (future feature)
- Smart splitting (equal, custom amounts, percentages)
- Category tagging for expense organization

### 🧮 Balance Calculation

- Real-time balance updates
- Detailed expense breakdowns
- Settlement suggestions (minimize transactions)

### 📱 Mobile Experience

- PWA capabilities (install to home screen)
- Offline expense entry (sync when online)
- Push notifications for new expenses

## Testing Strategy

- **Unit Tests**: Components, hooks, utility functions
- **Integration Tests**: User flows (login, add expense, view balances)
- **E2E Tests**: Critical paths with Cypress (future)

## Performance Optimizations

1. **Code Splitting**: Route-based lazy loading
2. **Memoization**: React.memo for expensive components
3. **Optimistic Updates**: UI updates before API confirmation
4. **Image Optimization**: WebP format, lazy loading
5. **Bundle Analysis**: webpack-bundle-analyzer integration

## Deployment

- **Build**: `npm run build` creates optimized production build
- **Hosting**: Designed for Vercel/Netlify deployment
- **Environment Variables**: API_URL, analytics keys, feature flags
- **CI/CD**: GitHub Actions for automated testing and deployment

---

_Built with 🎯 precision and the hope that friends will actually pay each other back_
