# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
import platform
import http.server
import socketserver

# Get laptop configuration details
html_content = f"""
<!DOCTYPE html>
<html>
<head>
    <title>Laptop Configuration</title>
</head>
<body>
    <h1>Laptop Configuration Details</h1>
    <p>Operating System: {platform.system()}</p>
    <p>Processor: {platform.processor()}</p>
    <p>Machine Architecture: {platform.machine()}</p>
    <p>Python Version: {platform.python_version()}</p>
</body>
</html>
"""

# Create HTML file
with open("index.html", "w") as file:
    file.write(html_content)

# Start webserver
PORT = 8000
Handler = http.server.SimpleHTTPRequestHandler

with socketserver.TCPServer(("", PORT), Handler) as server:
    print("Server started at http://127.0.0.1:8000")
    server.serve_forever()

# OUTPUT:
<img width="1917" height="1078" alt="EX01_Output png" src="https://github.com/user-attachments/assets/5b82f7b3-936b-46e8-922d-f4a933f52d5d" />


# RESULT:
The program for implementing simple webserver is executed successfully.
