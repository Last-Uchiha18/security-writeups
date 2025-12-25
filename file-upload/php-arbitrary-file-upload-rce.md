# Arbitrary File Upload Leading to Remote Code Execution (PHP)

## Overview

Arbitrary file upload vulnerabilities arise when an application allows users to upload files without enforcing strict validation on file type, storage location, and execution permissions. When combined with unsafe server configuration, this can escalate from a simple upload flaw to full **remote code execution (RCE)**.

This analysis examines how improper trust boundaries between user input, file storage, and server execution context lead to code execution in a PHP-based web application.

---

## Root Cause

The vulnerability stems from **treating uploaded files as data while storing them in an executable context**.

Specifically:

* No effective validation of file extensions or content
* Uploaded files stored within the web server’s document root
* Server configured to execute PHP files regardless of origin

The application implicitly trusted that uploaded content would be “images”, but failed to enforce that assumption at any technical boundary.

---

## Initial Observation & Hypothesis

The application exposed a feature that allowed users to upload images and
subsequently retrieve them via a dedicated endpoint.

While inspecting the upload request and server responses, I observed that:
- The backend was PHP-based
- Uploaded files were retrievable without transformation
- No server-side error was triggered when non-image content was submitted

This suggested that file type enforcement, if present, was either superficial or
absent, and that uploaded files might be handled directly by the web server.

---

## Exploitation Path

1. Upload a file containing PHP code while bypassing the application’s intended file-type constraints
2. Access the uploaded file via the provided endpoint
3. The web server interprets the file as PHP and executes it
4. Arbitrary commands execute with the privileges of the web server process

At this point, the vulnerability escalates from a file handling issue to full remote command execution.

---

## Execution Verification

At this stage, the critical question was not whether files could be uploaded,
but whether the server would *execute* them.

I tested this by uploading a minimal PHP file and accessing it through the
application’s retrieval endpoint. The server response confirmed that the file
was interpreted by the PHP runtime rather than served as inert data.

This observation established that the upload directory existed within an
executable context, converting the issue from unsafe file handling into
remote code execution.


## Why It Works (PHP & Server Execution Context)

The core failure was not the ability to upload a file, but the assumption that
uploads would never cross into the application’s execution boundary.

If the same file had been stored outside the webroot or served through a
static file handler, the payload would have remained inert. Execution occurred
only because the server treated user-supplied content as application code.


Key contributing factors:

### 1. PHP Execution Model

PHP files are executed server-side whenever the web server routes a request to the PHP interpreter. If an uploaded file is treated as PHP, its contents are executed rather than displayed.

### 2. Inadequate File Validation

Relying on client-side checks, MIME types, or file extensions is insufficient. Without server-side validation and enforcement, user-controlled input crosses a critical trust boundary.

### 3. Webroot Storage

Storing uploaded files inside the document root allows attackers to directly invoke them via HTTP requests. This collapses the separation between **user data** and **application code**.

### 4. Absence of Execution Controls

The server permitted execution of PHP code in the upload directory, rather than treating uploads as inert data.

Together, these conditions allow an attacker to introduce and execute arbitrary code.

---

## Impact

Successful exploitation results in:

* Arbitrary command execution
* File system access within server permissions
* Potential credential disclosure
* Lateral movement depending on environment configuration

In real-world deployments, this frequently leads to full application compromise.

---

## Defensive Considerations

Mitigations must focus on **breaking the execution chain**, not just filtering inputs:

* Store uploaded files **outside the webroot**
* Enforce strict server-side allowlists for file types
* Rename uploaded files using non-user-controlled identifiers
* Disable script execution in upload directories
* Treat file uploads as a trust boundary, not a convenience feature

Ultimately, file upload vulnerabilities persist because applications conflate *user data* with *executable resources*.

---

## Key Takeaways

1. File upload flaws are rarely isolated issues; they often become RCE due to server configuration.
2. Input validation alone is insufficient without execution-context isolation.
3. Trust boundaries between data storage and code execution must be explicit and enforced.
4. Secure design matters more than payload filtering.



