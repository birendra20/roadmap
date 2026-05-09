# Controlled vs Uncontrolled Components + Form Patterns

## Controlled Components

### Interview-Ready Definition

A controlled component is an input whose value is **driven by React state**. React is the "single source of truth" — every change goes through setState, and the input always reflects the current state value.

### Implementation

```jsx
function ControlledInput() {
  const [value, setValue] = useState('');

  function handleChange(e) {
    setValue(e.target.value);
  }

  return <input value={value} onChange={handleChange} />;
}
```

### The Flow
1. User types "a"
2. Browser fires `onChange` event
3. `handleChange` calls `setValue('a')`
4. React re-renders → input shows "a" (from state)

**React controls the value at all times.** If you don't update state in onChange, the input won't change (it's "locked").

### When to Use Controlled
- Validate on every keystroke
- Conditionally prevent input (e.g., only numbers)
- Transform input (e.g., uppercase, format phone number)
- Need value for derived state (character count, search filtering)
- Form submission needs current values at any time

---

## Uncontrolled Components

### Interview-Ready Definition

An uncontrolled component lets the **DOM hold the value**. React doesn't track it on every change — you read it when needed via a ref.

### Implementation

```jsx
function UncontrolledInput() {
  const inputRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log('Value:', inputRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="initial" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### The Flow
1. User types "a" → DOM updates the input directly (React doesn't know)
2. On submit → you read `ref.current.value` from the DOM

**Note:** Use `defaultValue` (not `value`) for uncontrolled inputs. `value` without `onChange` makes it read-only.

### When to Use Uncontrolled
- Simple forms where you only need value on submit
- File inputs (`<input type="file" />` — ALWAYS uncontrolled)
- Integration with non-React libraries
- Performance-critical forms with many fields (avoids re-render per keystroke)

---

## Comparison Table

| | Controlled | Uncontrolled |
|--|-----------|-------------|
| Source of truth | React state | DOM |
| Value access | `state` variable (always available) | `ref.current.value` (read on demand) |
| Re-renders | Every keystroke (onChange → setState) | None until you read the ref |
| Validation | Real-time (on every change) | On submit only |
| Input transformation | Easy (modify in onChange) | Hard (need DOM manipulation) |
| Performance | More re-renders (usually fine) | Fewer re-renders |
| File inputs | ❌ Not possible | ✅ Required |
| Default value | `value={state}` | `defaultValue="..."` |

---

## Multi-Step Form with Validation (Interview Pattern)

### Architecture

```jsx
function MultiStepForm() {
  const [step, setStep] = useState(1);
  const [formData, setFormData] = useState({
    // Step 1: Personal
    name: '',
    email: '',
    // Step 2: Address
    street: '',
    city: '',
    zip: '',
    // Step 3: Payment
    cardNumber: '',
    expiry: '',
  });
  const [errors, setErrors] = useState({});

  function updateField(field, value) {
    setFormData(prev => ({ ...prev, [field]: value }));
    // Clear error when user starts typing
    if (errors[field]) {
      setErrors(prev => ({ ...prev, [field]: '' }));
    }
  }

  function validateStep(stepNumber) {
    const newErrors = {};

    if (stepNumber === 1) {
      if (!formData.name.trim()) newErrors.name = 'Name is required';
      if (!formData.email.includes('@')) newErrors.email = 'Valid email required';
    }
    if (stepNumber === 2) {
      if (!formData.street.trim()) newErrors.street = 'Street is required';
      if (!formData.city.trim()) newErrors.city = 'City is required';
      if (!/^\d{5,6}$/.test(formData.zip)) newErrors.zip = 'Valid ZIP required';
    }
    if (stepNumber === 3) {
      if (!/^\d{16}$/.test(formData.cardNumber.replace(/\s/g, '')))
        newErrors.cardNumber = 'Valid card number required';
      if (!/^\d{2}\/\d{2}$/.test(formData.expiry))
        newErrors.expiry = 'Format: MM/YY';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  }

  function handleNext() {
    if (validateStep(step)) {
      setStep(s => s + 1);
    }
  }

  function handleBack() {
    setStep(s => s - 1);
  }

  function handleSubmit() {
    if (validateStep(step)) {
      console.log('Submitting:', formData);
    }
  }

  return (
    <div>
      <ProgressBar currentStep={step} totalSteps={4} />

      {step === 1 && <PersonalInfoStep data={formData} errors={errors} onChange={updateField} />}
      {step === 2 && <AddressStep data={formData} errors={errors} onChange={updateField} />}
      {step === 3 && <PaymentStep data={formData} errors={errors} onChange={updateField} />}
      {step === 4 && <ReviewStep data={formData} />}

      <div className="buttons">
        {step > 1 && <button onClick={handleBack}>Back</button>}
        {step < 4 && <button onClick={handleNext}>Next</button>}
        {step === 4 && <button onClick={handleSubmit}>Submit</button>}
      </div>
    </div>
  );
}
```

### Reusable Form Field Component

```jsx
function FormField({ label, name, value, error, onChange, type = 'text' }) {
  return (
    <div className="form-field">
      <label htmlFor={name}>{label}</label>
      <input
        id={name}
        type={type}
        value={value}
        onChange={e => onChange(name, e.target.value)}
        className={error ? 'input-error' : ''}
        aria-invalid={!!error}
        aria-describedby={error ? `${name}-error` : undefined}
      />
      {error && (
        <span id={`${name}-error`} className="error" role="alert">
          {error}
        </span>
      )}
    </div>
  );
}
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| Single `formData` state object | Data persists when going back between steps |
| Validation per step | Can't proceed without valid current step |
| Clear errors on typing | Better UX than showing stale errors |
| `aria-invalid`, `aria-describedby` | Accessibility — screen readers announce errors |
| `role="alert"` on error messages | Screen readers announce new errors immediately |

---

## React Hook Form vs Formik

| | React Hook Form | Formik |
|--|----------------|--------|
| Approach | **Uncontrolled** (refs internally) | **Controlled** (state internally) |
| Re-renders | Minimal — only on submit/error | Every keystroke (entire form) |
| Bundle size | ~9KB | ~44KB |
| Performance | ✅ Excellent (large forms) | ⚠️ Can be slow (many fields) |
| API style | `register` + refs | `Field` components + state |
| Validation | Resolver-based (Yup, Zod) | Built-in + Yup |
| Learning curve | Moderate | Easy |
| Best for | Performance-critical, large forms | Simple forms, quick setup |

### React Hook Form Example

```jsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Invalid email'),
  age: z.number().min(18, 'Must be 18+'),
});

function SignupForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm({
    resolver: zodResolver(schema),
  });

  async function onSubmit(data) {
    await api.signup(data);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} placeholder="Name" />
      {errors.name && <span>{errors.name.message}</span>}

      <input {...register('email')} placeholder="Email" />
      {errors.email && <span>{errors.email.message}</span>}

      <input {...register('age', { valueAsNumber: true })} placeholder="Age" type="number" />
      {errors.age && <span>{errors.age.message}</span>}

      <button disabled={isSubmitting}>
        {isSubmitting ? 'Submitting...' : 'Sign Up'}
      </button>
    </form>
  );
}
```

**Why React Hook Form is faster:** Uses uncontrolled inputs internally (refs). Typing doesn't trigger React re-renders. Only validation errors and submission trigger re-renders. For 50+ fields, this is a massive difference.

---

## Validation Strategies

| Strategy | When it runs | UX | Use when |
|----------|-------------|-----|----------|
| On submit | User clicks submit | Shows all errors at once | Simple forms |
| On blur | User leaves a field | Immediate feedback per field | Most forms |
| On change | Every keystroke | Real-time (can be annoying) | Search, character limits |
| **Hybrid** | On blur first, then on change after first error | **Best UX** | Production forms |

### Hybrid Validation (Best Practice)

```jsx
function useFieldValidation(validate) {
  const [error, setError] = useState('');
  const [touched, setTouched] = useState(false);

  function handleBlur(value) {
    setTouched(true);
    setError(validate(value));
  }

  function handleChange(value) {
    // Only validate on change AFTER field has been touched (blurred once)
    if (touched) {
      setError(validate(value));
    }
  }

  return { error, handleBlur, handleChange };
}
```

**Why hybrid is best:**
- User doesn't see errors while still typing (not annoying)
- Error appears when they leave the field (on blur)
- Once error is shown, it clears immediately as they fix it (on change)
- This is what users expect from modern forms

---

## Interview Q&A

**Q: What's the difference between controlled and uncontrolled components?**

**Ideal Answer:**

"In a controlled component, React state is the single source of truth for the input value. Every change goes through an onChange handler that updates state, and the input always reflects the current state. This gives you full control — you can validate, transform, or reject input on every keystroke.

In an uncontrolled component, the DOM holds the value. React doesn't track changes — you read the value when needed using a ref. This means fewer re-renders (no setState on every keystroke) but less control over the input.

I use controlled for most forms because I need real-time validation and input transformation. I use uncontrolled for file inputs (which can't be controlled), simple forms where I only need the value on submit, and performance-critical scenarios with many fields — or I use React Hook Form which manages uncontrolled inputs internally."

---

**Q: How would you build a multi-step form?**

**Ideal Answer:**

"I'd use a single state object for all form data across steps, a step counter, and per-step validation.

The key decisions are:
1. Single formData state — so data persists when navigating back
2. Validate only the current step before allowing 'Next'
3. Clear field errors when the user starts typing (better UX)
4. A review step at the end showing all data before submission
5. Accessible error messages with aria-invalid and aria-describedby

For the component structure, I'd have a parent managing state and step logic, with each step as a separate component receiving data, errors, and an onChange callback. A reusable FormField component handles the label, input, and error display pattern."

---

**Q: When would you choose React Hook Form over Formik?**

**Ideal Answer:**

"React Hook Form for performance-critical or large forms. It uses uncontrolled inputs internally, so typing doesn't trigger re-renders — only validation and submission do. It's also 5x smaller in bundle size.

Formik for simple forms where the controlled approach is fine and you want a straightforward API. It re-renders on every keystroke, which is acceptable for small forms but becomes a problem with 20+ fields.

In practice, I default to React Hook Form for new projects because it handles both simple and complex cases well, has excellent TypeScript support, and integrates cleanly with Zod for schema validation."

---

*Back to: [Day 6 Summary](./summary.md)*
