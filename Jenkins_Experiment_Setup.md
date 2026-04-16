# Jenkins CI/CD Pipeline Experiment

This document provides a step-by-step walkthrough of setting up Jenkins locally, configuring an administrator, and creating a declarative pipeline to simulate a CI/CD process involving code compilation, testing, and deployment.

## 1. Prerequisites & Downloading Jenkins

1. **Java Environment:** Ensure you have Java installed on your system (Jenkins requires Java JDK 17 or higher; this experiment used Java 24).
2. **Dedicated Directory:** We created a directory named `jinkins` to isolate all Jenkins components and its home folder (`jenkins_home`).
3. **Download Jenkins:** We fetched the latest stable `jenkins.war` executable file directly from the Jenkins repository:
   ```bash
   Invoke-WebRequest -Uri "https://get.jenkins.io/war-stable/latest/jenkins.war" -OutFile "jenkins.war"
   ```

## 2. Running Jenkins

Instead of installing Jenkins as a system service, we ran it directly from the executable archive. To ensure files were not scattered across the computer, the `JENKINS_HOME` environment variable was set locally.

```powershell
$env:JENKINS_HOME = ".\jenkins_home"
java -jar jenkins.war --enable-future-java --httpPort=8080
```
*(The `--enable-future-java` flag was required because the system was running Java 24, which is newer than the standard baseline).*

## 3. Initial Setup & Unlocking Jenkins

1. Once the server showed "**Jenkins is fully up and running**" in the console, we navigated to `http://localhost:8080` in the web browser.
2. The initial "Unlock Jenkins" page required a secret key. This was fetched from:
   `jenkins_home\secrets\initialAdminPassword`
3. After unlocking, we clicked the **"Install suggested plugins"** button. This automatically downloaded the essential extensions required for Pipeline execution and Git integration.

## 4. Creating the Administrative User

When prompted to create the First Admin User, the following credentials were provided for this experiment:

- **Username:** `admin`
- **Password:** `Admin@123`
- **Full Name:** `Administrator`
- **Email Address:** `admin@example.com`

The instance URL was left as `http://localhost:8080/`, and we proceeded to the Jenkins Dashboard.

## 5. Creating a Pipeline Job

To automate tasks such as code compilation, testing, and deployment, we set up a new Pipeline item.

1. Clicked **"New Item"** from the left navigation menu.
2. Entered the name **`MyPipelineExperiment`**.
3. Selected the **"Pipeline"** job type and clicked **OK**.
4. In the configuration page, scrolled down to the **Pipeline** section and provided a Declarative Pipeline script.

### Pipeline Script Explanation

```groovy
pipeline {
    agent any
    stages {
        stage('Compile') {
            steps { 
                echo 'Code compilation step' 
            }
        }
        stage('Test') {
            steps { 
                echo 'Code testing step' 
            }
        }
        stage('Deploy') {
            steps { 
                echo 'Code deployment step' 
            }
        }
    }
}
```

- `pipeline {}`: The structural wrapper for Declarative Pipeline syntax.
- `agent any`: Instructs Jenkins to allocate any available executor (node) on the system to run the build.
- `stages {}`: Contains a sequence of individual `stage` execution blocks.
- **Compile, Test, Deploy**: These are the simulated steps. In a production scenario, the `echo` commands would be replaced by actual build commands like `mvn clean compile`, `npm test`, or deploy scripts.

## 6. Execution & Verification

1. Saved the job configuration.
2. On the project page, clicked **"Build Now"**.
3. Navigated to the **Console Output** of the build run (e.g., `#1` or `#2`).
4. Verified that all stages succeeded and returned a green checkmark indicating successful compilation, testing, and deployment simulations. 

---
*This experiment successfully demonstrates the foundational capability of Jenkins to orchestrate automated task workflows.*
