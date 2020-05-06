**Persona: No BUC persona. Applicable for any customization developer.**

We recommend using this git repository ( https://github.ibm.com/WCI/buc-custom-oms-buc-customization ) as a starting reference repository for custom application development.

**Steps to create a new git repository and push code from reference repo to it:**
1. Create your new git repository on https://github.com/ or https://github.ibm.com/
    * Ensure that **Initialize this repository with a README** is not selected as we need to import from a different repository.
    * Once completed, note the ssh url for the newly created git repository.
    * We recommend starting the name with **custom-**. Let us assume the name chosen was: **custom-buc-custom-oms-buc-customization** on IBM git, so the ssh url will be: `git@github.ibm.com:WCI/custom-buc-custom-oms-buc-customization.git`.
2. Complete the main setup to have angular, node, git, yarn installed and the repository cloned locally etc. using steps detailed in the reference repository: https://github.ibm.com/WCI/buc-custom-oms-buc-customization#main-setup.
3. With these steps, you should be able to view all the content in the `develop` branch on your new repository: `git@github.ibm.com:WCI/custom-buc-custom-oms-buc-customization.git`. Set `develop` branch as the default branch in the Settings tab for the repository.
4. Create the following required branches and set them as protected branches with rules if required:
    * `master` for QA tenant - from `develop`
    * `release` for STAGE tenant - from `master`
    * `production` for PROD tenant - from `release`
5. Since the branches ascend from DEV to PROD tenants as shown above, we recommend following the pattern to merge code from lower branch to higher `develop` -> `master` -> `release` -> `production` branches in git to reflect the progression of development, testing and feature acceptance.
6. Complete the step to map localhost to bucgenerichost provided in reference repository: https://github.ibm.com/WCI/buc-custom-oms-buc-customization#mapping-localhost-to-bucgenerichost

**Starting the local angular server:**
1. Information about this step is shared in the readme for the reference repository: https://github.ibm.com/WCI/buc-custom-oms-buc-customization#starting-the-app-server-for-local-development
2. With the local angular development server started and certificate error accepted, the next [wiki step](https://github.ibm.com/WCI/buc-custom-oms-buc-customization/wiki/Custom-feature-ribbon-entry-for-DEV-tenant-per-customization-developer) will enable customization developer to add the ribbon entry and access the application in BUC.