Automated IMAP Spam Classifier
This repository contains a Python-based automation tool that uses machine learning to filter spam from an IMAP-enabled email inbox. It utilizes a Logistic Regression model to analyze unread messages and automatically organizes them based on a configurable confidence threshold.

Project Overview
The system is designed as a two-stage pipeline to ensure privacy and efficiency:

Classification Stage: A Scikit-learn pipeline using TF-IDF vectorization and a Logistic Regression model. It is trained on a standardized dataset to recognize patterns in spam communications, including specific handling for email addresses, URLs, and numeric strings.

IMAP Orchestration Stage: A custom client that interfaces with your email provider via SSL. It scans for unread messages, extracts text content (handling both plain text and HTML), and executes folder movements or status updates.

Key Features
Custom NLP Preprocessing: Uses NLTK for tokenization and stemming, and BeautifulSoup for cleaning HTML email bodies.

Confidence Filtering: Implements a probability threshold to minimize false positives.

Automatic Folder Detection: Dynamically searches for your provider's specific Spam or Junk folder naming convention.

Asynchronous Scheduling: Includes a background thread to run periodic scans without blocking other processes.

Dry Run Support: A built-in mode to log classification results without modifying the state of the inbox.

Technical Stack
Language: Python 3.10+

ML Framework: Scikit-learn, NumPy, Pandas

NLP Tools: NLTK, BeautifulSoup4

Communication: imaplib, email, requests

Scheduling: schedule, threading

Installation
Clone the repository:

Bash
git clone https://github.com/yourusername/imap-spam-filter.git
cd imap-spam-filter
Install dependencies:

Bash
    pip install pandas scikit-learn nltk beautifulsoup4 requests schedule
    ```

3.  **Download NLTK data:**
    
```python
    import nltk
    nltk.download('punkt')
    nltk.download('stopwords')
    ```

---

## Configuration

The script identifies credentials and settings via environment variables or interactive prompts:

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `EMAIL_ADDRESS` | Your email login | (Required) |
| `EMAIL_PASSWORD` | App-specific password | (Required) |
| `IMAP_SERVER` | IMAP server address | `imap.gmail.com` |
| `IMAP_PORT` | SSL Port | `993` |
| `CONFIDENCE_THRESHOLD` | Sensitivity level | `0.7` |

---

## Usage

### Testing the Classifier
To verify how the model performs on your current unread messages without moving them, use the dry run mode:
```python
process_once(max_messages=50, dry_run=True)
Running the Scheduler
To start the background service that checks your email every 6 hours:

Python
start_scheduler()
Troubleshooting
Socket Errors (WinError 10053)
If the connection is aborted by the host machine, it is usually due to an idle timeout on the IMAP server. To resolve this, ensure the _job function establishes a new connection at the start of each run and terminates it properly afterward:

Python
def _job():
    try:
        client.connect()
        process_once(max_messages=100, dry_run=False)
        client.conn.logout()
    except Exception as e:
        print("Run failed:", e)
Authentication Failures
For Gmail users, ensure you are using an App Password rather than your standard account password, and that IMAP access is enabled in your Gmail settings.
