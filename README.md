# Rme

⸻

Jenkins CI/CD Pipeline for Maven Web App

This setup uses three freestyle jobs (Build → Test → Deploy) and a Build Pipeline View.

⸻

Step 1: Open Jenkins
	•	Go to: http://localhost:8080
	•	Click New Item

⸻

Step 2: Create Build Job – MavenWeb_Build

1. Create Job
	•	Name: MavenWeb_Build
	•	Type: Freestyle project
	•	Click OK

2. Configure

Description
	•	“Web Build demo”

Source Code Management → Git
	•	Repository URL: GitMavenWeb repo URL
	•	Branch: */main or */master

Build Steps
Step 1:
	•	Add Build Step → Invoke top-level Maven targets
	•	Maven version: MAVEN_HOME
	•	Goals:

clean

Step 2:
	•	Add Build Step → Invoke top-level Maven targets
	•	Maven version: MAVEN_HOME
	•	Goals:

install

Post-build Actions
	1.	Archive the artifacts
	•	Files:

**/*


	2.	Build other projects
	•	Projects: MavenWeb_Test
	•	Trigger: Only if build is stable

Click Apply → Save

⸻

Step 3: Create Test Job – MavenWeb_Test

1. Create Job
	•	Name: MavenWeb_Test
	•	Type: Freestyle
	•	Click OK

2. Configure

Description
	•	“Test demo”

Build Environment
	•	Enable: Delete workspace before build starts

Build Step 1: Copy Artifacts
	•	Add Build Step → Copy artifacts from another project
	•	Project: MavenWeb_Build
	•	Build: Stable only
	•	Artifacts:

**/*



Build Step 2: Run Maven Tests
	•	Add Build Step → Invoke top-level Maven targets
	•	Maven version: MAVEN_HOME
	•	Goals:

test

Post-build Actions
	1.	Archive the artifacts
	•	Files: **/*
	2.	Build other projects
	•	Next project: MavenWeb_Deploy

Apply → Save

⸻

Step 4: Create Deploy Job – MavenWeb_Deploy

1. Create Job
	•	Name: MavenWeb_Deploy
	•	Type: Freestyle
	•	Click OK

2. Configure

Description
	•	“Web Code Deployment”

Build Environment
	•	Enable: Delete workspace before build starts

Copy Artifacts
	•	Add Build Step → Copy artifacts from another project
	•	Project: MavenWeb_Test
	•	Build: Stable only
	•	Artifacts: **/*

Post-build Action: Deploy WAR to Tomcat
	•	Add Post Build Action → Deploy WAR/EAR to a container
	•	WAR file:

**/*.war


	•	Context path:

Webpath


	•	Add container → Tomcat 9.x Remote
	•	Credentials:
	•	Username: admin
	•	Password: 1234
	•	Tomcat URL:

http://localhost:8085/



Click Apply → Save

⸻

Step 5: Create Pipeline View
	•	On Dashboard → click + beside “All”
	•	Name: MavenWeb_Pipeline
	•	Select: Build Pipeline View

Pipeline Flow
	•	Layout: Upstream/Downstream
	•	Initial job: MavenWeb_Build

Apply → Save

⸻

Step 6: Run Pipeline
	•	Click Run
	•	For each job (Build → Test → Deploy), click the black console icon to monitor logs
	•	Success jobs appear green

After Deploy
	1.	Open Tomcat Manager:

http://localhost:8085/


	2.	Login using Tomcat credentials
	3.	Under deployed applications, click your context path:

/webpath


	4.	Your web application ⸻


Objective
	1.	Configure and evaluate a Jenkins Pipeline.
	2.	Configure build triggers for the pipeline.
	3.	Create and run a Jenkins pipeline job using a pipeline script.
	4.	Capture screenshots of configuration and successful runs.

⸻

Job Creation Procedure (Pipeline Job)

1. Create a New Pipeline Job
	1.	Open Jenkins:
http://localhost:8080
	2.	Click New Item.
	3.	Enter a name, e.g. MavenWeb_Pipeline_Script.
	4.	Select Pipeline.
	5.	Click OK.

⸻

2. General Section
	•	Description:
Example:
Scripted pipeline for Maven Java project (build, test, package).

⸻

3. Build Triggers

Under Build Triggers, choose any trigger as required (as per task 2):

Examples:
	•	Build periodically → e.g. H/15 * * * * (every 15 minutes), or
	•	Poll SCM, or
	•	GitHub hook trigger for GITScm polling, or
	•	Manual only (if no box ticked).

You can choose any one trigger as “build trigger of your choice” as mentioned.

⸻

4. Pipeline Definition

In the Pipeline section:
	•	Definition: Pipeline script
	•	Script: paste the (corrected) pipeline code.

⸻

Corrected Pipeline Script

Your given script is basically correct but needs two fixes:
	•	Replace provide your github link with your actual GitHub repository URL.
	•	Remove #project name# (that is invalid syntax in Groovy).

Assuming the cloned folder is called mavenjava and the pom.xml is inside that folder:

pipeline {
    agent any

    tools {
        maven 'MAVEN-HOME'   // This must match the Maven name configured in Jenkins Global Tool Configuration
    }

    stages {
        stage('git repo & clean') {
            steps {
                // optional: delete folder if it exists (Windows)
                // bat 'rmdir /S /Q mavenjava'

                // clone your repo
                bat 'git clone https://github.com/<your-username>/<your-repo>.git mavenjava'

                // run mvn clean using the cloned project
                bat 'mvn clean -f mavenjava'
            }
        }

        stage('install') {
            steps {
                bat 'mvn install -f mavenjava'
            }
        }

        stage('test') {
            steps {
                bat 'mvn test -f mavenjava'
            }
        }

        stage('package') {
            steps {
                bat 'mvn package -f mavenjava'
            }
        }
    }
}

Notes:
	•	If Jenkins is on Linux, change bat to sh and commands accordingly (e.g. sh 'mvn clean -f mavenjava').
	•	If your repo name/folder is different, change mavenjava to your actual folder.

⸻

5. Apply and Save
	•	Click Apply
	•	Click Save

⸻

Running and Evaluating the Pipeline
	1.	Open the created job (e.g. MavenWeb_Pipeline_Script).
	2.	Click Build Now (or let the chosen trigger run it).
	3.	Check:
	•	The Build History shows new runs.
	•	Click a build number → Console Output to see each stage executing:
	•	git repo & clean
	•	install
	•	test
	•	package
	4.	A successful pipeline will show all stages green.

⸻

Screenshots to Capture (for lab record)

You should take screenshots of:
	1.	Job Configuration – General & Build Triggers
	•	Description section
	•	Selected Build trigger(s)
	2.	Job Configuration – Pipeline Section
	•	Definition: “Pipeline script”
	•	Full pipeline Groovy script visible
	3.	Build Execution
	•	Build history with successful run(s)
	•	Blue/green stage view (if Blue Ocean or classic stage view is installed)
	4.	Console Output / Stages
	•	Important logs: clone, mvn clean, mvn install, mvn test, mvn package

  Here are only the commands used in your Jenkins scripted pipeline.

git clone <your-github-repo-url> mavenjava

mvn clean -f mavenjava

mvn install -f mavenjava

mvn test -f mavenjava

mvn package -f mavenjava


Here is the exact, clear, step-by-step process to get your ngrok token.
You need this token to run:

ngrok config add-authtoken <your_token>

Follow these steps:

⸻

Step 1 — Go to ngrok website

Open:

https://dashboard.ngrok.com


⸻

Step 2 — Sign up / Log in

Use any method:
	•	Google account
	•	GitHub
	•	Email/password

After login, you will be automatically redirected to your ngrok dashboard.

⸻

Step 3 — Find your Authtoken

On the left side menu → click:

Getting Started → Your Authtoken

Or direct link:

https://dashboard.ngrok.com/get-started/your-authtoken

You will see something like:

Authtoken:
2fJkqHj923...xyzabc123

That long string is your token.

⸻

Step 4 — Copy the token

Copy the entire key.
Example (your key will be different):

2h3B3haQJ7D18Jk...Yt97sdjh12


⸻

Step 5 — Add it to ngrok

Run this in terminal (replace your key):

ngrok config add-authtoken <your_token>

Example:

ngrok config add-authtoken 2h3B3haQJ7D18JkYt97sdjh12

Output should show:

Authtoken saved to configuration file: /Users/<username>/.ngrok2/ngrok.yml


⸻

Step 6 — Start ngrok tunnel

For Jenkins (replace your Jenkins port):

ngrok http 8080

or

ngrok http 8085

You will see:

Forwarding    https://abc123.ngrok.io  ->  http://localhost:8085

Use that URL for GitHub webhook:

https://abc123.ngrok.io/github-webhook/


⸻
Now that your ngrok token is set, we continue with GitHub → Jenkins Webhook Setup (Working end-to-end).

Below are the exact next steps.

⸻

STEP 4 — Start ngrok tunnel for Jenkins

Run this in your terminal:

ngrok http 8080

(or use your Jenkins port: 8081 / 8085 / 9090 etc.)

You will see output like:

Forwarding    https://d4a2-110-225-xx-xx.ngrok.io -> http://localhost:8080

Copy the HTTPS URL.

Example:

https://d4a2-110-225-xx-xx.ngrok.io


⸻

STEP 5 — Configure GitHub Webhook
	1.	Go to GitHub → Your Repository → Settings
	2.	Left side → click Webhooks
	3.	Click Add Webhook

Fill this exactly:

Payload URL

https://<your-ngrok-id>.ngrok.io/github-webhook/

Example:

https://d4a2-110-225-xx-xx.ngrok.io/github-webhook/

Content type

application/json

Secret

Leave it empty.

Events

Choose:

Just the push event

Click Add Webhook.

⸻

STEP 6 — Configure Jenkins Job to accept webhook

Open your Jenkins job → Configure → scroll to:

Build Triggers

Check:

GitHub hook trigger for GITScm polling

Save.

⸻

STEP 7 — Test the Webhook

Go to your GitHub repo → Settings → Webhooks → Click your webhook.

Click:

Recent Deliveries

Click Redeliver.

If everything is correct, you will see:

Response: 200

And Jenkins will automatically start a new build.

⸻

Test using a real commit

Make any small change → push:

git add .
git commit -m "Testing Jenkins webhook"
git push

Immediately, Jenkins should start building.

⸻
docker pull jasonrivers/nagios
docker run --name nagios \ -d \ -p 8085:80 \ -p 5666:5666 \ jasonrivers/nagios
