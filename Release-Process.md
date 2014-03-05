1. git checkout dev 
1. Update SharedAssemblyInfo.cs with the new version number
2. Build the solution in Release mode
3. Run unit tests
5. Build the installer with Inno
7. scp todotxt-version.exe to benrhughes.com/var/www/tdtn/
7. ln -s todotxt-version.exe todotxt.exe
8. Update updates.xml with the new version number
9. git commit -am "Preparing release X.X.X"
10. git checkout master
1. git merge dev
11. git push origin