# Email Setup Guide for Decorwale Rahata Website

## Option 1: EmailJS (Recommended - Free & Easy)

EmailJS allows you to send emails directly from your website without a backend server.

### Step-by-Step Setup:

1. **Create EmailJS Account**
   - Go to https://www.emailjs.com/
   - Click "Sign Up" and create a free account
   - Free plan includes 200 emails/month

2. **Add Email Service**
   - After login, go to "Email Services"
   - Click "Add New Service"
   - Choose "Gmail" (or your preferred email provider)
   - Connect your Gmail account: decorwalerahata@gmail.com
   - Click "Create Service"
   - **Copy the Service ID** (you'll need this)

3. **Create Email Template**
   - Go to "Email Templates"
   - Click "Create New Template"
   - Use this template:

   **Template Name:** booking_notification

   **Subject:** New Event Booking - {{event_type}}

   **Content:**
   ```
   New Event Booking Request Received!
   
   Event Type: {{event_type}}
   
   Customer Details:
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Name: {{customer_name}}
   Phone: {{customer_phone}}
   Email: {{customer_email}}
   
   Event Details:
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Date: {{event_date}}
   Location: {{event_location}}
   Expected Guests: {{guest_count}}
   
   Additional Details:
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   {{additional_details}}
   
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Submitted on: {{submitted_on}}
   ```

   - Set "To Email" to: decorwalerahata@gmail.com
   - Click "Save"
   - **Copy the Template ID** (you'll need this)

4. **Get Your Public Key**
   - Go to "Account" → "General"
   - Find your "Public Key"
   - **Copy the Public Key**

5. **Update Your Website Code**
   - Open `script.js`
   - Find line: `emailjs.init('YOUR_PUBLIC_KEY');`
   - Replace `YOUR_PUBLIC_KEY` with your actual public key
   
   - Find line: `emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)`
   - Replace `YOUR_SERVICE_ID` with your Service ID
   - Replace `YOUR_TEMPLATE_ID` with your Template ID

   Example:
   ```javascript
   emailjs.init('user_abc123xyz');
   emailjs.send('service_gmail123', 'template_booking456', templateParams)
   ```

6. **Test Your Setup**
   - Open your website
   - Click "Book This Event"
   - Fill out the form
   - Submit
   - Check decorwalerahata@gmail.com for the email!

---

## Option 2: Alternative - Use Google Forms (Simpler but less integrated)

If EmailJS seems complicated, you can use Google Forms:

1. Create a Google Form with all booking fields
2. Get the form's pre-filled link
3. Replace the booking modal with a link to the Google Form
4. Form responses will go to a Google Sheet
5. Set up email notifications in Google Sheets

---

## Option 3: Backend Solution (More Complex)

If you want full control, you can create a simple backend:

### Using Node.js + Nodemailer:

1. Create a simple Express server
2. Use Nodemailer to send emails
3. Deploy to Heroku, Vercel, or Railway (free tiers available)

This requires more technical setup but gives you complete control.

---

## Current Fallback

Right now, if email fails, the system automatically:
- Shows a message to the user
- Opens WhatsApp with the booking details
- Ensures no booking is lost

---

## Recommended: Start with EmailJS

EmailJS is the easiest solution and works perfectly for your needs:
- ✅ Free (200 emails/month)
- ✅ No backend needed
- ✅ Easy setup (15 minutes)
- ✅ Reliable delivery
- ✅ Professional emails

Follow the steps above and you'll have email bookings working in no time!

---

## Need Help?

If you need assistance with setup:
1. Follow the EmailJS steps carefully
2. Make sure to copy the exact IDs
3. Test with a sample booking
4. Check spam folder if emails don't arrive

Contact me if you need further assistance!
