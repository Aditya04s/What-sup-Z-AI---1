# WhatsApp Template Setup Guide

## Overview
This guide explains how to create and approve WhatsApp message templates for the WhatsApp Booking & Reminder System using Meta Business Manager.

## Prerequisites
1. **Meta Business Account** - Created and verified
2. **WhatsApp Business API** - Connected to your Meta Business Account
3. **Phone Number** - Verified WhatsApp Business number
4. **Environment Variables** - All WhatsApp credentials configured in `.env`

## Required Templates

### 1. Appointment Reminder Template
**Template Name:** `appointment_reminder`
**Category:** `Appointment Updates`
**Language:** `en` (or your preferred language)

**Template Content:**
```
Hello {{1}},

This is a reminder for your appointment with {{2}} scheduled for {{3}}.

We look forward to seeing you!

Reply STOP to unsubscribe
```

**Parameters:**
- `{{1}}` - Customer Name
- `{{2}}` - Business Name  
- `{{3}}` - Appointment Date & Time

### 2. Appointment Confirmation Template
**Template Name:** `appointment_confirmation`
**Category:** `Appointment Updates`
**Language:** `en` (or your preferred language)

**Template Content:**
```
Hello {{1}},

Your appointment with {{2}} has been confirmed for {{3}}.

Appointment Details:
- Date: {{3}}
- Business: {{2}}

We'll send a reminder before your appointment.

Reply STOP to unsubscribe
```

**Parameters:**
- `{{1}}` - Customer Name
- `{{2}}` - Business Name
- `{{3}}` - Appointment Date & Time

### 3. Test Message Template (Optional)
**Template Name:** `test_message`
**Category:** `Marketing` (or `Utility`)
**Language:** `en` (or your preferred language)

**Template Content:**
```
Hello {{1}},

This is a test message from the WhatsApp Booking System sent at {{2}}.

System Status: Working correctly
Reply STOP to unsubscribe
```

**Parameters:**
- `{{1}}` - Recipient Name
- `{{2}}` - Current Date & Time

## Step-by-Step Setup

### Step 1: Access Meta Business Manager
1. Go to [Meta Business Suite](https://business.facebook.com/)
2. Select your Business Account
3. Navigate to **WhatsApp** → **Messaging**

### Step 2: Create Message Templates
1. Click on **Message Templates** (or **Template Management**)
2. Click **Create Template** or **Add New Template**
3. Fill in template details:

**For Appointment Reminder:**
- Template Name: `appointment_reminder`
- Category: `Appointment Updates`
- Language: `en`
- Content: (copy from above)
- Add buttons (optional):
  - **Button 1:** "View Appointment" (Type: Quick Reply, Text: "View Details")
  - **Button 2:** "Reschedule" (Type: Quick Reply, Text: "Reschedule")

**For Appointment Confirmation:**
- Template Name: `appointment_confirmation`
- Category: `Appointment Updates`
- Language: `en`
- Content: (copy from above)
- Add buttons (optional):
  - **Button 1:** "Add to Calendar" (Type: Quick Reply, Text: "Add to Calendar")
  - **Button 2:** "Contact Business" (Type: Phone Number, Phone: Your Business WhatsApp)

### Step 3: Submit for Review
1. Review all template details
2. Ensure no policy violations:
   - No misleading content
   - Clear opt-out instructions
   - Accurate category selection
3. Click **Submit for Review**

### Step 4: Wait for Approval
- **Standard Review Time:** 24-48 hours
- **Status Tracking:** Monitor in Template Manager
- **Possible Outcomes:**
  - ✅ **Approved** - Ready to use
  - ⏳ **Under Review** - Pending approval
  - ❌ **Rejected** - Fix issues and resubmit

### Step 5: Test Templates (After Approval)
Once templates are approved, test using the system:

1. **Enable WhatsApp in Environment:**
   ```env
   WHATSAPP_ENABLED=true
   ```

2. **Send Test Message:**
   ```bash
   curl -X POST http://localhost:3000/api/whatsapp/test \
     -H "Content-Type: application/json" \
     -d '{
       "phoneNumber": "+1234567890",
       "templateName": "test_message"
     }'
   ```

3. **Check Logs:**
   - Visit `/admin/whatsapp-logs`
   - Verify message status and delivery

## Template Variables Reference

### Supported Variable Types
- `{{1}}`, `{{2}}`, `{{3}}` - Text parameters
- Button variables - For interactive elements

### Parameter Limits
- **Maximum 1024 characters** per parameter
- **No more than 10 parameters** per template
- **Variables must be sequential** (start from {{1}})

## Best Practices

### 1. Template Design
- **Clear and Concise** - Easy to understand
- **Personalized** - Use customer name
- **Action-Oriented** - Include next steps
- **Brand Consistent** - Match your business tone

### 2. Compliance
- **Opt-Out Required** - Always include "Reply STOP"
- **Accurate Category** - Choose correct template category
- **No Spam** - Avoid promotional language in utility templates
- **Timing Rules** - Send during business hours

### 3. Testing
- **Test All Variables** - Verify each parameter works
- **Test on Real Numbers** - Not just sandbox
- **Test Edge Cases** - Long names, special characters
- **Monitor Delivery** - Check success rates

## Troubleshooting

### Common Issues
1. **Template Rejected**
   - Check category compliance
   - Review content policies
   - Ensure opt-out is present

2. **Messages Not Sending**
   - Verify WHATSAPP_ENABLED=true
   - Check phone number format
   - Confirm template approval status

3. **Parameter Errors**
   - Check variable numbering ({{1}}, {{2}}, etc.)
   - Verify parameter count matches
   - Ensure no missing variables

### Debug Mode
Use the test endpoint to verify configuration:
```bash
curl http://localhost:3000/api/whatsapp/test
```

## Environment Variables Checklist

Ensure these are set in your `.env` file:
```env
# WhatsApp Cloud API Configuration
META_PHONE_NUMBER_ID=your_phone_number_id
META_ACCESS_TOKEN=your_access_token
META_APP_ID=your_app_id
META_APP_SECRET=your_app_secret
WHATSAPP_ENABLED=true  # Set to true after template approval
```

## Next Steps After Setup

1. **Enable Live Sending** - Set `WHATSAPP_ENABLED=true`
2. **Test Full Flow** - Create appointment → Receive reminder
3. **Monitor Logs** - Check `/admin/whatsapp-logs`
4. **Set Up Scheduling** - Configure cron job for reminders
5. **Monitor Analytics** - Track delivery rates in dashboard

## Support Resources

- [Meta WhatsApp Business API Documentation](https://developers.facebook.com/docs/whatsapp/business-api/)
- [Message Template Guidelines](https://developers.facebook.com/docs/whatsapp/message-templates/)
- [Template Best Practices](https://developers.facebook.com/docs/whatsapp/message-templates/guidelines/)

---

**Important:** Templates must be approved before enabling `WHATSAPP_ENABLED=true`. Test thoroughly with mock mode first.