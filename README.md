# EX01 Developing a Simple Webserver
## Date:25.11.2026

## AIM:
To develop a simple webserver to serve html pages and display the Device Specifications of your Laptop.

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
```
from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<!DOCTYPE html>
<html>
<head>
    <title>Top 4 Luxury Car Companies</title>
    <style>
        table, th, td {
            border: 1px solid black;
            border-collapse: collapse;
            padding: 8px;
        }
    </style>
</head>
<body>
    <table>
        <caption><h2>Top 4 Luxury Car Companies and Their Annual Profit</h2></caption>

        <tr>
            <th>S.No</th>
            <th>Company</th>
            <th>Annual Profit</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Porsche</td>
            <td>$5.2 Billion</td>
        </tr>

        <tr>
            <td>2</td>
            <td>BMW</td>
            <td>$13.0 Billion</td>
        </tr>

        <tr>
            <td>3</td>
            <td>Ferrari</td>
            <td>$1.4 Billion</td>
        </tr>

        <tr>
            <td>4</td>
            <td>Lamborghini</td>
            <td>$0.8 Billion</td>
        </tr>

    </table>
</body>
</html>
"""

class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Request received")
        self.send_response(200)
        self.send_header('Content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyHandler)

print("My webserver is running...")
httpd.serve_forever()
```

## OUTPUT:

<img width="413" height="487" alt="Screenshot 2026-11-30 140715" src="https://github.com/user-attachments/assets/aa1c48b4-5e92-4c15-bca2-b75cf91efde5" />


## RESULT:
The program for implementing simple webserver is executed successfully.
