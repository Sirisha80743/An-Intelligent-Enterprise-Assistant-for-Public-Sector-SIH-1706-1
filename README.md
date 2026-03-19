# An-Intelligent-Enterprise-Assistant-for-Public-Sector-SIH-1706-1
## Hackathon
"Intelligent Enterprise Assistant: Enhancing Organizational Efficiency through AI-driven Chatbot Integration"

NAME: SIRISHA P

REG NO:212224040321

## PROBLEM TITLE: "Intelligent Enterprise Assistant: Enhancing Organizational Efficiency through AI-driven Chatbot Integration"

Introduction In large organizations, employees often need quick answers about HR rules, IT problems, or company events. Usually, they send emails or make calls, which takes time.The goal of this project is to make an AI chatbot that can answer employee questions instantly. The chatbot will use Natural Language Processing (NLP) and deep learning to understand questions and give accurate answers.It will also help employees by analyzing documents. The chatbot can summarize documents or find important keywords. Security, speed, and working for multiple users at the same time are also important parts of this project.

## Problem Statement

The chatbot should be able to:

Answer questions from employees about: o HR policies o IT support o Company events o Other organizational matters
Process uploaded documents (8–10 pages) and: o Summarize content o Extract keywords or important points
Handle minimum five users simultaneously.
Give responses in less than 5 seconds.
Implement Two-Factor Authentication (2FA) using email for login security.
Filter bad language using a system-maintained dictionary. This project shows how AI can be used to save time, improve efficiency, and provide easy access to information in large organizations
Features of the Chatbot

1.Question Answering • The chatbot can answer employee questions in natural language. • It will classify questions into categories like HR, IT, or events. • For example: o HR Question: “How many leaves can I take in a year?” o IT Question: “My email is not working. What should I do?” o Event Question: “When is the annual company meeting?” • The chatbot will search the knowledge base and give accurate answers quickly.

Document Processing • Employees can upload documents such as policy manuals, reports, or guides. • The chatbot can: o Extract text from PDFs or Word files. o Summarize long documents into short, easy-to-read points. o Find important keywords for faster information retrieval. • Example: Uploading a 10-page HR policy document, the chatbot can give a 1-page summary with the most important rules.

Security Features • Two-Factor Authentication (2FA): Users get a code via email to login safely. • Bad Language Filter: Prevents the use of inappropriate words during chats. • These features ensure data security and maintain a professional environment.

4.Performance & Scalability • The chatbot can serve multiple users at the same time (minimum 5). • Responses are delivered in less than 5 seconds. • Fast backend systems like Flask will be used to handle concurrent requests.

## Technology Used

Natural Language Processing (NLP) • GPT models for understanding questions and generating answers. • spaCy and NLTK for text preprocessing and keyword extraction.

Chatbot Frameworks • Rasa: Open-source framework for building intelligent chatbots. • Dialogflow: Google’s tool for building conversational agents. • Microsoft Bot Framework: For scalable enterprise chatbots.

Document Processing Tools • textract to read PDF or Word files. • Hugging Face summarization pipelines for summarizing long documents.

Backend & Security • Flask for fast responses and handling multiple users. • 2FA for secure login using email OTP. • Bad language dictionary for filtering inappropriate content.

How It’s works:

Workflow

Employee logs in using username and password.
2FA sends a one-time code to the user’s email for verification.
Employee types a question or uploads a document.
For questions: o Chatbot classifies the query. o Retrieves answer from the knowledge base. o Sends response in natural language.
For documents: o Chatbot reads the document. o Summarizes it and extracts keywords. o Displays the summary and important points.
The chatbot filters bad language automatically.
Example Interaction • User: “What is the leave policy for employees?”

• Chatbot: “Employees are allowed 12 paid leaves per year. Leaves must be applied at least 5 days in advance.”

• User uploads a policy document.

• Chatbot summarizes: “Employees can take 12 leaves per year. Sick leaves require a doctor’s certificate. Maternity leave is 90 days.”

Expected Results

• Fast and accurate answers for employees.

• Easy access to summarized documents.

• Secure login with 2FA.

• Professional chat environment with language filtering.

• Supports multiple users at the same time.

This project will make it easier for employees to find information, reduce delays, and improve overall efficiency in a large organization.

## Project Structure
intelligent-enterprise-assistant/ │ ├── app.py │ ├── templates/ │ └── index.html │ └── static/ └── (CSS / JS files)

## Implementation Code:
app.py

from flask import Flask, render_template, request, jsonify

app = Flask(name)

responses = { "hi": "Hello! How can I assist you today?", "hello": "Hi there! How can I help?", "how are you": "I'm working perfectly! 😊", "bye": "Goodbye! Have a great day!",

```
"what is an intelligent enterprise": "An Intelligent Enterprise uses AI, automation, and data to improve efficiency and decision making.",
"what is your purpose": "My purpose is to assist employees and citizens by providing quick and accurate information.",
"how do you help employees": "I help employees by answering questions instantly and reducing manual work.",
"how to apply for leave": "You can apply leave using the HR Portal under Employee Self Service.",
"what are office working hours": "Office hours are Monday to Friday, 9 AM to 5 PM.",
"how to register a complaint": "You can register a complaint through the Citizen Grievance Portal.",
"how to reset my password": "You can reset your password through the IT Helpdesk Support System.",
"where to get service forms": "Service forms are available on the official e-Governance portal.",
"what documents are needed for id card": "You need Aadhaar Card, Employee ID, and a passport-size photograph."
```
}

@app.route("/") def index(): return render_template("index.html")

@app.route("/get", methods=["POST"]) def chatbot_response(): user_msg = request.form["msg"].lower() reply = responses.get(user_msg, "Sorry, I didn't understand. Can you try again?") return jsonify({"response": reply})

if name == "main": app.run(debug=True)

index.html

<title>Simple Chatbot</title>

app.py

```py
import torch
from transformers import pipeline
import re

# Bad word filter
bad_words = ["badword1", "badword2"]

# Load QA pipeline
qa_pipeline = pipeline("question-answering", model="distilbert-base-cased-distilled-squad")

def clean_input(user_input):
    for word in bad_words:
        user_input = re.sub(word, "***", user_input, flags=re.IGNORECASE)
    return user_input

def get_response(user_input, context=""):
    user_input = clean_input(user_input)
    if context:
        result = qa_pipeline(question=user_input, context=context)
        return result['answer']
    else:
        return "Sorry, I need more info to answer."

```

chatbot.py

```py
import torch 
from transformers import pipeline
import re

# Load a simple QA pipeline
qa_pipeline = pipeline("question-answering", model="distilbert-base-cased-distilled-squad")

# Bad word filter dictionary
bad_words = ["badword1", "badword2"]

def clean_input(user_input):
    for word in bad_words:
        user_input = re.sub(word, "***", user_input, flags=re.IGNORECASE)
    return user_input

def get_response(user_input, context=""):
    user_input = clean_input(user_input)
    if context:
        result = qa_pipeline(question=user_input, context=context)
        return result['answer']
    else:
        return "Sorry, I need more info to answer."
```

email_module.py

```py
# email.py
import random
import smtplib
from email.message import EmailMessage

def send_otp(email_address):
    otp = str(random.randint(100000, 999999))
    msg = EmailMessage()
    msg.set_content(f"Your OTP is: {otp}")
    msg['Subject'] = 'Chatbot 2FA Verification'
    msg['From'] = 'your_email@gmail.com'   # replace with your email
    msg['To'] = email_address

    # Send email via Gmail SMTP
    server = smtplib.SMTP_SSL('smtp.gmail.com', 465)
    server.login('your_email@gmail.com', 'app_password')  # use App Password
    server.send_message(msg)
    server.quit()
    return otp
```

doc.py

```py
# doc.py
import PyPDF2
from docx import Document
from transformers import pipeline

# Function to read PDF from file-like object
def read_pdf(file_obj):
    text = ""
    reader = PyPDF2.PdfReader(file_obj)  # pass FileStorage object directly
    for page in reader.pages:
        text += page.extract_text() + "\n"
    return text

# Function to read DOCX from file-like object
def read_docx(file_obj):
    doc = Document(file_obj)  # pass FileStorage object directly
    return "\n".join([p.text for p in doc.paragraphs])

# Function to summarize text
summarizer = pipeline("summarization")  # load once globally

def summarize_text(text):
    summary = summarizer(text, max_length=150, min_length=50, do_sample=False)
    return summary[0]['summary_text']
```

index.html

```py
<!DOCTYPE html>
<html>
<head>
    <title>Enterprise Chatbot</title>
</head>
<body>
    <h1>Enterprise Chatbot</h1>
    <form method="POST" enctype="multipart/form-data">
        <input type="file" name="document">
        <br><br>
        <input type="text" name="question" placeholder="Ask your question">
        <button type="submit">Ask</button>
    </form>
    <h2>Answer:</h2>
    <p>{{ answer }}</p>
</body>
</html>

```

## Output :

![alt text](image.png)

## Conclusion

The Intelligent Enterprise Assistant will help employees save time and effort. It will make it easier to access HR rules, IT support, and company events. Document summarization and keyword extraction will reduce reading time. Security features ensure safe use, and the system can handle multiple users at once. Overall, this AI chatbot will improve productivity, efficiency, and employee satisfaction in the organization.