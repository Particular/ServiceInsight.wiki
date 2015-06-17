Here's the steps to deploy ServiceInsight.

1. Go to the TeamCity build for ServiceInsight. ([Link](http://builds.particular.net/project.html?projectId=ServiceInsight&tab=projectOverview))

2. If you're happy with the latest build then manually run `2. Deploy`.

3. Switch over to Octopus Deploy ([Link](http://deploy.nservicebus.com/app#/projects/serviceinsight))

4. The TeamCity Deploy Build will have started a release in Staging. The last step is to verify the release notes.

5. Assign the step to yourself.

6. Go to https://github.com/Particular/ServiceInsight/releases and verify the latest release. **DO NOT PUBLISH IT** Make sure the release is still a draft.

7. Once you're happy with the release notes go back to Octopus Deploy and approve the step in staging.

8. Now you can promote the release from staging to production in Octopus Deploy.

That's it.

**NOTE:** Currently the automated release doesn't post to the google group. For now that is a manual step at the end but soon that will change.