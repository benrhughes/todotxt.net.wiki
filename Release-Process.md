1. git update dev 
1. Update SharedAssemblyInfo.cs with the new version number
2. Build the solution
3. Run unit tests
4. Update the installer's version number
5. Build the installer (in Release mode)
6. Rename msi to include version number
7. Upload msi to github
8. Update updates.xml with the new version number
9. git commit -am "Preparing release X.X.X"
10. git checkout master
1. git merge dev
11. git push origin dev
12. git push origin master