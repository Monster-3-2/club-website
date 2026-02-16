# Stats O Locked - Club Website

A modern, responsive website for Stats O Locked technical club built with Python Flask. Everything in one file!

## 🚀 Quick Start

### Installation & Running

```bash
# Install Flask
pip install flask

# Run the website
python3 run_website.py
```

Open your browser: **http://localhost:5000**

That's it! 🎉

## ✨ Features

### Pages
- **🏠 Home** - Hero section, mission cards, upcoming events preview
- **ℹ️ About** - Club history, timeline (2020-2026), achievements
- **👥 Team** - Leadership, technical team, core members
- **📅 Events** - Filterable events (All, Workshops, Competitions, Seminars)
- **📧 Contact** - Contact form with validation

### Design
- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Modern gradient backgrounds
- ✅ Smooth animations and transitions
- ✅ Card-based layouts with hover effects
- ✅ Mobile hamburger menu
- ✅ Single Page Application (SPA)

### Technical
- ✅ RESTful API endpoints
- ✅ Event registration system
- ✅ Contact form submission
- ✅ Dynamic content loading
- ✅ JSON data exchange

## 📁 Project Structure

```
stats-o-locked-website/
├── run_website.py     # Complete standalone application (HTML, CSS, JS, Flask)
└── README.md          # This file
```

Everything is in **one file** for simplicity!

## 🔌 API Endpoints

```bash
# Get all events
curl http://localhost:5000/api/events

# Filter by category
curl http://localhost:5000/api/events?category=workshop

# Get team
curl http://localhost:5000/api/team

# Register for event
curl -X POST http://localhost:5000/api/register -H "Content-Type: application/json" -d '{"event_id": 1, "name": "John", "email": "john@example.com"}'

# Contact form
curl -X POST http://localhost:5000/api/contact -H "Content-Type: application/json" -d '{"name": "Jane", "email": "jane@example.com", "subject": "Hello", "message": "Great!"}'
```

## 🎨 Customization

### Update Events
Edit `EVENTS_DATA` (line 13):
```python
EVENTS_DATA = [
    {
        'id': 6,
        'title': 'Your New Event',
        'category': 'workshop',
        'date': '2026-07-15',
        'time': '2:00 PM',
        'description': 'Event description',
        'venue': 'Your Venue',
        'capacity': 100
    }
]
```

### Update Team Members
Edit `TEAM_DATA` (line 50):
```python
TEAM_DATA = {
    'leadership': [
        {
            'name': 'Your Name',
            'role': 'President',
            'email': 'president@stats_o_locked.edu',
            'linkedin': '#',
            'github': '#'
        }
    ]
}
```

### Change Colors
Edit CSS variables (line 96):
```css
:root {
    --primary: #6366f1;      /* Main color */
    --secondary: #8b5cf6;    /* Secondary color */
    --accent: #ec4899;       /* Accent color */
}
```

### Update Contact Info
Edit HTML contact section (around line 520):
```html
<p>stats_o_locked@university.edu</p>
<p>+91 1244217890</p>
<p>Room 601, Academic Block 1</p>
```

### Change Club Name
Edit line 241:
```html
<div class="logo" onclick="showPage('home')">🚀 Stats O Locked</div>
```

## 🔧 Troubleshooting

### Flask not found
```bash
pip install flask
# or
pip3 install flask
```

### Port 5000 already in use
Change port in last line:
```python
app.run(debug=True, host='0.0.0.0', port=5001)
```

### Permission denied
```bash
chmod +x run_website.py
python3 run_website.py
```

### Website not loading
- Try `http://127.0.0.1:5000` instead
- Check firewall settings
- Ensure port 5000 is not blocked

## 📱 Mobile Features

- ✅ Responsive navigation with hamburger menu
- ✅ Touch-friendly buttons (44px minimum)
- ✅ Flexible grid layouts
- ✅ Optimized font sizes
- ✅ Mobile-friendly forms

## 🌐 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers

## 🚀 Production Deployment

**Heroku**: Add `gunicorn` to requirements.txt, create Procfile with `web: gunicorn run_website:app`
**Railway/Render**: Connect repo, build with `pip install -r requirements.txt`, start with `gunicorn run_website:app`
**PythonAnywhere**: Upload file, install Flask, configure WSGI

## 💡 Tips

- All data is in-memory (use database for production)
- Debug mode enabled (disable in production)
- CORS not configured (add if needed for external APIs)
- No authentication (add if needed)

## 📊 Performance

- Single file = Fast deployment
- Embedded CSS/JS = No external dependencies
- Minimal assets = Quick loading
- SPA architecture = Smooth navigation

## 🎓 What's Inside

- **Flask**: Web framework
- **HTML5**: Structure
- **CSS3**: Modern styling with Grid, Flexbox, animations
- **JavaScript**: SPA routing, API calls, DOM manipulation
- **JSON**: Data format

## 🔒 Security Notes

For production:
- Add HTTPS
- Implement authentication
- Add CSRF protection
- Validate all inputs
- Use environment variables for secrets
- Add rate limiting
- Enable CORS properly
- Use a real database

## 📞 Support

- **Email**: stats_o_locked@university.edu
- **Phone**: +91 1244217890
- **Location**: Room 601, Academic Block 1

## 📝 License

Open source - Use freely for your club!

## 🎉 Quick Commands

```bash
# Start server
python3 run_website.py

# Test API
curl http://localhost:5000/api/events

# Stop server
Ctrl+C
```

---

**Built with ❤️ for Stats O Locked**

**Version**: 1.0.0 | **Last Updated**: 2026

