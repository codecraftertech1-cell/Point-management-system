# Contributing to University Bus Management System

Thank you for considering contributing to this project! This guide will help you understand how to contribute effectively.

##  Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)

##  Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Help others learn and grow
- Maintain a positive environment

## 🚀 Getting Started

1. **Fork the repository**
2. **Clone your fork:**
   ```bash
   git clone https://github.com/your-username/bus-management-system.git
   cd bus-management-system
   ```
3. **Create a new branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 💻 Development Workflow

### Frontend Development

1. Navigate to frontend directory:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

2. Make your changes in the appropriate directories:
   - Components: `src/components/`
   - Pages: `src/pages/`
   - Stores: `src/store/`
   - Services: `src/services/`
   - Types: `src/types/`

3. Test your changes:
   ```bash
   npm run lint
   npm run build
   ```

### Backend Development

1. Navigate to backend directory:
   ```bash
   cd backend
   composer install
   php artisan serve
   ```

2. Make your changes in the appropriate directories:
   - Controllers: `app/Http/Controllers/`
   - Models: `app/Models/`
   - Migrations: `database/migrations/`
   - Routes: `routes/`

3. Test your changes:
   ```bash
   php artisan test
   ```

## 📝 Coding Standards

### Frontend (TypeScript/React)

- Use TypeScript for type safety
- Follow React best practices and hooks guidelines
- Use functional components with hooks
- Keep components small and focused
- Use proper prop types and interfaces
- Follow the existing file structure
- Use meaningful variable and function names
- Add comments for complex logic
- Use shadcn/ui components when possible
- Follow Tailwind CSS conventions

**Example:**
```typescript
import type { FC } from 'react';
import { Button } from '@/components/ui/button';

interface StudentCardProps {
  name: string;
  rollNumber: string;
  onEdit: () => void;
}

export const StudentCard: FC<StudentCardProps> = ({ 
  name, 
  rollNumber, 
  onEdit 
}) => {
  return (
    <div className="p-4 border rounded-lg">
      <h3 className="text-lg font-semibold">{name}</h3>
      <p className="text-sm text-muted-foreground">{rollNumber}</p>
      <Button onClick={onEdit} className="mt-2">
        Edit
      </Button>
    </div>
  );
};
```

### Backend (PHP/Laravel)

- Follow PSR-12 coding standards
- Use proper type hints
- Write descriptive docblocks
- Keep controllers thin, use services for business logic
- Use Laravel's built-in features (validation, authentication, etc.)
- Follow RESTful API conventions
- Use proper HTTP status codes
- Validate all inputs
- Use Laravel resources for API responses

**Example:**
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Student;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class StudentController extends Controller
{
    /**
     * Get student profile
     */
    public function profile(Request $request): JsonResponse
    {
        $student = $request->user()->student()->with(['bus', 'busPoint'])->first();
        
        if (!$student) {
            return response()->json([
                'message' => 'Student profile not found'
            ], 404);
        }
        
        return response()->json([
            'data' => $student
        ]);
    }
}
```

##  Commit Guidelines

Use conventional commit messages:

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, etc.)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

**Examples:**
```bash
git commit -m "feat: add real-time bus tracking feature"
git commit -m "fix: resolve login authentication issue"
git commit -m "docs: update API documentation"
```

## 🔄 Pull Request Process

1. **Ensure your code follows the coding standards**

2. **Update documentation if needed**

3. **Test your changes thoroughly**

4. **Create a pull request with:**
   - Clear title describing the change
   - Detailed description of what was changed and why
   - Screenshots/GIFs for UI changes
   - Reference to related issues

5. **PR Template:**
   ```markdown
   ## Description
   Brief description of the changes
   
   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Breaking change
   - [ ] Documentation update
   
   ## Testing
   Describe how you tested your changes
   
   ## Screenshots (if applicable)
   Add screenshots here
   
   ## Related Issues
   Closes #issue_number
   ```

6. **Wait for review:**
   - Address any feedback from reviewers
   - Make requested changes
   - Re-request review after updates

7. **After approval:**
   - Your PR will be merged by a maintainer
   - Delete your feature branch

## 🐛 Reporting Bugs

When reporting bugs, please include:

- Clear and descriptive title
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots if applicable
- Environment details (OS, browser, etc.)
- Any error messages

## 💡 Suggesting Features

When suggesting features, please include:

- Clear and descriptive title
- Detailed description of the feature
- Why this feature would be useful
- Any implementation ideas
- Mockups or examples if applicable

##  Resources

### Frontend
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [shadcn/ui Documentation](https://ui.shadcn.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Zustand Documentation](https://zustand-demo.pmnd.rs/)
- [TanStack Query Documentation](https://tanstack.com/query/latest)

### Backend
- [Laravel Documentation](https://laravel.com/docs)
- [PHP Documentation](https://www.php.net/docs.php)
- [Laravel Sanctum](https://laravel.com/docs/sanctum)
- [Laravel Echo](https://laravel.com/docs/broadcasting)

##  Questions?

If you have questions about contributing, feel free to:

- Open an issue with the `question` label
- Contact the development team
- Check existing documentation

##  Thank You!

Your contributions help make this project better for everyone. We appreciate your time and effort!