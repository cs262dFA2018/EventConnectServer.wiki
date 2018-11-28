1. Download and install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
2. Clone the repository `git clone https://github.com/cs262dFA2018/EventConnectServer.git` to somewhere on your computer and open it in IntellJ
3. Switch to a branch `git checkout [branch]`
4. In IntelliJ, install Google Cloud tools by following the instructions below:
        
        To install the plugin:
            From inside IDEA, open File > Settings. Or, on Mac OS X, open IntelliJ IDEA > Preferences.
            In the navigation pane, select Plugins.
            Click Browse repositories.
            In the dialog that opens, select Google Cloud Tools.
            Click Install.
            Click Close.
            Click OK in the Settings dialog.
            Click Restart.
            Configure the project JDK:
                Open File > Project Structure. Or on Mac OS X open IntelliJ IDEA > Project Structure.
                Choose Project Settings > Project.
                If the Project JDK is missing, click New... and choose a JDK.

5. Set up `gcloud` select the project `calvincs262-fall2018-cs262d` when prompted and don't set the default region:
        
        gcloud init
        gcloud auth application-default login
        gcloud components install app-engine-java
        gcloud components update 

6. Make your desired changes to the code
7. **Make sure the App Engine app _and_ the PostgreSQL database** are powered on in the google cloud console
8. Deploy the new code to App Engine to test
        
        mvn clean package
        mvn endpoints-framework:openApiDocs
        gcloud endpoints services deploy target/openapi-docs/openapi.json
        mvn appengine:deploy

9. Test your changes

   To connect to the SQL database directly `gcloud sql connect calvincs262-fall2018-cs262d-db --user=postgres --quiet`
10. Commit your the changes to your branch
11. Return to step 6
12. Eventually exit the loop
13. **Disable the App Engine app and the PostgreSQL database to save google cloud credit**