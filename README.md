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

## Conclusion

The Intelligent Enterprise Assistant will help employees save time and effort. It will make it easier to access HR rules, IT support, and company events. Document summarization and keyword extraction will reduce reading time. Security features ensure safe use, and the system can handle multiple users at once. Overall, this AI chatbot will improve productivity, efficiency, and employee satisfaction in the organization.