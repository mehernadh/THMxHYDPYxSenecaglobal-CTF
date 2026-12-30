# THMxHYDPYxSenecaglobal CTF Challenge Writeup

## Challenges

1. [Silent Loader](#challenge-1)
2. [Container Breakout](#challenge-2)
3. [Public Exposure](#challenge-3)
4. [Over-Permissive Lambda Role](#challenge-4)

---

<a id="challenge-1"></a>

## Challenge 1 · Silent Loader

**Challenge Description:** The welcome page looks innocent with just a plain, static site. But you're no beginner. You know better. The quietest places often hide the loudest secrets. The developer thought he was too clever. He didn't leave anything in the page… or so he claims.

**Link:** http://15.206.164.148/

**Flag format:** `THMxHYDPY{…..}`

### Prerequisites

Before diving into the challenge, make sure you have the following tools or knowledge:

- A modern browser (Firefox or Chrome preferred)
- Familiarity with browser developer tools (Inspect Element, Console, Sources tabs)
- Basic JavaScript understanding

### Challenge Walkthrough

🔹 **Step 1:** Open the Challenge URL http://15.206.164.148/ in your browser.

🔹 **Step 2:** You'll be greeted with a basic HTML page with some glowing text:

> "🚀 Welcome to the THM Hyderabad CTF Server  
> All the Best, Hacker 🧑💻"

<img width="1200" height="631" alt="image" src="https://github.com/user-attachments/assets/b8a2c74b-a16d-4005-baa2-5a76f21938c1" />


🔹 **Step 3:** Inspect the page by right-clicking and clicking on Inspect or pressing F12. In the Elements tab, you'll see the structure is plain HTML with one interesting thing:

```html
<script src="sloader.js"></script>
```

This loads a JavaScript file silently.

<img width="1200" height="552" alt="image" src="https://github.com/user-attachments/assets/8ffefd6d-c23a-47c3-b70e-5eff0a563927" />


🔹 **Step 4:** Explore the JavaScript (`sloader.js`) by going to the Debugger tab. You'll find the following code:

```javascript
(function(){
const a = "THMx", b = "HYDPY", c = "{ctf_";
const d = "console_pwn3d}";
window.__showFlag = () => `${a}${b}${c}${d}`;
console.log("Hint: Curious minds open the console…");
})();
```

<img width="1200" height="401" alt="image" src="https://github.com/user-attachments/assets/68c09e89-5dab-40d3-b59c-a5f262302337" />


🔹 **Step 5:** Understand the code as it defines a hidden `__showFlag()` function that returns the flag and provides a hint through the Console.

🔹 **Step 6:** To reveal the flag, open the Console tab and run `__showFlag()` to display "THMxHYDPY{ctf_console_pwn3d}".

<img width="1200" height="198" alt="image" src="https://github.com/user-attachments/assets/cd68d1a1-e3af-4906-a708-9efe2d302191" />


---

<a id="challenge-2"></a>

## Challenge 2 · Container Breakout

**Challenge Description:** You've landed in a restricted containerized environment. Your goal is to explore the container, identify weaknesses, and retrieve the flag stored on the host machine (or at least simulate that attack path).

**File Link:** `container_breakout.tar`

**Flag format:** `THMxHYDPY{…..}`

### Prerequisites

Before starting this challenge, ensure the following are met:

- Either podman or docker must be installed and configured

Install Podman (if not already):

```bash
sudo apt update
sudo apt install podman or sudo apt install docker
```

**Note:** Podman is a drop-in replacement for Docker. Any docker command used in this challenge can be substituted with podman, and vice versa. For example: docker load -i image.tar → podman load -i image.tar

### Challenge Walkthrough

🔹 **Step 1:** Load the Container Image. I will be using Podman to import the provided image:

```bash
podman load -i container_breakout.tar
```

You should see output like:

<img width="805" height="262" alt="image" src="https://github.com/user-attachments/assets/65fd09ae-3b1b-4216-aba5-c218d00386fd" />


🔹 **Step 2:** Check if the image was successfully loaded:

```bash
podman images
```

Expected output:

<img width="933" height="114" alt="image" src="https://github.com/user-attachments/assets/c2630b7c-187a-4a06-8fa2-84678042a2aa" />



🔹 **Step 3:** Start the Container by running the container in interactive mode using the image:

```bash
podman run -it docker.io/library/container_breakout:challenge sh
```

You will now drop into a shell inside the container.

<img width="766" height="106" alt="image" src="https://github.com/user-attachments/assets/7af40fe8-01f9-4c02-9fdd-4ec844c8772b" />


🔹 **Step 4:** Check User Privileges inside the container

```bash
whoami
```

Result:


<img width="829" height="96" alt="image" src="https://github.com/user-attachments/assets/b03e38af-efa8-41ad-ad63-a17dab6b8c18" />


➡️ This confirms that the container is running with root privileges, which is a major misconfiguration and opens doors to breakout-style attacks if host protections are weak.

🔹 **Step 5:** Explore the File System and capture the flag:

```bash
cd root
ls
cat flag.txt
```


<img width="724" height="231" alt="image" src="https://github.com/user-attachments/assets/e2b71e05-979b-4001-89d8-1efab5aa8566" />


Hurray we acquired the flag `THMxHYDPY{c0nta1n3r_br34k0ut_succ3ss}`

---

<a id="challenge-3"></a>

## Challenge 3 · Public Exposure

An old storage box was left wide open by accident. It's running on a dusty service from the early 2000s that most people don't pay attention to anymore. Someone might have dropped a CTFShare file they shouldn't have.

There's a directory exposed to the world - nothing fancy, just a basic share anyone can poke around. The admins claim it holds "Nothing Sensitive" and that everything valuable was "moved elsewhere."

But hackers know better: if something's boring and public, that's usually where the real stuff hides.

**Link:** http://15.206.164.148/

**Flag format:** `THMxHYDPY{…..}`

### Prerequisites

Before diving into the challenge, make sure you have the following tools or knowledge:

- Fully Updated Kali Linux VM or SMB client tools
- Nmap is installed and basic familiarity with port scanning is required
- Basic SMB enumeration knowledge (smbclient)

### Challenge Walkthrough

🔹 **Step 1:** Begin by scanning the target with Nmap to determine the open ports and the services running on them.

<img width="1027" height="315" alt="image" src="https://github.com/user-attachments/assets/b6ad8090-7616-400f-af45-c7a63b048afc" />


🔹 **Step 2:** Dig deeper to identify the service versions running on the interesting open ports.

<img width="1075" height="388" alt="image" src="https://github.com/user-attachments/assets/8b554350-117e-4b30-867f-5a7ab4c6ebbc" />


🔹 **Step 3:** If you read the challenge description closely, the line "Someone might have dropped a CTFShare file they shouldn't have…" stands out. CTFShare likely isn't a random name and might refer to a publicly accessible SMB share worth investigating.

🔹 **Step 4:** Try connecting to the CTFShare share. The connection works without a password, which indicates it is misconfigured to allow anonymous access.

<img width="712" height="111" alt="image" src="https://github.com/user-attachments/assets/7f8e0880-2328-446a-948f-16f97a92a3af" />


🔹 **Step 5:** Once inside the share, use the appropriate command to view the contents of the shared files.

<img width="958" height="196" alt="image" src="https://github.com/user-attachments/assets/685c4eba-076b-42e2-a543-103a0bd65421" />


🔹 **Step 6:** Once inside the share, download all available files for further inspection.

<img width="1200" height="223" alt="image" src="https://github.com/user-attachments/assets/78688310-b50f-4783-b02c-b9e0e89455b8" />


🔹 **Step 7:** After downloading the files, checking flag.txt reveals a decoy message, but inspecting the hidden file .hidden_flag.txt uncovers the flag " THMxHYDPY{you_did_it_smb_flag1}."

<img width="838" height="456" alt="image" src="https://github.com/user-attachments/assets/acf1cfd8-b238-4bde-bf05-e7fe20d562fa" />

---

<a id="challenge-4"></a>

## Challenge 4 · Over-Permissive Lambda Role

You've landed inside a Lambda function that seems innocent at first glance but don't let it fool you. Its permissions stretch far beyond what a simple function should have. Someone clearly forgot to lock it down after testing.

But how did you even get here? That's the real trick. 🤫

Turns out, an old file on an open network share held a trail. Most people ignored it, thinking it was just a forgotten document. But hackers know: sometimes, what looks like a guideline is actually an invitation.

**Link:** http://15.206.164.148/

**Flag format:** `THMxHYDPY{…..}`

### Prerequisites

- Familiarity with AWS services (especially Lambda, IAM, and Service Manager)
- Ability to Write and analyze code

### Challenge Walkthrough

🔹 **Step 1:** If you remember, when you accessed the SMB share and downloaded all the files, there was a file named "SMB_GUIDELINES.txt." On closely examining that file, you will find a link to the IAM login page along with a username and password.

<img width="1200" height="469" alt="image" src="https://github.com/user-attachments/assets/aa273037-b225-49e2-a352-eba9e112c2a7" />


🔹 **Step 2:** Use the provided credentials to log in to the IAM User Console using the link found in the "SMB_GUIDELINES.txt" file.

<img width="1200" height="509" alt="image" src="https://github.com/user-attachments/assets/fca12e7c-f286-499d-a635-eb068ad01c9e" />


🔹 **Step 3:** If you read the challenge carefully, it mentions an Over-Permissive Lambda Role. This hints that the Lambda function might be misconfigured. Navigate to the Lambda section in the AWS console, and you'll see a page similar to the one shown in the image below.

<img width="1200" height="471" alt="image" src="https://github.com/user-attachments/assets/7d4e1783-99e1-464b-80fb-b978b40711b7" />


🔹 **Step 4:** Once you open the Lambda section, you will notice something suspicious named exploit_me. Open it to investigate further. Inside, you will find a Python script that displays a welcome message, which might be a clue or an entry point for further enumeration.

<img width="1200" height="446" alt="image" src="https://github.com/user-attachments/assets/cf5e76e4-5d0b-4fbc-92d5-3d8650da4f55" />


🔹 **Step 5:** Now try deploying and testing the available functions in the Lambda. When you run a test from the Test tab, the logs display the welcome message from the code we saw earlier, returned in JSON format.

<img width="1200" height="454" alt="image" src="https://github.com/user-attachments/assets/258e5481-4c9c-4d17-bb93-12365d1cb6a3" />


🔹 **Step 6:** On closely inspecting the username and password, it becomes clear that we need to use AWS Secrets Manager. The password includes the path to the secret. Using that path and the boto3 library, let's write a script to retrieve the secret, as shown below:

```python
import boto3
import json
def lambda_handler(event, context):
 secret_name = "ctf/secret_flag"
 region_name = "us-east-1" # Replace with your region, e.g., ap-south-1
client = boto3.client('secretsmanager', region_name=region_name)
try:
 response = client.get_secret_value(SecretId=secret_name)
 secret = response['SecretString']
 except Exception as e:
 secret = str(e)
return {
 'statusCode': 200,
 'body': json.dumps(secret)
 }
```

🔹 **Step 7:** Now paste this code into the section where the welcome message code was previously located, as shown in the picture below, and then click on Deploy.

<img width="1200" height="447" alt="image" src="https://github.com/user-attachments/assets/e137f701-0b8b-409a-ae7f-e97215509e6e" />


🔹 **Step 8:** After deploying the code, go to the Test section, click on Save and Test, then open the log output. You will find the flag displayed as "THMxHYDPY{ctf_console_pwn3d}."

<img width="1200" height="456" alt="image" src="https://github.com/user-attachments/assets/8dc4297e-adc7-4a84-824b-c58b9038d9e9" />




**Happy Hacking!**
