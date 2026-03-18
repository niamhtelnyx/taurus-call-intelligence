# Taurus Call Intelligence - Brand Specification

**Visual identity and design guidelines for the Taurus AI meeting analysis platform**

---

## Brand Identity

### **Name**
**Taurus** Call Intelligence

### **Tagline** 
*"AI-powered meeting insights"*

### **Brand Personality**
- **Intelligent**: AI-driven analysis and insights
- **Reliable**: Consistent 95%+ accuracy 
- **Efficient**: Automated 15-minute cycles
- **Professional**: Enterprise-grade for RevOps teams

---

## Logo & Visual Identity

### **Primary Logo**
![Taurus Logo](taurus-logo.png)

**Official Logo**: Glowing white Taurus symbol on starry night background

### **Logo Variations**
- **Full Logo**: Starry background version (primary)
- **Icon Only**: White Taurus symbol on transparent background
- **Monochrome**: Single color versions for different contexts
- **Text Companion**: "TAURUS" in Inter Bold when text is needed

### **Logo Files**
- `taurus-logo.png` - Full starry background version (primary)
- `taurus-icon.svg` - Icon only, scalable vector (to be created)
- `taurus-logo-light.png` - Version for dark backgrounds (to be created)

### **Logo Usage**
- Slack notifications
- Salesforce field labels
- System documentation
- Internal communications

---

## Color Palette

### **Primary Colors**
- **Taurus Gold**: `#FFD700` (primary brand color)
- **Deep Blue**: `#1E3A8A` (professional, tech)
- **Charcoal**: `#374151` (text, secondary)

### **Accent Colors**  
- **Success Green**: `#10B981` (processed successfully)
- **Warning Orange**: `#F59E0B` (attention needed)
- **Alert Red**: `#EF4444` (no-shows, errors)

### **Neutral Colors**
- **Light Gray**: `#F9FAFB` (backgrounds)
- **Medium Gray**: `#6B7280` (secondary text)
- **White**: `#FFFFFF` (primary backgrounds)

---

## Typography

### **Primary Font**
**Inter** (modern, professional, readable)

### **Hierarchy**
- **Headers**: Inter Bold, Taurus Gold (#FFD700)
- **Subheaders**: Inter SemiBold, Deep Blue (#1E3A8A)  
- **Body**: Inter Regular, Charcoal (#374151)
- **Captions**: Inter Medium, Medium Gray (#6B7280)

---

## Iconography

### **Primary Icon**
♉ (Taurus zodiac symbol)

### **System Icons**
- 🎯 **Analysis Complete**: Target/bullseye
- 📊 **Business Intelligence**: Chart/graph  
- 🚫 **No-Show Detected**: Prohibited sign
- ✅ **Successfully Processed**: Check mark
- ⚠️ **Attention Required**: Warning triangle
- 🔄 **Processing**: Refresh/cycle
- 📝 **Meeting Notes**: Document/memo
- 🤖 **AI Analysis**: Robot face

### **Slack Emojis**
- `:taurus:` ♉ (custom emoji for Slack)
- `:taurus_analysis:` 🎯 (for analysis posts)
- `:taurus_alert:` ⚠️ (for no-shows/issues)

---

## UI Components

### **Slack Notification Format**
```
♉ **Taurus Analysis** | [Company Name]

🎯 **Meeting Intelligence**
[AI-generated analysis content]

📊 **Next Steps**
[Recommended actions]

---
*Processed in 15 minutes • 95% accuracy*
```

### **Salesforce Field Labels**
- `D_T_Taurus_Updated__c` → **"🎯 Taurus Analysis Date"**
- Analysis content → **"♉ Taurus Intelligence"** (section header)

### **Button Styles** 
- **Primary**: Taurus Gold background, white text
- **Secondary**: Deep Blue border, Deep Blue text
- **Success**: Success Green background, white text
- **Warning**: Warning Orange background, white text

---

## Application Guidelines

### **Slack Integration**
- Use ♉ prefix for all Taurus-related messages
- Color-code alerts: 🎯 (analysis), ⚠️ (no-show), ✅ (success)
- Maintain consistent formatting and spacing

### **Salesforce Integration** 
- Prefix field labels with ♉ or 🎯 for recognition
- Use Taurus Gold for highlighting important analysis
- Consistent timestamp formatting

### **Documentation**
- Headers in Taurus Gold (#FFD700)
- Use system icons throughout
- Professional tone matching brand personality

### **Error/Alert States**
- No-shows: Alert Red (#EF4444) with 🚫 icon
- Processing errors: Warning Orange (#F59E0B) with ⚠️ icon  
- Successful processing: Success Green (#10B981) with ✅ icon

---

## Brand Voice

### **Tone**
- **Professional** but approachable
- **Confident** in capabilities  
- **Clear** and direct communication
- **Data-driven** insights

### **Language Guidelines**
- Use active voice
- Lead with insights, not process
- Quantify results when possible (95% accuracy, 15-minute cycles)
- Avoid technical jargon in user-facing content

### **Example Messaging**
- ✅ "Taurus detected a no-show from [Company]"
- ✅ "Analysis complete: High-quality lead with clear next steps"
- ❌ "Document processing algorithm completed successfully"

---

## File Naming & Organization

### **Asset Naming Convention**
```
taurus-[type]-[variation]-[size].[ext]

Examples:
taurus-logo-full-medium.png
taurus-icon-primary-small.svg  
taurus-notification-template-slack.html
```

### **Brand Asset Repository**
```
/brand/
  /logos/
  /icons/
  /colors/
  /templates/
    /slack/
    /salesforce/
    /documentation/
```

---

## Usage Examples

### **Slack Notification**
```
♉ **Taurus Analysis** | Acme Corp

🎯 **Meeting Intelligence**  
High-engagement prospect call. Strong technical questions about API integration. Request for POC timeline indicates buying intent.

📊 **Next Steps**
1. Send technical documentation within 24hrs
2. Schedule POC planning session  
3. Flag as high-priority lead in Salesforce

---
*Processed in 15 minutes • 95% accuracy*
```

### **Salesforce Update**
```
♉ TAURUS ANALYSIS
Generated: 2026-03-18 16:15 CDT

[Analysis content appended to existing description]
```

---

**Brand Guidelines Version**: 1.0  
**Last Updated**: 2026-03-18  
**Approved By**: Revenue Operations Team