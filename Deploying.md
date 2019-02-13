Ensure you lodge a PR that gets approval from one of the admins into the develop branch. After this is squash-merged via github, and the build successfully deploys to `dev`. `dev` can be merged into master for deployment.

Please follow below steps:

```bash
git checkout dev
git fetch && git pull origin dev
git checkout master
git pull origin master
git reset --hard dev 
npm version [major,minor,patch]
git push origin master --force --tags
```