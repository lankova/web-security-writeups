# Writeup: Remote Code Execution via Web Shell Upload

**Platform:** PortSwigger Web Security Academy  

## 🎯 Objective
The goal of this lab is to exploit a file upload vulnerability to execute arbitrary code on the server. Specifically, we need to upload a malicious PHP script that reads the contents of Carlos's secret file, located at `/home/carlos/secret`.

## 🛠️ Exploitation Steps

### Step 1: Upload a Legitimate File
1. Log in to the application with the provided credentials.
2. Navigate to the **My Account** page.
3. Upload a random image from your computer as your avatar.
4. In Burp Suite, go to **Proxy > HTTP history**, find the `GET` request that fetches your uploaded avatar, and send it to **Repeater**. This gives us the base URL structure for the files.

### Step 2: Create the Malicious Payload
Create a new file on your computer named `exploit.php` containing the following PHP code:
```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

### Step 3: Bypass Validation and Upload the Payload
In Burp, find the POST /my-account/avatar request and send it to Repeater.

Change the filename to exploit.php.

Change the Content-Type for the file part to image/jpeg to trick the server.

Send the request. The server should respond with a success message (e.g., The file avatars/exploit.php has been uploaded.).

### Step 4: Execute the Payload
Go back to the Repeater tab where you have the GET request from Step 1.

Change the path of the request to point to your newly uploaded payload:
GET /files/avatars/exploit.php HTTP/1.1

Send the request.

The server executes the PHP script and returns the secret in the response. The lab is solved.
