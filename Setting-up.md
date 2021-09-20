# 🛠 Setting up

Frequently used commands

# 📦 Clone repo

```bash
git clone https://github.com/RoshniP/car-review-RESTapi ./car_api
```

# 📂 Ready to be use

```bash
cd car_api
npm install
```

# 🌏 Setting up environments

Create  .env file in the root directory with the following contents

```bash
MONGODB_URL=YourConnectionString
# Example Connection String:-  
# mongodb://127.0.0.1:27017/rest-api-nodejs-mongodb
# mongodb://[MongodbHost]:[PORT]/[DatabaseName]

JWT_SECRET=YourSecret
# Example Secret:-  abcdefghijklmnopqrstuvwxyz1234567890

JWT_TIMEOUT_DURATION="2 hours"
# You can place duration available here: https://github.com/auth0/node-jsonwebtoken#usage
# Search for "expiresIn" option on above link.

EMAIL_SMTP_HOST=YourSMTPHost
EMAIL_SMTP_PORT=YourSMTPPort
EMAIL_SMTP_USERNAME=YourSMTPUsername
EMAIL_SMTP_PASSWORD=YourSMTPPassword
# true for 465, false for other ports
EMAIL_SMTP_SECURE=false
```

# 🚚 Run Locally

```bash
npm run dev
```

You will know the server is running by checking the output of the command `npm run dev`

> `Connected to mongodb:YOUR_DB_CONNECTION_STRING
App is running ...

Press CTRL + C to stop the process.`

**Note:** `YOUR_DB_CONNECTION_STRING` will be your MongoDB connection string

## **ESLint**

### **Running Eslint**

`npm run lint`

You can set custom rules for eslint in `.eslintrc.json` file, Added at project root.

# 🚢 [Deployment](How%20to%20Deploy%20a9da6c5b84424f20b59029a795e4bb09/how%20e66985910a1d4190ad658ed4a2f50bb1.md)