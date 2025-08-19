# 💻 Coding Interview Preparation

## 🎯 Tujuan
- Menguasai teknik coding interview untuk frontend
- Mampu menyelesaikan coding challenges dengan efisien
- Berkomunikasi dengan jelas saat coding
- Menangani berbagai jenis masalah coding

## 🗣️ Coding Interview Communication

### Opening the Interview
- **"Hi, I'm ready to start the coding challenge."**
- **"I'll think out loud as I work through this problem."**
- **"Let me make sure I understand the requirements correctly."**
- **"I'll start by breaking down the problem into smaller parts."**

### Asking Clarifying Questions
- **"What should the function return if the input is empty?"**
- **"Are we assuming the input is always valid?"**
- **"Should we handle edge cases like null or undefined?"**
- **"What's the expected time complexity?"**
- **"Can I use built-in methods or should I implement from scratch?"**

### Explaining Your Approach
- **"I'll use a hash map to store the frequency of each element."**
- **"This approach has O(n) time complexity and O(n) space complexity."**
- **"I'm using a two-pointer technique to solve this efficiently."**
- **"Let me walk through an example to make sure this works."**

## 🧮 Common Frontend Coding Problems

### Array Manipulation
```javascript
// Problem: Find the most frequent element in an array
function findMostFrequent(arr) {
    const frequency = {};
    let maxFreq = 0;
    let mostFrequent = null;
    
    for (let num of arr) {
        frequency[num] = (frequency[num] || 0) + 1;
        if (frequency[num] > maxFreq) {
            maxFreq = frequency[num];
            mostFrequent = num;
        }
    }
    
    return mostFrequent;
}
```

### String Problems
```javascript
// Problem: Check if a string is a palindrome
function isPalindrome(str) {
    const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
    return cleaned === cleaned.split('').reverse().join('');
}

// Problem: Find the longest substring without repeating characters
function longestSubstring(s) {
    const seen = new Set();
    let maxLength = 0;
    let start = 0;
    
    for (let end = 0; end < s.length; end++) {
        while (seen.has(s[end])) {
            seen.delete(s[start]);
            start++;
        }
        seen.add(s[end]);
        maxLength = Math.max(maxLength, end - start + 1);
    }
    
    return maxLength;
}
```

### DOM Manipulation
```javascript
// Problem: Create a function that toggles a class on click
function createToggleButton(elementId, className) {
    const element = document.getElementById(elementId);
    if (!element) return;
    
    element.addEventListener('click', () => {
        element.classList.toggle(className);
    });
}

// Problem: Implement a simple counter component
function createCounter() {
    let count = 0;
    const container = document.createElement('div');
    
    const display = document.createElement('span');
    display.textContent = count;
    
    const incrementBtn = document.createElement('button');
    incrementBtn.textContent = '+';
    incrementBtn.onclick = () => {
        count++;
        display.textContent = count;
    };
    
    const decrementBtn = document.createElement('button');
    decrementBtn.textContent = '-';
    decrementBtn.onclick = () => {
        count--;
        display.textContent = count;
    };
    
    container.appendChild(decrementBtn);
    container.appendChild(display);
    container.appendChild(incrementBtn);
    
    return container;
}
```

## ⚛️ React-Specific Problems

### Component Implementation
```javascript
// Problem: Create a reusable Button component
const Button = ({ 
    children, 
    onClick, 
    variant = 'primary', 
    disabled = false,
    className = '' 
}) => {
    const baseClasses = 'px-4 py-2 rounded font-medium transition-colors';
    const variantClasses = {
        primary: 'bg-blue-500 text-white hover:bg-blue-600',
        secondary: 'bg-gray-500 text-white hover:bg-gray-600',
        danger: 'bg-red-500 text-white hover:bg-red-600'
    };
    
    return (
        <button
            className={`${baseClasses} ${variantClasses[variant]} ${className}`}
            onClick={onClick}
            disabled={disabled}
        >
            {children}
        </button>
    );
};
```

### Custom Hooks
```javascript
// Problem: Create a custom hook for form handling
function useForm(initialValues = {}) {
    const [values, setValues] = useState(initialValues);
    const [errors, setErrors] = useState({});
    
    const handleChange = (name, value) => {
        setValues(prev => ({ ...prev, [name]: value }));
        // Clear error when user starts typing
        if (errors[name]) {
            setErrors(prev => ({ ...prev, [name]: '' }));
        }
    };
    
    const handleSubmit = (onSubmit) => (e) => {
        e.preventDefault();
        onSubmit(values);
    };
    
    const setError = (name, message) => {
        setErrors(prev => ({ ...prev, [name]: message }));
    };
    
    return { values, errors, handleChange, handleSubmit, setError };
}
```

### State Management
```javascript
// Problem: Implement a simple state management solution
class SimpleStore {
    constructor(initialState = {}) {
        this.state = initialState;
        this.listeners = [];
    }
    
    getState() {
        return this.state;
    }
    
    setState(newState) {
        this.state = { ...this.state, ...newState };
        this.listeners.forEach(listener => listener(this.state));
    }
    
    subscribe(listener) {
        this.listeners.push(listener);
        return () => {
            this.listeners = this.listeners.filter(l => l !== listener);
        };
    }
}
```

## 🎨 CSS & Styling Problems

### Layout Challenges
```css
/* Problem: Create a responsive grid layout */
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 20px;
}

/* Problem: Center an element both horizontally and vertically */
.centered {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

/* Problem: Create a sticky header */
.sticky-header {
    position: sticky;
    top: 0;
    background: white;
    z-index: 100;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
```

### Responsive Design
```css
/* Problem: Create a mobile-first responsive design */
.container {
    width: 100%;
    padding: 10px;
}

@media (min-width: 768px) {
    .container {
        max-width: 750px;
        margin: 0 auto;
        padding: 20px;
    }
}

@media (min-width: 1024px) {
    .container {
        max-width: 1000px;
    }
}
```

## 🧪 Testing Problems

### Unit Testing
```javascript
// Problem: Write tests for a utility function
function capitalize(str) {
    if (!str) return '';
    return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();
}

// Tests
describe('capitalize', () => {
    test('should capitalize first letter', () => {
        expect(capitalize('hello')).toBe('Hello');
    });
    
    test('should handle empty string', () => {
        expect(capitalize('')).toBe('');
    });
    
    test('should handle null/undefined', () => {
        expect(capitalize(null)).toBe('');
        expect(capitalize(undefined)).toBe('');
    });
    
    test('should handle already capitalized', () => {
        expect(capitalize('WORLD')).toBe('World');
    });
});
```

### Component Testing
```javascript
// Problem: Test a React component
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

describe('Button Component', () => {
    test('renders with correct text', () => {
        render(<Button>Click me</Button>);
        expect(screen.getByText('Click me')).toBeInTheDocument();
    });
    
    test('calls onClick when clicked', () => {
        const handleClick = jest.fn();
        render(<Button onClick={handleClick}>Click me</Button>);
        
        fireEvent.click(screen.getByText('Click me'));
        expect(handleClick).toHaveBeenCalledTimes(1);
    });
    
    test('is disabled when disabled prop is true', () => {
        render(<Button disabled>Click me</Button>);
        expect(screen.getByText('Click me')).toBeDisabled();
    });
});
```

## 🚀 Performance Optimization Problems

### Memoization
```javascript
// Problem: Implement a memoization function
function memoize(fn) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        if (cache.has(key)) {
            return cache.get(key);
        }
        
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

// Usage example
const expensiveCalculation = memoize((n) => {
    console.log('Computing...');
    return n * 2;
});
```

### Debouncing
```javascript
// Problem: Implement a debounce function
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => {
            func.apply(this, args);
        }, delay);
    };
}

// Usage example
const debouncedSearch = debounce((query) => {
    // Perform search API call
    console.log('Searching for:', query);
}, 300);
```

## 🗣️ Problem-Solving Framework

### 1. Understand the Problem
- **Read the problem carefully**
- **Ask clarifying questions**
- **Identify input/output requirements**
- **Consider edge cases**

### 2. Plan Your Approach
- **Break down the problem**
- **Choose appropriate data structures**
- **Consider time/space complexity**
- **Think about edge cases**

### 3. Implement the Solution
- **Write clean, readable code**
- **Use meaningful variable names**
- **Add comments for complex logic**
- **Test with examples**

### 4. Test and Optimize
- **Test with various inputs**
- **Check edge cases**
- **Analyze time/space complexity**
- **Look for optimization opportunities**

## 📝 Common Interview Questions

### Easy Level
1. **Reverse a string**
2. **Find the maximum number in an array**
3. **Check if a number is even or odd**
4. **Calculate the sum of an array**
5. **Count the frequency of elements**

### Medium Level
1. **Find the longest substring without repeating characters**
2. **Implement a stack using arrays**
3. **Check if two strings are anagrams**
4. **Find the missing number in an array**
5. **Implement a debounce function**

### Hard Level
1. **Implement a LRU cache**
2. **Find the longest palindromic substring**
3. **Implement a promise from scratch**
4. **Create a virtual scrolling component**
5. **Implement a state management system**

## 🎯 Tips for Success

### Before the Interview
- **Practice coding problems regularly**
- **Review fundamental algorithms**
- **Understand time/space complexity**
- **Practice explaining your code**

### During the Interview
- **Think out loud**
- **Ask clarifying questions**
- **Start with a simple solution**
- **Optimize when possible**
- **Test your code**

### After the Interview
- **Reflect on your performance**
- **Identify areas for improvement**
- **Practice similar problems**
- **Learn from feedback**

---

**Tips: Practice coding problems daily and focus on explaining your thought process clearly. Remember, communication is as important as coding skills! 🚀**
