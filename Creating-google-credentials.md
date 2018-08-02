Examples for getting google credentials:

## oauth2

Requirements:
* google-auth-oauthlib (pip install google-auth-oauthlib)

```
from google_auth_oauthlib.flow import InstalledAppFlow

SCOPE = ['https://www.googleapis.com/auth/drive']
CREDENTIAL_FILE = 'client_secret_xxx-xxx.apps.googleusercontent.com.json'

flow = InstalledAppFlow.from_client_secrets_file(
    CREDENTIAL_FILE,
    scopes=SCOPE)
credentials = flow.run_local_server(port=5555)
```