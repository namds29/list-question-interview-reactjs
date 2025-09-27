# Senior ReactJS Interview Questions - Answers & Explanations

Detailed answers and explanations for the interview questions in README.md

## Core React Concepts

### 1. Virtual DOM & Reconciliation

**Q: Explain the Virtual DOM concept and how React's reconciliation algorithm works**

**A:** The Virtual DOM is a JavaScript representation of the actual DOM kept in memory. React uses it to:

1. **Performance**: Batch DOM updates and minimize expensive DOM operations
2. **Predictability**: Provide a declarative API while handling imperative DOM updates
3. **Cross-browser compatibility**: Abstract away browser differences

**Reconciliation Process:**
```javascript
// When state changes, React creates a new Virtual DOM tree
const newVTree = render(newState);

// React compares (diffs) the new tree with the previous tree
const patches = diff(oldVTree, newVTree);

// React applies only the necessary changes to the real DOM
applyPatches(realDOM, patches);
```

**Q: What is the difference between React Fiber and the old reconciliation algorithm?**

**A:** 
- **Old Stack Reconciler**: Synchronous, recursive, couldn't be interrupted
- **Fiber Reconciler**: Asynchronous, can be paused/resumed, enables:
  - Time slicing (breaking work into chunks)
  - Priority-based updates
  - Concurrent features
  - Better error boundaries

```javascript
// Fiber enables priority-based updates
function MyComponent() {
  const [urgent, setUrgent] = useState('');
  const [nonUrgent, setNonUrgent] = useState('');
  
  const deferredNonUrgent = useDeferredValue(nonUrgent);
  
  return (
    <div>
      <input onChange={(e) => setUrgent(e.target.value)} /> {/* High priority */}
      <ExpensiveList items={deferredNonUrgent} /> {/* Low priority */}
    </div>
  );
}
```

**Q: How does React decide when to re-render components?**

**A:** React re-renders when:
1. **State changes** (useState, useReducer)
2. **Props change** (shallow comparison)
3. **Parent re-renders** (unless memoized)
4. **Context value changes**
5. **Force update** (forceUpdate in class components)

```javascript
// React uses Object.is() for comparison
const [state, setState] = useState({ count: 0 });

// This will NOT trigger re-render (same reference)
setState(state);

// This WILL trigger re-render (new reference)
setState({ ...state, count: state.count + 1 });
```

**Q: Explain the concept of "keys" and their importance in lists**

**A:** Keys help React identify which items have changed, been added, or removed:

```javascript
// ❌ Bad: Using index as key
{items.map((item, index) => (
  <Item key={index} data={item} />
))}

// ✅ Good: Using stable, unique identifier
{items.map(item => (
  <Item key={item.id} data={item} />
))}

// Why keys matter:
// Without proper keys, React might:
// 1. Lose component state when list order changes
// 2. Have performance issues with reconciliation
// 3. Cause unexpected behavior with controlled inputs
```

### 2. Component Lifecycle

**Q: Compare class component lifecycle methods with useEffect hooks**

**A:**

```javascript
// Class Component Lifecycle
class MyComponent extends React.Component {
  componentDidMount() {
    // Runs after first render
    this.fetchData();
  }
  
  componentDidUpdate(prevProps, prevState) {
    // Runs after every update
    if (prevProps.userId !== this.props.userId) {
      this.fetchData();
    }
  }
  
  componentWillUnmount() {
    // Cleanup
    this.cleanup();
  }
}

// Equivalent with Hooks
function MyComponent({ userId }) {
  useEffect(() => {
    fetchData();
    
    return () => {
      cleanup(); // componentWillUnmount
    };
  }, []); // componentDidMount
  
  useEffect(() => {
    fetchData();
  }, [userId]); // componentDidUpdate with dependency
}
```

**Q: When would you use componentDidCatch vs Error Boundaries?**

**A:** `componentDidCatch` IS the implementation of Error Boundaries:

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    // Update state to show fallback UI
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    // Log error to service
    console.error('Error caught:', error, errorInfo);
    // Send to error reporting service
    errorReportingService.captureException(error);
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

### 3. Event System

**Q: How does React's SyntheticEvent system work?**

**A:** React wraps native events in SyntheticEvent objects:

```javascript
function Button() {
  const handleClick = (e) => {
    // e is a SyntheticEvent, not native Event
    console.log(e.type); // 'click'
    console.log(e.currentTarget); // button element
    
    // Access native event if needed
    console.log(e.nativeEvent);
    
    // SyntheticEvents are pooled (in older React versions)
    // e.persist(); // Keep reference beyond event handler
  };
  
  return <button onClick={handleClick}>Click me</button>;
}
```

**Benefits:**
- Cross-browser compatibility
- Consistent API
- Performance optimizations
- Event pooling (older versions)

## Advanced React Patterns

### 4. Higher-Order Components (HOCs)

**Q: When would you use HOCs vs custom hooks?**

**A:**

```javascript
// HOC - Good for:
// - Wrapping components with additional JSX
// - Class component compatibility
// - Component composition
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { user, loading } = useAuth();
    
    if (loading) return <Spinner />;
    if (!user) return <LoginForm />;
    
    return <WrappedComponent {...props} user={user} />;
  };
}

// Custom Hook - Good for:
// - Sharing stateful logic
// - Cleaner, more composable
// - Better with modern React
function useAuth() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Auth logic
  }, []);
  
  return { user, loading, login, logout };
}

// Usage comparison
// HOC
const AuthenticatedDashboard = withAuth(Dashboard);

// Hook
function Dashboard() {
  const { user, loading } = useAuth();
  if (loading) return <Spinner />;
  if (!user) return <LoginForm />;
  return <div>Dashboard for {user.name}</div>;
}
```

**Q: Implement a HOC for authentication logic**

```javascript
function withAuthentication(WrappedComponent, options = {}) {
  const {
    redirectTo = '/login',
    requiredRoles = [],
    LoadingComponent = () => <div>Loading...</div>,
    UnauthorizedComponent = () => <div>Unauthorized</div>
  } = options;
  
  return function AuthenticatedComponent(props) {
    const { user, loading, hasRole } = useAuth();
    const navigate = useNavigate();
    
    useEffect(() => {
      if (!loading && !user) {
        navigate(redirectTo);
      }
    }, [user, loading, navigate]);
    
    if (loading) {
      return <LoadingComponent />;
    }
    
    if (!user) {
      return null; // Will redirect
    }
    
    if (requiredRoles.length > 0 && !requiredRoles.some(role => hasRole(role))) {
      return <UnauthorizedComponent />;
    }
    
    return <WrappedComponent {...props} user={user} />;
  };
}

// Usage
const AdminDashboard = withAuthentication(Dashboard, {
  requiredRoles: ['admin'],
  redirectTo: '/unauthorized'
});
```

### 5. Render Props Pattern

**Q: Explain the render props pattern and provide an example**

**A:**

```javascript
// Render Props - Component that takes a function as a prop
function DataFetcher({ url, children }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [url]);
  
  return children({ data, loading, error });
}

// Usage
function UserProfile({ userId }) {
  return (
    <DataFetcher url={`/api/users/${userId}`}>
      {({ data: user, loading, error }) => {
        if (loading) return <Spinner />;
        if (error) return <Error message={error.message} />;
        return <div>Hello, {user.name}!</div>;
      }}
    </DataFetcher>
  );
}

// Alternative: render prop as a prop
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  useEffect(() => {
    const handleMouseMove = (e) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };
    
    document.addEventListener('mousemove', handleMouseMove);
    return () => document.removeEventListener('mousemove', handleMouseMove);
  }, []);
  
  return render(position);
}

// Usage
<MouseTracker render={({ x, y }) => (
  <div>Mouse is at ({x}, {y})</div>
)} />
```

### 6. Compound Components

**Q: Implement a compound component pattern (e.g., Modal with Header, Body, Footer)**

**A:**

```javascript
// Context for sharing state between compound components
const ModalContext = createContext();

function Modal({ children, isOpen, onClose }) {
  const value = { isOpen, onClose };
  
  if (!isOpen) return null;
  
  return (
    <ModalContext.Provider value={value}>
      <div className="modal-overlay" onClick={onClose}>
        <div className="modal-content" onClick={e => e.stopPropagation()}>
          {children}
        </div>
      </div>
    </ModalContext.Provider>
  );
}

function ModalHeader({ children }) {
  const { onClose } = useContext(ModalContext);
  
  return (
    <div className="modal-header">
      {children}
      <button onClick={onClose}>×</button>
    </div>
  );
}

function ModalBody({ children }) {
  return <div className="modal-body">{children}</div>;
}

function ModalFooter({ children }) {
  return <div className="modal-footer">{children}</div>;
}

// Attach compound components
Modal.Header = ModalHeader;
Modal.Body = ModalBody;
Modal.Footer = ModalFooter;

// Usage
function App() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <Modal isOpen={isOpen} onClose={() => setIsOpen(false)}>
      <Modal.Header>
        <h2>Confirm Action</h2>
      </Modal.Header>
      <Modal.Body>
        <p>Are you sure you want to delete this item?</p>
      </Modal.Body>
      <Modal.Footer>
        <button onClick={() => setIsOpen(false)}>Cancel</button>
        <button onClick={handleDelete}>Delete</button>
      </Modal.Footer>
    </Modal>
  );
}
```

### 7. Custom Hooks

**Q: Design a custom hook for data fetching with caching**

**A:**

```javascript
// Simple cache implementation
const cache = new Map();

function useApiData(url, options = {}) {
  const {
    cacheTime = 5 * 60 * 1000, // 5 minutes
    staleTime = 30 * 1000, // 30 seconds
    retry = 3,
    retryDelay = 1000
  } = options;
  
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  const fetchData = useCallback(async (retryCount = 0) => {
    try {
      setLoading(true);
      setError(null);
      
      // Check cache first
      const cached = cache.get(url);
      const now = Date.now();
      
      if (cached && (now - cached.timestamp) < staleTime) {
        setData(cached.data);
        setLoading(false);
        return;
      }
      
      const response = await fetch(url);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      
      const result = await response.json();
      
      // Cache the result
      cache.set(url, {
        data: result,
        timestamp: now
      });
      
      // Clean up old cache entries
      for (const [key, value] of cache.entries()) {
        if (now - value.timestamp > cacheTime) {
          cache.delete(key);
        }
      }
      
      setData(result);
    } catch (err) {
      if (retryCount < retry) {
        setTimeout(() => {
          fetchData(retryCount + 1);
        }, retryDelay * Math.pow(2, retryCount)); // Exponential backoff
      } else {
        setError(err);
      }
    } finally {
      setLoading(false);
    }
  }, [url, staleTime, cacheTime, retry, retryDelay]);
  
  useEffect(() => {
    fetchData();
  }, [fetchData]);
  
  const refetch = useCallback(() => {
    cache.delete(url); // Clear cache for this URL
    fetchData();
  }, [url, fetchData]);
  
  return { data, loading, error, refetch };
}

// Usage
function UserList() {
  const { data: users, loading, error, refetch } = useApiData('/api/users', {
    staleTime: 60000, // 1 minute
    cacheTime: 300000 // 5 minutes
  });
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <div>
      <button onClick={refetch}>Refresh</button>
      {users.map(user => <UserCard key={user.id} user={user} />)}
    </div>
  );
}
```

## Performance Optimization

### 8. Memoization

**Q: Explain React.memo, useMemo, and useCallback**

**A:**

```javascript
// React.memo - Memoizes component based on props
const ExpensiveComponent = React.memo(function ExpensiveComponent({ data, onUpdate }) {
  // Only re-renders if data or onUpdate changes
  return <div>{/* expensive rendering */}</div>;
});

// Custom comparison function
const MyComponent = React.memo(function MyComponent({ user }) {
  return <div>{user.name}</div>;
}, (prevProps, nextProps) => {
  // Return true if props are equal (skip re-render)
  return prevProps.user.id === nextProps.user.id;
});

// useMemo - Memoizes expensive calculations
function DataProcessor({ items, filter }) {
  const processedData = useMemo(() => {
    console.log('Processing data...'); // Only runs when dependencies change
    return items
      .filter(item => item.category === filter)
      .map(item => ({ ...item, processed: true }))
      .sort((a, b) => a.name.localeCompare(b.name));
  }, [items, filter]);
  
  return <div>{processedData.map(item => <Item key={item.id} data={item} />)}</div>;
}

// useCallback - Memoizes function references
function Parent({ items }) {
  const [filter, setFilter] = useState('');
  
  // Without useCallback, this creates a new function on every render
  const handleItemClick = useCallback((itemId) => {
    console.log('Item clicked:', itemId);
    // Handle click logic
  }, []); // No dependencies, function never changes
  
  const handleItemUpdate = useCallback((itemId, newData) => {
    // Update logic that depends on current filter
    updateItem(itemId, { ...newData, filter });
  }, [filter]); // Recreate when filter changes
  
  return (
    <div>
      {items.map(item => (
        <MemoizedItem
          key={item.id}
          item={item}
          onClick={handleItemClick} // Stable reference
          onUpdate={handleItemUpdate}
        />
      ))}
    </div>
  );
}
```

**Q: When should you NOT use memoization?**

**A:**

```javascript
// ❌ Don't memoize when:

// 1. Props change frequently
const AlwaysChanging = React.memo(({ timestamp }) => {
  return <div>{timestamp}</div>; // timestamp changes every render
});

// 2. Cheap calculations
const SimpleCalc = ({ a, b }) => {
  // Don't memoize simple operations
  const sum = useMemo(() => a + b, [a, b]); // Overkill!
  return <div>{sum}</div>;
};

// 3. Complex comparison functions
const BadMemo = React.memo(({ complexObject }) => {
  return <div>{complexObject.nested.deep.value}</div>;
}, (prev, next) => {
  // This comparison might be more expensive than re-rendering!
  return JSON.stringify(prev.complexObject) === JSON.stringify(next.complexObject);
});

// 4. When creating new objects in dependencies
function BadUseMemo({ items }) {
  const processed = useMemo(() => {
    return processItems(items);
  }, [items.map(item => item.id)]); // New array every time!
  
  return <div>{processed}</div>;
}

// ✅ Better approach
function GoodUseMemo({ items }) {
  const itemIds = useMemo(() => items.map(item => item.id), [items]);
  const processed = useMemo(() => {
    return processItems(items);
  }, [itemIds]);
  
  return <div>{processed}</div>;
}
```

### 9. Code Splitting

**Q: Implement lazy loading with React.lazy and Suspense**

**A:**

```javascript
// Basic lazy loading
const LazyComponent = React.lazy(() => import('./LazyComponent'));

function App() {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <LazyComponent />
      </Suspense>
    </div>
  );
}

// Advanced lazy loading with error boundaries
const LazyDashboard = React.lazy(() => 
  import('./Dashboard').catch(() => {
    // Fallback to a default component if import fails
    return { default: () => <div>Failed to load dashboard</div> };
  })
);

// Preloading strategy
const LazySettings = React.lazy(() => import('./Settings'));

// Preload on hover
function Navigation() {
  const preloadSettings = () => {
    import('./Settings'); // Preload without rendering
  };
  
  return (
    <nav>
      <Link to="/dashboard">Dashboard</Link>
      <Link 
        to="/settings" 
        onMouseEnter={preloadSettings}
      >
        Settings
      </Link>
    </nav>
  );
}

// Route-based code splitting
function AppRouter() {
  return (
    <Router>
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/dashboard" element={<LazyDashboard />} />
          <Route path="/settings" element={<LazySettings />} />
        </Routes>
      </Suspense>
    </Router>
  );
}

// Component-based code splitting with loading states
function FeatureToggle({ feature, children }) {
  const [Component, setComponent] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    if (feature.enabled) {
      setLoading(true);
      import(feature.componentPath)
        .then(module => setComponent(() => module.default))
        .catch(setError)
        .finally(() => setLoading(false));
    }
  }, [feature]);
  
  if (!feature.enabled) return children;
  if (loading) return <FeatureLoader />;
  if (error) return <FeatureError error={error} />;
  if (Component) return <Component />;
  
  return children;
}
```

### 10. Bundle Optimization

**Q: How do you analyze and optimize bundle size?**

**A:**

```javascript
// 1. Bundle Analysis Tools
// webpack-bundle-analyzer
npm install --save-dev webpack-bundle-analyzer

// In webpack.config.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
      reportFilename: 'bundle-report.html'
    })
  ]
};

// 2. Tree Shaking Optimization
// ❌ Imports entire library
import _ from 'lodash';

// ✅ Import only what you need
import { debounce, throttle } from 'lodash';
// or
import debounce from 'lodash/debounce';

// 3. Dynamic imports for conditional features
async function loadFeature(featureName) {
  switch (featureName) {
    case 'charts':
      const { Chart } = await import('chart.js');
      return Chart;
    case 'editor':
      const { Editor } = await import('@monaco-editor/react');
      return Editor;
    default:
      return null;
  }
}

// 4. Webpack optimization
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
        common: {
          name: 'common',
          minChunks: 2,
          chunks: 'all',
          enforce: true
        }
      }
    },
    usedExports: true,
    sideEffects: false
  }
};

// 5. Performance monitoring
function BundlePerformanceMonitor() {
  useEffect(() => {
    // Monitor bundle loading performance
    const observer = new PerformanceObserver((list) => {
      list.getEntries().forEach((entry) => {
        if (entry.entryType === 'navigation') {
          console.log('Page load time:', entry.loadEventEnd - entry.loadEventStart);
        }
      });
    });
    
    observer.observe({ entryTypes: ['navigation'] });
    
    return () => observer.disconnect();
  }, []);
  
  return null;
}
```

## State Management

### 12. Context API

**Q: Design a scalable Context API architecture for a large application**

**A:**

```javascript
// 1. Split contexts by domain
// AuthContext.js
const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  const login = useCallback(async (credentials) => {
    setLoading(true);
    try {
      const user = await authService.login(credentials);
      setUser(user);
    } finally {
      setLoading(false);
    }
  }, []);
  
  const logout = useCallback(() => {
    authService.logout();
    setUser(null);
  }, []);
  
  const value = useMemo(() => ({
    user,
    loading,
    login,
    logout,
    isAuthenticated: !!user
  }), [user, loading, login, logout]);
  
  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
};

// ThemeContext.js
const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(() => {
    return localStorage.getItem('theme') || 'light';
  });
  
  const toggleTheme = useCallback(() => {
    setTheme(prev => {
      const newTheme = prev === 'light' ? 'dark' : 'light';
      localStorage.setItem('theme', newTheme);
      return newTheme;
    });
  }, []);
  
  const value = useMemo(() => ({
    theme,
    toggleTheme,
    isDark: theme === 'dark'
  }), [theme, toggleTheme]);
  
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

// 2. Compose providers
function AppProviders({ children }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <NotificationProvider>
          <SettingsProvider>
            {children}
          </SettingsProvider>
        </NotificationProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}

// 3. Prevent unnecessary re-renders
function OptimizedProvider({ children }) {
  const [state, setState] = useState(initialState);
  
  // Split frequently changing values from stable ones
  const stableValue = useMemo(() => ({
    // Stable methods
    updateUser: (user) => setState(prev => ({ ...prev, user })),
    updateSettings: (settings) => setState(prev => ({ ...prev, settings }))
  }), []);
  
  const dynamicValue = useMemo(() => ({
    // Frequently changing values
    user: state.user,
    settings: state.settings,
    loading: state.loading
  }), [state.user, state.settings, state.loading]);
  
  return (
    <StableContext.Provider value={stableValue}>
      <DynamicContext.Provider value={dynamicValue}>
        {children}
      </DynamicContext.Provider>
    </StableContext.Provider>
  );
}
```

**Q: How do you prevent Context value changes from causing unnecessary re-renders?**

**A:**

```javascript
// Problem: Object recreation causes re-renders
function BadProvider({ children }) {
  const [user, setUser] = useState(null);
  
  // ❌ New object every render
  const value = {
    user,
    setUser,
    isLoggedIn: !!user
  };
  
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}

// Solution 1: useMemo
function GoodProvider({ children }) {
  const [user, setUser] = useState(null);
  
  // ✅ Memoized value
  const value = useMemo(() => ({
    user,
    setUser,
    isLoggedIn: !!user
  }), [user]);
  
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}

// Solution 2: Split contexts
const UserStateContext = createContext();
const UserActionsContext = createContext();

function SplitProvider({ children }) {
  const [user, setUser] = useState(null);
  
  // Actions don't change
  const actions = useMemo(() => ({
    setUser,
    login: async (credentials) => { /* ... */ },
    logout: () => setUser(null)
  }), []);
  
  // State changes, but consumers can choose what to subscribe to
  const state = useMemo(() => ({
    user,
    isLoggedIn: !!user
  }), [user]);
  
  return (
    <UserActionsContext.Provider value={actions}>
      <UserStateContext.Provider value={state}>
        {children}
      </UserStateContext.Provider>
    </UserActionsContext.Provider>
  );
}

// Selective subscriptions
const useUserActions = () => useContext(UserActionsContext);
const useUserState = () => useContext(UserStateContext);

// Solution 3: useCallback for functions
function OptimizedProvider({ children }) {
  const [user, setUser] = useState(null);
  
  const login = useCallback(async (credentials) => {
    const userData = await authAPI.login(credentials);
    setUser(userData);
  }, []);
  
  const logout = useCallback(() => {
    authAPI.logout();
    setUser(null);
  }, []);
  
  const value = useMemo(() => ({
    user,
    login,
    logout,
    isLoggedIn: !!user
  }), [user, login, logout]);
  
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}
```

## Testing

### 15. Testing Strategies

**Q: What's your approach to testing React components?**

**A:**

```javascript
// 1. Unit Tests - Test individual components in isolation
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Button from './Button';

describe('Button Component', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: /click me/i })).toBeInTheDocument();
  });
  
  it('calls onClick when clicked', async () => {
    const handleClick = jest.fn();
    const user = userEvent.setup();
    
    render(<Button onClick={handleClick}>Click me</Button>);
    
    await user.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
  
  it('is disabled when loading', () => {
    render(<Button loading>Click me</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });
});

// 2. Integration Tests - Test component interactions
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { BrowserRouter } from 'react-router-dom';
import LoginForm from './LoginForm';
import { AuthProvider } from '../contexts/AuthContext';

const renderWithProviders = (ui) => {
  return render(
    <BrowserRouter>
      <AuthProvider>
        {ui}
      </AuthProvider>
    </BrowserRouter>
  );
};

describe('LoginForm Integration', () => {
  it('successfully logs in user', async () => {
    const user = userEvent.setup();
    
    // Mock API
    jest.spyOn(global, 'fetch').mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve({ user: { id: 1, name: 'John' } })
    });
    
    renderWithProviders(<LoginForm />);
    
    // Fill form
    await user.type(screen.getByLabelText(/email/i), 'john@example.com');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    
    // Submit
    await user.click(screen.getByRole('button', { name: /log in/i }));
    
    // Verify success
    await waitFor(() => {
      expect(screen.getByText(/welcome, john/i)).toBeInTheDocument();
    });
  });
});

// 3. Component Tests with MSW (Mock Service Worker)
import { rest } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  rest.post('/api/login', (req, res, ctx) => {
    return res(
      ctx.json({ user: { id: 1, name: 'John Doe' } })
    );
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

**Q: How do you test custom hooks?**

**A:**

```javascript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('initializes with default value', () => {
    const { result } = renderHook(() => useCounter());
    
    expect(result.current.count).toBe(0);
  });
  
  it('initializes with custom value', () => {
    const { result } = renderHook(() => useCounter(10));
    
    expect(result.current.count).toBe(10);
  });
  
  it('increments count', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
  
  it('decrements count', () => {
    const { result } = renderHook(() => useCounter(5));
    
    act(() => {
      result.current.decrement();
    });
    
    expect(result.current.count).toBe(4);
  });
});

// Testing hooks with dependencies
import { renderHook } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from 'react-query';
import { useUserData } from './useUserData';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false }
    }
  });
  
  return ({ children }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};

describe('useUserData', () => {
  it('fetches user data', async () => {
    const { result, waitFor } = renderHook(
      () => useUserData(1),
      { wrapper: createWrapper() }
    );
    
    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true);
    });
    
    expect(result.current.data).toEqual({
      id: 1,
      name: 'John Doe'
    });
  });
});
```

## Modern React Features

### 21. Concurrent Features

**Q: Explain React 18's concurrent features (Suspense, useTransition, useDeferredValue)**

**A:**

```javascript
// 1. useTransition - Mark updates as non-urgent
import { useTransition, useState } from 'react';

function SearchResults() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();
  
  const handleSearch = (newQuery) => {
    setQuery(newQuery); // Urgent update (immediate)
    
    startTransition(() => {
      // Non-urgent update (can be interrupted)
      setResults(searchData(newQuery));
    });
  };
  
  return (
    <div>
      <input 
        value={query}
        onChange={(e) => handleSearch(e.target.value)}
        placeholder="Search..."
      />
      {isPending && <div>Searching...</div>}
      <ResultsList results={results} />
    </div>
  );
}

// 2. useDeferredValue - Defer expensive updates
import { useDeferredValue, useMemo } from 'react';

function ProductList({ searchTerm }) {
  // Defer the search term to prevent blocking urgent updates
  const deferredSearchTerm = useDeferredValue(searchTerm);
  
  // Expensive filtering operation
  const filteredProducts = useMemo(() => {
    return products.filter(product => 
      product.name.toLowerCase().includes(deferredSearchTerm.toLowerCase())
    );
  }, [deferredSearchTerm]);
  
  return (
    <div>
      {/* Show loading state when deferred value is behind */}
      {searchTerm !== deferredSearchTerm && (
        <div className="loading-overlay">Updating...</div>
      )}
      {filteredProducts.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}

// 3. Suspense for Data Fetching
function UserProfile({ userId }) {
  return (
    <Suspense fallback={<ProfileSkeleton />}>
      <UserDetails userId={userId} />
      <Suspense fallback={<PostsSkeleton />}>
        <UserPosts userId={userId} />
      </Suspense>
    </Suspense>
  );
}

// Component that suspends
function UserDetails({ userId }) {
  // This would throw a promise that Suspense catches
  const user = use(fetchUser(userId)); // React 18+ use hook
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}

// 4. Concurrent rendering with time slicing
function App() {
  const [count, setCount] = useState(0);
  const [items, setItems] = useState([]);
  const [isPending, startTransition] = useTransition();
  
  const handleClick = () => {
    // Urgent: Update counter immediately
    setCount(c => c + 1);
    
    // Non-urgent: Generate expensive list
    startTransition(() => {
      setItems(generateLargeList(count));
    });
  };
  
  return (
    <div>
      <button onClick={handleClick}>Count: {count}</button>
      {isPending ? (
        <div>Generating list...</div>
      ) : (
        <ExpensiveList items={items} />
      )}
    </div>
  );
}
```

**Q: How do you handle race conditions in React?**

**A:**

```javascript
// 1. Using AbortController
function useApiCall(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const abortController = new AbortController();
    
    const fetchData = async () => {
      try {
        setLoading(true);
        setError(null);
        
        const response = await fetch(url, {
          signal: abortController.signal
        });
        
        if (!response.ok) throw new Error('Failed to fetch');
        
        const result = await response.json();
        
        // Only update if not aborted
        if (!abortController.signal.aborted) {
          setData(result);
        }
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError(err);
        }
      } finally {
        if (!abortController.signal.aborted) {
          setLoading(false);
        }
      }
    };
    
    fetchData();
    
    return () => {
      abortController.abort();
    };
  }, [url]);
  
  return { data, loading, error };
}

// 2. Using ref to track current request
function useSearch(query) {
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);
  const currentRequestId = useRef(0);
  
  useEffect(() => {
    if (!query) {
      setResults([]);
      return;
    }
    
    const requestId = ++currentRequestId.current;
    setLoading(true);
    
    searchAPI(query).then(data => {
      // Only update if this is still the latest request
      if (requestId === currentRequestId.current) {
        setResults(data);
        setLoading(false);
      }
    });
  }, [query]);
  
  return { results, loading };
}

// 3. Using React Query (handles race conditions automatically)
function useUserSearch(query) {
  return useQuery({
    queryKey: ['users', query],
    queryFn: () => searchUsers(query),
    enabled: !!query,
    staleTime: 5000
  });
}
```

### 22. Server Components

**Q: Explain React Server Components and their benefits**

**A:**

```javascript
// Server Component (runs on server)
// UserProfile.server.js
import { db } from './database';

// This component runs on the server
export default async function UserProfile({ userId }) {
  // Direct database access (no API needed)
  const user = await db.users.findById(userId);
  const posts = await db.posts.findByUserId(userId);
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.bio}</p>
      
      {/* Can render client components */}
      <InteractiveButton userId={userId} />
      
      <div>
        {posts.map(post => (
          <PostCard key={post.id} post={post} />
        ))}
      </div>
    </div>
  );
}

// Client Component (runs in browser)
// InteractiveButton.client.js
'use client'; // Directive to mark as client component

import { useState } from 'react';

export default function InteractiveButton({ userId }) {
  const [liked, setLiked] = useState(false);
  
  const handleLike = () => {
    setLiked(!liked);
    // API call to update like status
  };
  
  return (
    <button onClick={handleLike}>
      {liked ? '❤️' : '🤍'} Like
    </button>
  );
}

// Benefits of Server Components:
// 1. Zero bundle size impact
// 2. Direct backend access
// 3. Automatic code splitting
// 4. Better SEO
// 5. Reduced client-server waterfalls

// Mixed Server/Client Component Tree
function App() {
  return (
    <html>
      <body>
        {/* Server Component */}
        <Header />
        
        <main>
          {/* Server Component with data fetching */}
          <UserProfile userId="123" />
          
          {/* Client Component for interactivity */}
          <ChatWidget />
        </main>
        
        {/* Server Component */}
        <Footer />
      </body>
    </html>
  );
}
```

**Q: How do Server Components differ from SSR?**

**A:**

```javascript
// Traditional SSR
// 1. Server renders HTML
// 2. Client downloads JavaScript bundle
// 3. Client hydrates the entire component tree
// 4. All components become interactive

// Server Components
// 1. Server components render on server (no client JS)
// 2. Client components render on client
// 3. Only client components are hydrated
// 4. Server components never become interactive

// SSR Example
function SSRPage({ initialData }) {
  const [data, setData] = useState(initialData);
  
  // This entire component is sent to client
  // and hydrated, even if it's mostly static
  return (
    <div>
      <StaticHeader />
      <DataDisplay data={data} />
      <InteractiveForm onSubmit={setData} />
    </div>
  );
}

// Server Components Example
// Page.server.js
export default async function Page() {
  const data = await fetchData();
  
  return (
    <div>
      {/* Rendered on server, no client JS */}
      <StaticHeader />
      <DataDisplay data={data} />
      
      {/* Only this component is sent to client */}
      <InteractiveForm />
    </div>
  );
}

// Key Differences:
// 1. Bundle Size: Server Components = 0KB, SSR = Full component size
// 2. Hydration: Server Components = No hydration, SSR = Full hydration
// 3. Re-rendering: Server Components = Server re-render, SSR = Client re-render
// 4. Data Access: Server Components = Direct DB access, SSR = API calls
```

This covers the major concepts and provides practical examples for each topic. The answers demonstrate deep understanding of React internals, performance considerations, and modern development practices that would be expected from a senior developer with 8 years of experience.