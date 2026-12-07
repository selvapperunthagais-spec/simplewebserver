# EX01 Developing a Simple Webserver
## Date:

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
from http.server import HTTPServer, BaseHTTPRequestHandler

# Step 1: HTML content creation displaying Windows Specifications
content = """
<!DOCTYPE html>
<html>
<head>
    <title>My Laptop Specifications</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        table { border-collapse: collapse; width: 60%; }
        th, td { border: 1px solid #dddddd; text-align: left; padding: 10px; }
        th { background-color: #f2f2f2; }
    </style>
</head>
<body>
    <h2>Device & Windows Specifications</h2>
    <table>
        <tr><th>Specification</th><th>Details</th></tr>
        <tr><td>Device Name</td><td>LAPTOP-XXXXXXX</td></tr>
        <tr><td>Processor</td><td>12th Gen Intel(R) Core(TM) i5-1235U @ 1.30 GHz</td></tr>
        <tr><td>Installed RAM</td><td>16.0 GB (15.7 GB usable)</td></tr>
        <tr><td>System Type</td><td>64-bit operating system, x64-based processor</td></tr>
        <tr><td>Edition</td><td>Windows 11 Home Single Language</td></tr>
        <tr><td>Version</td><td>23H2</td></tr>
    </table>
</body>
</html>
"""

## OUTPUT:
<img width="1012" height="485" alt="Screenshot 2026-12-07 155602" src="https://github.com/user-attachments/assets/1abb23d7-67bb-4498-ac6d-e2c19393beed" />


## RESULT:
The program for implementing simple webserver is executed successfully.
