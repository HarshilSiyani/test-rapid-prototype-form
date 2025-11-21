# Rapid Prototyping Event - Feedback Form

A formal and elegant feedback form for collecting attendee responses from the Rapid Prototyping event.

## Features

- **Mandatory Fields**: First name, last name, and email
- **Rating System**: 1-10 rating scale for event experience
- **Free Text Feedback**: Open-ended feedback area
- **Strategy Session Interest**: Optional checkbox for follow-up contact
- **Automatic Email Delivery**: Submissions sent to harshillalji@gmail.com
- **LinkedIn Redirect**: Automatically redirects to https://www.linkedin.com/in/hsiyani/ after submission
- **Responsive Design**: Works perfectly on all devices
- **Elegant Styling**: Professional purple gradient theme

## How to Use

1. Open `index.html` in a web browser
2. Fill out the form
3. Click "Submit Feedback"
4. Responses are automatically emailed to you

## Important: First-Time Setup

When you submit the form for the **first time**, FormSubmit will send a verification email to **harshillalji@gmail.com**. You need to click the confirmation link in that email to activate the form. After this one-time verification, all future submissions will be sent directly to your email without any additional steps.

## Email Service

This form uses [FormSubmit](https://formsubmit.co/), a free service that handles form submissions without requiring a backend. Each submission will be sent to your email with:
- Subject: "New Rapid Prototyping Event Feedback"
- All form fields in a clean table format
- No captcha for better user experience

## Deployment

To make this form accessible to attendees, you can:

1. **GitHub Pages** (Free):
   - Push this repository to GitHub
   - Enable GitHub Pages in repository settings
   - Access via: `https://yourusername.github.io/repo-name`

2. **Netlify** (Free):
   - Drag and drop the folder to Netlify
   - Get instant deployment with HTTPS

3. **Vercel** (Free):
   - Connect repository or upload files
   - Automatic deployment

4. **Any Web Host**:
   - Upload files via FTP
   - Access via your domain

## Files

- `index.html` - Main form structure
- `styles.css` - Elegant styling and responsive design
- `README.md` - Documentation

## Customization

To change the email recipient, edit line 16 in `index.html`:
```html
<form id="feedbackForm" action="https://formsubmit.co/your-email@example.com" method="POST">
```

To change the LinkedIn redirect, edit line 18 in `index.html`:
```html
<input type="hidden" name="_next" value="https://www.linkedin.com/in/your-profile/">
```
