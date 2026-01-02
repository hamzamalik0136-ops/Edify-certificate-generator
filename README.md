🎓 Automatic Certificate Generator
An automated n8n workflow that generates and emails professional certificates to course participants based on form submissions.
📋 Overview
This project automates the entire certificate generation and distribution process. When a user submits their details through a web form, the system automatically generates a beautifully designed certificate PDF and emails it to the recipient.

✨ Features
Web Form Interface: Clean, user-friendly form for collecting participant information
Automatic Certificate Generation: Creates professional certificates with custom branding
PDF Conversion: Converts HTML certificates to PDF format
Email Delivery: Automatically sends certificates to recipients via Gmail
Multiple Course Support: Handles 5 different course types with appropriate durations
Unique Verification IDs: Generates unique verification codes for each certificate
Professional Design: Modern certificate design with geometric elements and branding

🎨 Supported Courses
AI & Machine Learning (6 months)
Full Stack Development (5 months)
Data Science (4 months)
Digital Marketing (3 months)
Graphic Design (3 months)

🏗️ Workflow Structure
The n8n workflow consists of 5 main nodes:
1. Certificate Request Form- Collects user information
2. Set Course Details- Processes form data and calculates dates
3. Generate Certificate HTML- Creates the certificate design
4. HTML to PDF- Converts HTML to downloadable PDF
5. Send a message- Emails the certificate to the recipient
6. 
🔧 Prerequisites
[n8n](https://n8n.io/) instance (self-hosted or cloud)
Gmail account with OAuth2 credentials configured
HTML to PDF API credentials (htmlcsstopdf.com)

📦 Installation
1. Import the Workflow
   bash
   # Import the workflow JSON file into your n8n instance

2. Configure Gmail Credentials
   - Go to n8n Credentials
   - Add Gmail OAuth2 credentials
   - Authorize your Gmail account

3. Configure HTML to PDF API
   - Sign up at [htmlcsstopdf.com](https://htmlcsstopdf.com)
   - Get your API credentials
   - Add them to n8n credentials

4. Activate the Workflow
   - Open the workflow in n8n
   - Click "Active" toggle to enable it
   - 
🚀 Usage
 For End Users
1. Navigate to the form URL (provided by n8n webhook)
2. Fill in the required information:
   - Full Name
   - Email Address
   - Course Name (select from dropdown)
3. Submit the form
4. Receive certificate via email within minutes
For Administrators
1. Access the n8n workflow editor
2. Monitor executions in the workflow history
3. View success/failure status of certificate generation
4. Customize certificate design in the "Generate Certificate HTML" node
   
🎨 Customization
Modifying Certificate Design
Edit the HTML/CSS in the Generate Certificate HTML node:
javascript
Customize colors
const primaryColor = '#2c3e7a';  // Blue
const accentColor = '#d4a948';   // Gold

Modify fonts
font-family: 'Oswald', sans-serif;
font-family: 'Anton', sans-serif;
font-family: 'Bebas Neue', sans-serif;

Adding New Courses
Update the form dropdown in Certificate Request Form node:
json
{
  "option": "Your New Course Name"
}
Then update the course duration logic in **Set Course Details** node.
Changing Company Branding
Modify these sections in the HTML:
- Logo design (`.logo` class)
- Company name (`EDIFY`)
- Partner logos (`.partner-logos`)
- Verification URL

📊 Certificate Data Fields
| Field | Description | Example |
|-------|-------------|---------|
| Full Name | Recipient name | John Doe |
| Email | Recipient email | john@example.com |
| Course Name | Selected course | AI & Machine Learning |
| Course Duration | Auto-calculated | 6 months |
| Start Date | 6 months before now | July 2024 |
| End Date | Current month | January 2025 |
| Issue Date | Current date | January 02, 2025 |
| Verification ID | Unique ID | EDIFY-2025-ABC123XYZ |

🔐 Security Considerations
Form webhook URL should be kept private or protected
Gmail credentials are securely stored in n8n
Verification IDs are randomly generated for authenticity
Consider adding CAPTCHA for production use

🐛 Troubleshooting
Certificate Not Received
1. Check workflow execution logs in n8n
2. Verify Gmail credentials are valid
3. Check spam folder in recipient's email
4. Ensure HTML to PDF API has remaining credits
PDF Generation Fails
1. Verify HTML to PDF API credentials
2. Check API rate limits and quotas
3. Review HTML syntax in the code node
Form Not Loading
1. Ensure workflow is activated
2. Check webhook URL is accessible
3. Verify n8n instance is running

📝 License
This project is open source and available under the MIT License.

🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

👤 Author
**EDIFY College of IT**

📧 Support
For support, email your-email@example.com or open an issue in the repository.

🙏 Acknowledgments
- n8n for the automation platform
- Google Fonts for typography
- htmlcsstopdf.com for PDF conversion
