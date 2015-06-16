## Setting up a DotNetNuke development environment

#### The minimum OS requirements are Windows XP Pro.

### Initial toolchain setup

1. Download Microsoft's "web developer express":http://www.microsoft.com/en-us/download/details.aspx?id=14597

Throughout this process you will install Web Matrix(IIS), Web Developer Express (the IDE), and SQL Server. Do not proceed until you have all those tools running.
#missingInstructions

2. Download "DotNetNuke":http://www.microsoft.com/web/gallery/install.aspx?appsxml=www.microsoft.com%2fweb%2fwebpi%2f2.0%2fWebApplicationList.xml&appid=106

3. Create a directory to work in:
```
MKDIR C:\inetpub\wwwroot\dotnetnuke
```

4. Unzip the DNN install package into the directory created in step 3

5. Open Web Matrix and choose the option to open folder as site. Use the DNN install directory created in steps 3 & 4.

h3. Database setup

6. Start SQL Server Management Studio and create a database named 'dotnetnuke' (or whatever name you care to use)

7. Point your web browser to your localhost address for dnn (e.g. localhost/dontnetnuke <- or whatever virtual directory you created)

8. Click your way through the default setup option using the database credentials created in step 6.

9. Setup a host(root) account.

That should be it. [dillon] will need to correct/update these instructions during an actual install (i.e. Add detailed instructions for WebMatrix/SQL Server)