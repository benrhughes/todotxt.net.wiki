1. git checkout dev 
1. git pull origin dev
1. Update SharedAssemblyInfo.cs with the new version number
2. Build the solution
3. Run unit tests
5. Build the installer with Installer\Create-Installer.bat
8. Update updates.xml with the new version number
9. git commit -am "Release X.X.X"
1. git checkout master
1. git merge dev
0. git tag vX.X.X
1. git push origin
1. git push origin --tags
1. Upload installer and portable zip to the X.X.X github [release page](https://github.com/benrhughes/todotxt.net/releases)