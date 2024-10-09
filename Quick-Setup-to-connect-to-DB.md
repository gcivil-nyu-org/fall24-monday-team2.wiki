# Quick Startup Guide

### 1. **Download and Install AWS CLI**
   To manage your AWS services, you'll need to install the AWS Command Line Interface (CLI). Follow the instructions below for your OS:

   - **Windows**: Download the MSI installer [here](https://awscli.amazonaws.com/AWSCLIV2.msi).
   - **macOS**: Run the following in your terminal:
     ```bash
     brew install awscli
     ```
   - **Linux**: Run the following in your terminal:
     ```bash
     curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
     unzip awscliv2.zip
     sudo ./aws/install
     ```

### 2. **Verify Installation**
   Once AWS CLI is installed, verify the installation by running the following in your terminal or command prompt:
   ```bash
   aws --version
```


### 3. **Configure AWS CLI**
   Configure your AWS credentials by running:
   ```bash
   aws configure
```

### 4. **Pull from the Develop Branch**
```
git checkout develop
git pull origin develop
```

### 5. **Activate Virtual Environment**
```
venv\Scripts\activate
source venv/bin/activate
```

### 6. **Run the DynamoDB Test**
```
python test_dynamodb.py
```