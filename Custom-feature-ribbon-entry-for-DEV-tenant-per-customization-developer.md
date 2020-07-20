**Persona: Adam, Adam and Fred combined (recommended)**

All BUC features are rendered inside the shell as an iframe with a BUC hosted (or external) url as the iframe src. The `Settings -> Customization` page allows the customization developers to add their own features to the ribbon and serve the ui for the feature iframe either from:

1. Local angular development server
2. BUC hosted url
3. Custom non-BUC hosted url

and the option to toggle between these options using a simple checkbox.

After one tenant has been marked as DEV (CustomerABC_dev_tenant), all the customization team members need to add the feature they are working on in the ribbon using the `Settings -> Customization` page. This document provides the steps to create the ribbon entries for BUC Custom Oms BUC Customization application and its child entries:

* OMS BUC Customization App
    * IV Starter Home - accessible to Fred persona. This is the home page for IV that contains call to IV APIs and can be used to further develop IV related features.
    * OMS Starter Home - accessible to Adam persona (demonstration for understanding the capability). This is the home page for OMS that contains call to OMS APIs and can be used to further develop OMS related features.

## Steps to add custom ribbon entries and details about all customization attributes:

1. The **Feature list** displays all the available features as they would look in the ribbon.
    * We recommend the customization developer to have Adam and Fred persona (so that they can access all features).
    * Regardless of the customization developer persona, the `Customization` page will list out all the features.
    * Customization allows creation of new custom features. Moving or editing out of the box features is not supported.
2. Click on **Create new** button three times to add 3 new custom features under **Feature list**.
    * These new features will be added at the end of the list.
3. Rename the features added. Select the custom features added and change their title field:
    * Change the title of first to: _**OMS BUC Customization App**_
    * Second to: _**IV Starter Home**_
    * Third to: _**OMS Starter Home**_
    * These title changes are applied immediately to the Feature list.
4. Re-arrange the features to achieve the desired structure and position. Feature list supports drag and drop. Each custom feature has a separate draggable area at the start.
    * Drag the features: _**IV Starter Home**_ and _**OMS Starter Home**_ one after the other into the parent feature: _**OMS BUC Customization App**_.
    * Now, the OMS BUC Customization App feature with its children can be moved to the desired location in the ribbon. For this application, we will add it before the **Settings** feature.
5. **Feature id**: This is the mandatory unique identifier for the feature and thus cannot be shared with any custom or out of the box feature.
    * It must start with `custom-` and cannot contain any spaces for all custom features added.
    * Set the values as: `custom-oms-buc-customization-app`, `custom-iv-starter-home` and `custom-oms-starter-home` for the features.
6. **Icon name**: Drop down that lists out all the available icons.
    * The icons for child features are not displayed, however they must be provided to avoid validation prompts when feature nesting is changed.
    * Select `website-20` for all three custom features.
7. **Enable feature for persona checkboxes**:
    * These checkboxes enable the customization developer to control access to the features based on the persona of the end user. Based on the persona selection and the end user persona, the ribbon will include or exclude the feature.
    * All custom features are enabled for both the personas. Persona based control (authorization) can be applied by leaving only the desired persona checkbox selected. At least one checkbox must remain selected. 
    * As mentioned above, the following is required:
        * _**IV Starter Home**_ - to be accessible to Fred (Fulfillment manager) persona
        * _**OMS Starter Home**_ - to be accessible to Adam (Tenant administrator) persona
    * Thus, ensure that only the required persona checkboxes for the features remain selected.
    * For the parent feature - _**OMS BUC Customization App**_, retain the default selection of both checkboxes as all the users will need this to be available for them in the ribbon.
8. **State**:
    * By default all new features are marked ACTIVE. Retain this selection for all 3 features.
    * If it is required to temporarily make a feature unavailable in the ribbon for all users, then INACTIVE can be selected.
9. **Enable local development mode checkbox**:
    * Once selected, the iframe src for the feature will be the value provided in **Local development mode url**.
    * If deselected, the iframe src for the feature will be the value provided in **BUC hosted relative url** if the application is hosted on BUC or **Url** if the application is hosted outside of BUC.
    * It is recommended to leave this selected when starting with customization development so that local angular server can be used by customization developer to access and develop the application.
    * Once certain development milestone is reached and feature is committed to develop branch, the CI-CD pipleline will upload the artifacts to BUC if the UI is to be hosted on BUC. If the UI is being hosted elsewhere, the CI-CD pipeline with upload the **features.json** to BUC.
    * For all the 3 custom features, leave this option selected.
10. **Path**:
    * This is the relative url that will be displayed in the browser's address bar when this feature is selected.
    * For any single feature or parent feature, we recommend to keep this value same as the `base-href` value to be provided in the `package.json` file. Thus, it will start with a forward slash: "/". Trailing slash is not required.
    * In case of child features, it should start with the `base-href`. We recommend the pattern: `<base-href value>/<relative angular route for the feature in routing module file>`. Other patterns may be followed as well but path should start with `base-href`.
    * Set values as: `/custom-oms-buc-customization`, `/custom-oms-buc-customization/home/ivhome` and `/custom-oms-buc-customization/home/omshome`.
11. **Enable UI to be hosted by BUC checkbox**:
    * By default, this option is selected for all new features and we recommend keeping this unchanged for most application setup.
    * In this case, **BUC hosted relative url** needs to be provided.
    * Retain the default selection for all 3 features.
    * This checkbox should be deselected only if the application wishes to host the UI themselves. It is not recommended for BUC cloud customers. Only on-perm customers may choose to use this option.
    * Once deselected, **Url** needs to be provided.
12. **BUC hosted relative url**:
    * This option is available when **Enable UI to be hosted by BUC** checkbox is selected.
    * Customization developer needs to provide the relative path to their application here starting from the `base-href` value to be provided in the package.json. It will start with a forward slash: "/" and trailing slash is not required.
    * In case of child features, following pattern must be observed: `<base-href value>/<relative angular route for the feature in routing module file>` to avoid invalid url.
    * This relative path is converted into the correct iframe src for the tenant by BUC.
    * Set values as: `/custom-oms-buc-customization`, `/custom-oms-buc-customization/home/ivhome` and `/custom-oms-buc-customization/home/omshome`.
13. **Url**:
    * This option is available when **Enable UI to be hosted by BUC** checkbox is deselected.
    * Customization developer needs to provide the complete path to the url from which their application will be accessible. Only https protocol is supported for security.
    * This will be used as the iframe src value. The value must take into account the `base-href` used during the build. The value will follow the pattern: `https://<domain_name (and port if any)>/<base-href-value>/<relative angular route for the feature in routing module file>`
    * The **features.json** provided in this repo does not follow this pattern. If the UI will be hosted outside of BUC, modify this file to reflect the changes. The **link** property in each feature entry will change to include the fully qualified domain name where the UI is hosted.
14. **Local development mode url**:
    * The url entered here becomes the iframe src if **Enable local development mode** checkbox is selected.
    * It must be a **bucgenerichost** https url on which the local angular development server is running.
    * Set values as: `https://bucgenerichost:9000/custom-oms-buc-customization`, `https://bucgenerichost:9000/custom-oms-buc-customization/home/ivhome` and `https://bucgenerichost:9000/custom-oms-buc-customization/home/omshome`.
15. **Feature json**:
    * This field provides the json that needs to be added to the `features.json` file in the application's git repository.
    * If the feature has unsaved content, the value will not be displayed as it is generated only after the changes are saved in BUC.
15. Save all changes:
    * Save the changes and then select each feature to view and copy their feature json. All the 3 newly added feature json values will need to be added inside an array to `features.json` file.
16. Refresh the browser to view the new entry for _**OMS BUC Customization App**_ in the ribbon.
    * Local angular development server has already been started in previous step.
    * Click on the required ribbon entry for _**IV Starter Home**_ or _**OMS Starter Home**_ to view the UI and use the application.

**Other UI fields:**
1. Delete selected: deletes the selected feature.
2. Revert unsaved: all the unsaved changes will be reverted and the last saved state of features list will be used to create the `Customization` page.

**Cheatsheet - values of all the features added:**

| Attribute name | OMS BUC Customization App | IV Starter Home | OMS Starter Home |
|---|---|---|---|
| **Feature id** | custom-oms-buc-customization-app | custom-iv-starter-home | custom-oms-starter-home |
| **Icon name** | website-20 | website-20 | website-20 |
| **Title** | OMS BUC Customization App | IV Starter Home | OMS Starter Home |
| **Enable feature for persona: Filfillment manager checkbox** state | _selected_ | _selected_ | _deselected_ |
| **Enable feature for persona: Tenant administrator checkbox** state | _selected_ | _deselected_ | _selected_ |
| **State** | ACTIVE | ACTIVE | ACTIVE |
| **Enable local development mode checkbox** state | _selected_ | _selected_ | _selected_ |
| **Path** | /custom-oms-buc-customization | /custom-oms-buc-customization/home/ivhome | /custom-oms-buc-customization/home/omshome |
| **Enable UI to be hosted by BUC checkbox** state | _selected_ | _selected_ | _selected_ |
| **BUC hosted relative url** (if UI is hosted by BUC) | /custom-oms-buc-customization | /custom-oms-buc-customization/home/ivhome | /custom-oms-buc-customization/home/omshome |
| **Local development mode url** | https://bucgenerichost:9000/custom-oms-buc-customization | https://bucgenerichost:9000/custom-oms-buc-customization/home/ivhome | https://bucgenerichost:9000/custom-oms-buc-customization/home/omshome |
| **Url** (Enable UI to be hosted by BUC checkbox is deselected) | `Absolute URL of the application` | `https://<domain_name (and port if any)>/<base-href-value>/<relative angular route for the feature in routing module file>` | `https://<domain_name (and port if any)>/<base-href-value>/<relative angular route for the feature in routing module file>` |

**NOTE:**

1. After this step is completed, all users on the tenant marked as DEV (CustomerABC_dev_tenant) will not be able to view the new features. A DEV tenant tracks customization features per customization developer.
    * Hence, all team members need to configure the features individually.
    * This enables customization team members to work specific features at a time without the need to setup all the required git repositories locally.
    * Once the build artifacts are uploaded to BUC, all non-customization developer users will be able to view the features and customization team members would be able to toggle the local development mode on or off to view the local content or BUC hosted content.
2.  Once **Enable local development mode** checkbox is selected for a DEV tenant, there is a way to change OMS end point to the one configured for the tenant to any other OMS end point.
    * This is done as customization development teams may have any other OMS installation where the configurations and data is being setup for feature development. It may not always be the OMS configured for the DEV tenant.
    * The method `BucSvcAngularStaticAppInfoFacadeUtil.setLocalDevModeCustomizationTeamOMSUrl()` can be used in `app.module.ts` to point to any https OMS url.
    * This override will be used by the framework **only for DEV tenant** and when **Enable local development mode** checkbox is selected.
    * No, additional conditional checks are required by customization developers on other branches and tenants. The method call can be retained in the git setup as the code propagates through branches because the framework will automatically ignore this on QA, STAGE and PROD tenants.