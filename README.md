# 🛒 Greencart – Online Grocery Delivery Website

Greencart is a **full-stack grocery delivery e-commerce web application** built using the **MERN stack (MongoDB, Express, React, Node.js)**.

It offers a smooth shopping experience for users, a seller dashboard for managing products, and online payment integration through **eSewa**.

In addition to application development, this project includes a practical **AWS DevOps implementation** using Jenkins, Docker, Amazon ECR, Amazon EC2, and Docker Compose to build, containerize, and deploy the application.

---

## 🚀 Features

### 👤 User Features
- Browse grocery products by category.
- View product details with images and pricing.
- Add items to cart and manage quantities.
- Select delivery address.
- Checkout using the eSewa payment gateway.
- Responsive and user-friendly interface.
- User authentication and authorization.

### 🧑‍💼 Seller/Admin Features
- Seller dashboard.
- Add, update, and delete products.
- Manage product listings.
- Upload product images using Cloudinary.

---

## 🛠 Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- React Router
- Axios
- Nginx (production web server)

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Multer

### Payment Gateway
- **eSewa (Nepal Online Payment System)**
- eSewa Sandbox Integration

### Cloud & DevOps
- Amazon Web Services (AWS)
- Amazon EC2
- Amazon Elastic Container Registry (ECR)
- AWS IAM Roles and Policies
- Jenkins
- Docker
- Docker Compose
- CloudWatch
- Git and GitHub

### External Services
- MongoDB Atlas – Cloud database
- Cloudinary – Product image storage

---

## 📂 Project Structure

```text
Greencart-grocery--web/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
├── backend/
│   ├── configs/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── Dockerfile
│   └── package.json
│
├── compose.yaml
├── Jenkinsfile
├── .gitignore
├── README.md
└── package.json
```

---

## ⚙️ Local Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Sanik1100/Greencart-grocery--web.git

cd Greencart-grocery--web
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory and configure the required environment variables.

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

Add the required eSewa configuration and other application settings to the environment file.

Start the backend:

```bash
npm run server
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend development server will be available at the local Vite address displayed in your terminal.

---

## ☁️ AWS DevOps Implementation

One of the main objectives of this project was to understand how a full-stack application can be built, containerized, and deployed using AWS and DevOps tools.

The application was deployed using two separate EC2 instances:

1. Jenkins EC2 – CI pipeline and Docker image building.
2. Greencart EC2 – Running the frontend and backend application containers.

### 🏗️ AWS Architecture

```text
                  Developer
                      |
                      v
                   GitHub
                      |
                      v
              Jenkins EC2 Instance
                      |
                Jenkins Pipeline
                      |
             +--------+--------+
             |                 |
             v                 v
       Build Backend     Build Frontend
       Docker Image      Docker Image
             |                 |
             v                 v
        Test Image        Test Image
             |                 |
             +--------+--------+
                      |
                      v
                Amazon ECR
              Private Registry
                      |
              +-------+-------+
              |               |
              v               v
        Backend Image    Frontend Image
              |               |
              +-------+-------+
                      |
                      v
             Greencart EC2 Instance
                      |
                 Docker Compose
                      |
              +-------+-------+
              |               |
              v               v
        Backend Container  Frontend Container
           Node.js             Nginx
              |               |
              +-------+-------+
                      |
                      v
                 Application
                      |
             +--------+--------+
             |                 |
             v                 v
         MongoDB Atlas      Cloudinary
```

---

## 🔄 CI Pipeline Using Jenkins

Jenkins was installed and configured inside a Docker container on a dedicated AWS EC2 instance.

The Jenkins pipeline connects to the GitHub repository and automates the Docker image building and publishing process.

### Jenkins Pipeline Stages

1. **Welcome**
   - Initializes the pipeline and displays build information.

2. **Build Backend**
   - Builds the backend Docker image using the backend production Dockerfile.

3. **Build Frontend**
   - Builds the frontend Docker image using the frontend production Dockerfile.

4. **Test Images**
   - Performs basic checks to verify that the generated Docker images can run.

5. **Login to Amazon ECR**
   - Authenticates Jenkins with Amazon ECR using AWS CLI and the EC2 IAM role.

6. **Push Backend Image**
   - Pushes the backend image to the private ECR backend repository.

7. **Push Frontend Image**
   - Pushes the frontend image to the private ECR frontend repository.

### Docker Image Tagging

Images are tagged dynamically using the Jenkins build number.

```groovy
IMAGE_TAG = "build-${BUILD_NUMBER}"
```

Example:

```text
Build 1 → build-1
Build 2 → build-2
Build 3 → build-3
```

This helps identify images generated by individual Jenkins builds.

---

## 🐳 Docker Containerization

The frontend and backend are containerized separately using individual production Dockerfiles.

### Backend Docker Image

- Built using Node.js 22 Alpine.
- Uses a multi-stage Docker build.
- Installs production dependencies using `npm ci --omit=dev`.
- Runs the Express backend on port `4000`.

### Frontend Docker Image

- Built using React and Vite.
- Generates optimized production frontend files.
- Uses Nginx to serve the production application.
- Runs on port `80`.

### Container Communication

Docker Compose creates a private bridge network that allows the frontend and backend containers to communicate.

Nginx acts as a reverse proxy and forwards `/api/` requests to the backend service.

The backend port is not directly exposed to the public internet.

---

## 📦 Amazon Elastic Container Registry (ECR)

Two private ECR repositories were created to store the Docker images.

| Repository | Purpose |
|---|---|
| `greencart-backend` | Stores backend Docker images |
| `greencart-frontend` | Stores frontend Docker images |

Example image references:

```text
818360848045.dkr.ecr.ap-southeast-2.amazonaws.com/greencart-backend:build-3

818360848045.dkr.ecr.ap-southeast-2.amazonaws.com/greencart-frontend:build-3
```

Both repositories use immutable image tags to prevent existing tags from being overwritten.

---

## 🚀 Deployment on Amazon EC2

A separate EC2 instance was configured to host the Greencart application.

The deployment process involves:

1. Installing Docker Engine and Docker Compose.
2. Configuring an EC2 IAM role with ECR read permissions.
3. Authenticating with Amazon ECR.
4. Pulling frontend and backend Docker images.
5. Configuring application environment variables.
6. Creating a Docker Compose configuration.
7. Starting the application containers.

### Pull Docker Images from ECR

Authenticate with Amazon ECR:

```bash
aws ecr get-login-password --region ap-southeast-2 | \
docker login --username AWS --password-stdin \
818360848045.dkr.ecr.ap-southeast-2.amazonaws.com
```

Pull the backend image:

```bash
docker pull 818360848045.dkr.ecr.ap-southeast-2.amazonaws.com/greencart-backend:build-3
```

Pull the frontend image:

```bash
docker pull 818360848045.dkr.ecr.ap-southeast-2.amazonaws.com/greencart-frontend:build-3
```

### Deploy Using Docker Compose

The application uses Docker Compose to manage both containers.

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

View application logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

---

## 🔐 AWS IAM and Security

IAM roles and policies were configured to provide secure AWS access to EC2 instances.

### Jenkins EC2 IAM Role

Configured with permissions to:
- Authenticate with Amazon ECR.
- Push backend Docker images.
- Push frontend Docker images.

### Greencart EC2 IAM Role

Configured with ECR read permissions to:
- Authenticate with Amazon ECR.
- Pull backend images.
- Pull frontend images.

**Important:** AWS access was provided through IAM roles rather than storing permanent AWS access keys on the EC2 instances.

### Security Groups

Security groups were configured to control network access.

- SSH access restricted to an authorized client IP.
- HTTP traffic allowed on port `80` for the application.
- Backend port `4000` remains internal to the Docker network.

### Environment Variables

Application credentials and configuration are stored in a protected `.env` file on the application server.

Sensitive values are not committed to GitHub.

---

## 🗄️ External Cloud Services

### MongoDB Atlas

MongoDB Atlas is used as the cloud database.

The backend connects to MongoDB using the `MONGODB_URI` environment variable.

The EC2 public IP address is configured in the MongoDB Atlas network access list.

### Cloudinary

Cloudinary handles product image storage.

The backend communicates with Cloudinary using environment-based credentials.

### eSewa Sandbox

The project integrates eSewa sandbox payment processing for testing checkout and payment functionality.

---

## ✅ Deployment Verification

The following tests were successfully performed after deployment:

### Jenkins and Docker
- [x] Jenkins successfully connects to the GitHub repository.
- [x] Backend Docker image builds successfully.
- [x] Frontend Docker image builds successfully.
- [x] Generated images pass basic runtime checks.
- [x] Jenkins authenticates with Amazon ECR.
- [x] Backend image successfully pushed to ECR.
- [x] Frontend image successfully pushed to ECR.

### AWS EC2 Deployment
- [x] Both images successfully pulled from ECR.
- [x] Docker Compose starts both containers.
- [x] Backend container health check returns HTTP 200.
- [x] Frontend is accessible through the EC2 public IP.
- [x] Nginx successfully proxies API requests to the backend.
- [x] Backend port is not publicly exposed.

### Application Testing
- [x] Homepage loads successfully.
- [x] User authentication tested.
- [x] MongoDB Atlas connection verified.
- [x] Product images load successfully.
- [x] Seller dashboard tested.
- [x] Product image upload tested.
- [x] eSewa sandbox payment tested.

---

## 📈 Current CI/CD Workflow

The current implementation automates continuous integration and image publishing through Jenkins.

Deployment to the application EC2 instance is currently performed as a separate step.

```text
GitHub
  |
  v
Jenkins
  |
  v
Build Frontend and Backend
  |
  v
Test Docker Images
  |
  v
Push Images to Amazon ECR
  |
  v
Pull Images on Greencart EC2
  |
  v
Docker Compose Deployment
  |
  v
Greencart Application Running
```

---

## 🔮 Future Improvements

- [ ] Register and configure a custom `.com.np` domain.
- [ ] Configure HTTPS and SSL certificates.
- [ ] Improve production cookie and CORS configuration.
- [ ] Improve backend health and readiness checks.
- [ ] Automate deployment after successful ECR image publishing.
- [ ] Implement deployment rollback procedures.
- [ ] Improve application monitoring and alerting using CloudWatch.
- [ ] Learn and implement Terraform for AWS infrastructure provisioning.

---

## 🎯 Learning Outcomes

This project provided practical experience with:

- Full-stack MERN application deployment.
- AWS EC2 infrastructure.
- Jenkins CI pipeline implementation.
- Docker image creation and containerization.
- Multi-container application deployment using Docker Compose.
- Amazon ECR private image repositories.
- IAM roles, policies, and temporary AWS credentials.
- Nginx reverse proxy configuration.
- Cloud database and image storage integration.
- Application troubleshooting and deployment verification.

---

## 📌 Project Status

**Successfully deployed and functionally tested on AWS EC2.**

The Jenkins CI pipeline, Docker image building, Amazon ECR integration, and application deployment are working.

Custom domain configuration, HTTPS, and fully automated continuous deployment are planned as future improvements.

---

## 👨‍💻 Author

Project Repository: [Greencart Grocery Web](https://github.com/Sanik1100/Greencart-grocery--web)

---

## 🙏 Credits

- Original project inspiration: [YouTube Tutorial](https://youtu.be/PaQX0pktLnw?si=qXcpcCB2cKJc_lCV)
- Customized by replacing Stripe with the eSewa payment gateway.
- Extended with AWS infrastructure, Jenkins automation, Docker containerization, and Amazon ECR deployment for DevOps learning purposes.
