# Exercise 19.1 - Introduction to Sass

## What is Sass?

Sass (Syntactically Awesome Style Sheets) is a CSS preprocessor that extends CSS with powerful features such as variables, nesting, mixins, functions, and inheritance.

---

## Advantages of Sass

### 1. Variables
Allows reuse of values throughout the stylesheet.

Example:

$primary-color: blue;

---

### 2. Nesting
Allows CSS selectors to be nested inside one another.

Example:

nav {
    ul {
        margin: 0;
    }
}

---

### 3. Mixins
Reusable blocks of CSS code.

Example:

@mixin button-style {
    padding: 10px;
    border-radius: 5px;
}

---

### 4. Inheritance
Share styles between selectors using @extend.

Example:

.message {
    border: 1px solid #ccc;
}

.success {
    @extend .message;
}

---

## Conclusion

Sass improves CSS maintainability, readability, and reusability, making frontend development faster and more organized.