# HubSpot Deployment Guide for Profit Stream Diagnostic

## 📋 Overview

This guide walks you through deploying the Profit Stream Diagnostic to HubSpot with full form integration and analytics tracking.

---

## 🚀 Quick Start (5 Minutes)

### Step 1: Create HubSpot Form
1. Go to **Marketing → Lead Capture → Forms**
2. Click **Create form** → Choose "Embedded form"
3. Name it: "Profit Stream Diagnostic - Email Capture"
4. Add these fields:
   - **Email** (required, default field)
   - **Diagnostic Result** (single-line text, create new)
   - **Archetype Name** (single-line text, create new)
   - **Starting Point** (single-line text, create new)
5. Under **Options** tab:
   - Set "What should happen after a visitor submits this form?" to "Display a thank you message"
   - Message: "Thank you! Processing your results..."
6. Click **Publish**
7. **SAVE YOUR FORM ID** from the URL (e.g., `forms/12345678` → Form ID is `12345678`)

### Step 2: Get Your Portal ID
1. Go to **Settings** (gear icon) → **Account Setup** → **Account Defaults**
2. Find your **Hub ID** or **Portal ID**
3. **SAVE THIS NUMBER**

### Step 3: Configure the Diagnostic File
1. Open `profit-streams-diagnostic-hubspot.html`
2. Find the configuration section (around line 25-30):
```javascript
const HUBSPOT_CONFIG = {
    PORTAL_ID: 'YOUR_PORTAL_ID',  // Replace with your number
    FORM_ID: 'YOUR_FORM_ID',      // Replace with your number
    ENABLED: false                 // Change to true
};
```
3. Replace the values:
   - `YOUR_PORTAL_ID` → Your actual Portal ID
   - `YOUR_FORM_ID` → Your actual Form ID  
   - `false` → `true`
4. Save the file

### Step 4: Deploy to HubSpot
1. Go to **Marketing → Website → Landing Pages**
2. Click **Create** → Choose a template (or blank)
3. Name it: "Profit Stream Diagnostic"
4. In the page editor:
   - Delete all default content
   - Add a **Custom HTML module**
   - Copy the ENTIRE contents of `profit-streams-diagnostic-hubspot.html`
   - Paste into the Custom HTML module
   - Click **Apply**
5. Configure page settings:
   - Page URL: `/profit-stream-diagnostic`
   - Page title: "Profit Stream Diagnostic - Free Assessment"
   - Meta description: "Discover your product team's monetization pattern and get a personalized 5-step roadmap to improve it."
6. (Optional) Under **Advanced options**:
   - Uncheck "Show header" if you want full-screen app
   - Uncheck "Show footer"
7. Click **Publish**

### Step 5: Test It
1. Open your published page
2. Complete the diagnostic
3. Submit your email at the end
4. Check HubSpot:
   - Go to **Contacts** → Find the new contact
   - Verify the diagnostic result fields are populated
   - Check **Activities** to see form submission

---

## 📊 What Gets Tracked

### Form Submissions
When someone submits their email:
- **Email address**
- **Diagnostic Result**: "Cost-Driven", "Market-Driven", etc.
- **Archetype Name**: "The Cost Guardian", etc.
- **Starting Point**: "Value Exchange Definition", etc.

### Behavioral Events (via HubSpot tracking code)
If HubSpot tracking code is on your page:
- `profit_stream_diagnostic_started` - When someone clicks "Start"
- `profit_stream_email_submitted` - When email is captured
- `profit_stream_diagnostic_completed` - When results are shown

---

## 🔧 Customization Options

### Change Button Color
Find the `.btn-primary` CSS (around line 250):
```css
.btn-primary {
    background: #3b82f6;  /* Change this color */
    color: white;
}
```

### Change Accent Color
Find these lines and change `#3b82f6` to your brand color:
- Line 85: `.progress-fill { background: #3b82f6; }`
- Line 250: `.btn-primary { background: #3b82f6; }`
- Line 500: `.rank-number-outside { background: #3b82f6; }`
- etc.

### Add Your Logo
In the header section (around line 1500), add:
```html
<div className="header">
    <img src="YOUR_LOGO_URL" alt="Logo" style={{maxHeight: '40px', marginBottom: '15px'}} />
    <h1>Profit Stream Diagnostic™</h1>
    ...
```

### Change Thank You Page
After form submission, redirect to custom page:
```javascript
// Find the handleEmailSubmit function (around line 1950)
if (response.ok) {
    // Add this line:
    window.location.href = '/thank-you-diagnostic';
    // Or keep existing: proceedToResults();
}
```

---

## 🎯 Setting Up Workflows

### Auto-Email Results to User
1. Go to **Automation → Workflows**
2. Create workflow: "Diagnostic Results Email"
3. Trigger: Form submission (your diagnostic form)
4. Action: Send email
5. Email content:
```
Subject: Your Profit Stream Diagnostic Results - {{contact.diagnostic_result}}

Hi {{contact.firstname}},

Your product team's dominant monetization pattern is: {{contact.archetype_name}}

Your starting point on the Profit Stream Canvas: {{contact.starting_point}}

[Link back to results or downloadable PDF]
```

### Segment by Result Type
1. Go to **Contacts → Lists**
2. Create active list: "Diagnostic - Cost-Driven"
3. Filter: Diagnostic Result is exactly "Cost-Driven"
4. Repeat for other patterns

### Trigger Follow-Up Sequences
Create separate workflows for each pattern:
- **Cost-Driven leads** → Email series about value-based pricing
- **Market-Driven leads** → Content about segmentation
- **Value-Driven leads** → ROI articulation resources
- etc.

---

## 📈 Analytics & Reporting

### Create Dashboard
1. Go to **Reports → Dashboards**
2. Create new dashboard: "Profit Stream Diagnostic"
3. Add reports:
   - Form submissions by date
   - Breakdown by diagnostic result
   - Email vs skip rate
   - Completion rate
   - Traffic sources

### Track Conversion Events
1. Set up goals in HubSpot
2. Track these events:
   - Started diagnostic
   - Completed all questions
   - Submitted email
   - Viewed results

---

## 🐛 Troubleshooting

### Email Submissions Not Showing in HubSpot
**Check:**
- Portal ID is correct (no spaces, quotes, or extra characters)
- Form ID is correct
- `ENABLED: true` is set
- Form fields match exactly: `email`, `diagnostic_result`, `archetype_name`, `starting_point`
- Check browser console for errors (F12)
- Check Network tab for failed API calls

**Common Issues:**
- CORS errors → HubSpot form settings, enable cross-domain posting
- 404 errors → Portal ID or Form ID is wrong
- 403 errors → Form is not published or has restrictions

### App Not Loading
- Make sure you copied the ENTIRE file (including `<html>` tags)
- Check for JavaScript errors in console
- Ensure React CDN links are accessible
- Try in incognito mode (could be browser extension blocking)

### Drag and Drop Not Working on Mobile
- This is expected on some touch devices
- Users can still complete by tapping/selecting
- Consider fallback: dropdown selectors for mobile

### Results Not Calculating Correctly
- Check localStorage in browser DevTools
- Verify all 7 questions were answered
- Try "Run New Diagnostic" to reset

---

## 🔒 Privacy & Compliance

### GDPR Compliance
Add to email capture screen:
```html
<p style={{fontSize: '12px', color: '#718096', marginTop: '15px'}}>
    By submitting, you agree to receive emails from us about your results. 
    You can unsubscribe at any time. <a href="/privacy-policy">Privacy Policy</a>
</p>
```

### Data Retention
Configure in HubSpot:
- Settings → Data Management → Privacy & Consent
- Set retention policies
- Add opt-out options

---

## 📱 Mobile Optimization

The diagnostic is fully responsive, but test these:
- Landing page cards (should stack)
- Question text readability
- Button tap targets (minimum 44x44px)
- Drag-and-drop on touch screens
- Email input on mobile keyboards

---

## 🚦 Going Live Checklist

- [ ] Portal ID and Form ID configured
- [ ] `ENABLED: true` is set
- [ ] Tested form submission (check HubSpot contacts)
- [ ] Page published with SEO settings
- [ ] Tested on desktop
- [ ] Tested on mobile
- [ ] Tested all 7 questions
- [ ] Tested email capture (both submit and skip)
- [ ] Verified HubSpot tracking events
- [ ] Set up workflow automation
- [ ] Created dashboard for tracking
- [ ] Added to main website navigation (if applicable)
- [ ] Shared with team for feedback

---

## 💡 Advanced Features

### A/B Test Landing Copy
Create 2 versions of the landing page:
- Version A: Current copy
- Version B: Alternative headline/benefits
Use HubSpot's A/B testing feature

### Add Chatbot Trigger
If someone abandons (doesn't complete):
```javascript
// Add to landing screen
setTimeout(() => {
    if (window.HubSpotConversations) {
        window.HubSpotConversations.widget.open();
    }
}, 30000); // 30 seconds
```

### Create PDF Results
Generate downloadable PDF:
1. Set up workflow
2. Trigger: Form submission
3. Action: Send personalized PDF based on diagnostic result
4. Use HubSpot Documents or external service

---

## 📞 Support

If you need help:
1. Check HubSpot Community Forums
2. Contact HubSpot Support (include Portal ID, Form ID)
3. Check browser console for specific error messages
4. Review this guide's troubleshooting section

---

## 📝 Next Steps

After deploying:
1. **Monitor for 1 week** - Check completion rates, drop-offs
2. **Review contact data** - Are fields populating correctly?
3. **Set up automation** - Email sequences, lists, workflows
4. **Add to marketing** - Promote in emails, social, website
5. **Iterate** - Use data to improve the diagnostic

---

**Ready to deploy?** Follow steps 1-5 above and you'll be live in minutes!
