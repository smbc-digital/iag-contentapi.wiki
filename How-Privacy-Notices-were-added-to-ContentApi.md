## **Repository** ##

* Create PrivacyNoticeRepository in Repositories
* Create PrivacyNoticeRepository interface 
* PrivacyNoticeRepository class implements PrivacyNoticeRepository interface
* Initialise global variables for IContentfulFactory(both model types), and IContentfulClient
* Create constructor and inject dependencies into it
* Create async Task<PrivacyNotice> method to get a single privacy notice passing in the slug
* Initialise builder to QueryBuilder of type ContentfulPrivacyNotice where ContentType is privacy notice and the slugs match
* Initialise entries to await GetEntriesAsync and pass in builder
* Initialise entry to the firstOrDefault in entries
* Initialise privacyNotice to entry cast to model using IContentfulFactory global variable
* Return privacyNotice
* Create async Task<List<PrivacyNotice>> method to get all privacy notices
* Initialise builder to QueryBuilder of type ContentfulPrivacyNotice where ContentType is privacy notice and set limit to 1000
* Initialise entries to await GetEntriesAsync and pass in builder
* Initialise convertedEntries to all entries cast to model IContentfulFactory global variable and convert to a list
* Return convertedEntries

## **Model** ##

* Create PrivacyNotice in Model
* Get/set for all properties
* Create empty constructor
* Create constructor with all fields

## **ContentfulModels** ##

* Create ContentfulPrivacyNotice in ContentfulModels
* Get/set for all fields PLUS SystemProperties sys
* Create empty constructor
* Create constructor with all properties

## **ContentfulFactories** ##

* Create PrivacyNoticeContentfulFactory in ContentfulFactories
* PrivacyNoticeContentfulFactory implements IContentfulFactory interface with types ContentfulPrivacyNotice and PrivacyNotice
* Initialise IContentfulFactory<ContentfulReference, Crumb> global variable of _crumbFactory
* Create constructor and inject dependencies into it
* Create ToModel method returning a PrivacyNotice and pass in a ContentfulPrivacyNotice
* Initialise breadcrumbs (see snapshot below)

![Add breadcrumbs to Factory](https://github.com/smbc-digital/iag-contentapi/raw/master/images/breadcrumbs.png)

* Initialise privacyNotice as type PrivacyNotice and pass in all values required (entry.Slug, entry.Title etc and breadcrumbs)
* Return privacyNotice

## **Controllers** ##

* Create PrivacyNoticeController in Controllers which inherits Controller
* Initialise global variable for ResponseHandler
* Initialise global variable for a _privacyNoticeRepository Func that takes in a ContentfulConfig and outputs an IPrivacyNoticeRepository
* Initialise global variable for a _createConfig Func that takes in a string and outputs a ContentfulConfig
* Create constructor
* Create HttpGet
* Add 2 route attributes (with v1 and without v1) with {businessId}/privacy-notice/{slug}
* Create async Task<IActionResult> to get a single privacy notice passing in the slug and the businessId as strings
* Return await and use async Get on the _handler with a lambda (see snapshot below)

![Get privacy notice](https://github.com/smbc-digital/iag-contentapi/raw/master/images/handler-get.png)

* Initialise repository to _privacyNoticeRepository passing in (_createConfig passing in businessId)
* Initialise privacyNotice to await repository.GetPrivacyNotice passing in the slug
* If privacyNotice is null, return Failure response
* Else, return Successful response with the privacyNotice
* Return privacyNotice
* Create HttpGet
* Add 2 route attributes (with v1 and without v1) with {businessId}/privacy-notices
* Create async Task<IActionResult> method to get all privacy notices passing in the businessId as a string
* Return await and use async Get on the _handler with a lambda (see snapshot below)

![Get all privacy notices](https://github.com/smbc-digital/iag-contentapi/raw/master/images/handler-get-all.png)

* Initialise repository to _privacyNoticeRepository passing in (_createConfig passing in businessId)
* Initialise allPrivacyNotices to await repository.GetAllPrivacyNotices (no parameters)
* If allPrivacyNotices is null, return Failure response
* Else, return Successful response with  allPrivacyNotices

## **Extensions/ServiceCollectionExtensions** ##

* Add a new singleton to the services that would be injected to the relevant new classes (see snapshots below)

![IContentfulFactory singleton](https://github.com/smbc-digital/iag-contentapi/raw/master/images/singleton1.png)

![IContentfulConfig singleton](https://github.com/smbc-digital/iag-contentapi/raw/master/images/singleton2.png)
