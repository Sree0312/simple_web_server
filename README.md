# EX01 Developing a Simple Webserver

# Date:20/11/2026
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
```
index.html
<html>
    <head>
        <title>LAPTOP CONFIGURATION</title>
    </head>
    <body>
        <h2>LAPTOP CONFIGURATION DETAILS</h2>
        <table border="1">
            <tr>
                <th>DETAILS</th>
                <th>CONFIGURATION</th>
            </tr>
            <tr>
                <td>Operating System</td>
                <td>Windows</td>
            </tr>
            <tr>
                <td>Processor</td>
                <td>Intel64 Family 6 Model 186 Stepping 2, GenuineIntel</td>
            </tr>
            <tr>
                <td>Machine Architecture</td>
                <td>AMD64</td>
            </tr>
            <tr>
                <td>Python Version</td>
                <td>3.14.7</td>
            </tr>
        </table>
    </body>
</html>

server.py
import platform
from http.server import HTTPServer, SimpleHTTPRequestHandler

print("Laptop Configuration Details")

os = platform.system()
processor = platform.processor()
machine = platform.machine()
version = platform.python_version()

html = """
<html>
    <head>
        <title>LAPTOP CONFIGURATION</title>
    </head>
    <body>
        <h2>LAPTOP CONFIGURATION DETAILS</h2>
        <table border="1">
            <tr>
                <th>DETAILS</th>
                <th>CONFIGURATION</th>
            </tr>
            <tr>
                <td>Operating System</td>
                <td>""" + os + """</td>
            </tr>
            <tr>
                <td>Processor</td>
                <td>""" + processor + """</td>
            </tr>
            <tr>
                <td>Machine Architecture</td>
                <td>""" + machine + """</td>
            </tr>
            <tr>
                <td>Python Version</td>
                <td>""" + version + """</td>
            </tr>
        </table>
    </body>
</html>
"""

with open("index.html", "w") as file:
    file.write(html)

server = HTTPServer(("localhost", 8000), SimpleHTTPRequestHandler)

print("Server started at http://localhost:8000")

server.serve_forever()
```


# OUTPUT:
<img width="1916" height="1027" alt="Screenshot 2026-11-20 190127" src="https://github.com/user-attachments/assets/fc94824d-deb9-44a8-a897-84d318190157" />

<img width="946" height="212" alt="Terminal" src="https://github.com/user-attachments/assets/a32434dc-34bf-434e-a61d-f45f4887d945" />


# RESULT:
The program for implementing simple webserver is executed successfully.
