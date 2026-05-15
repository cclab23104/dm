```pip
!pip install google-api-python-client
```

```python
from google.colab import auth
auth.authenticate_user()

print("Authenticated successfully!")
```

```pip
!pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

```python
import google.auth
from googleapiclient.discovery import build

# 1. Get credentials from the Colab authentication
# We define the scope for Indexing
SCOPES = ['https://www.googleapis.com/auth/indexing']
credentials, project_id = google.auth.default(scopes=SCOPES)

# 2. Build the API service
service = build('indexing', 'v3', credentials=credentials)

# --- Lab Logic (Mock URLs) ---
url = 'https://example.com/test-page'
body = {"url": url, "type": "URL_UPDATED"}

print("--- Indexing Request ---")
print(f"URL: {body['url']}")
print(f"Type: {body['type']}")

# Simulated API Response (Mocking the call for the lab)
mock_response = {
    "url": url,
    "type": "URL_UPDATED",
    "notifyTime": "2026-04-07T12:00:00Z"
}

print("\n--- Simulated API Response ---")
print(f"URL: {mock_response['url']}")
print(f"Status: {mock_response['type']}")
print(f"Notification Time: {mock_response['notifyTime']}")

# Multiple URL Simulation
urls = ['https://example.com/page1', 'https://example.com/page2']
print("\n--- Multiple URL Simulation ---")
for u in urls:
    print(f"Prepared payload: {{'url': '{u}', 'type': 'URL_UPDATED'}}")
```
