{\rtf1\ansi\ansicpg1252\cocoartf2867
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 <p align="center">\
  <img src="Report/Assets/Cover_page.png" alt="Phishing Email Detection & Awareness Report Cover" width="750">\
</p>\
\
<h1 align="center">\uc0\u55357 \u57057 \u65039  Phishing Email Detection & Awareness Report</h1>\
\
<p align="center">\
<b>Future Interns \'96 Cyber Security Internship (Task 2)</b><br>\
Phishing Email Analysis \'95 Email Header Investigation \'95 Risk Classification \'95 Security Awareness\
</p>\
\
---\
\
# \uc0\u55357 \u56524  Project Overview\
\
This repository contains my submission for **Task 2** of the **Future Interns Cyber Security Internship Program**.\
\
The objective of this project was to analyze phishing email samples, identify phishing indicators, inspect email authentication mechanisms (SPF, DKIM, and DMARC), classify email risks, and develop practical cybersecurity awareness recommendations.\
\
The assessment was conducted using publicly available educational phishing samples. No malicious links or attachments were executed during this project.\
\
---\
\
# \uc0\u55356 \u57263  Project Objectives\
\
- Analyze phishing email samples.\
- Identify phishing indicators and social engineering techniques.\
- Examine email authentication mechanisms (SPF, DKIM, and DMARC).\
- Inspect sender information and embedded URLs.\
- Classify phishing emails based on risk.\
- Document findings using a professional reporting format.\
- Develop cybersecurity awareness recommendations.\
\
---\
\
# \uc0\u55357 \u57056 \u65039  Tools Used\
\
- Google Message Header Analyzer\
- MXToolbox Email Header Analyzer\
- Public GitHub Phishing Email Samples\
- Web Browser Inspection\
- Canva\
- Visual Studio Code\
- GitHub\
\
---\
\
# \uc0\u55357 \u56551  Email Samples Analyzed\
\
## Sample 1 \'96 Account Verification Scam\
\
**Risk Level:** \uc0\u55357 \u56628  High\
\
**Key Indicators**\
\
- Generic greeting\
- Urgent language\
- Threat of account suspension\
- Suspicious verification link\
- Social engineering\
\
---\
\
## Sample 2 \'96 Fake Fax Notification\
\
**Risk Level:** \uc0\u55357 \u56628  High\
\
**Key Indicators**\
\
- Fake SharePoint branding\
- Unexpected fax notification\
- Malicious attachment\
- Suspicious hyperlink\
- Unknown sender\
- SPF authentication failure\
\
---\
\
## Sample 3 \'96 Fake Voice Message\
\
**Risk Level:** \uc0\u55357 \u56628  High\
\
**Key Indicators**\
\
- SPF authentication failure\
- Missing DKIM signature\
- DMARC authentication failure\
- Fake voicemail notification\
- Suspicious sender information\
- Social engineering\
- Attachment-based phishing\
\
---\
\
# \uc0\u55357 \u56522  Key Findings\
\
- Three phishing email samples were successfully analyzed.\
- All analyzed emails were classified as **High Risk**.\
- Social engineering techniques were present in every sample.\
- Authentication failures (SPF, DKIM, and DMARC) strengthened phishing identification.\
- Users should always verify senders before opening attachments or clicking links.\
- Employee cybersecurity awareness remains one of the most effective defenses against phishing attacks.\
\
---\
\
# \uc0\u55357 \u56514  Repository Structure\
\
```text\
FutureInterns-CyberSecurity-Task2/\
\uc0\u9474 \
\uc0\u9500 \u9472 \u9472  README.md\
\uc0\u9474 \
\uc0\u9500 \u9472 \u9472  Evidences/\
\uc0\u9474    \u9500 \u9472 \u9472  Sample1_Email.png\
\uc0\u9474    \u9500 \u9472 \u9472  Sample2_Email.png\
\uc0\u9474    \u9500 \u9472 \u9472  Sample2_Email_Open.png\
\uc0\u9474    \u9500 \u9472 \u9472  Sample2_Phishing_Website.jpeg\
\uc0\u9474    \u9500 \u9472 \u9472  Sample3_Email.png\
\uc0\u9474    \u9500 \u9472 \u9472  Sample3_Email_Open.png\
\uc0\u9474    \u9492 \u9472 \u9472  Sample3_Phishing_Website.jpeg\
\uc0\u9474 \
\uc0\u9500 \u9472 \u9472  Header_Analysis/\
\uc0\u9474    \u9500 \u9472 \u9472  Sample2_Header.png\
\uc0\u9474    \u9500 \u9472 \u9472  Sample2_Header.txt\
\uc0\u9474    \u9500 \u9472 \u9472  Sample3_Header.png\
\uc0\u9474    \u9492 \u9472 \u9472  Sample3_Header.txt\
\uc0\u9474 \
\uc0\u9500 \u9472 \u9472  Notes/\
\uc0\u9474    \u9500 \u9472 \u9472  Sample1_Analysis.txt\
\uc0\u9474    \u9500 \u9472 \u9472  Sample2_Analysis.txt\
\uc0\u9474    \u9492 \u9472 \u9472  Sample3_Analysis.txt\
\uc0\u9474 \
\uc0\u9500 \u9472 \u9472  Samples/\
\uc0\u9474    \u9500 \u9472 \u9472  Sample_Email_1.txt\
\uc0\u9474    \u9500 \u9472 \u9472  Sample_Email_2.eml\
\uc0\u9474    \u9492 \u9472 \u9472  Sample_Email_3.eml\
\uc0\u9474 \
\uc0\u9492 \u9472 \u9472  Report/\
    \uc0\u9500 \u9472 \u9472  Assets/\
    \uc0\u9474    \u9492 \u9472 \u9472  Cover_page.png\
    \uc0\u9474 \
    \uc0\u9492 \u9472 \u9472  FutureInterns_CyberSecurity_Task2_Phishing_Email_Analysis_Report_Thieraj_Ramasamy.pdf\
```\
\
---\
\
# \uc0\u55357 \u56513  Deliverables\
\
This repository includes:\
\
- Professional Phishing Email Detection & Awareness Report (PDF)\
- Supporting evidence and screenshots\
- Email header analysis\
- Authentication findings\
- Analyst notes\
- Phishing email samples\
- Employee awareness recommendations\
\
---\
\
# \uc0\u9878 \u65039  Ethical Statement\
\
This project was completed strictly for educational and cybersecurity awareness purposes.\
\
No malicious links were visited, no phishing attachments were intentionally executed, and no intrusive or harmful activities were performed. All phishing emails used in this project were obtained from publicly available educational resources for analysis only.\
\
---\
\
# \uc0\u55357 \u56538  References\
\
- Future Interns \'96 Cyber Security Internship Task 2\
- Google Message Header Analyzer\
- MXToolbox Email Header Analyzer\
- GitHub \'96 Phishing Mail Examples\
- GitHub \'96 Phishing Pot\
\
---\
\
# \uc0\u55357 \u56424 \u8205 \u55357 \u56507  Author\
\
**Thieraj Ramasamy**\
\
Future Interns \'96 Cyber Security Internship\
\
**August 2026**\
Educational Use Only}