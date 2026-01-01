# AWS EC2 Web Server Demo

This project contains a simple static HTML web page designed to demonstrate a basic web server deployment on Amazon EC2.

## Description

The `index.html` file is a styled web page that confirms successful deployment of a web server on an AWS EC2 instance. It features a clean, modern design with a gradient background and centered content box.

## Features

- Responsive design
- Modern CSS styling with gradients and shadows
- Confirmation message for EC2 deployment

## Local Development

To view the page locally:

1. Open `index.html` in any modern web browser
2. The page will display the deployment confirmation message

## AWS EC2 Deployment

This page is intended to be served from an AWS EC2 instance. To deploy:

1. Launch an EC2 instance with a web server (e.g., Amazon Linux with Apache/Nginx)
2. Upload the `index.html` file to the web server's document root
3. Ensure the security group allows HTTP/HTTPS traffic
4. Access the instance's public IP or domain

## Project Structure

```
EC2/
├── index.html    # Main web page
└── README.md     # This file
```

## License

This project is for demonstration purposes. Feel free to modify and use as needed.