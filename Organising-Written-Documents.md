### Creation of Overleaf Document and Naming Convention
The naming convention for written texts is described in this flowchart:
![The flowchart for publication naming and location](https://raw.githubusercontent.com/ManganLab/common/master/wiki-images/Publication-Organisation.png)

You should go ahead and set-up a student account with Overleaf, set-up new projects named in the format `<title>_<year>_<conf/pub/poster>_<venue>_<Initials>`. For masters and Undergrad students, you can set up one project for your initial review and then another for your final thesis write-up, these can be private and don't have to follow the naming convention.

### Syncing to GitHub
Each Overleaf project can be linked to a GitHub project. This can be done by clicking the top-left menu button, then going to sync -> GitHub. If it's the first time you are doing this you will be asked to login with GitHub. After this you will be walked through a repository creation wizard. Double-check at this point that the repository has the same `<title>_<year>_<conf/pub/poster>_<venue>_<Initials>` naming format as the Overleaf project. Make sure that the repository is being created in the [ManganLab organization area](https://github.com/ManganLab) by selecting "ManganLab" under the "Owner" tab on Overleaf - if "ManganLab" does not appear as an owner option, follow the guide [here](https://help.github.com/en/github/setting-up-and-managing-your-github-user-account/requesting-organization-approval-for-oauth-apps) to give Overleaf permission to add things to the ManganLab organisation.
Your final GitHub synchronization settings should look something like this:

![Example github/overleaf configuration settings](https://raw.githubusercontent.com/ManganLab/common/master/wiki-images/how-to-overgit.png)

Once this has been created related posters can be placed into a poster folder within this repository and relevant [topics added](https://help.github.com/en/github/administering-a-repository/classifying-your-repository-with-topics). See the image at the top of this page for a flowchart on written text positioning and naming conventions, and see [this project](https://github.com/ManganLab/TowardsInsectInspiredVisualSensorsForRobots_2020_Conf_UKRAS_BM) as an example.

Afterwards use the sync -> GitHub button to manually check-in the changes you have made via Overleaf to GitHub. Note that this is only automatic if you pay for Overleaf.

### Linking to Mendeley or Zotero
Each project can be linked to a Mendeley or Zotero account too, via the "new file" button, which will allow you to create a new file "from" either Mendeley or Zotero. This is pretty useful when it comes to keeping all of your references in once place. However, the file has to be re-synced by clicking on it and then clicking on the sync button at the bottom of the page. Sometimes this file can become detached from the account, particularly if you clone the project. This requires just re-creating the file.