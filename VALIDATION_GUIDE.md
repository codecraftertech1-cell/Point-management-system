# Frontend Validation Guide

## Overview
This document outlines the validation rules and data flow implemented across all form inputs in the Bus Management System frontend.

## Technology Stack
- **React Hook Form**: Form state management and validation handling
- **Zod**: Schema validation library for type-safe validation rules
- **shadcn/ui Form Components**: UI components with built-in validation support

## Validation Implementation

### 1. Registration Form (`RegisterPage.tsx`)

#### Field Validations

##### Full Name
- **Rules:**
  - Minimum 3 characters
  - Maximum 100 characters
  - Only letters and spaces allowed
  - Pattern: `/^[a-zA-Z\s]+$/`
- **Error Messages:**
  - "Name must be at least 3 characters"
  - "Name must not exceed 100 characters"
  - "Name should only contain letters and spaces"

##### Email
- **Rules:**
  - Required field
  - Valid email format
  - Automatically converted to lowercase
- **Error Messages:**
  - "Email is required"
  - "Please enter a valid email address"

##### Roll Number
- **Rules:**
  - Minimum 3 characters
  - Maximum 50 characters
  - Only letters, numbers, and hyphens
  - Pattern: `/^[a-zA-Z0-9-]+$/`
- **Error Messages:**
  - "Roll number must be at least 3 characters"
  - "Roll number must not exceed 50 characters"
  - "Roll number should only contain letters, numbers, and hyphens"

##### Department
- **Rules:**
  - Minimum 2 characters
  - Maximum 100 characters
- **Error Messages:**
  - "Department must be at least 2 characters"
  - "Department must not exceed 100 characters"

##### CNIC (National Identity Card)
- **Rules:**
  - Required field
  - **Only numbers and hyphens allowed** (non-numeric characters blocked on input)
  - Must match Pakistani CNIC format
  - Pattern: `/^\d{5}-\d{7}-\d{1}$/`
  - Example: `12345-1234567-1`
  - Maximum length: 15 characters
- **Input Filtering:**
  - Non-numeric characters (except hyphens) are automatically removed as user types
- **Error Messages:**
  - "CNIC is required"
  - "CNIC can only contain numbers and hyphens"
  - "CNIC must be in format: 12345-1234567-1"

##### Phone Number
- **Rules:**
  - Optional field
  - **Only numbers allowed** (non-numeric characters blocked on input)
  - Must be valid Pakistani number format
  - Pattern: `/^(\+92|0)?[0-9]{10}$/`
  - Examples: `03001234567`, `+923001234567`
  - Maximum length: 13 characters
- **Input Filtering:**
  - Non-numeric characters (except + sign) are automatically removed as user types
- **Error Messages:**
  - "Phone can only contain numbers"
  - "Phone must be a valid Pakistani number (e.g., 03001234567)"

##### Password
- **Rules:**
  - Minimum 8 characters
  - Maximum 100 characters
  - Must contain at least one uppercase letter
  - Must contain at least one lowercase letter
  - Must contain at least one number
  - Pattern: `/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/`
- **Error Messages:**
  - "Password must be at least 8 characters"
  - "Password must not exceed 100 characters"
  - "Password must contain at least one uppercase letter, one lowercase letter, and one number"

##### Confirm Password
- **Rules:**
  - Must match the password field
  - Custom validation using Zod's `refine` method
- **Error Messages:**
  - "Please confirm your password"
  - "Passwords don't match"

### 2. Login Form (`LoginPage.tsx`)

#### Field Validations

##### Login Type
- **Rules:**
  - Must be either 'email' or 'cnic'
  - Enum validation
- **Options:**
  - CNIC (default)
  - Email

##### Identifier (Email or CNIC)
- **Rules:**
  - Required field
  - Dynamic validation based on login type
  - If Email: Must be valid email format
  - If CNIC: 
    - **Only numbers and hyphens allowed** (non-numeric characters blocked on input)
    - Must match CNIC pattern `/^\d{5}-\d{7}-\d{1}$/`
    - Maximum length: 15 characters
- **Input Filtering:**
  - When CNIC selected: Non-numeric characters (except hyphens) are automatically removed as user types
- **Error Messages:**
  - "This field is required"
  - "Please enter a valid email address" (for email)
  - "CNIC can only contain numbers and hyphens" (for CNIC)
  - "CNIC must be in format: 12345-1234567-1" (for CNIC)

##### Password
- **Rules:**
  - Required field
  - Minimum 8 characters
- **Error Messages:**
  - "Password is required"
  - "Password must be at least 8 characters"

## Data Flow

### Registration Flow
```
1. User fills form
   ↓
2. Validation on blur (per field)
   ↓
3. User submits form
   ↓
4. Final validation (all fields)
   ↓
5. If valid: API call to backend
   ↓
6. Success: Show success message + redirect to login (3s delay)
   OR
   Error: Display error message from backend
```

### Login Flow
```
1. User selects login type (CNIC/Email)
   ↓
2. User enters identifier and password
   ↓
3. Validation on blur (per field)
   ↓
4. User submits form
   ↓
5. Final validation (all fields)
   ↓
6. If valid: API call to backend
   ↓
7. Success: Redirect based on role (admin/student/driver)
   OR
   Error: Display error message from backend
```

## User Experience Features

### Real-time Validation
- **onBlur mode**: Validation triggers when user leaves a field
- Prevents unnecessary validation while typing
- Provides immediate feedback after field completion
- **Input Filtering**: Non-numeric characters are automatically blocked in numeric-only fields (Phone, CNIC)

### Loading States
- Submit buttons show loading spinner during API calls
- All form fields disabled during submission
- Prevents duplicate submissions

### Error Handling
- **Frontend validation errors**: Displayed below each field
- **Backend validation errors**: Displayed in alert banner at top
- **Network errors**: User-friendly error messages

### Success Feedback
- Success messages with checkmark icon
- Auto-redirect after successful registration (3 seconds)
- Immediate redirect after successful login

### Accessibility
- All fields have proper labels
- Error messages linked to fields via aria-describedby
- aria-invalid attribute on invalid fields
- Keyboard navigation support
- Focus management

## Styling & UI Components

### Form Components Used
- `Form`: Wrapper component from react-hook-form
- `FormField`: Individual field wrapper with validation
- `FormItem`: Layout container for field
- `FormLabel`: Accessible label component
- `FormControl`: Input wrapper with accessibility attributes
- `FormDescription`: Helper text for fields
- `FormMessage`: Error message display
- `Input`: shadcn input component
- `Button`: shadcn button with loading states
- `Alert`: Notification banner for global messages
- `Select`: Dropdown for login type selection

### Visual Feedback
- Red border and text for invalid fields
- Helper text below fields for format guidance
- Icons for success/error messages
- Loading spinner on submit button
- Disabled state styling during submission

## Best Practices Implemented

1. **Type Safety**: Full TypeScript types inferred from Zod schemas
2. **Schema Validation**: Centralized validation logic with Zod
3. **Separation of Concerns**: Validation separate from UI
4. **Reusable Components**: shadcn form components used throughout
5. **Progressive Enhancement**: HTML5 validation + JS validation
6. **Error Recovery**: Clear error messages with actionable guidance
7. **Performance**: Validation only on blur to reduce re-renders
8. **Accessibility**: WCAG compliant form structure
9. **Consistent UX**: Same validation approach across all forms
10. **Backend Integration**: Proper handling of server-side errors

## Testing Validation

### Manual Testing Checklist

#### Registration Form
- [ ] Submit empty form - all fields show required errors
- [ ] Enter name with numbers - shows format error
- [ ] Enter invalid email - shows email format error
- [ ] Enter short roll number (< 3 chars) - shows length error
- [ ] Try typing letters in CNIC field - letters are blocked automatically
- [ ] Try typing special chars in CNIC field - blocked automatically
- [ ] Enter invalid CNIC format - shows pattern error
- [ ] Try typing letters in phone field - letters are blocked automatically
- [ ] Enter invalid phone format - shows format error
- [ ] Enter short password (< 8 chars) - shows length error
- [ ] Enter password without uppercase - shows requirement error
- [ ] Enter mismatched passwords - shows match error
- [ ] Submit valid form - shows success and redirects

#### Login Form
- [ ] Select Email login - field placeholder changes
- [ ] Select CNIC login - field placeholder changes
- [ ] Try typing letters in CNIC mode - letters are blocked automatically
- [ ] Enter invalid email format - shows error
- [ ] Enter invalid CNIC format - shows error
- [ ] Enter short password - shows error
- [ ] Submit valid credentials - redirects to dashboard

## Future Enhancements

1. **Password Strength Indicator**: Visual meter for password strength
2. **Email Verification**: Backend email verification flow
3. **Remember Me**: Persistent login option
4. **Forgot Password**: Password reset functionality
5. **Two-Factor Authentication**: Optional 2FA for enhanced security
6. **Field Suggestions**: Autocomplete for department names
7. **Phone Number Formatting**: Auto-format phone numbers as user types
8. **CNIC Formatting**: Auto-add hyphens in CNIC field
9. **Async Validation**: Check email/roll number uniqueness in real-time
10. **Rate Limiting**: Frontend rate limiting for API calls

## Maintenance

### Adding New Fields
1. Add field to Zod schema with validation rules
2. Add FormField component in JSX
3. Include in TypeScript type (auto-inferred from schema)
4. Add error messages
5. Update this documentation

### Modifying Validation Rules
1. Update Zod schema
2. Update error messages if needed
3. Update documentation
4. Test all affected scenarios

### Common Issues & Solutions

#### Issue: Validation not triggering
- **Solution**: Check `mode` prop in `useForm` (should be 'onBlur' or 'onChange')

#### Issue: Error messages not displaying
- **Solution**: Ensure `FormMessage` component is included in each `FormField`

#### Issue: TypeScript errors
- **Solution**: Ensure form values match Zod schema type inference

#### Issue: Form not submitting
- **Solution**: Check for validation errors in console, ensure `handleSubmit` is called correctly

## Code Examples

### Adding a New Validated Field
```typescript
// 1. Add to schema
const schema = z.object({
  // ... existing fields
  newField: z.string()
    .min(3, 'Minimum 3 characters')
    .max(50, 'Maximum 50 characters'),
});

// 2. Add FormField in JSX
<FormField
  control={form.control}
  name="newField"
  render={({ field }) => (
    <FormItem>
      <FormLabel>New Field *</FormLabel>
      <FormControl>
        <Input placeholder="Enter value" {...field} />
      </FormControl>
      <FormDescription>
        Helper text here
      </FormDescription>
      <FormMessage />
    </FormItem>
  )}
/>
```

### Custom Validation Logic
```typescript
const schema = z.object({
  // ... fields
}).refine((data) => {
  // Custom validation logic
  return data.field1 !== data.field2;
}, {
  message: "Fields must be different",
  path: ["field2"], // Which field to show error on
});
```

---

**Last Updated**: 2026-01-24  
**Maintainer**: Development Team
