# Node Js Stripe Application Deployed on AWS EC2

### Project Overview
This project demonstrates deploying a Node.js application integrated with Stripe API on AWS EC2.

### Tech Stack
- Node.js
- Express
- Stripe API
- AWS EC2

### Deployment Steps
1. Launch EC2 instance
2. SSH into server
3. Install Node.js & npm
4. Clone repository
5. Configure environment variables (.env)
6. Install dependencies
7. Start the server

### Run Application
npm install
npm start

### Environment Variables
DOMAIN="http://localhost:3000"
PORT=3000
STATIC_DIR="./client"
PUBLISHABLE_KEY=""
SECRET_KEY=""

### Demo set up an AWS EC2 instance

1. Create an IAM user & login to your AWS Console
    - Access Type - Password
    - Permissions - Admin
2. Create an EC2 instance
    - Select an OS image - Ubuntu
    - Create a new key pair & download `.pem` file
    - Instance type - t3.micro
3. Connecting to the instance using ssh

### Author 
Jerome Cruz
