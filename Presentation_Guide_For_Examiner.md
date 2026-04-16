# How to Present Your Jenkins Experiment to the Examiner

This quick guide lists the commands you need to run to show your working setup, and provides step-by-step instructions on how to demonstrate the CI/CD pipeline output inside the Jenkins dashboard.

## Phase 1: Showing the Setup (Terminal/Command Prompt)

Before opening the browser, show the examiner that you have set up Jenkins locally by running the application from the command line.

**1. Navigate to your project folder:**
Open your command prompt or PowerShell and go to your Jenkins folder:
```bash
cd "d:\Salessss\Devops Practical\jinkins"
```

**2. Start the Jenkins Server:**
Execute the following commands to set the workspace and start the server:
```powershell
$env:JENKINS_HOME = ".\jenkins_home"
java -jar jenkins.war --enable-future-java --httpPort=8080
```
> **Tip for the Viva:** Explain to the examiner that setting `$env:JENKINS_HOME` keeps all configuration inside this local folder, rather than cluttering your system's user directory.

*Wait until the console outputs: `Jenkins is fully up and running`.*

---

## Phase 2: Demonstrating the CI/CD Pipeline (Web Browser)

Once the server is running, you'll want to show them the automated pipeline job orchestrating the compilation, testing, and deployment stages.

**Step 1: Access the Dashboard**
1. Open your web browser and go to: `http://localhost:8080`
2. Log in using the credentials you created:
   - **Username:** `admin`
   - **Password:** `Admin@123`

**Step 2: Locate the Job**
1. On the main Jenkins dashboard page, you will see a list of jobs.
2. Click on the job named **`MyPipelineExperiment`**.

**Step 3: Show the Pipeline Script (Optional but highly recommended)**
1. On the `MyPipelineExperiment` project page, click **"Configure"** on the left-hand menu.
2. Scroll to the very bottom to the **"Pipeline"** section.
3. Show the examiner the Groovy script where you defined the explicit `Compile`, `Test`, and `Deploy` stages.
4. Click the **Jenkins Logo** in the top-left corner to return to the dashboard, or just press back.

**Step 4: Execute the Pipeline**
1. Back on the `MyPipelineExperiment` project page, click **"Build Now"** from the left-hand menu.
2. Under the **"Stage View"** section in the center of the screen, you will see a new build appear. It will visually show blocks representing the **Compile**, **Test**, and **Deploy** stages turning green as they succeed.

**Step 5: Show the Console Output (The proof of execution)**
1. In the **"Build History"** box on the bottom left, click on the flashing blue/green circle next to your new build number (e.g., `#3`).
   *(Alternatively, click the build number `#3` and then click **"Console Output"** on the left).*
2. The console output screen will appear. Scroll down and show the examiner the raw terminal logs.
3. Point out specific lines in the log:
   - `[Pipeline] stage`
   - `[Pipeline] { (Compile)`
   - `Code compilation step`
   - `[Pipeline] { (Test)`
   - `Code testing step`
   - `Finished: SUCCESS`

> **Note to Examiner:** "As you can see in the Console Output, Jenkins successfully interpreted our declarative pipeline script, provisioned the workspace, and executed the mock unit testing and deployment scripts sequentially, guaranteeing CI/CD automation."
