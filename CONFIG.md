# AI Workstation - Advanced Configuration

## 🔧 Technical Details

### Browser Compatibility
- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### Local Storage
- Storage Key: `aiWorkstationData`
- Password Key: `aiWorkstationPassword`
- Data Format: JSON
- Browser Limit: ~5-10MB (sufficient for most use)

### Data Structure
```json
{
  "apiKeys": [
    {
      "name": "My OpenAI Key",
      "value": "sk-...",
      "type": "openai",
      "createdAt": "2024-01-01T12:00:00Z"
    }
  ],
  "services": [
    {
      "name": "GPT-4",
      "type": "openai",
      "apiKey": "My OpenAI Key",
      "createdAt": "2024-01-01T12:00:00Z"
    }
  ],
  "history": [
    {
      "service": "GPT-4",
      "prompt": "Hello!",
      "response": "Hi there!",
      "timestamp": "2024-01-01T12:00:00Z"
    }
  ]
}
```

## 🔐 Security Implementation

### Password Storage
- Master password stored in `localStorage` as plain text
- For production use, consider adding SHA-256 hashing:

```javascript
// Example: Add SHA-256 hashing to app.js
async function hashPassword(password) {
    const encoder = new TextEncoder();
    const data = encoder.encode(password);
    const hashBuffer = await crypto.subtle.digest('SHA-256', data);
    return Array.from(new Uint8Array(hashBuffer))
        .map(b => b.toString(16).padStart(2, '0'))
        .join('');
}
```

### API Key Security
- Never logged to console in production
- Never sent to external servers
- Stored only in browser localStorage
- Consider using a service worker to manage keys

## 🚀 Real API Integration

### OpenAI Integration Example
Replace `simulateAPICall()` in `app.js`:

```javascript
async function callOpenAIAPI(prompt, apiKey, model) {
    try {
        const response = await fetch('https://api.openai.com/v1/chat/completions', {
            method: 'POST',
            headers: {
                'Authorization': `Bearer ${apiKey}`,
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                model: model,
                messages: [
                    {
                        role: 'user',
                        content: prompt
                    }
                ],
                max_tokens: 2000
            })
        });

        const data = await response.json();
        
        if (data.error) {
            throw new Error(data.error.message);
        }

        return data.choices[0].message.content;
    } catch (error) {
        console.error('OpenAI API Error:', error);
        throw error;
    }
}
```

### Claude Integration Example
```javascript
async function callClaudeAPI(prompt, apiKey, model) {
    try {
        const response = await fetch('https://api.anthropic.com/v1/messages', {
            method: 'POST',
            headers: {
                'x-api-key': apiKey,
                'anthropic-version': '2023-06-01',
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                model: model || 'claude-3-sonnet-20240229',
                max_tokens: 2000,
                messages: [
                    {
                        role: 'user',
                        content: prompt
                    }
                ]
            })
        });

        const data = await response.json();
        return data.content[0].text;
    } catch (error) {
        console.error('Claude API Error:', error);
        throw error;
    }
}
```

## 📚 Adding Custom Model Support

### Example: Local Ollama Integration
```javascript
async function callOllamaAPI(prompt, endpoint, model) {
    try {
        const response = await fetch(`${endpoint}/api/generate`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                model: model,
                prompt: prompt,
                stream: false
            })
        });

        const data = await response.json();
        return data.response;
    } catch (error) {
        console.error('Ollama API Error:', error);
        throw error;
    }
}
```

## 🔄 CORS Considerations

Most AI APIs have CORS restrictions. Options:

### 1. Use a CORS Proxy (Development Only)
```javascript
const CORS_PROXY = 'https://cors-anywhere.herokuapp.com/';
const response = await fetch(CORS_PROXY + apiUrl, { ... });
```

### 2. Use Your Own Backend (Recommended)
Create a simple Node.js proxy that forwards requests.

### 3. Browser Extensions
Use a browser extension that adds CORS headers.

## 🌙 Dark/Light Mode Toggle

Add to `app.js`:
```javascript
function toggleTheme() {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('theme', document.body.classList.contains('dark-mode') ? 'dark' : 'light');
}

// Initialize theme on page load
window.addEventListener('DOMContentLoaded', () => {
    if (localStorage.getItem('theme') === 'dark') {
        document.body.classList.add('dark-mode');
    }
});
```

Add CSS:
```css
body.dark-mode {
    background: #1a1a1a;
    color: #e0e0e0;
}

body.dark-mode .modal-content {
    background: #2d2d2d;
    color: #e0e0e0;
}
```

## 📊 Analytics (Optional)

Track usage without privacy violations:
```javascript
function logEvent(event, data) {
    const events = JSON.parse(localStorage.getItem('events') || '[]');
    events.push({
        event,
        data,
        timestamp: new Date().toISOString()
    });
    localStorage.setItem('events', JSON.stringify(events));
}

// Usage
logEvent('prompt_sent', { service: 'GPT-4', promptLength: prompt.length });
```

## 🔔 Notifications

Add desktop notifications:
```javascript
function notify(title, options = {}) {
    if ('Notification' in window && Notification.permission === 'granted') {
        new Notification(title, options);
    }
}

// Request permission
if ('Notification' in window && Notification.permission === 'default') {
    Notification.requestPermission();
}

// Usage
notify('Response received!', {
    body: 'Your prompt has been answered',
    icon: '🤖'
});
```

## 🧹 Data Cleanup

Auto-delete old history:
```javascript
function cleanOldHistory(daysToKeep = 30) {
    const data = getData();
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - daysToKeep);
    
    data.history = data.history.filter(item => 
        new Date(item.timestamp) > cutoffDate
    );
    
    saveData(data);
}

// Run daily
setInterval(() => cleanOldHistory(30), 24 * 60 * 60 * 1000);
```

## 🚀 Deployment Options

### Option 1: GitHub Pages (Free)
Already configured! Just enable in Settings → Pages.

### Option 2: Netlify (Free)
1. Push to GitHub
2. Connect repo to Netlify
3. Auto-deploys on every push

### Option 3: Vercel (Free)
1. Push to GitHub
2. Connect to Vercel
3. Auto-deploys on every push

### Option 4: Self-Hosted
```bash
# Install Python simple server
python -m http.server 8000

# Or use Node.js
npx http-server
```

Then visit `http://localhost:8000`

## 📈 Performance Optimization

### Lazy Loading
```javascript
const images = new IntersectionObserver((entries, observer) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.src = entry.target.dataset.src;
            observer.unobserve(entry.target);
        }
    });
});

document.querySelectorAll('img[data-src]').forEach(img => images.observe(img));
```

### Service Workers (Offline Support)
Create `sw.js`:
```javascript
self.addEventListener('install', event => {
    event.waitUntil(
        caches.open('ai-workstation-v1').then(cache => {
            return cache.addAll([
                '/',
                '/index.html',
                '/styles.css',
                '/app.js'
            ]);
        })
    );
});
```

## 🧪 Testing

### Unit Testing
```javascript
// Test example
function testAuthentication() {
    localStorage.setItem('aiWorkstationPassword', 'testpass123');
    console.assert(authenticate('testpass123') === true, 'Auth failed');
}
```

### Integration Testing
Test the full workflow of adding API key → creating service → sending prompt

## 📱 Mobile Optimization

The app is already responsive, but you can enhance it:

1. Add viewport settings (already in HTML)
2. Touch-friendly buttons (already 48px+ minimum)
3. Mobile-first CSS (already implemented)
4. PWA support (optional):

```html
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#667eea">
```

## 🔗 Environment Variables

For sensitive data, consider using environment variables:
```javascript
const API_ENDPOINT = process.env.API_ENDPOINT || 'http://localhost:3000';
const API_KEY = process.env.API_KEY || '';
```

## 📖 API Documentation References

- [OpenAI API Docs](https://platform.openai.com/docs)
- [Anthropic Claude Docs](https://docs.anthropic.com)
- [Ollama Docs](https://github.com/ollama/ollama)

## 🆘 Debugging

Enable debug mode in browser console:
```javascript
window.DEBUG = true;

// Add logging
if (window.DEBUG) console.log('Data:', getData());
```

---

**Need help? Check README.md for basic setup!** 🚀
