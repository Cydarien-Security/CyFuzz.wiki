The first step is to create an account on the Cydarien Fuzzer website.
Then, you must connect your GitHub account to the Cydarien Fuzzer and authorize the CyFuzz GitHub application to your repository.
Next, you can create and set up a CyFuzz project from your repository by following the website.
At the end of the setup, the website will provide two files for you that are needed to be included in your repository:
* A YAML file that contains the configuration for your CI/CD
* A Python script that is being run in case of a trigger

After including those files in your repository, the final step would be to configure your repository by adding your Cydarien username and password as repository secrets. To do so, from your repository follow this path __Settings > Secrets and Variables > Actions__ and add these two variables in __Repository secrets__ section with proper values:
* `CYDARIEN_USERNAME`
* `CYDARIEN_PASSWORD`

Now you should be able to run fuzztest on every push on the repository.