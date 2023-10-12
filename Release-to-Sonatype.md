Release to Sonatype
===================
git checkout main
git merge --no-ff develop
git push origin main
mvn release:clean
mvn release:prepare
git push origin vX.Y
mvn:release:perform -P release-to-ossrh
git push origin main
git checkout develop
git merge main
git push origin develop
Welcome to the pica2mods wiki!
