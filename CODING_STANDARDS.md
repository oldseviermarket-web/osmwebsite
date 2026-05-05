# Coding Standards and Best Practices

This document outlines the coding standards and best practices for both OSM_Website and Admin_Portal projects.

## General Principles

1. **Write Clean, Readable Code**: Code should be self-explanatory
2. **Follow DRY Principle**: Don't Repeat Yourself
3. **SOLID Principles**: Especially Single Responsibility Principle
4. **Consistent Formatting**: Use Prettier (already configured)
5. **Meaningful Names**: Use descriptive variable and function names
6. **Comment Complex Logic**: Explain the "why", not the "what"

## Naming Conventions

### Files and Directories

```
kebab-case for all files:
✅ user-profile.component.ts
✅ firebase-auth.service.ts
✅ user.model.ts
❌ UserProfile.component.ts
❌ firebaseAuthService.ts
```

### Classes and Interfaces

```typescript
// PascalCase for classes
export class UserProfileComponent { }
export class FirebaseAuthService { }

// PascalCase with 'I' prefix for interfaces
export interface IUser { }
export interface IApiResponse { }

// PascalCase for enums
export enum UserRole {
  ADMIN = 'admin',
  USER = 'user'
}
```

### Variables and Functions

```typescript
// camelCase for variables and functions
const userProfile = getUserProfile();
let isAuthenticated = false;

// Private class members prefixed with underscore
private _userId: string;
private _initializeAuth(): void { }

// UPPER_SNAKE_CASE for constants
const MAX_FILE_SIZE = 5 * 1024 * 1024;
const API_BASE_URL = 'https://api.example.com';
```

## TypeScript Best Practices

### Type Safety

```typescript
// ✅ Always specify types
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// ❌ Avoid 'any' type
function processData(data: any) { // Bad
  return data.value;
}

// ✅ Use specific types or unknown
function processData(data: unknown) {
  if (typeof data === 'object' && data !== null && 'value' in data) {
    return (data as { value: string }).value;
  }
}
```

### Null Safety

```typescript
// ✅ Use optional chaining
const userName = user?.profile?.name;

// ✅ Use nullish coalescing
const displayName = user?.name ?? 'Anonymous';

// ✅ Explicit null checks
if (user !== null && user !== undefined) {
  console.log(user.name);
}
```

### Modern JavaScript

```typescript
// ✅ Use arrow functions
const double = (x: number) => x * 2;

// ✅ Use destructuring
const { name, email } = user;
const [first, second] = array;

// ✅ Use spread operator
const newUser = { ...user, updatedAt: new Date() };

// ✅ Use template literals
const message = `Welcome, ${user.name}!`;
```

## Angular Best Practices

### Component Design

```typescript
// ✅ Use OnPush change detection for performance
@Component({
  selector: 'app-user-profile',
  changeDetection: ChangeDetectionStrategy.OnPush,
  standalone: true,
  imports: [CommonModule]
})
export class UserProfileComponent {
  // ✅ Use signals for reactive state
  public readonly userName = signal<string>('');

  // ✅ Use computed for derived values
  public readonly displayName = computed(() => {
    return this.userName() || 'Anonymous';
  });

  // ✅ Implement lifecycle hooks as needed
  ngOnInit(): void {
    this._loadUserData();
  }

  // ✅ Private methods prefixed with underscore
  private _loadUserData(): void {
    // Implementation
  }
}
```

### Service Design

```typescript
@Injectable({
  providedIn: 'root' // ✅ Use providedIn: 'root' for singleton services
})
export class UserService {
  // ✅ Use signals for reactive state
  public readonly users = signal<IUser[]>([]);
  public readonly isLoading = signal<boolean>(false);

  // ✅ Use async/await instead of promise chains
  public async loadUsers(): Promise<void> {
    this.isLoading.set(true);
    try {
      const users = await this._fetchUsers();
      this.users.set(users);
    } catch (error) {
      console.error('Failed to load users:', error);
    } finally {
      this.isLoading.set(false);
    }
  }

  // ✅ Document public methods
  /**
   * Fetch a user by ID
   * @param id User ID
   * @returns User object or null if not found
   */
  public async getUserById(id: string): Promise<IUser | null> {
    // Implementation
    return null;
  }

  private async _fetchUsers(): Promise<IUser[]> {
    // Implementation
    return [];
  }
}
```

### Template Best Practices

```html
<!-- ✅ Use @if instead of *ngIf (Angular 17+) -->
@if (isLoading()) {
  <div class="loading-spinner">Loading...</div>
}

<!-- ✅ Use @for instead of *ngFor (Angular 17+) -->
@for (user of users(); track user.id) {
  <div class="user-card">{{ user.name }}</div>
}

<!-- ✅ Use async pipe with signals -->
<div>{{ userName() }}</div>

<!-- ✅ Use semantic HTML -->
<button type="button" (click)="handleClick()">
  Click Me
</button>

<!-- ✅ Add accessibility attributes -->
<button
  type="button"
  [attr.aria-label]="'Delete ' + user.name"
  (click)="deleteUser(user.id)"
>
  Delete
</button>
```

## Error Handling

### Try-Catch Pattern

```typescript
// ✅ Always handle errors
public async saveUser(user: IUser): Promise<boolean> {
  try {
    await this._userRepository.save(user);
    this.toastService.success('User saved successfully');
    return true;
  } catch (error) {
    console.error('Failed to save user:', error);
    this.toastService.error('Failed to save user');
    return false;
  }
}

// ✅ Create custom error classes
export class AuthenticationError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'AuthenticationError';
  }
}
```

### Input Validation

```typescript
// ✅ Validate inputs
public createUser(email: string, password: string): void {
  if (!email || !email.includes('@')) {
    throw new Error('Invalid email address');
  }

  if (!password || password.length < 8) {
    throw new Error('Password must be at least 8 characters');
  }

  // Proceed with creation
}
```

## Testing

### Unit Tests

```typescript
describe('UserService', () => {
  let service: UserService;

  beforeEach(() => {
    service = TestBed.inject(UserService);
  });

  it('should create', () => {
    expect(service).toBeTruthy();
  });

  it('should load users successfully', async () => {
    await service.loadUsers();
    expect(service.users().length).toBeGreaterThan(0);
  });

  it('should handle errors gracefully', async () => {
    // Mock error scenario
    spyOn(console, 'error');
    // Test error handling
  });
});
```

### Test Coverage

- Aim for **80%+ code coverage**
- Test edge cases and error scenarios
- Test public APIs, not implementation details

## Performance Best Practices

### Component Performance

```typescript
// ✅ Use OnPush change detection
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})

// ✅ Use trackBy with @for
@for (item of items(); track item.id) {
  <div>{{ item.name }}</div>
}

// ✅ Lazy load feature modules
const routes: Routes = [
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component')
      .then(m => m.AdminComponent)
  }
];
```

### Avoid Memory Leaks

```typescript
export class MyComponent implements OnDestroy {
  private _subscription?: Subscription;

  ngOnInit(): void {
    // ✅ Always unsubscribe from observables
    this._subscription = this.dataService.getData()
      .subscribe(data => {
        console.log(data);
      });
  }

  ngOnDestroy(): void {
    // ✅ Clean up in ngOnDestroy
    this._subscription?.unsubscribe();
  }
}

// ✅ Or use takeUntilDestroyed (Angular 16+)
export class MyComponent {
  private readonly destroyRef = inject(DestroyRef);

  ngOnInit(): void {
    this.dataService.getData()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(data => {
        console.log(data);
      });
  }
}
```

## Security Best Practices

### Input Sanitization

```typescript
// ✅ Sanitize user input
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';

export class MyComponent {
  constructor(private sanitizer: DomSanitizer) {}

  getSafeHtml(html: string): SafeHtml {
    return this.sanitizer.sanitize(SecurityContext.HTML, html) || '';
  }
}
```

### Authentication

```typescript
// ✅ Always verify authentication state
export class AuthGuard {
  constructor(private authService: FirebaseAuthService) {}

  canActivate(): boolean {
    if (!this.authService.currentUser()) {
      // Redirect to login
      return false;
    }
    return true;
  }
}
```

### Firebase Security

```typescript
// ✅ Never expose Firebase config in client code
// Use environment variables

// ✅ Implement proper security rules
// See SETUP.md for examples

// ❌ Never trust client-side validation alone
// Always validate on the server/Firebase rules
```

## Git Commit Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user profile page
fix: resolve authentication bug
docs: update README with setup instructions
style: format code with Prettier
refactor: reorganize service structure
test: add tests for UserService
chore: update dependencies
```

## Code Review Checklist

Before submitting a PR:

- [ ] Code follows naming conventions
- [ ] All tests pass
- [ ] No TypeScript errors
- [ ] No console.log statements in production code
- [ ] Proper error handling implemented
- [ ] Documentation updated if needed
- [ ] No hardcoded values (use environment config)
- [ ] Accessibility considerations addressed
- [ ] Performance implications considered
- [ ] Security best practices followed

## Resources

- [Angular Style Guide](https://angular.dev/style-guide)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Clean Code by Robert C. Martin](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS)

## Questions?

When in doubt:
1. Check this guide
2. Look at existing code for patterns
3. Ask the team for clarification
4. Use Claude Code for help with specific issues

Remember: **Consistency is key!** Follow these standards to maintain a clean, maintainable codebase.
