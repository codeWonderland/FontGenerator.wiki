When developing this application in IntelliJ, there are a few settings that need to be put in place to get everything working. These mainly surround the JDK and library set up on Windows (we've found that there really aren't any issues with Linux or macOS). 

Once you have downloaded the JDK and the JRE, open IntelliJ and navigate to `File -> Project Structure -> Project` and under JDK, click new. The JDK should be located at `C:/Program Files/Java/jdk1.8.0_191`

You may also need to specifically include the JavaFX library, if so go to `File -> Project Structure -> Libraries` and click the plus sign. The file should be located at `C:/Program Files/Java/jre1.8.0_191/lib/ext/jfxrt`