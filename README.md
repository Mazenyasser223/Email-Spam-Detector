# Email Spam Filter

A Jupyter Notebook that connects to your Gmail inbox via IMAP, classifies incoming emails as spam or ham using a machine learning model, and automatically moves spam to your spam folder on a scheduled basis.

---

## How It Works

1. Connects to your Gmail account over IMAP/SSL
2. Trains a logistic regression classifier on the SMS Spam Collection dataset (UCI)
3. Fetches unseen emails from your inbox
4. Classifies each email by subject and body text
5. Moves spam to your spam folder or marks ham as read
6. Runs automatically every 6 hours via a background scheduler

The classifier achieves **97.3% accuracy** on the test set with a spam recall of 95.3%.

---

## Requirements

- Python 3.9+
- A Gmail account with **IMAP enabled** and an **App Password** generated (not your regular password)

Install dependencies:

```bash
pip install beautifulsoup4 nltk scikit-learn pandas requests schedule
```

Download required NLTK data:

```python
import nltk
nltk.download('stopwords')
nltk.download('punkt')
```

---

## Configuration

Set these environment variables before running, or the notebook will prompt you interactively:

| Variable | Description | Default |
|----------|-------------|---------|
| `EMAIL_ADDRESS` | Your Gmail address | — (required) |
| `EMAIL_PASSWORD` | Your Gmail App Password | — (required) |
| `IMAP_SERVER` | IMAP server hostname | `imap.gmail.com` |
| `IMAP_PORT` | IMAP port | `993` |
| `INBOX_FOLDER` | Inbox folder name | `INBOX` |
| `CONFIDENCE_THRESHOLD` | Min confidence to move as spam | `0.7` |

> **Important:** Use a Gmail App Password, not your account password. Generate one at Google Account → Security → 2-Step Verification → App Passwords.

---

## Usage

Run the notebook cells in order:

1. **Cell 1** — Load credentials and config
2. **Cell 2** — Connect to IMAP and define helper functions
3. **Cell 3** — Train the spam classifier
4. **Cell 4** — Detect your spam folder automatically
5. **Cell 5** — Define the classification and processing logic
6. **Cell 6** — Run a dry run (no emails moved, just printed)
7. **Cell 7** — Start the 6-hour scheduler (live mode)

### Dry Run First

Before letting it move emails, always run a dry run to verify classifications look correct:

```python
process_once(max_messages=50, dry_run=True)
```

### Live Mode

Once you're satisfied with the output:

```python
process_once(max_messages=100, dry_run=False)
```

Or start the scheduler to run automatically every 6 hours:

```python
start_scheduler()   # starts background thread
stop_scheduler()    # call to stop it
```

---

## Model Details

- **Dataset:** SMS Spam Collection (UCI ML Repository) — 5,574 labeled messages
- **Preprocessing:** Lowercasing, email/URL/number normalization, punctuation removal, stopword filtering, Porter stemming
- **Model:** TF-IDF (unigrams + bigrams, 20,000 features) + Logistic Regression (balanced class weights)
- **Performance:**

| Class | Precision | Recall | F1 |
|-------|-----------|--------|----|
| Ham (0) | 0.993 | 0.976 | 0.984 |
| Spam (1) | 0.861 | 0.953 | 0.904 |
| **Overall** | — | **0.973** | — |

---

## Notes

- The IMAP connection may time out if the notebook is idle for a long time. Re-run the connection cell if you see a socket error.
- The model is trained on SMS data, so it may occasionally misclassify newsletter-style emails. Adjust `CONFIDENCE_THRESHOLD` (e.g. raise to `0.85`) to reduce false positives.
- Spam detection runs on subject + body text only. Attachments and sender reputation are not considered.

---

## Security

- Never commit your `.env` file or hardcode credentials in the notebook
- Use App Passwords, not your main Gmail password
- The notebook only requires IMAP access — it does not send any emails

---

## License

MIT — for personal and educational use.
