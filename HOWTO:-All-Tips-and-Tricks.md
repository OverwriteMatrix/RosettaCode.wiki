# HOWTO: Adding External Jar Files to A Maven Java Project in NetBeans IDE

From Stack Overflow: https://stackoverflow.com/questions/17693040/adding-external-jar-to-maven-project-in-netbeans

From the NetBeans forum:
1. Open the Projects tab.
2. Right-click on Dependencies.
3. Select Add dependency.
4. Set groupId to: group.id (can be anything)
5. Set artifactId to: artifact.id (can be anything)
6. Set version to: 1.0 (can be anything)
7. Click Add to continue.

Dependency is added to pom.xml and appears under the Libraries node of Maven project. Continue:
1. Expand Dependencies.
2. Right-click on library (e.g., group.id).
3. Select Manually install artifact.
4. Set Artifact to install with the Java Archive (.jar) file path.
5. Click Install locally.
6. Library is installed locally with dependency attributes (coordinates) entered in steps 4 - 6.

I found those instructions helpful when going through the NetBeans GUI. Basically when right clicking to add a 
dependency, the group id, version, and name must be populated with anything. Then that "dependency" will be listed 
in the dependency drop down. Right click on that newly created dependency and right click to install locally and 
navigate to the appropriate jar file.

I found this helpful when working with lots of different Java libraries during my time at my 1st Co-Op


# HOWTO: Download and Install Gradle on Windows

### Gradle Download And Installation On Windows | Gradle Tutorial For Beginners | Simplilearn
### by: Simplilearn on YouTube
- Video Link: https://www.youtube.com/watch?v=2RUX3JS4FWQ&t=305s
- Gradle Releases: https://gradle.org/releases/


### Creating a New Gradle Project w/ Windows Command Prompt
1. Open Command Prompt (cmd)
2. Navigate to your home directoy
   - cd %USERPROFILE%
3. Create a projects folder if it doesn't exist
   - mkdir Projects
4. Move (cd) into the new folder
   - cd Projects
5. Create a new Gradle project directory
   - mkdir ExampleProjectFolderName
   - cd ExampleProjectFolderName
6. Run Gradle init or Gradle init --stacktrace
   - gradle init
   - gradle init --stacktrace

### Difference Between gradle init and gradle init --stacktrace

1️⃣ gradle init
 - This initializes a new Gradle project in the current directory.
 - It sets up the necessary Gradle files, like build.gradle, settings.gradle, and the project structure.
 - You may be prompted to select a project type (basic, application, library, etc.).
 - If no errors occur, this is all you need!

2️⃣ gradle init --stacktrace
 - This does the same initialization process but with extra debugging information.
 - If an error occurs during initialization, Gradle provides a detailed stack trace of the failure.
 - Useful for troubleshooting issues like missing dependencies, permission issues, or misconfigurations.

When Should You Use --stacktrace?
 - If gradle init fails unexpectedly.
 - If you need to diagnose a problem with your Gradle setup.
 - If you're getting vague error messages like BUILD FAILED without details.

✅ In most cases, gradle init is enough, but if something goes wrong, use gradle init --stacktrace for debugging! 🚀

# HOWTO: Download Files from GitHub
https://docs.github.com/en/get-started/start-your-journey/downloading-files-from-github

1. Click on the "<> Code" tab of the repository
2. Go into the main section of a repository and click the large green "<> Code" button in the top-right
3. Click "Download ZIP"

# HOWTO: Change the Default Visual Studio Project Location

Tools --> Options --> Projects and Solutions --> Location

# HOWTO: Creating a Website with Visual Studio 2022
Video: https://www.youtube.com/watch?v=o_lmRHkLvp8

### Prerequisites: Install ASP.NET and web development
1. Open VS 2022
2. Click Create New Project
3. Scroll all the way down and click Install more tools and features
4. Install ASP.NET and web development (Usually top-left one)
### Creating the Website/LocalHost
1. Open VS 2022
2. Continue w/o Code
3. Press Shift + Alt + O
4. Press create new site in the top-right
5. Open the new site by clicking on it and then open
6. Create new files and run it to see code