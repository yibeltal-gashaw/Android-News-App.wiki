# FAQs

This section covers common questions and troubleshooting tips for the Android-News-App.

---

## 1. Build Failures Related to Java Version

**Q:** I get an error saying _"Android Gradle plugin requires Java 17. You are currently using Java 11."_ What should I do?

**A:**  
- Ensure your system’s `JAVA_HOME` points to JDK 17.  
- Install JDK 17 if you haven’t already: [Adoptium JDK 17](https://adoptium.net/).  
- Configure your IDE (Android Studio) to use JDK 17 under **File > Project Structure > SDK Location**.

---

## 2. Gradle Deprecation Warnings

**Q:** What do the Gradle deprecation warnings mean, and how can I fix them?

**A:**  
- These warnings indicate some build scripts or plugins use outdated features that will be removed in future Gradle versions.  
- Run the build with detailed warnings using:  
  ```bash
  ./gradlew build --warning-mode all
 ```
Review and update deprecated usages in your build.gradle files or plugin versions.

### 3. Application Crashes or UI Issues

**Q:** The app crashes or UI doesn’t load as expected. What should I check?

**A:**

- Verify the API key or network connectivity if the app depends on online data.
- Check the Android Studio logcat for error messages.
- Clean the project and rebuild:

  ```bash
  ./gradlew clean build
