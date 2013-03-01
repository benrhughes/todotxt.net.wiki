1. git checkout dev 
1. Update SharedAssemblyInfo.cs with the new version number
2. Build the solution
3. Run unit tests
4. Update the installer's version number
5. Build the installer (in Release mode)
3. mv todotxt.msi todotxt_<version>.msi
7. scp file to benrhughes.com/var/www/tdtn/
7. ln -s todotxt_<version>.msi todotxt.msi
8. Update updates.xml with the new version number
9. git commit -am "Preparing release X.X.X"
10. git checkout master
1. git merge dev
11. git push origin