# 🚀 Vertex AI Setup Guide

Because of strict Google Cloud security policies on personal accounts, we **cannot use standard string API keys**. 

Instead, we are using **Application Default Credentials (ADC)**. This allows our local Python environments to securely use the shared GCP project billing without anyone having to manage or hide secret key files.

---

## 👑 Phase 1: Project Admin Setup (Owner Only)
*This section is **only** for the person hosting the $300 free trial account. If you are only joining the project, skip to Phase 2.*

Once you have created a Google Cloud account and activated your $300 free trial, open the **Cloud Shell** (the `>_` terminal icon in the top right of the GCP Console) and run these commands to configure the project.

**1. Set the active project:**
*(This is usually not needed but if you have several projects set the right one with 300 credits linked before following steps)*
~~~bash
gcloud config set project YOUR_GCP_PROJECT_ID
~~~

**2. Enable the Vertex AI API:**
*(This turns on the machine learning engine for the project)*
~~~bash
gcloud services enable aiplatform.googleapis.com
~~~

**3. Invite team members:**
*(Run this command for every person on the team, replacing the email. This grants them permission to use the Vertex AI models without giving them access to change billing or delete the project).*
~~~bash
gcloud projects add-iam-policy-binding YOUR_GCP_PROJECT_ID \
    --member="user:TEAM_MEMBER_EMAIL@gmail.com" \
    --role="roles/aiplatform.user"
~~~

---

## 💻 Phase 2: Developer Setup (For the Whole Team)
*Everyone on the team must complete these steps to connect their local machine to the project.*

### 📋 Prerequisites
1. Get the `GCP_PROJECT_ID` from the admin.
2. The admin must have added your email using the step above.

### Step 1: Install the Google Cloud CLI
The `gcloud` CLI is required to generate the local security token that Python will use to talk to Vertex AI.
* **Mac/Linux:** Follow the [Installation Instructions](https://cloud.google.com/sdk/docs/install-mac).
* **Windows:** Download the [installer here](https://cloud.google.com/sdk/docs/install-windows).

### Step 2: Authenticate Your Machine
Once the CLI is installed, open your computer's terminal and run:
~~~bash
gcloud auth application-default login
~~~
A browser window will open. **Log in using the exact Google email address that was invited to the project.** *(Note: This creates a temporary, hidden credential file on your computer. You may need to re-run this command every few weeks if your token expires).*

Also if you used another google account before check the active account with 
~~~bash
gcloud auth list
~~~

### Step 3: Install Python Dependencies
In your virtual environment, install the required packages:
~~~bash
pip install google-cloud-aiplatform langchain-google-vertexai python-dotenv
~~~

### Step 4: Set Up Your .env File
To keep our configuration clean, we use a `.env` file. 
1. Create a file named exactly `.env` in the root of your project folder.
2. Add the following line to it:
   `GCP_PROJECT_ID="your-project-id-here"`

### Step 5: Run the Sanity Check Test
Create a file called `test_vertex.py`, paste the code below, and run it. This script uses the absolute cheapest, fastest model just to verify that your local machine is successfully routing requests to our project.

~~~python
import os
from dotenv import load_dotenv
from langchain_google_vertexai import ChatVertexAI

# 1. Load the .env file
load_dotenv()
PROJECT_ID = os.getenv("GCP_PROJECT_ID")
LOCATION = os.getenv("GCP_LOCATION", "us-central1")

if not PROJECT_ID:
    raise ValueError("❌ GCP_PROJECT_ID is missing! Please add it to your .env file.")

print(f"Pinging Vertex AI on project: {PROJECT_ID}...")

# 2. Initialize the lightweight model for testing
try:
    llm = ChatVertexAI(
    model="gemini-2.5-flash",
    project=PROJECT_ID,
    location=LOCATION,
    temperature=0,
    max_tokens=32,
)
    response = llm.invoke("Output exactly 4 characters: PONG")
    print("content repr:", repr(response.content))
    print("content stripped:", response.content.strip())
    print("full response:", response)
    print("response_metadata:", getattr(response, "response_metadata", None))
    print("usage_metadata:", getattr(response, "usage_metadata", None))
    print("additional_kwargs:", getattr(response, "additional_kwargs", None))

except Exception as e:
    print(f"\n❌ API ERROR: Could not connect to Vertex AI.")
    print("Make sure you ran 'gcloud auth application-default login' and that your GCP_PROJECT_ID is correct.")
    print(f"Details: {e}")
~~~