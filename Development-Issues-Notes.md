
### ChatGPT Mistakes during the project

- `gui-timezone-clock.py` deleted on local repo but remained on the remote repo?
-- I needed to delete this file from the Github repo because in the early phases we made a copy and moved it to another folder and did not delete this. I confirmed with ChatGPT if we need it and why it was never addressed. 
- Assumed that the app will start automatically start whenever a user opens their desktop.
- Kept mentioning installing `pip` dependences when I ever after telling it multiple times that we aren’t going to use Python libraries cause we don’t need them, the system dependencies will work.
- More of a mistake on my part but I had to re-due the game plan because ChatGPT had a hard time understanding that the app I wanted to use for CI/CD was going to be on a desktop environment that needs a KDE and was not a headless app. I leaned that next time I should go for a service instead to integrate and deploy. If I use AI again to game plan, hopefully I won’t run into this issue again.

***

### Things to keep in mind

- The Time Zone Clock app is not for headless environments
- The Time Zone Clock app: CI (Continues Integration) installs system deps even though runtime does not. Meaning the CI will install system deps and does not need to run any computer instructions during the app’s runtime in order to work.
- The application must behave **exactly the same** as it does now.
- Making edits while root vs not root
    - File ownership and SSH key issues creep in later
    - Don’t make a habit to work in root
- How to think about DevOps when game planning
    
    Most people leap straight to:
    
    - Docker
    - Kubernetes
    - CI pipelines
    
    without understanding what problem they’re solving.
    
    You’re doing the opposite:
    
    - Understand the app
    - Understand the environment
    - Then decide what needs automation
    
    That’s the right order.

***

## Issue: ChatGPT Pip dependencies issues

**Symptom**

Chatgpt is writing some of the code with `install apt python3-pip` when we don't need it for this project. Those packages are python deps and Tkinter uses system deps so trying to install pip will not work anyways. Plus I was running into issues with the `install.sh` that was not printing echo syntax at the bottom of the script. 

**Root Cause**

ChatGPT mentioned it was a best practice tendency when it came to building with Python.

**Fix**

Had to manually change some documents and keep reminding ChatGPT to stop adding pip instructions.  

**Takeaway**

Learned about the different dependences for Linux, development and project planning using AI, and AI can 100% make mistakes. 

## Issue: ChatGPT making it’s assumptions

**Symptom**

Caught ChatGPT early in the beginning stages of game planning this project that it wanted to make the time-zone-clock app start on it’s own whenever the user would run the [install.sh](http://install.sh/). 

**Root Cause**

Based from what I was able to gather, it assumed that the app was mention for kiosks machines. This was an issue the first time I was working on this app, it wanted to write lines for starting the app whenever the operating system started. 

**Fix**

Confirmed with ChatGPT to exclude this idea from the game plan 

**Takeaway**

Again, AI can be wrong. It did however gave me some additional prospective on how software developers should think whenever their building apps. As in, how to build something and think about how the actual user will be using your app. 

## Issue: YML formatting issues

**Symptom**

Was running into formatting issues with the YML file I made for Github Actions.

**Root Cause**

Improper dashes, spaces and names 

**Fix**

Ran code through Github Co-pilot. Wanted to compare mine with Co-pilot and see what I was missing. It also propose a handful of other fixes for the YML file and I ended up uses this one over the one ChatGPT created.  

**Takeaway**

I might end up using a proper IDE on my Virtual Machines and just copy and paste code because writing long strings of code in `nano` or `vim` is harder to spot those syntax errors before it gets pushed. 

## Issue: File structure issues

**Symptom**

I had multiple subfolders with the same name buried within the `.github` folder

**Root Cause**

It must have been when I tried to `mv` the `ci.yml` file but it was me that made multiple subfolders 

**Fix**

I had to make a copy of the yml file and then re-create the whole file structure from scratch. I kept renaming files and directory to the yml file. 

**Takeaway**

Get better at using the `mv` command. I thought I knew how to use it but I kept just renaming files. Also, learned that GitHub Actions require the parent directory of the workflow directory  to have a `.`. For example, `.github/workflows`. If not, GitHub will skip it.