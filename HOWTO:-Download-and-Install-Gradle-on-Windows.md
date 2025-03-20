### Gradle Download And Installation On Windows | Gradle Tutorial For Beginners | Simplilearn
## by: Simplilearn on YouTube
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

