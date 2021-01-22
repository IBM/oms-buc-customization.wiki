**Persona: Adam**

Order Hub has 4 different tenant types: DEV, QA, STAGE and PROD.

Typically, a customer will have at least 4 different Order Hub tenants. We recommend configuring each tenant as a unique tenant type, and then associating each tenant to a different branch in the application's git repository. Following table summarizes the association:

| Order Hub tenant name | Order Hub tenant type | Application git branch |
|---|---|---|
| CustomerABC_dev_tenant | DEV | develop |
| CustomerABC_qa_tenant | QA | master |
| CustomerABC_pre_prod_tenant | STAGE | release |
| CustomerABC_prod_tenant | PROD | production |

Refer [Application git setup](https://github.com/IBM/oms-buc-customization/wiki/Application-git-setup) for further details and significance of this association.

## Steps:

1. Login to Order Hub and select the required tenant.
2. Use the ribbon menu to navigate to: `Settings -> Configuration` page.
3. Click on **Edit** button on **Customization configuration**. This will open a popup.
4. Changing the tenant type or selecting generate or regenerate option will update the tenant with the new configuration automatically and a separate saving step is not required.
5. Select the required tenant type.
    * Setting a tenant as **DEV** will enable `Customization` ribbon menu option under `Settings`. The menu option will be visible on browser refresh or customization developer re-login. Only one tenant should be marked as **DEV** tenant.
    * Changing or selecting a tenant type will automatically generate or regenerate the **Customization context root**, **Customization client id**, **Customization auth key**. They should be noted and kept securely for the tenant.
    * They correspond to variables `CUSTOMIZATION_CONTEXT_ROOT_<branch name>`, `BUC_CLIENT_ID_<branch name>` and `BUC_CLIENT_SECRET_<branch name>` respectively used in `.travis.yml` and configured in Travis (used for CI-CD) settings and are used to upload the build artifacts to BUC for the branch linked to the tenant.
    * These will be unique for each tenant and thus branch. So, for DEV tenant and develop branch: `CUSTOMIZATION_CONTEXT_ROOT_DEVELOP`, `BUC_CLIENT_ID_DEVELOP` and `BUC_CLIENT_SECRET_DEVELOP`. For QA tenant and master branch: `CUSTOMIZATION_CONTEXT_ROOT_MASTER`, `BUC_CLIENT_ID_MASTER` and `BUC_CLIENT_SECRET_MASTER` and so on.
6. **Regenerate keys** option should be used when the **Customization auth key** is lost or misplaced and as the name suggests, it will regenerate the key.
    * Once the new key is generated, the correct variable must be updated with this new `BUC_CLIENT_SECRET_<branch name>` value to enable uploading the build artifacts. E.g.: When this option is used for QA branch, the variable `BUC_CLIENT_SECRET_MASTER` must be updated.
7. Once the popup is closed, there will be a small tick close to **Customization Configuration** indicating the configuration is completed.
8. Complete this for all other tenants as well.
9. This is not directly related to customization, but ensure that the required subscriptions and end points for OMS, Data Exchange, IV etc. are completed for each tenant.

## List of environment Variables:

1. `CUSTOMIZATION_CONTEXT_ROOT_DEVELOP`
2. `BUC_CLIENT_ID_DEVELOP`
3. `BUC_CLIENT_SECRET_DEVELOP`
4. `CUSTOMIZATION_CONTEXT_ROOT_MASTER`
5. `BUC_CLIENT_ID_MASTER`
6. `BUC_CLIENT_SECRET_MASTER`
7. `CUSTOMIZATION_CONTEXT_ROOT_RELEASE`
8. `BUC_CLIENT_ID_RELEASE`
9. `BUC_CLIENT_SECRET_RELEASE`
10. `CUSTOMIZATION_CONTEXT_ROOT_PRODUCTION`
11. `BUC_CLIENT_ID_PRODUCTION`
12. `BUC_CLIENT_SECRET_PRODUCTION`