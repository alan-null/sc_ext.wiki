> [[Wiki|Home]] ▸ [[Modules]] ▸ [[Launcher]] ▸ **Commands**

<a name="Commands"></a>
## Available commands
- [AdminShortcuts](Commands#AdminShortcuts )
- [ContentEditorRibbon](Commands#ContentEditorRibbon )
- [ContentEditor](Commands#ContentEditor )
- [LaunchPadCommandsProvider](Commands#LaunchPadCommandsProvider )
- [SitecoreApplicationsCommandsProvider](Commands#SitecoreApplicationsCommandsProvider)
- [ShellCommandsProvider](Commands#ShellCommandsProvider)

### <a name="AdminShortcuts" href="Commands#AdminShortcuts">#</a> AdminShortcuts  [↑](#Commands)

| Name                                    | Description                                                                                                 |
| :-------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| Administration Tools.aspx               | List of all administrative tools                                                                            |
| Cache.aspx                              | Caches overview.                                                                                            |
| Config Layers.aspx                      | Merge configuration files depending on configuration layers and roles                                       |
| DB Browser.aspx                         | The interface for various item manipulations.                                                               |
| DB Browser.aspx?id=CurrentItem          | Opens DB Browser.aspx and navigates to current item                                                         |
| Database Cleanup.aspx                   | Perform various cleanup operations on specific databases.                                                   |
| Dependency Injection Configuration.aspx | Shows the configured services. For detailed information use details=1 query.                                |
| EventQueue Statistics.aspx              | Overview of the EventQueue processing.                                                                      |
| Fill DB - Sitecore Item Generator.aspx  | Fill the specific database with dummy items.                                                                |
| Install a language.aspx                 | Install a new language for your content in Sitecore.                                                        |
| Jobs Viewer.aspx                        | Overview of jobs execution.                                                                                 |
| Ling Scratch Pad.aspx                   | Execute custom search code.                                                                                 |
| Logs.aspx                               | Choose log file type to open                                                                                |
| Media Hash Generator.aspx               | Lets you generate hash values for dynamic image scaling URLs                                                |
| Package Item.aspx                       | Package specific items with their dependencies.                                                             |
| Path Analyzer Utilities.aspx            | Configure the Path Analyzer                                                                                 |
| Pipeline Profiler.aspx                  | Pipelines execution timings.                                                                                |
| PublishQueue statistics.aspx            | Overview of the PublishQueue processing.                                                                    |
| Raw Search.aspx                         | Search for the specific string in database or on the file system.                                           |
| Rebuild Key Behavior Cache.aspx         | Rebuild the Key Behavior Cache                                                                              |
| Rebuild Reporting Database.aspx         | Rebuild the Reporting database                                                                              |
| Redeploy Marketing Data.aspx            | Redeploy segments and maps for the Path Analyzer and Experience Analytics                                   |
| Remove Broken Links.aspx                | Remove broken links from the specific database.                                                             |
| Rendering statistics.aspx               | Overview of renderings performance                                                                          |
| Restore Item.aspx                       | Restore items from archive.                                                                                 |
| Security Tools.aspx                     | Various login and user management features.                                                                 |
| Serialization.aspx                      | Serialize and revert databases                                                                              |
| Set Application Center Endpoint.aspx    | Change Application Center endpoint address                                                                  |
| Show Config.aspx                        | Merge configuration files.                                                                                  |
| Sitecore Support Package Generator.aspx | Sending such package to Sitecore Support reduces the time it takes to diagnose and resolve Sitecore issues. |
| Sql Shell.aspx                          | Execute sql sripts using the specific connection strings.                                                   |
| Unlock Admin.aspx                       | Unlock Admin user.                                                                                          |
| Update Installation Wizard.aspx         | Install Sitecore updates.                                                                                   |
| User Info.aspx                          | Logged in user details.                                                                                     |


### <a name="ContentEditorRibbon" href="Commands#ContentEditorRibbon">#</a> <b>ContentEditorRibbon</b>  [↑](#Commands)

| Name                       | Description                                                                                |
| :------------------------- | :----------------------------------------------------------------------------------------- |
| **Home**                   |
| Save                       | Save any changes. (Ctrl+S)                                                                 |
| Edit                       | Lock or unlock the item for editing. (F8)                                                  |
| Insert from template       | Insert from template                                                                       |
| Duplicate item             | Duplicate item                                                                             |
| Clone item                 | Clone item                                                                                 |
| Copy to                    | Copy the item to another location.                                                         |
| Move to                    | Move the item to another location.                                                         |
| Delete                     | Delete the item.                                                                           |
| Delete children            | Delete current item subitems.                                                              |
| Rename                     | Rename the item key. (F2)                                                                  |
| Display name               | Change the language-specific name.                                                         |
| Move Up                    | Move the item one step up in the Content Tree. (Ctrl+Shift+Alt+Up)                         |
| Move Down                  | Move the item one step down in the Content Tree. (Ctrl+Shift+Alt+Down)                     |
| Move First                 | Move the item to the first place at this level in the Content Tree.                        |
| Move Last                  | Move the item to the last place at this level in the Content Tree.                         |
| **Navigate**               |
| Open                       | Open an item.                                                                              |
| Navigate: Back             | Go to the previously selected item.                                                        |
| Navigate: Forward          | Go to the next selected item.                                                              |
| Navigate: Up               | Go to the parent item.                                                                     |
| Navigate: Home             | Go to your home item. (Ctrl+Shift+Home)                                                    |
| Add to favorites           | Add current item to favourites                                                             |
| Organize                   | Organize favorites                                                                         |
| Search                     | Open the Search application. (Ctrl+Shift+F)                                                |
| **Review**                 |
| Spellcheck                 | Run the spellcheck on all text and HTML fields in the selected item.                       |
| Validate Markup            | Send all HTML fields to the W3C HTML Validator.                                            |
| Validation                 | View the validation results. (F7)                                                          |
| My items                   | View the items you have locked.                                                            |
| Set reminder               | Set reminder                                                                               |
| Clear reminder             | Clear reminder                                                                             |
| Archive item now           | Archive item now                                                                           |
| Archive version now        | Archive version now                                                                        |
| Set archive date           | Set archive date                                                                           |
| **Analyze**                |
| Goals                      | Associate goals with the selected item.                                                    |
| Attributes                 | Associate attributes to the selected item.                                                 |
| Tracking Details           | View the attributes assigned to the selected item.                                         |
| Page Analyzer              | Page Analyzer                                                                              |
| Reports                    | Run an item report on the selected item.                                                   |
| **Publish**                |
| Change Publishing Settings | Set up the publishing settings.                                                            |
| Publish Now                | Publish the item in all languages to all publishing targets.                               |
| Publish Item               | Publish item                                                                               |
| Publish Site               | Publish site                                                                               |
| Experience Editor          | Start the Experience Editor.                                                               |
| Preview                    | Start the Preview mode.                                                                    |
| Publishing viewer          | View the publishing dates of each version.                                                 |
| Messages                   | Create, edit, and post a message on a target network.                                      |
| **Versions**               |
| Reset Fields               | Reset the field values.                                                                    |
| Add Version                | Add a version of the selected item.                                                        |
| Compare Versions           | Compare the versions of the selected item.                                                 |
| Remove Version             | Remove the item version that is currently displayed.                                       |
| Remove all versions        | Remove all versions                                                                        |
| Translate                  | Show the translate mode.                                                                   |
| **Configure**              |
| Help                       | Write help texts.                                                                          |
| Editors                    | Configure the custom editors.                                                              |
| Tree node style            | Define the appearance in the content tree.                                                 |
| Contextual tab             | Specify a contextual tab in the ribbon.                                                    |
| Context menu               | Specify the context menu.                                                                  |
| Bucket                     | Convert this item into an item bucket. (Ctrl+Shift+B)                                      |
| Revert                     | Revert this item bucket to a normal folder. (Ctrl+Shift+D)                                 |
| Sync                       | Synchronize this item bucket. (Ctrl+Shift+U)                                               |
| Bucketable:Current item    | Allow the current item to be stored as an unstructured item in an item bucket.             |
| Bucketable:Standard values | Allow all items based on the Sample Item to be stored as an unstructured item in a bucket. |
| Set Masters                | Assign insert options                                                                      |
| Reset                      | Reset to the insert options defined on the template.                                       |
| Change Template            | Change to another template.                                                                |
| Edit Template              | Open the Template Editor.                                                                  |
| Hide Item                  | Mark the item as hidden or visible.                                                        |
| Protect Item               | Protect or unprotect the item from changes. (Ctrl+Shift+Alt+L)                             |
| **Presentation**           |
| Layout Details             | View and edit the layout details for the selected item.                                    |
| Reset Layout               | Reset the layout details to the settings defined on the template level.                    |
| Preview                    | Preview of the selected item presentation.                                                 |
| Screenshots                | Take screenshots of your webpages.                                                         |
| Aliases                    | Assign URL aliases.                                                                        |
| Set Feed Presentation      | Set up the design of RSS feed for the selected item.                                       |
| **Security**               |
| Remove Inherit             | Security Preset: Remove Inherit                                                            |
| Require Login              | Security Preset: Require Login                                                             |
| Assign                     | Assign security rights for the selected item.                                              |
| Security Details           | View assigned security rights for the selected item.                                       |
| Change                     | Change of the ownership                                                                    |
| Access Viewer              | Open the Access Viewer.                                                                    |
| User Manager               | Open the User Manager.                                                                     |
| **View**                   |
| Content tree               | Show or hide the content tree.                                                             |
| Entire tree                | Show or hide all the sections in the content tree.                                         |
| Hidden items               | Show or hide items marked with the Hidden attribute.                                       |
| Standard fields            | Show or hide fields from the Standard Template (system fields). (Ctrl+Shift+Alt+T)         |
| Raw values                 | Show field values as input boxes or as raw values. (Ctrl+Shift+Alt+R)                      |
| Buckets                    | Show or hide the bucket repository items                                                   |
| **My Toolbar**             |
| Customize                  | Customize My Toolbar                                                                       |
| **Developer**              |
| Create Template            | Create a new template                                                                      |
| Go to Master               | Go to the first branch                                                                     |
| Go to Template             | Go to the template                                                                         |
| Serialize item             | Serialize the item to the file system                                                      |
| Serialize tree             | Serialize the item and subitems to the file system                                         |
| Update item                | Update the item from the file system                                                       |
| Revert item                | Revert the item from the file system                                                       |
| Update tree                | Update the item and subitems from the file system                                          |
| Revert tree                | Revert the item and subitems from the file system                                          |
| Update database            | Update the database from the file system. Not removing local modifications                 |
| Revert database            | Revert the database from the file system                                                   |
| Rebuild all                | Rebuild all the indexes.                                                                   |
| Re-Index Tree              | Rebuild the index for this item and its descendants.                                       |

### <a name="ContentEditor" href="Commands#ContentEditor">#</a> <b>ContentEditor</b>  [↑](#Commands)
| Name                                      | Description                                                      |
| :---------------------------------------- | :--------------------------------------------------------------- |
| Unclone                                   | Unclone current item and all children                            |
| Unclone item                              | Unclone single item                                              |
| New folder                                | Create new Common/Folder                                         |
| Assign Security Rights                    | Edit permissions for the selected item                           |
| Remove language                           | Remove every version of the item in the current language.        |
| Select icon                               | Select the new icon that you want to assign to the selected item |
| Select language                           | Select the language that you want                                |
| Custom Editors                            | Select the custom editors for the current item.                  |
| Set Initial Workflow                      | Select the workflow that you want to use                         |
| Reset default workflow                    | Set the initial workflow to none                                 |
| Change ownership (set owner)              | Change the owner of the item.                                    |
| Sort order of subitems (subitems sorting) | Select the criteria for how the subitems must be sorted          |
| Transfer item to database                 | Move an Item to Another Database                                 |
| Upload Files                              | Upload files to a media library                                  |
| Reset Masters (insert options)            | Reset the insert options to those defined in the template        |
| New media folder                          | Create new Media/Media folder                                    |
| Download media                            | Download attached media file                                     |
| View media                                | View attached media file                                         |
| Deep link                                 | Stores url to the current item into clipboard                    |

### <a name="LaunchPadCommandsProvider" href="Commands#LaunchPadCommandsProvider">#</a> <b>LaunchPadCommandsProvider</b>  [↑](#Commands)
| Name                         | Description                                                                                                                                |
| :--------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| Experience Analytics         | View a selection of dashboards and reports that enable you to get an overview of the patterns and trends in your experience data           |
| Experience Profile           | Complete insight into your customers experiences                                                                                           |
| Federated Experience Manager | Track visitor interactions and generate analytics information on external, non-Sitecore websites with Sitecore                             |
| Experience Optimization      | Performance reports                                                                                                                        |
| List Manager                 | Manage your Sitecore contacts in lists and create the lists of recipients for your email campaigns                                         |
| Campaign Creator             | Create new campaign activities and apply taxonomy in order classify campaign activities into larger campaign groups                        |
| Path Analyzer                | Create a map that shows the sequential paths that contacts take as they navigate through your website                                      |
| Marketing Control Panel      | Create outcome types and definitions                                                                                                       |
| Content Editor               | Manage and edit all the content on your website                                                                                            |
| Experience Editor            | Make changes to items directly on the page                                                                                                 |
| Media Library                | The Media Library contains all your media items, such as images, documents, videos, and audio files                                        |
| Workbox                      | Displays information about the items in a workflow such as editing history or the number of items that you can find in each workflow state |
| Recycle Bin                  | Restore deleted items or remove them from Sitecore completely.                                                                             |
| Control Panel                | Manage your Sitecore instance.                                                                                                             |
| App Center                   | Extend the Sitecore Experience Platform with preintegrated experience management apps                                                      |
| Desktop                      | Default start location                                                                                                                     |
| Access Viewer                | Get an overview of the access rights assigned to each account for each item in the content tree                                            |
| Domain Manager               | Use the Domain Manager to create and manage domains                                                                                        |
| Role Manager                 | Create and manage the roles that you want to assign the users of your system                                                               |
| Security Editor              | Manage the access rights that roles and users have to the items in Sitecore                                                                |
| User Manager                 | Create and manage the users that have access to the system                                                                                 |
| Xpath Builder                | Test Sitecore query                                                                                                                        |


### <a name="SitecoreApplicationsCommandsProvider" href="Commands#SitecoreApplicationsCommandsProvider">#</a> <b>SitecoreApplicationsCommandsProvider</b>  [↑](#Commands)
| Name                    | Description                                                                                                                                |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| License Details         | About License Details                                                                                                                      |
| Access Viewer           | Get an overview of the access rights assigned to each account for each item in the content tree                                            |
| Archive                 | See archived items                                                                                                                         |
| Content Editor          | Manage your website content.                                                                                                               |
| Developer Center        | Create new functionality.                                                                                                                  |
| Domain Manager          | Use the Domain Manager to create and manage domains                                                                                        |
| File Explorer           | Browse your web application files.                                                                                                         |
| Image Editor            | Edit images                                                                                                                                |
| Install Package         | Package design tool                                                                                                                        |
| Keyboard Map            | You can use this functionality to assign keyboard shortcuts to an action in Sitecore, for example, Save or Open.                           |
| Licenses                | Information about installed licenses.                                                                                                      |
| Log Viewer              | View your applications logs                                                                                                                |
| Marketing Control Panel | Configure marketing features.                                                                                                              |
| Media Library           | Maintain your media items.                                                                                                                 |
| Package Designer        | Package design tool                                                                                                                        |
| Recycle Bin             | Restore deleted items or remove them from Sitecore completely.                                                                             |
| Role Manager            | Create and manage the roles that you want to assign the users of your system                                                               |
| Run                     | Enter the name of the application, folder, document, or internet resource that you want to open.                                           |
| Scan for Broken Links   | Scan for Broken Links                                                                                                                      |
| Search                  | Sitecore search application                                                                                                                |
| Security Editor         | Manage the access rights that roles and users have to the items in Sitecore                                                                |
| Template Manager        | Create new templates.                                                                                                                      |
| User manager            | Create and manage the users that have access to the system                                                                                 |
| Workbox                 | Displays information about the items in a workflow such as editing history or the number of items that you can find in each workflow state |


### <a name="ShellCommandsProvider" href="Commands#ShellCommandsProvider">#</a> <b>ShellCommandsProvider</b>  [↑](#Commands)
| Name                                    | Description                                                                                                      |
| :-------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| Analytics - Reports                     | Experience Analytics reports                                                                                     |
| Analytics - Status Information          | An overview of your servers and their current status.                                                            |
| Export Languages                        | Select the languages that you want to export.                                                                    |
| Import Languages                        | Enter the language file name of the language that you want to import                                             |
| Scan for Untranslated Fields            | Select the languages that you want to scan for untranslated fields.                                              |
| Change Region and Language Options      | Select your preferred number and date format and the application language                                        |
| Change personal/user Information        | Change your personal information                                                                                 |
| Change wallpaper                        | Select a desktop background.                                                                                     |
| Content Carousel                        | Presents content items as a carousel                                                                             |
| Customize My Toolbar                    | Add or remove commands from My Toolbar.                                                                          |
| User Options                            | Application Options                                                                                              |
| Add a new language                      | Choose a predefined language code or enter a language identifier and a country/region code for the new language. |
| Delete a Language                       | Select the languages that you want to delete.                                                                    |
| Database Usage                          | Database usage stastistics                                                                                       |
| Rebuild Link Databases                  | Rebuild Link Databases                                                                                           |
| License Details                         | Show license details window                                                                                      |
| Licenses                                | Show installed licenses                                                                                          |
| Indexing Manager (rebuild serach index) | Select the search indexes that you want to rebuild.                                                              |
| Generate the Solr schema                | Generate the Solr Schema.xml file                                                                                |
| Deploy marketing definitions            | Deploy marketing definitions                                                                                     |