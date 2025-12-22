# Lesson 9: Forms + Interactivity

**Duration**: 3 hours
**Difficulty**: Intermediate

## Learning Objectives
- [ ] Create semantic HTML forms
- [ ] Style form inputs with CSS
- [ ] Understand form validation (HTML5)
- [ ] Integrate with Formspree for contact forms
- [ ] Add focus states and accessibility
- [ ] Handle form submission without backend

## Part 1: Theory (30 minutes)

### HTML Form Structure
```html
<form action="/submit" method="POST">
  <label for="name">Name</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="message">Message</label>
  <textarea id="message" name="message" rows="5" required></textarea>

  <button type="submit">Send Message</button>
</form>
```

### Form Input Types
```html
<input type="text">        <!-- Plain text -->
<input type="email">       <!-- Email with validation -->
<input type="tel">         <!-- Phone number -->
<input type="number">      <!-- Numeric input -->
<input type="date">        <!-- Date picker -->
<input type="url">         <!-- URL with validation -->
<input type="password">    <!-- Password (hidden) -->
```

### HTML5 Validation Attributes
```html
<input type="text" required>                    <!-- Required field -->
<input type="email" required>                   <!-- Email format -->
<input type="text" minlength="3" maxlength="50"> <!-- Length limits -->
<input type="number" min="1" max="100">         <!-- Number range -->
<input type="text" pattern="[A-Za-z]+">         <!-- Regex pattern -->
```

### Formspree Integration
Free form backend service (no coding required):
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  <label for="email">Your email:</label>
  <input type="email" name="email" required>

  <label for="message">Message:</label>
  <textarea name="message" required></textarea>

  <button type="submit">Send</button>
</form>
```

## Part 2: Practice (2 hours)

### Task 1: Create Contact Form HTML (30 min)
Add a contact section to your portfolio:

```html
<section id="contact">
  <h2>Get In Touch</h2>
  <p>Have a question or want to work together? Send me a message!</p>

  <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="contact-form">
    <div class="form-group">
      <label for="name">Name</label>
      <input
        type="text"
        id="name"
        name="name"
        placeholder="John Doe"
        required
        minlength="2"
      >
    </div>

    <div class="form-group">
      <label for="email">Email</label>
      <input
        type="email"
        id="email"
        name="email"
        placeholder="john@example.com"
        required
      >
    </div>

    <div class="form-group">
      <label for="subject">Subject</label>
      <input
        type="text"
        id="subject"
        name="subject"
        placeholder="Project Inquiry"
        required
      >
    </div>

    <div class="form-group">
      <label for="message">Message</label>
      <textarea
        id="message"
        name="message"
        rows="6"
        placeholder="Your message here..."
        required
        minlength="10"
      ></textarea>
    </div>

    <button type="submit" class="submit-btn">Send Message</button>
  </form>
</section>
```

### Task 2: Style the Form (45 min)
Create beautiful, accessible form styles:

```css
/* Contact Form */
.contact-form {
  max-width: 600px;
  margin: 30px auto 0;
}

.form-group {
  margin-bottom: 24px;
}

.form-group label {
  display: block;
  color: var(--primary-color);
  font-weight: 600;
  margin-bottom: 8px;
  font-size: 16px;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px 16px;
  background-color: var(--bg-elevated);
  border: 2px solid var(--border-color);
  border-radius: 8px;
  color: var(--text-primary);
  font-family: inherit;
  font-size: 16px;
  transition: all var(--transition-speed) ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.1);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: var(--text-muted);
}

/* Submit button */
.submit-btn {
  width: 100%;
  padding: 14px 32px;
  background-color: var(--primary-color);
  color: var(--bg-dark);
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-speed) ease;
  box-shadow: 0 4px 6px rgba(56, 189, 248, 0.2);
}

.submit-btn:hover {
  background-color: #0ea5e9;
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(56, 189, 248, 0.3);
}

.submit-btn:active {
  transform: translateY(0);
}
```

### Task 3: Add Validation States (30 min)
Style valid and invalid states:

```css
/* Valid state */
.form-group input:valid,
.form-group textarea:valid {
  border-color: #22c55e;
}

/* Invalid state (only when touched) */
.form-group input:invalid:not(:placeholder-shown),
.form-group textarea:invalid:not(:placeholder-shown) {
  border-color: #ef4444;
}

/* Focus states for accessibility */
.form-group input:focus-visible,
.form-group textarea:focus-visible {
  outline: 2px solid var(--primary-color);
  outline-offset: 2px;
}
```

### Task 4: Set Up Formspree (15 min)
1. Go to https://formspree.io/
2. Sign up for free account
3. Create new form
4. Copy your form ID
5. Replace `YOUR_FORM_ID` in the form action
6. Test by submitting the form

Example:
```html
<form action="https://formspree.io/f/xpzvnqyw" method="POST">
  <!-- Your form fields -->
</form>
```

### Task 5: Add Loading State (Optional)
Create visual feedback during submission:

```css
/* Loading state */
.submit-btn.loading {
  background-color: #64748b;
  cursor: not-allowed;
  position: relative;
}

.submit-btn.loading::after {
  content: "Sending...";
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}
```

## Part 3: Accessibility Best Practices (15 minutes)

### Label Association
Always associate labels with inputs:
```html
<!-- Good: explicit association -->
<label for="email">Email</label>
<input type="email" id="email" name="email">

<!-- Also good: implicit association -->
<label>
  Email
  <input type="email" name="email">
</label>
```

### ARIA Attributes
```html
<input
  type="email"
  id="email"
  name="email"
  aria-required="true"
  aria-describedby="email-help"
>
<small id="email-help">We'll never share your email</small>
```

### Keyboard Navigation
Ensure all form elements are keyboard-accessible:
- Tab to navigate between fields
- Enter to submit
- Space to check checkboxes

## Review Checklist
- [ ] Contact form is properly structured with semantic HTML
- [ ] All inputs have associated labels
- [ ] Form validation works (required, email format, etc.)
- [ ] Form is styled with focus states
- [ ] Formspree integration is working
- [ ] Form is responsive on mobile
- [ ] Keyboard navigation works
- [ ] Form submission sends email successfully

## Testing Your Form
1. Fill out all fields correctly - should submit
2. Leave required fields empty - should show validation
3. Enter invalid email - should show validation
4. Submit successfully - should receive email
5. Test on mobile device
6. Test keyboard navigation (Tab, Enter)

## Next Lesson Preview
**Lesson 10**: Best practices, accessibility audit, and final polish

```bash
git checkout lesson-10
```
