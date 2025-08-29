# Objects
These may have fields, arguments, or a collection of other types. If they have `possible types` they require the fragment notation to select non-overlapping fields. If field names overlap and the types are different, you must specify an alias to select both.

## AccountDataDialogOutput
### Fields
- prompt: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Provides prompt text for either a data access REQUEST or CONFIRM
- redirectionPrompt: [`AccountDataDialogRedirectionPrompt`](API-Object#accountdatadialogredirectionprompt)
> A prompt to instruct Amazon Account Pool customers to initiate the data request process on Amazon page.
> Null if not Amazon Account Pool customers.
- supportMessage: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Provides supporting body text for either a data access REQUEST or CONFIRM

[Return to Top](#objects)


## AccountDataDialogRedirectionPrompt
### Fields
- action: [`RedirectLink!`](API-Object#redirectlink)
> Link to the Amazon page.
- message: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Text to instruct customers to initiate the data request process on Amazon page.

[Return to Top](#objects)


## ActionLink
> Generic type for an action link which has a url and optionally associated label (localized text)
### Fields
- label: [`CallToActionText`](API-Object#calltoactiontext)
> Optional label (localized text) to associate with URL.
> The label could be used with a button, text link, or other UI component.
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The URL for the action link

[Return to Top](#objects)


## AdCreativeInfo
### Fields
- hasAutoplay: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag used to communicate if the ad creative contains a video to be autoplayed by the client.
- isEligibleFor3pAd: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag that determines if the app slot is eligible to render 3p ad.
- isPremium: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag used to communicate if the ad returned is premium.
- shouldFitToWidth: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag used to indicate if the client should fit the ad creative to the width of the screen.
- size: [`CreativeSize!`](API-Object#creativesize)
> Metadata including height and width of the returned creative
- slotMarkup: [`String!`](API-SCALAR#builtin-graphql-scalars)
> HTML markup for the slot containing the ad creative

[Return to Top](#objects)


## AdLayoutConfiguration
> An entry to the ad layout slot configuration map containing an ad layout type and a list of supported slots
> and their configurations.
### Fields
- adLayoutType: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The ad layout type represented as a string.
- adSlotConfigs: [`[AdSlotConfiguration!]!`](API-Object#adslotconfiguration)
> A list of AdSlotConfigurations.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## AdProductType
> Attributes of an ad product
### Fields
- grade: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Enumeration of the relative specialness of this AdProductType.
> Values include "standard" and "premium".
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Name of the ad product. Human readable, but not intended for display.
> Values include "premium-page".
- symbol: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A 3-character symbol for this ad product.
> Values include "prm".

[Return to Top](#objects)


## AdSlot
### Fields
- adFeedbackUrl: [`URL`](API-Scalar#url)
> Ad feedback URL to be linked in the sponsored label of the ad
- creativeInfo: [`AdCreativeInfo!`](API-Object#adcreativeinfo)
> The creative metadata and slotsMarkup returned for the given ad slot
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the ad slot

[Return to Top](#objects)


## AdSlotConfiguration
> The configuration for an ad slot.
### Fields
- apsConfig: [`ApsConfiguration`](API-Object#apsconfiguration)
> The APS configuration for the ad slot in this AdSlotConfiguration. The config
> contain information for each supported APS placement for the slot.
> When this field is missing, the client will not make any 3p ad requests for this slot.
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The IMDb slot name (e.g. inline20).
- size: [`CreativeSize!`](API-Object#creativesize)
> The width and height of the slot.

[Return to Top](#objects)


[Return to Top](#objects)


## AdditionalCreditItem
> This is an unverified Resume credit, which Pro customers can create for display on
>   their pro name page. These credits are not vetted and are accepted as is.
### Fields
- category: [`LocalizedString!`](API-Object#localizedstring)
> The name of the category of the credit.
- details: [`LocalizedString!`](API-Object#localizedstring)
> The name of the company or director that made the project.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the additional credit object.
- job: [`LocalizedString!`](API-Object#localizedstring)
> The role or position the individual had on the project.
- title: [`LocalizedString!`](API-Object#localizedstring)
> The name or title of the project.

[Return to Top](#objects)


## AdditionalResumeInfo
### Fields
- details: [`LocalizedString`](API-Object#localizedstring)
> The details for an additional resume info section.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the additional resume info object.
- title: [`LocalizedString`](API-Object#localizedstring)
> The title for the additional resume info section.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## AdvancedNameSearchResult
### Fields
- name: [`Name!`](API-Object#name)

[Return to Top](#objects)


[Return to Top](#objects)


## AdvancedTitleSearchResult
### Fields
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


## AgeDetails
### Fields
- displayableProperty: [`DisplayableNameAgeDetailsProperty!`](API-Object#displayablenameagedetailsproperty)
> Age displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Age display text
- value: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number which represents person's age

[Return to Top](#objects)


## AgePlayingRange
### Fields
- from: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- to: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Agency
> An agency that represents a name
### Fields
- agents: [`[Agent]`](API-Object#agent)
> The employees at this company who specifically represent a person.
> 
> A name can be represented by 0, 1, or many people at a specific company.
- company: [`Company!`](API-Object#company)
> The company representing a name

[Return to Top](#objects)


## Agent
> An employee of a company who represents a name in some capacity
### Fields
- branch: [`CompanyBranch`](API-Object#companybranch)
- company: [`Company!`](API-Object#company)
- employeeContact: [`CompanyContactDetails`](API-Object#companycontactdetails)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- isPrimaryAgent: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether or not this person is the primary representative.
> 
> Each representation type and company combination can have one point of contact
> but is not guaranteed to have one, even if there is only one associated representative.
> 
> For example, if a person has multiple Talent Agents at CAA, this being
> true would indicate the associated name is the person's main Talent Agent
> at CAA
- jobTitle: [`LocalizedString`](API-Object#localizedstring)
- name: [`Name!`](API-Object#name)
- occupation: [`OccupationValue`](API-Object#occupationvalue)
- relationshipType: [`RepresentationRelationshipType!`](API-Object#representationrelationshiptype)
> The type of relationship this representation has with their client

[Return to Top](#objects)


## AggregateRatingsBreakdown
### Fields
- histogram: [`Histogram`](API-Object#histogram)
> Default value for demographicFilter
- isCollapsed: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether the aggregate rating breakdown info display should be hidden by default
- ratingsSummaryByCountry: [`[RatingsSummaryByCountry]`](API-Object#ratingssummarybycountry)
> Country is set by detection during registration or the user, the latter taking precedence.
> RatingsSummaryByCountry will vend only the top N country summary ordered specifically by number of ratings.
> We will only return countries with a voting count and rating data, countries with no votes will be filtered
> out. If there is no limit we will return all country rating data available for a title.
- ratingsSummaryByDemographics: [`[DemographicRatings]`](API-Object#demographicratings)

[Return to Top](#objects)


## Aka
> Aka details
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
> Other attributes about this aka
- country: [`DisplayableCountry`](API-Object#displayablecountry)
> If applicable, the country where this was the title text
- displayableProperty: [`DisplayableTitleAkaProperty!`](API-Object#displayabletitleakaproperty)
> Aka as displayable property
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of this title text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The alternative title text

[Return to Top](#objects)


## AlexaQuestion
> An Alexa question.
### Fields
- answer: [`Markdown!`](API-Object#markdown)
> The answer
- attributeId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An id representing the attribute that the question/answer concerns (e.g.
> 'height'). Unique within a group of questions for an entity
- question: [`Markdown!`](API-Object#markdown)
> The question

[Return to Top](#objects)


## AlternateVersion
> Alternate version details
### Fields
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> Alternate version as displayable article
- text: [`Markdown!`](API-Object#markdown)
> The alternate version text

[Return to Top](#objects)


## AmazonMusicProduct
### Fields
- amazonId: [`AmazonStandardId!`](API-Object#amazonstandardid)
> The Amazon Standard Identification Number for the product
- artists: [`[AmazonMusicProductArtist]`](API-Object#amazonmusicproductartist)
> Artist data for the product
- format: [`AmazonMusicProductFormat!`](API-Object#amazonmusicproductformat)
> The format of the product being offered, e.g. CD
- image: [`Image`](API-Object#image)
> Image for the product
- productTitle: [`AmazonMusicProductTitle!`](API-Object#amazonmusicproducttitle)
> The product title

[Return to Top](#objects)


## AmazonMusicProductArtist
### Fields
- artistName: [`AmazonMusicProductArtistName!`](API-Object#amazonmusicproductartistname)
> The name of the artist

[Return to Top](#objects)


## AmazonMusicProductArtistName
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The text for format

[Return to Top](#objects)


## AmazonMusicProductFormat
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The text for format

[Return to Top](#objects)


## AmazonMusicProductTitle
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The product title

[Return to Top](#objects)


## AmazonStandardId
### Fields
- asin: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Amazon Standard Identification Number
- obfuscatedMarketplaceId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Amazon marketplace identifier
- region: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Region of the external identifier e.g. US

[Return to Top](#objects)


## AnswerItem
### Possible Types
- [`Image`](API-Object#image)
- [`Name`](API-Object#name)
- [`Title`](API-Object#title)

[Return to Top](#objects)


## AppAdsInfoOutput
> Contains the eligibility status for apps to serve 3p ads and configuration map for slots on each mobile app page.
### Fields
- adLayoutSlotConfig: [`[AdLayoutConfiguration!]!`](API-Object#adlayoutconfiguration)
> A map using ad layout types as keys containing a list of slots and their information as values.
- thirdPartyAdsEligibility: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Represents whether the app is currently eligible to request and serve 3p ads
> based on user's geo and the enablement status of the feature.
> A value of true indicates the apps can request 3p ads and a value of false indicates they should not.

[Return to Top](#objects)


## ApsConfiguration
> The configuration of APS placements for an individual IMDb ad slot.
### Fields
- apsSlot: [`ApsSlot!`](API-Object#apsslot)
> The APS slot object for the given IMDb ad slot.
- apsSlotAdRefresh: [`ApsSlot`](API-Object#apsslot)
> The APS slot object for the given IMDb ad slot on ad refresh requests.
> A missing value indicates the client cannot make a 3p ad request for this slot on ad refresh.

[Return to Top](#objects)


## ApsSlot
> The APS slot level information needed for 3p ad requests.
### Fields
- apsSlotId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The slot id generated by APS for the given ad slot.
- apsSlotName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The slot name associated with the slot id in APS for the given ad slot (e.g. app-title-inline20).

[Return to Top](#objects)


## ApsSlotParam
> Key-value pair for APS slot parameters.
> (e.g. { key: "ggProduct", value: "inScreen" } used for APS adhesion ads)
### Fields
- key: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The key of the parameter
- value: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The value of the parameter

[Return to Top](#objects)


## AspectRatio
> An aspect ratio, along with any attributes. For example, the aspect ratio for the IMAX and IMAX3D versions might be
> 2.35:1.
### Fields
- aspectRatio: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Aspect ratio
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Aspect ratio as displayable property

[Return to Top](#objects)


## AspectRatios
> Aspect ratios for this title.
### Fields
- items: [`[AspectRatio!]!`](API-Object#aspectratio)
> The list of aspect ratio items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of aspect ratio items

[Return to Top](#objects)


## AuthProviderDeprecationMessage
### Fields
- message: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Deprecation reason message with a user's obfuscated email address.
- urls: [`[AuthProviderDeprecationUrl!]!`](API-Object#authproviderdeprecationurl)
> URLs for actions to take based on this deprecated provider (i.e. resetting password, learn more, etc.)

[Return to Top](#objects)


## AuthProviderDeprecationUrl
### Fields
- label: [`AuthProviderDeprecationUrlLabel!`](API-Object#authproviderdeprecationurllabel)
> The url label to create a hyperlink.
- value: [`URL!`](API-Scalar#url)
> The url value.

[Return to Top](#objects)


## AuthProviderDeprecationUrlLabel
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## AuthProviderStatus
### Fields
- provider: [`AuthProviderType!`](API-ENUM#authprovidertype)
> The auth provider type
- providerLinkingURL: [`URL`](API-Scalar#url)
> Link if the provider is not linked.
> Not provided if provider is already linked.

[Return to Top](#objects)


## AwardCategory
### Fields
- text: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## AwardCompany
### Fields
- company: [`Company!`](API-Object#company)
> The associated company
- displayableProperty: [`DisplayableAwardedEntity!`](API-Object#displayableawardedentity)
> The award company displayable property, e.g. '\[link=co0274041\] (production company/broadcaster)'
- note: [`Markdown`](API-Object#markdown)
> Note associated with the company

[Return to Top](#objects)


## AwardDetails
### Fields
- awardNominationCategories: [`AwardNominationsWithCategoryConnection`](API-Object-Connection#awardnominationswithcategoryconnection)
> Nominations for an award grouped by its category
- eventEdition: [`EventEdition!`](API-Object#eventedition)
> Edition of this event (e.g. The Golden Globes 2013) for which this award nomination occurred.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Award Id
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Award name

[Return to Top](#objects)


[Return to Top](#objects)


## AwardName
### Fields
- displayableProperty: [`DisplayableAwardedEntity!`](API-Object#displayableawardedentity)
> The award name displayable property, e.g. '\[link=nm0745074\] (unit production manager) (plaque)'
- name: [`Name!`](API-Object#name)
> The associated name
- note: [`Markdown`](API-Object#markdown)
> Note associated with the name

[Return to Top](#objects)


## AwardNomination
### Fields
- award: [`AwardDetails!`](API-Object#awarddetails)
> Details about the award, such as the name and year
- awardedEntities: [`AwardedEntities!`](API-Object#awardedentities)
> Title(s) and/or name(s) the award is for
- category: [`AwardCategory`](API-Object#awardcategory)
> The category in which the award was given. Example: Best Motion Picture of the Year.
- forEpisodes: [`[Title]`](API-Object#title)
> Optional specific episode(s) for which the nomination is associated with
- forSongTitles: [`[String]`](API-SCALAR#builtin-graphql-scalars)
> Optional song title(s) for which the nomination is associated with
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Award Nomination ID
- isWinner: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Did the title/name win this award
- notes: [`Markdown`](API-Object#markdown)
> Additional notes associated with the award.
- winAnnouncementDate: [`DisplayableDate`](API-Object#displayabledate)
> Optional date and time when the award win was officially announced.
- winningRank: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The ranking of this nomination, when applicable.

[Return to Top](#objects)


## AwardNominationsWithCategory
### Fields
- awardNominations: [`AwardNominationConnection`](API-Object-Connection#awardnominationconnection)
> Nominations belong to the category
- category: [`AwardCategory`](API-Object#awardcategory)
> The category of the nomination e.g. 'Best Picture'
> Category can be null because we have nominations without category, those
> nominations will be listed under the category 'null'

[Return to Top](#objects)


## AwardTitle
### Fields
- displayableProperty: [`DisplayableAwardedEntity!`](API-Object#displayableawardedentity)
> The award title displayable property, e.g. '\[link=tt3513498\] (as Queen Watevra Wa'Nabi)'
- note: [`Markdown`](API-Object#markdown)
> Note associated with the title
- title: [`Title!`](API-Object#title)
> The associated title

[Return to Top](#objects)


## AwardedCompanies
### Fields
- awardCompanies: [`[AwardCompany]`](API-Object#awardcompany)
> The company/companies that this nomination is primarily form, multiple companies may share
> an award. Ordered by display preference

[Return to Top](#objects)


## AwardedEntities
### Possible Types
- [`AwardedNames`](API-Object#awardednames)
- [`AwardedTitles`](API-Object#awardedtitles)

[Return to Top](#objects)


## AwardedNames
### Fields
- awardNames: [`[AwardName!]!`](API-Object#awardname)
> The name(s) that this nomination is primarily for. There is typically one name, but multiple names may share
> an award. Ordered by display preference.
- secondaryAwardCompanies: [`[AwardCompany]`](API-Object#awardcompany)
> Optional companies associated with the primary name(s) for this award nomination
- secondaryAwardTitles: [`[AwardTitle]`](API-Object#awardtitle)
> Optional titles associated with the primary name(s) for this award nomination

[Return to Top](#objects)


## AwardedTitles
### Fields
- awardTitles: [`[AwardTitle!]!`](API-Object#awardtitle)
> The title(s) that this nomination is primarily for. There is typically one title, but multiple titles may share
> an award. Ordered by display preference.
- secondaryAwardCompanies: [`[AwardCompany]`](API-Object#awardcompany)
> Optional companies associated with the primary name(s) for this award nomination
- secondaryAwardNames: [`[AwardName]`](API-Object#awardname)
> Optional names associated with the primary title(s) for this award nomination

[Return to Top](#objects)


## AwardsEvent
### Fields
- editions: [`EventEditionConnection`](API-Object-Connection#eventeditionconnection)
> A list of all the event's editions sorted by year, followed by
> instanceWithinYear, with the most recent first (e.g. 2023, 2022 edition 2,
> 2022 edition 1, ...)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Event ID
- location: [`DisplayableLocation`](API-Object#displayablelocation)
> The location of the event
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Event name
- trivia: [`[Markdown]`](API-Object#markdown)
> List of trivia items related to the event with potential markdown links for movies/people
- urls: [`[EventUrl]`](API-Object#eventurl)
> The urls for the event

[Return to Top](#objects)


## Badge
> Badge represents an achievement that can be earned by customers
### Fields
- description: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Localized description of the badge and awarding criteria
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the badge
- image: [`MediaServiceImage!`](API-Object#mediaserviceimage)
> Image data associated with the badge.
> Includes `url` field for fetching the image asset from media storage.
> Includes `fileType` field indicating the delivered image type.
> Includes `accessibilityText` field which is intended to be used for screen reader accessibility.
> Includes `height` and `width` fields for determining image size ratio.
> Throws UNSUPPORTED_IMAGE_TYPE if the service cannot provide the requested image type. Supports SVG initially.
- subtitle: [`CommonLocalizedDisplayableConcept`](API-Object#commonlocalizeddisplayableconcept)
> Additional title information e.g. 2025 for an Oscars titled badge
- title: [`CommonLocalizedDisplayableConcept!`](API-Object#commonlocalizeddisplayableconcept)
> The localized display title of the badge

[Return to Top](#objects)


## BadgeGuideEntry
> BadgeGuideEntry is a help page description for directions on how to achieve one or many badges.
> e.g. All Oscars badge awarding criteria is represented as the Oscars BadgeGuideEntry
### Fields
- description: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Localized description of the entry and awarding criteria
- image: [`MediaServiceImage!`](API-Object#mediaserviceimage)
> Image data associated with the entry.
> Includes `url` field for fetching the image asset from media storage.
> Includes `fileType` field indicating the delivered image type.
> Includes `accessibilityText` field which is intended to be used for screen reader accessibility.
> Includes `height` and `width` fields for determining image size ratio.
> Throws UNSUPPORTED_IMAGE_TYPE if the service cannot provide the requested image type. Supports SVG initially.
- subtitle: [`CommonLocalizedDisplayableConcept`](API-Object#commonlocalizeddisplayableconcept)
> Additional title information e.g. 20XX for the Oscars entry
- title: [`CommonLocalizedDisplayableConcept!`](API-Object#commonlocalizeddisplayableconcept)
> Localized display title of the entry. e.g. Oscars

[Return to Top](#objects)


## Banner
### Fields
- attributionUrl: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Link provided by the image source, if required by the license
- height: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Original height of the banner image resource, in pixels
- imageUrl: [`String!`](API-SCALAR#builtin-graphql-scalars)
> DEPRECATED: recommend using `url` instead - URL for the image resource
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> URL for the image resource
- width: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Original width of the banner image resource, in pixels

[Return to Top](#objects)


## BirthName
### Fields
- displayableProperty: [`DisplayableBirthNameProperty!`](API-Object#displayablebirthnameproperty)
> The birthName as a displayable property
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The birthName as raw data

[Return to Top](#objects)


## BlogLink
### Fields
- label: [`String`](API-SCALAR#builtin-graphql-scalars)
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## BoxOfficeAreaType
> Displayable BoxOfficeArea type.
> See sections 'Area Rollups and Special Areas' and 'Individual Areas' at
> https://developer.imdb.com/documentation/bulk-data-documentation/data-dictionary/box-office.
### Fields
- code: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A non-localized field representing the BoxOfficeAreaType code, e.g. 'XDOM'.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An Opaque unique Identifier for the BoxOfficeAreaType.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable BoxOfficeAreaType, e.g. 'Domestic'.

[Return to Top](#objects)


## BoxOfficeGross
### Fields
- total: [`Money!`](API-Object#money)

[Return to Top](#objects)


## BoxOfficeRelease
> BoxOfficeRelease: a program of content designed to be consumed in a single
> session that is exhibited in a specific Box Office Area in a continuous period of time.
> Most releases consist of a single film shown during a limited run in a cinema, but other cases refer to more than one title.
> For example a double-bill (two full-length movies shown back-to-back with a single ticket)
> or the "Oscar Shorts" program (theatrically exhibited collection of multiple films back to back with a single ticket).
### Fields
- titles: [`[Title!]!`](API-Object#title)
> Titles in the release
- weeksRunning: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Number of weeks this release has been running

[Return to Top](#objects)


## BoxOfficeWeekendChart
### Fields
- entries: [`[ChartEntry!]!`](API-Object#chartentry)
- weekendEndDate: [`Date!`](API-Scalar#date)
- weekendStartDate: [`Date!`](API-Scalar#date)

[Return to Top](#objects)


## CallToAction
### Fields
- landingPagePro: [`LinkCallToAction`](API-Object#linkcalltoaction)
- nameBanner: [`MarkdownSlotCallToAction`](API-Object#markdownslotcalltoaction)
- nameClaimPageForFree: [`SectionCallToAction`](API-Object#sectioncalltoaction)
- nameDiscoverMoreInsights: [`LinkCallToAction`](API-Object#linkcalltoaction)
- nameImagesReels: [`LinkCallToAction`](API-Object#linkcalltoaction)
- nameProUpsell: [`MultiLinkCallToAction`](API-Object#multilinkcalltoaction)
- nameViewStarMeter: [`LinkCallToAction`](API-Object#linkcalltoaction)
- navbarProFlyout: [`ImageAndLinkCallToAction`](API-Object#imageandlinkcalltoaction)
- titleProUpsell: [`LinkCallToAction`](API-Object#linkcalltoaction)

[Return to Top](#objects)


[Return to Top](#objects)


## CallToActionImage
> Generic type for an image resource which has height, url, width, and optional caption for accessibility
### Fields
- caption: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Image caption text
- height: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Original height of the image resource, in pixels
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> URL for the image resource
- width: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Original width of the image resource, in pixels

[Return to Top](#objects)


## CallToActionText
> Generic type for a localized text which has an ID or token, associated display text, and the language of the display text
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The text ID or token
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language for the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized display text

[Return to Top](#objects)


## Camera
> A camera (or lens), along with any attributes. For example, a wide angle lens used for outdoor shots.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- camera: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Camera
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Camera as displayable property

[Return to Top](#objects)


## Cameras
> Cameras for this title.
### Fields
- items: [`[Camera!]!`](API-Object#camera)
> The list of camera items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of camera items

[Return to Top](#objects)


## CanRate
### Fields
- isRatable: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Cast
> Cast details
### Fields
- attributes: [`[CreditAttribute]`](API-Object#creditattribute)
- category: [`CreditCategory!`](API-Object#creditcategory)
- characters: [`[Character]`](API-Object#character)
> Characters (e.g. 'Neo')
- episodeCredits: [`EpisodeCastConnection`](API-Object-Connection#episodecastconnection)
- name: [`Name!`](API-Object#name)
- position: [`Int`](API-SCALAR#builtin-graphql-scalars)
> A cast credit may have an optional position attribute indicating the order of
> appearance within the title’s ending credits. This position can be null for
> some or all of the title’s credits. By default (see CreditConnection.orderBy),
> the cast credit that has a value in their position field will be ordered first
> (by that number), then all other cast credits that have a null in their
> position field will be ordered alphabetically.
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


## CategorizedWatchOptions
### Fields
- categoryName: [`LocalizedString!`](API-Object#localizedstring)
> Localized categoryName of the watch option category.
- watchOptions: [`[WatchOption!]!`](API-Object#watchoption)
> Returns a list with the maximum number of watch options in this category.
> NO FILTERS, NO PAGINATION

[Return to Top](#objects)


## CategorizedWatchOptionsList
### Fields
- categorizedWatchOptionsList: [`[CategorizedWatchOptions!]!`](API-Object#categorizedwatchoptions)

[Return to Top](#objects)


## Certificate
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
> Additional descriptive attributes about the rating
- country: [`DisplayableCountry!`](API-Object#displayablecountry)
- id: [`String!`](API-SCALAR#builtin-graphql-scalars)
- rating: [`String!`](API-SCALAR#builtin-graphql-scalars)
- ratingReason: [`String`](API-SCALAR#builtin-graphql-scalars)
- ratingsBody: [`RatingsBody`](API-Object#ratingsbody)
- ratingsBodyCertificateId: [`String`](API-SCALAR#builtin-graphql-scalars)
> The certificate id assigned by the ratings body

[Return to Top](#objects)


[Return to Top](#objects)


## ChangeLoginSecurityRedirectURLOutput
### Fields
- redirectURL: [`URL!`](API-Scalar#url)
> Redirect URL for user login & security page or user instructions to access their login & security settings

[Return to Top](#objects)


## Character
> Character details.
### Fields
- id: [`ID`](API-SCALAR#builtin-graphql-scalars)
> Opaque ID, suitable for caching this concept.
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ChartEntry
### Fields
- title: [`Title!`](API-Object#title)
- weekendGross: [`BoxOfficeGross!`](API-Object#boxofficegross)

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## CheckboxFieldConstraints
> Defines standard form constraints for a checkbox type of input.
### Fields
- isRequired: [`BooleanValidationConstraint`](API-Object-Constraint#booleanvalidationconstraint)
> Specifies whether selecting the checkbox is required, i.e.:
> - If isRequired is true, the checkbox must be checked by the customer (e.g. a
> confirmation dialog or "I agree to the terms and conditions").
> - If isRequired is false, the checkbox can be either checked or unchecked
> (e.g. a checkbox to confirm if a credit is uncredited/not listed in the end credits)

[Return to Top](#objects)


## Cinema
> Cinema type
> Extends external type.
### Fields
- accessibility: [`CinemaAccessibility`](API-Object#cinemaaccessibility)
> Accessibility information for the cinema.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- contactDetails: [`CinemaContactDetails`](API-Object#cinemacontactdetails)
> Contact details for the cinema.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- distanceToCinema: [`DistanceToCinema`](API-Object#distancetocinema)
> Distance from the requested location to the cinema.
> 'location.radiusInMeters' has no effect on the result of this query
>   
> Errors:
> - Throws `BAD_USER_INPUT` with symbol `location.postalCode` if the location is unknown.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- location: [`CinemaLocation`](API-Object#cinemalocation)
> Location information for the cinema.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- name: [`CinemaName`](API-Object#cinemaname)
> Name of the cinema.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech

[Return to Top](#objects)


## CinemaAccessibility
> Accessibility information for a cinema.
### Fields
- audioAccessibility: [`CinemaAudioAccessibility`](API-Object#cinemaaudioaccessibility)
> Indicates if the cinema provides hearing devices.
- wheelchairAccessibility: [`CinemaWheelchairAccessibility`](API-Object#cinemawheelchairaccessibility)
> Indicates if the cinema has wheelchair access.

[Return to Top](#objects)


## CinemaAudioAccessibility
> Audio accessibility information for a cinema.
### Fields
- hasHearingDevices: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Indicates if the cinema provides hearing devices.

[Return to Top](#objects)


## CinemaContactDetails
> Contact details for a cinema.
### Fields
- phoneNumber: [`String`](API-SCALAR#builtin-graphql-scalars)
> Phone number for the cinema.
> A null `phoneNumber` value indicates that there is no phoneNumber available.

[Return to Top](#objects)


## CinemaLocation
> Location data of a cinema.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this cinema location.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the cinema location display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Displayable text for this cinema location.

[Return to Top](#objects)


## CinemaName
> The name of a cinema.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this cinema name.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the cinema name display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Text indicating the name of this cinema.

[Return to Top](#objects)


## CinemaWheelchairAccessibility
> Wheelchair accessibility information for a cinema.
### Fields
- hasWheelchairAccess: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Indicates if the cinema has wheelchair access.

[Return to Top](#objects)


## ClaimedName
### Fields
- name: [`Name`](API-Object#name)
> The requesting customer's claimed name
- status: [`ClaimedNameStatus!`](API-ENUM#claimednamestatus)
> The status of name claiming

[Return to Top](#objects)


## Coloration
> A coloration, along with any attributes. For example, we could have a color picture that used technicolor, with black
> and white flashback scenes.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- conceptId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> An ID for this coloration, suitable for use in URLs. For example, `black_and_white` or `color`.
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Coloration as displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## Colorations
> Colorations for this title.
### Fields
- items: [`[Coloration!]!`](API-Object#coloration)
> The list of coloration items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of coloration items

[Return to Top](#objects)


## CommonLocalizedDisplayableConcept
> Implementation of the LocalizedDisplayableConcept interface. See LocalizedDisplayableConcept docs
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Type token
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## Company
### Fields
- acronyms: [`CompanyAcronymConnection`](API-Object-Connection#companyacronymconnection)
> The acronyms of a given company
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- affiliations: [`CompanyAffiliationConnection`](API-Object-Connection#companyaffiliationconnection)
> The affiliations of a given company
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- bio: [`CompanyBio`](API-Object#companybio)
> Details of the company bio. Returns null if no bio available.
> 
> ---------------------
> Graphlet Details:
> - Name: managedCompany
> - CTI: IMDb/GraphQL/Managed Company
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- branches: [`CompanyBranchConnection`](API-Object-Connection#companybranchconnection)
> Details about the branches (generally the different offices) of this company.
> Larger companies like Disney have offices in multiple locations, each one
> with its own staff, contact details, etc.
> 
> Not all companies have branch information, and some companies only have one.
> 
> Will return an empty set of edges if we have no branch information for the
> company.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- clients: [`CompanyClientConnection`](API-Object-Connection#companyclientconnection)
> The names represented by this company in some capacity, like
> the names this company provides PR or Legal services for.
> 
> Generally when a company represents a name there are employees
> at the company specifically associated with that representation
> but not all companies have associated representatives.
> 
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- companyText: [`CompanyText`](API-Object#companytext)
> The localized text for the company.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- companyTypes: [`[CompanyType]`](API-Object#companytype)
> The types of a given company
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- country: [`LocalizedDisplayableCountry`](API-Object#localizeddisplayablecountry)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- experimental_branches: [`Experimental_CompanyBranchConnection`](API-Object-Connection#experimental_companybranchconnection)
> \@experimental Experimental: DO NOT USE
> 
> Details about the branches (generally the different offices) of this company.
> Larger companies like Disney have offices in multiple locations, each one
> with its own staff, contact details, etc.
> 
> Not all companies have branch information, and some companies only have one.
> 
> Will return an empty set of edges if we have no branch information for the
> company.
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- experimental_clients: [`Experimental_CompanyClientConnection`](API-Object-Connection#experimental_companyclientconnection)
> \@experimental Experimental: DO NOT USE
> 
> The names represented by this company in some capacity, like
> the names this company provides PR or Legal services for.
> 
> Generally when a company represents a name there are employees
> at the company specifically associated with that representation
> but not all companies have associated representatives.
> 
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
- images: [`ImageConnection`](API-Object-Connection#imageconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- keyStaff: [`CompanyKeyStaffConnection`](API-Object-Connection#companykeystaffconnection)
> Key staff for the company, ordered by StarMeter ranking (ASC) by default.
> Defaults to 10 results if first is omitted.
> 
> ---------------------
> Graphlet Details:
> - Name: managedCompany
> - CTI: IMDb/GraphQL/Managed Company
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- knownForClients: [`CompanyKnownForClientConnection`](API-Object-Connection#companyknownforclientconnection)
> Known for clients for this company, ordered by relevance.
> Defaults to 10 results if first is omitted.
> 
> ---------------------
> Graphlet Details:
> - Name: managedCompany
> - CTI: IMDb/GraphQL/Managed Company
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- knownForTitles: [`CompanyKnownForTitleConnection`](API-Object-Connection#companyknownfortitleconnection)
> Known for titles for this company, ordered by relevance.
> Defaults to 10 results if first is omitted.
> 
> ---------------------
> Graphlet Details:
> - Name: managedCompany
> - CTI: IMDb/GraphQL/Managed Company
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- managedData: [`ManagedCompanyData`](API-Object#managedcompanydata)
> Data that company managers control for consumption by company manager and IMDb admins.
> 
> ---------------------
> Graphlet Details:
> - Name: managedCompany
> - CTI: IMDb/GraphQL/Managed Company
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- meterRank: [`CompanyMeterRanking`](API-Object#companymeterranking)
> CompanyMeter rank information
> Ranking information beyond 5000 requires entitlement proving Pro subscription.
> Use useEntitlement = false to access non entitled version.
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: ranking
> - CTI: IMDb/GraphQL/ProRanking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- meterRankingHistory: [`CompanyMeterRankingHistory`](API-Object#companymeterrankinghistory)
> History of IMDbPro COMPANYmeter rankings of a company.
> Requires entitlement proving Pro subscription.
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: ranking
> - CTI: IMDb/GraphQL/ProRanking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- primaryImage: [`Image`](API-Object#image)
> The primary image for the company.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- staffOccupations: [`[CompanyEmployeeOccupation]`](API-Object#companyemployeeoccupation)
> All occupations used by staff at this company. Returns null if the company has no staff.
> Occupations is a limited set of 10 possibilities (as of 2025) so there is no need for pagination.
> 
> ---------------------
> Graphlet Details:
> - Name: managedCompany
> - CTI: IMDb/GraphQL/Managed Company
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking

[Return to Top](#objects)


## CompanyAcronym
> An acronym of a company
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Company acronym ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable acronym , e.g. 'CAA' for Creative Artists Agency

[Return to Top](#objects)


## CompanyAffiliation
> The affiliated company
### Fields
- company: [`Company!`](API-Object#company)
> The company that is affiliated
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Company affiliation ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable affiliation, e.g. 'Subsidiary of'

[Return to Top](#objects)


## CompanyBio
### Fields
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> The bio as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique ID for this bio item
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the bio text
- text: [`Markdown!`](API-Object#markdown)
> The bio text

[Return to Top](#objects)


## CompanyBranch
### Fields
- directContact: [`CompanyContactDetails`](API-Object#companycontactdetails)
> Ways to contact this part of the company directly
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An obfuscated persistent id to uniquely identify this data
- name: [`LocalizedString`](API-Object#localizedstring)
> Branch name

[Return to Top](#objects)


## CompanyClient
### Fields
- agents: [`[Agent]`](API-Object#agent)
> The employees working at this company who work with the client
> in this type of relationship
> 
> Returns nothing if we have no information about the individual
> employees at this company who work specifically with this client.
- client: [`Name!`](API-Object#name)
> The name being represented
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An obfuscated persistent id to uniquely identify this data

[Return to Top](#objects)


## CompanyContactDetails
### Fields
- emailAddress: [`String`](API-SCALAR#builtin-graphql-scalars)
- faxNumber: [`LocalizedString`](API-Object#localizedstring)
- phoneNumbers: [`[LocalizedString]`](API-Object#localizedstring)
- physicalAddress: [`Location`](API-Object#location)
> A physical mailing address for this company or this company's specific office
- website: [`WebsiteLink`](API-Object#websitelink)

[Return to Top](#objects)


## CompanyCredit
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
> This field may contain distribution format, opening credit and other attributes related to credit of a company
- category: [`CompanyCreditCategory!`](API-Object#companycreditcategory)
> Category (e.g. 'Production').
- company: [`Company!`](API-Object#company)
> The company credited
- countries: [`[DisplayableCountry]`](API-Object#displayablecountry)
> The countries in which this company was involved with this title
- displayableProperty: [`DisplayableTitleCompanyCreditProperty!`](API-Object#displayabletitlecompanycreditproperty)
> Company credit as displayable property
- distributionFormats: [`[DistributionFormat]`](API-Object#distributionformat)
> For distribution companies it lists the different formats the company is
> distributing the title in. For other company credits it always returns null.
- title: [`Title!`](API-Object#title)
> The title on which this credit appears
- yearsInvolved: [`YearRange`](API-Object#yearrange)
> Start and optionally end year(s) that this company was involved with this title

[Return to Top](#objects)


## CompanyCreditCategory
> The category for the company credit, e.g. sales, distribution etc.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique identifier for the credit category
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable text for the credit category

[Return to Top](#objects)


## CompanyCreditCategoryWithCompanyCredits
### Fields
- category: [`CompanyCreditCategory`](API-Object#companycreditcategory)
- companyCredits: [`CompanyCreditConnection`](API-Object-Connection#companycreditconnection)
- restriction: [`CompanyCreditRestriction`](API-Object#companycreditrestriction)

[Return to Top](#objects)


## CompanyCreditRestriction
> Information about restrictions applied to Company Credits
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## CompanyEmployeeOccupation
> The occupation the client held while employed by the company
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique identifier for a particular occupation
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language that the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text describing the job, e.g. talent agent, executive

[Return to Top](#objects)


## CompanyEmployeeTitle
> The title a company employee held while working for a company
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique identifier for a particular title
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language that the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text describing the title, e.g. managing partner

[Return to Top](#objects)


## CompanyEmployment
> The employment relationship a staff member has with a company
### Fields
- branch: [`EmployeeBranchName`](API-Object#employeebranchname)
> The name of the branch that the employee works
- occupation: [`CompanyEmployeeOccupation!`](API-Object#companyemployeeoccupation)
> The occupation the staff memeber performed for this company, e.g. talent agent, executive
- title: [`CompanyEmployeeTitle!`](API-Object#companyemployeetitle)
> The title the staff member had at this company, e.g. managing partner

[Return to Top](#objects)


## CompanyJob
> The job for a company credit that has detail beyond the job category, free form text
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier that matches the text string itself since jobs are free form text
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language that the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The text describing the job

[Return to Top](#objects)


## CompanyKeyStaff
> A key staff memeber of a company
### Fields
- name: [`Name!`](API-Object#name)
> A key staff memeber for this company
- summary: [`CompanyKeyStaffSummary!`](API-Object#companykeystaffsummary)
> A summary of the relationship the staff member has with this company

[Return to Top](#objects)


## CompanyKeyStaffSummary
> A summary of the relationship a company has a the key staff member
### Fields
- employment: [`[CompanyEmployment]`](API-Object#companyemployment)
> How this company has employed this staff member

[Return to Top](#objects)


## CompanyKnownForClient
> A known for client for a company
### Fields
- name: [`Name!`](API-Object#name)
> A client this company is known for
- summary: [`CompanyKnownForClientSummary!`](API-Object#companyknownforclientsummary)
> A summary of the relationship the known for client has with this company

[Return to Top](#objects)


## CompanyKnownForClientSummary
> A summary of the relationship the company has with the client it is known for
### Fields
- representation: [`[CompanyRepresentationCategory]`](API-Object#companyrepresentationcategory)
> The ways in which this company represented this client
- representationCategories: [`[CompanyRepresentationCategories]`](API-Object#companyrepresentationcategories)
> The ways in which this company represents this client aggregated by representation type

[Return to Top](#objects)


## CompanyKnownForCreditCategory
> The job category for a company credit
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the credit category
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The text describing the credit category

[Return to Top](#objects)


## CompanyKnownForJob
> The job a company did on a particular known for
### Fields
- category: [`CompanyKnownForCreditCategory!`](API-Object#companyknownforcreditcategory)
> The job category, e.g. distribution, production etc.
- job: [`CompanyJob`](API-Object#companyjob)
> The job that has detail beyond the job category, free form text

[Return to Top](#objects)


## CompanyKnownForTitle
> A Known for title for a company
### Fields
- summary: [`CompanyKnownForTitleSummary!`](API-Object#companyknownfortitlesummary)
> A summary of the relationship the known for title has with this company
- title: [`Title!`](API-Object#title)
> A title this company is known for

[Return to Top](#objects)


## CompanyKnownForTitleSummary
> A summary of the relationship a company has with a title it is known for
### Fields
- countries: [`[DisplayableCountry]`](API-Object#displayablecountry)
> The countries the company did work for the known for title in
- jobs: [`[CompanyKnownForJob!]!`](API-Object#companyknownforjob)
> The jobs this company performed on the known for title
- yearRange: [`YearRange`](API-Object#yearrange)
> The year range the company was associated with the known for title. A single displayed if the start matches the end.

[Return to Top](#objects)


## CompanyMetadata
### Fields
- companyCreditCategories: [`[CompanyCreditCategory!]!`](API-Object#companycreditcategory)
> All the company credit categories

[Return to Top](#objects)


## CompanyMeterRanking
### Fields
- currentRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The current IMDbPro CompanyMeter ranking of the company. A lower value is better.
> Ranking information beyond 5000 requires entitlement proving Pro subscription.
- rankChange: [`MeterRankChange`](API-Object#meterrankchange)
> If a previous rank exists, this is a set of fields comparing the current rank
> to the previous rank

[Return to Top](#objects)


## CompanyMeterRankingHistory
### Fields
- bestRank: [`MeterRankingHistoryEntry`](API-Object#meterrankinghistoryentry)
> The best historical IMDbPro COMPANYmeter ranking of a company. 
> A lower value is better. By default, returns the values over all time.
> Requires entitlement proving Pro subscription.
- ranks: [`[MeterRankingHistoryEntry]`](API-Object#meterrankinghistoryentry)
> History of IMDbPro COMPANYmeter rankings of a company.
> Requires entitlement proving Pro subscription.
- restriction: [`MeterRestriction`](API-Object#meterrestriction)

[Return to Top](#objects)


[Return to Top](#objects)


## CompanyRepresentationCategories
> A breakdown of a type of representative that represents this client
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique id for the representation type
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language that the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The text for the representation type, will be plural for total > 1. Agent types rolled up to 'agent'/'agents'
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of this type of representative that represent the client

[Return to Top](#objects)


## CompanyRepresentationCategory
> The type of client representation a company performed for a client
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique identifier for a particular category
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language that the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text describing the type of representation, e.g. talent agent

[Return to Top](#objects)


## CompanyText
### Fields
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## CompanyType
> The type of a company
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Company type ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable company type, e.g. 'Talent Agency'

[Return to Top](#objects)


## ConnectionCategoryWithConnections
### Fields
- category: [`TitleConnectionCategory!`](API-Object#titleconnectioncategory)
- connections: [`TitleConnectionConnection`](API-Object-Connection#titleconnectionconnection)

[Return to Top](#objects)


## Consent
> Common interface for all consent types
### Fields
- consentOperation: [`ConsentOperation!`](API-ENUM#consentoperation)
- consentType: [`ConsentType!`](API-ENUM#consenttype)
- expirationDate: [`DateTime!`](API-Scalar#datetime)
> This is the time at which this consent
> is no longer valid for this user.
### Possible Types
- [`TrackerConsent`](API-Object#trackerconsent)

[Return to Top](#objects)


## ContentWarnings
### Fields
- isPrimarilyAdultActor: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> A boolean flag that indicates whether IMDb considers this person's work to be primarily pornographic or adult genre.

[Return to Top](#objects)


[Return to Top](#objects)


## ContributionLink
> Contains the URL for contributing to this data type. Is a type for extendability.
### Fields
- url: [`URL!`](API-Scalar#url)

[Return to Top](#objects)


## Contributor
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The user ID
- user: [`UserProfile`](API-Object#userprofile)
> The user profile for this contributor

[Return to Top](#objects)


## ContributorLeaderboard
### Fields
- description: [`LocalizedString`](API-Object#localizedstring)
> Description of the leaderboard, to appear under title
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- isFinalized: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Have rankings been finalized or can they still change
- lastUpdated: [`DateTime!`](API-Scalar#datetime)
> Date last updated
- leaderboardUrl: [`URL!`](API-Scalar#url)
> Public url of the leaderboard
- month: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Month of leaderboard if appropriate (null for ALL_TIME and YEAR periods)
> 1=Jan, 2=Feb, 3=Mar etc
- period: [`ContributorLeaderboardPeriodType!`](API-Object#contributorleaderboardperiodtype)
> Type of period that the leaderboard covers
- rankings: [`ContributorRankingsConnection!`](API-Object-Connection#contributorrankingsconnection)
> Paginated rankings in ascending order, jumpTo option for jumping to a specific contributorId or rank in the leaderboard.
> Please do not use cursors (after, before, jumpTo) in rankings queries when
> nested within the results of a paginated leaderboard query
> to avoid unintended side effects.
- title: [`LocalizedString!`](API-Object#localizedstring)
> Title of the leaderboard
- totalApprovedItems: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total approved items for this period and type
- totalContributors: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total contributors for this period and type
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Year of leaderboard if appropriate (null for ALL_TIME periods)

[Return to Top](#objects)


## ContributorLeaderboardPeriodType
### Fields
- id: [`ContributorLeaderboardPeriodTypeId!`](API-ENUM#contributorleaderboardperiodtypeid)

[Return to Top](#objects)


## ContributorLeaderboardRank
### Fields
- leaderboard: [`ContributorLeaderboard!`](API-Object#contributorleaderboard)
> Leaderboard this ranking is sourced from
- ranking: [`ContributorRank!`](API-Object#contributorrank)
> Rank position and counts

[Return to Top](#objects)


## ContributorLeaderboards
### Fields
- all: [`ContributorLeaderboardConnection!`](API-Object-Connection#contributorleaderboardconnection)
> Returns page of all leaderboards in reverse chronological order
- allTime: [`ContributorLeaderboard`](API-Object#contributorleaderboard)
> Returns the all-time leaderboard
- month: [`ContributorLeaderboard`](API-Object#contributorleaderboard)
> Returns the leaderboard for a specific month
- months: [`ContributorLeaderboardConnection!`](API-Object-Connection#contributorleaderboardconnection)
> Returns page of monthly leaderboards in reverse chronological order
- year: [`ContributorLeaderboard`](API-Object#contributorleaderboard)
> Returns the leaderboard for a specific year
- years: [`ContributorLeaderboardConnection!`](API-Object-Connection#contributorleaderboardconnection)
> Returns page of yearly leaderboards in reverse chronological order

[Return to Top](#objects)


## ContributorRank
### Fields
- approvedItems: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number of contribution items submitted and subsequently approved
- approvedItemsDelta: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Difference in items contributed from last period
- contributor: [`Contributor`](API-Object#contributor)
> Contributor ranked at this position, null means they are anonymous
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Numerical rank position, where 1 is the contributor with the highest approved contribution items.
- rankDelta: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Difference in rank from last period

[Return to Top](#objects)


[Return to Top](#objects)


## CountriesOfOrigin
### Fields
- countries: [`[CountryOfOrigin!]!`](API-Object#countryoforigin)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> DEPRECATED - DO NOT USE

[Return to Top](#objects)


## CountryAttributeMetadata
### Fields
- limit: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The maximum number of values a customer can have for a country-related attribute. A null value means no limit
- validValues: [`[LocalizedDisplayableCountry!]!`](API-Object#localizeddisplayablecountry)
> All valid countries

[Return to Top](#objects)


## CountryOfOrigin
### Fields
- displayableProperty: [`DisplayableTitleCountryOfOriginProperty!`](API-Object#displayabletitlecountryoforiginproperty)
> Country of origin as displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The country code - either an ISO 3166 code or an internally defined code if no ISO code exists for that country.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the country (e.g. 'United States').

[Return to Top](#objects)


## CrazyCredit
> Crazy credit details
### Fields
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> Crazy credit as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Crazy credit ID
- interestScore: [`InterestScore!`](API-Object#interestscore)
> Votes from users about whether this crazy credit item is interesting.
- text: [`Markdown!`](API-Object#markdown)
> The crazy credit text

[Return to Top](#objects)


[Return to Top](#objects)


## CreateAccountRedirectURLOutput
### Fields
- redirectURL: [`URL!`](API-Scalar#url)
> Redirect URL for user account creation

[Return to Top](#objects)


## CreativeSize
### Fields
- height: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The height of the creative in pixels
- width: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The width of the creative in pixels

[Return to Top](#objects)


## Credit
> Credit details. Open question: do we want to add a persistent ID for credits?
> Without this we require a nameID, titleID and Category to uniquely identify it.
### Fields
- category: [`CreditCategory!`](API-Object#creditcategory)
> Category (e.g. 'Producer').
> Open question: the name of this field comes from TitleCreditsBaseV5. Should we change it?
- name: [`Name!`](API-Object#name)
> The person credited
- title: [`Title!`](API-Object#title)
> The title on which this credit appears
### Possible Types
- [`Cast`](API-Object#cast)
- [`Crew`](API-Object#crew)

[Return to Top](#objects)


[Return to Top](#objects)


## CreditAttribute
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
### Possible Types
- [`CreditedAsCreditAttribute`](API-Object#creditedascreditattribute)
- [`JobCreditAttribute`](API-Object#jobcreditattribute)
- [`MiscellaneousCreditAttribute`](API-Object#miscellaneouscreditattribute)
- [`SeriesCreditAttribute`](API-Object#seriescreditattribute)

[Return to Top](#objects)


## CreditCategory
### Fields
- categoryId: [`String`](API-SCALAR#builtin-graphql-scalars)
> Unique ID for this category within IMDb's catalog systems.
> Allows lookup of category metadata for later display, for example for localising credits fetched previously
> and stored offline.
> This ID is stable across languages, unlike the `id` field.
- featuredCreditedRoles: [`[DisplayableFeaturedCreditedRole]`](API-Object#displayablefeaturedcreditedrole)
> A list of the most relevant credited roles for this name credit category e.g 'lighting rigger'
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Opaque ID, suitable for caching this concept.
> As an ID of a LocalizedDisplayableConcept, the ID must change based on the language of the returned content.
> This is to ensure that caches can distinguish between different languages of the same content.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Displayable text for this category.
- traits: [`[String]`](API-SCALAR#builtin-graphql-scalars)
> The set of traits associated with this name credit category.
> Supported values are: 'CAST_TRAIT', 'CREW_TRAIT', 'ADDITIONAL_APPEARANCES_TRAIT'.
> For details see CreditCategoryTrait type.

[Return to Top](#objects)


## CreditCategorySummary
### Fields
- category: [`CreditCategory!`](API-Object#creditcategory)
> The credit category
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of credits for the category

[Return to Top](#objects)


## CreditGrouping
> Credits are assigned to exactly one category, but may be displayed in different
> groupings to better represent talent contributions. These groupings provide
> flexible presentation of credits that may differ from their strict categorical
> classification.
### Fields
- groupingId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> ID for this credit grouping.
> Stable identifier that remains constant across localizations, used for filtering and pagination.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Opaque ID, suitable for caching this concept.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## CreditHierarchy
> Captures details of the hierarchy of credits, for credit groups that support a hierarchy.
> Two examples where this exists today:
> * Writer (https://help.imdb.com/article/contribution/filmography-credits/writers/GPLAT3NTCGA67A6R#)
>   * This category supports a three-level hierarchy. The levels are named
> "WriterFamily", "WriterTeam", and "WriterTeamMember".
>   * Documentation below shows examples of this hierarchy
> * Cast (https://help.imdb.com/article/contribution/filmography-credits/how-are-cast-credits-ordered-why-don-t-the-main-stars-appear-at-the-top-of-the-cast/G39K5N4YYV2QJ4GR)
>   * These credits are vended as a collection of ordered credits, followed by a collection of unordered credits.
>     Our hierarchy here is therefore one level deep, with up to two expected levelKeys at that level.
>   * Concretely we would see a hierarchy of the form:
> 
>     \[Root\]
>       /\
>      /  \
>     A    B        # CastGrouping
>    /|    /|\
>   / |   / | \
>  C  D  E  F  G    # CastMember
> 
>  * In this example, C and D would be cast members with an order number associated with them. E, F, G would have no
>    associated order, and so are in the second CastGrouping.
### Fields
- levelDetails: [`[CreditHierarchyLevelDetail]`](API-Object#credithierarchyleveldetail)
> For each non-leaf node in our hierarchy, provide a count for the number of child nodes.
> Allows a client to look at an individual credit record and understand its relative position in the hierarchy,
> without knowledge of the hierarchy itself.
> For example, given the following hierarchy:
> 
> \[Root\]
> |
> A
> | \
> B  C
> |  | \
> D  E  F
> 
> If a client is rendering the credit F, they can determine that F is the last credit within the C subtree,
> because:
> * This group of credits is vended with `hierarchy` containing:
>   `{ "levels": \["WriterFamily", "WriterTeam", "WriterTeamMember"\],
>      "levelDetails": \[
>        { "levelsKey": "WriterFamily\[0\].WriterTeam\[0\]", childCount: 1 },
>        { "levelsKey": "WriterFamily\[0\].WriterTeam\[1\]", childCount: 2 },
>      \]
>    }`
> * F is vended with `hierarchyDetail` of
>   `\[ { "level": "WriterFamily", "position": 0 }, { "level": "WriterTeam",
> "position": 1 }, { "level": "WriterTeamMember", "position": 1 } \]`
> * A client can see that within "WriterFamily\[0\].WriterTeam\[1\]", F's WriterTeamMember-level position (2) matches the
>   total childCount for that node in the `hierarchy` data.
- levels: [`[String!]!`](API-SCALAR#builtin-graphql-scalars)
> Ordered list of levels. Allows a client to understand the content of `levelDetails`,
> and the `hierarchyDetails` against a grouped credit edge (see CreditGroupingEdge).
> For the Writer group this would return `\["WriterFamily", "WriterTeam", "WriterTeamMember"\]`.

[Return to Top](#objects)


## CreditHierarchyDetail
> Captures an individual CreditV2's position within a credit group's hierarchy.
> This type captures the position within a single level of the hierarchy.
> An array of these can identify a credit's unique position within a multi-level hierarchy.
> Values are zero-indexed.
> For example, for the Writer credit group (with levels "WriterFamily", "WriterTeam", "WriterTeamMember"),
> and hierarchy of shape:
> 
>       \[Root\]
>       |
>       A          # WriterFamily
>      / \
>     /   \
>    B     C       # WriterTeam
>   /|    /|\
>  / |   / | \
> D  E  F  G  H    # WriterTeamMember
> 
> Node "F" would have values:
> `\[
>    { "level": "WriterFamily", "position": 0 },
>    { "level": "WriterTeam", "position": 1 },
>    { "level": "WriterTeamMember", "position": 0 }
>  \]`
### Fields
- level: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Name of the level of hierarchy we are giving a position for.
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> This credit's relative position within this level of the hierarchy.
> Values are zero-indexed.
> Considers sibling nodes under the same parent, and not other nodes from the same level but
> with different parents.

[Return to Top](#objects)


## CreditHierarchyLevelDetail
### Fields
- childCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Count of the number of children beneath this node in the hierarchy.
> Does not count children of children.
> In the example above, the childCount for node "C" is 2 (counting nodes "E" and "F").
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique ID for this displayable text.
> ID will encode the titleId for this title as well as `levelsKey`, as each
> title can have different headers for their hierarchies.
> Required as part of LocalizedDisplayableConcept interface to support caching.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- levelsKey: [`String`](API-SCALAR#builtin-graphql-scalars)
> Identifies a single node in a hierarchy, in xpath-like syntax
> For the three-level Writer hierarchy, a levelsKey value would be "WriterFamily\[0\].WriterTeam\[1\]".
> This corresponds to node "C" in the following hierarchy:
> 
> \[Root\]
> |
> A
> | \
> B  C
> |  | \
> D  E  F
> 
> We only represent nodes with children with a CreditHierarchyLevelDetail. Leaf nodes would not be
> expected to have a value, since their childCount is always zero.
> Null values are possible, for credit groups that have no inherent hierarchy but do have text to associate with
> the credits. For example in Writers grouping, a series of hierarchical credits can be followed by unordered credits.
> These are vended with no levelsKey but with other fields like text populated.
- text: [`Markdown!`](API-Object#markdown)
> Descriptive text for this level of the hierarchy.
> For Cast, we could expect en-US text of the form "(in credits order) verified as complete" and
> "Rest of cast listed alphabetically". Some levels will have no text to show, in which case we vend an
> empty text, not null.

[Return to Top](#objects)


[Return to Top](#objects)


## CreditRestriction
> Information about restrictions applied to Credits
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## CreditV2
> Details of a credit for a name on a title. Distinct from Company Credits or Crazy Credits.
> Successor to Credit type.
> Denotes the role(s) a person had on a title.
> Fields within this record may be aggregations or summaries of work done, depending on how the data was requested.
> 
> When requesting credits for a series, roles performed on the episodes of that series are rolled up to the series level.
> Each rolled-up role comes with its own listing of the episodes that the role was performed on.
> If the attributes of a role are not shared across all episodes, we drop that detail.
> * Example: Kaley Cuoco (nm0192505) was credited as Kaley Cuoco-Sweeting for some but not all episodes of
> The Big Bang Theory (tt0898266). When viewing credits at the series level, this attribute is dropped. The attribute
> is still present at an episode level.
> 
> Characters and CreditedRoles for a series are ordered by most recent value first. This ensures a person's most recent
> contribution to a title (and so the work they are most likely to demonstrate their skillset) is shown first.
> This also helps to highlight the roles that users are likely to be exploring, particularly for long-running shows
> where acting roles change over time (for example, Saturday Night Live).
> Note that the ordering of these fields differs when using name.knownForV2 (see its documentation for details).
> 
> Appearance credits (such as acting and self-appearances) are contributed to IMDb's catalog as a single credit per title.
> * Example: Ryan Reynolds (nm0005351) plays Deadpool and Nicepool in Deadpool & Wolverine (tt6263850).
> This is different to crew credits, where a single person can have many roles on a title, even within a single
> credit category.
> * Example: Hugh Wilson (nm0933505) is both screenplay and story writer for Down Periscope (tt0116130), and these are
> captured in the catalog as separate credits.
> 
> The CreditV2 shape maintains this distinction. For appearance credits, the individual roles played can be accessed
> individually from the `CreditV2.creditedRoles.characters` field.
> 
> When a person performs different appearance roles across episodes in a TV series, we maintain this cast-specific
> difference in data shape. All appearance work is aggregated into a single CreditV2 entry, with a single
> `creditedRoles.text` value that includes up to 100 roles, and all roles available in the `characters` field.
> * Example: Kaley Cuoco (nm0192505) plays two different roles across episodes in The Big Bang Theory (tt0898266).
> This is vended at the series level as a single credit with one `creditedRoles.text` ("Penny/Penny Hofstatder") and
> two character values (\["Penny", "Penny Hofstatder"\]).
> Character names are ordered by their frequency across episodes, then by which occurs first in release order.
### Fields
- creditedRoles: [`CreditedRoleConnection`](API-Object-Connection#creditedroleconnection)
> List of credited roles and related details.
> Only supports fetching an initial page of credits. To continue pagination, use name.creditedRoles  (yet to be built).
- episodeCredits: [`EpisodeCreditConnection`](API-Object-Connection#episodecreditconnection)
> Details of per-episode credits for when the parent credit is a series.
> Only supports fetching an initial page of credits. To continue pagination, use name.episodeCredits (yet to be built).
- hierarchyDetails: [`[CreditHierarchyDetail]`](API-Object#credithierarchydetail)
> Details of this credit position in its group's hierarchy, if any.
> Is only present when fetching credit data from a title source.
> See CreditHierarchyDetail for details.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Opaque ID, suitable for caching this concept.
- name: [`Name!`](API-Object#name)
> The person credited
- title: [`Title!`](API-Object#title)
> The title on which this credit appears

[Return to Top](#objects)


## CreditedAsCreditAttribute
### Fields
- creditedAs: [`String!`](API-SCALAR#builtin-graphql-scalars)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## CreditedRole
### Fields
- attributes: [`[CreditAttribute]`](API-Object#creditattribute)
> List of attributes related to this credited role.
> Attributes are ordered based on a fixed ordering of attribute type. We prioritise contextual information
> (like what segments of a title the role relates to and whether the person only appears in archive footage) over
> credit accuracy markers (like whether the person is uncredited, rumored, or does not appear onscreen while still
> receiving a credit).
- category: [`CreditCategory!`](API-Object#creditcategory)
> The category this role belongs to.
> When retrieving credits in the context of a name (such as name.knownForV2 field), the text's natural gender
> is chosen to match the gender of the person, if known.
> category.categoryId is always populated when accessed within this context.
- characters: [`CharacterConnection`](API-Object-Connection#characterconnection)
> For appearance credits, a breakdown of multiple characters into individual strings. This field will be populated
> with at least one value for all appearance credits, even where the credited role for that credit is blank (in
> which case we vend the category text as the role).
> For crew credits, this field will always be null.
> Allows clients to display a subset of characters.
> Only supports fetching an initial page of credits. To continue pagination, use name.characters (yet to be built).
- episodeCredits: [`EpisodeCreditConnection`](API-Object-Connection#episodecreditconnection)
> Details of per-episode credits for when the parent credit is a series.
> Only supports fetching an initial page of credits. To continue pagination, use name.episodeCredits (yet to be built).
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Opaque ID, suitable for caching this concept.
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> Role this person performed on this title. Optional, as some roles are implicit or duplicate the category of the credit.
> See CreditV2 for details of how aggregation of data applies to this field.

[Return to Top](#objects)


## CreditedWithNameItem
### Fields
- name: [`Name!`](API-Object#name)
> The credited with name

[Return to Top](#objects)


## CreditsCompletenessStatus
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## CreditsOrderedBy
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Crew
> Crew details
### Fields
- attributes: [`[CreditAttribute]`](API-Object#creditattribute)
- category: [`CreditCategory!`](API-Object#creditcategory)
- episodeCredits: [`EpisodeCrewConnection`](API-Object-Connection#episodecrewconnection)
- jobDetails: [`[CrewJobDetails]`](API-Object#crewjobdetails)
> List of job and related Attributes
- jobs: [`[CrewJob]`](API-Object#crewjob)
> List of jobs (e.g. 'Executive Producer')
> Open questions: the name of this field comes from TitleCreditsBaseV5. Should we change it?
- name: [`Name!`](API-Object#name)
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


## CrewJob
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## CrewJobDetails
### Fields
- attributes: [`[CreditAttribute]`](API-Object#creditattribute)
> List of attributes related to the Job
- displayableProperty: [`CrewJobDisplayableProperty`](API-Object#crewjobdisplayableproperty)
> Crew Job as a standardized displayableProperty
- job: [`CrewJob!`](API-Object#crewjob)
> Job information
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of the display text

[Return to Top](#objects)


## CrewJobDisplayableProperty
### Fields
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> The crew job text qualifiers in Markdown such as uncredited, voice etc.
- value: [`Markdown!`](API-Object#markdown)
> Displayable text for Job and attribute

[Return to Top](#objects)


## CroppingParameters
> Parameters used to define how an image should be cropped
### Fields
- height: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The height of the cropped image
- width: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The width of the cropped image
- xOffset: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The x-coordinate by which to offset the crop box
- yOffset: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The y-coordinate by which to offset the crop box

[Return to Top](#objects)


## CustomFeaturedImages
> Featured images that customer selected manually
### Fields
- images: [`[Image]`](API-Object#image)
- isAdminEdited: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if data status is EDITED
- isAdminNotificationSeen: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- isBlocked: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if data status is BLOCKED
- isPublished: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if custom selections within this type should override automatic ones
- isReset: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if data status is RESET
- lastEdited: [`DateTime`](API-Scalar#datetime)
- lastEditedByAdmin: [`DateTime`](API-Scalar#datetime)

[Return to Top](#objects)


## CustomKnownFor
> Known for titles that customer selected manually
### Fields
- isAdminEdited: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if data status is EDITED
- isAdminNotificationSeen: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- isBlocked: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if data status is BLOCKED
- isPublished: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if custom selections within this type should override automatic ones
- isReset: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if data status is RESET
- lastEdited: [`DateTime`](API-Scalar#datetime)
- lastEditedByAdmin: [`DateTime`](API-Scalar#datetime)
- titles: [`[Title]`](API-Object#title)
> Known for titles that customer selected manually last time. Max number of titles is 4

[Return to Top](#objects)


## CustomPrimaryImage
> Primary image that the name owner had edited
### Fields
- imageEditParameters: [`ImageEditParameters`](API-Object#imageeditparameters)
> Parameters used to define the cropping on the image
- originalImage: [`Image!`](API-Object#image)
> The original image, without any cropping or rotation customizations applied

[Return to Top](#objects)


## DateComponents
> A type to represent dates that cannot be represented in ISO 8601 format, e.g. missing year in 23 March.
### Fields
- day: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The day as per Gregorian calendar.
- isApproximate: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> If the date is approximate, e.g. circa 370 BC.
- isBCE: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> If the date is before Common Era as per Gregorian calendar.
- month: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The month of the date as per Gregorian calendar.
- partialYear: [`String`](API-SCALAR#builtin-graphql-scalars)
> The year of the date as per Gregorian calendar, can contain non-numerical
> wildcard to signify decade or century, e.g. 1 May 197?.
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The year of the date as per Gregorian calendar.

[Return to Top](#objects)


[Return to Top](#objects)


## DeletionDialogOutput
### Fields
- deletionPrompt: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
- redirectionPrompt: [`DeletionDialogRedirectionPrompt`](API-Object#deletiondialogredirectionprompt)
> A prompt to instruct Amazon Account Pool customers to initiate the deletion process on Amazon page.
> Null if not Amazon Account Pool customers.
- requestId: [`String`](API-SCALAR#builtin-graphql-scalars)
> For REQUEST dialogs, this will be the requestId to pass in to requestAccountDeletion
> mutation. This is not needed for other types of dialogs.

[Return to Top](#objects)


## DeletionDialogRedirectionPrompt
### Fields
- action: [`RedirectLink!`](API-Object#redirectlink)
> Link to the Amazon page.
- message: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Text to instruct customers to initiate the deletion process on Amazon page.

[Return to Top](#objects)


## Demographic
### Fields
- age: [`Age`](API-ENUM#age)
- country: [`Country`](API-ENUM#country)
- displayText: [`LocalizedString!`](API-Object#localizedstring)
- gender: [`Gender`](API-ENUM#gender)
- userCategory: [`UserCategory`](API-ENUM#usercategory)

[Return to Top](#objects)


## DemographicDataComponent
> A single component of a demographic data value
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The id of the demographic data component e.g. asian
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the displayable text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized displayable text of the demographic data component e.g. Asian

[Return to Top](#objects)


## DemographicDataItem
> A single demographic data item
### Fields
- selfVerified: [`SelfVerified!`](API-Object#selfverified)
> The selfVerified status of the demographic data item
- type: [`DemographicDataType!`](API-Object#demographicdatatype)
> The type of the demographic data item
- value: [`DemographicDataValue!`](API-Object#demographicdatavalue)
> The value of the demographic data item

[Return to Top](#objects)


## DemographicDataType
> A single demographic data type
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The id of the demographic data type e.g. gender_identity
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the displayable text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized displayable text of the demographic data type e.g. Gender Identity
- value: [`DemographicDataTypeValue!`](API-ENUM#demographicdatatypevalue)
> The enum value for the demographic data type

[Return to Top](#objects)


## DemographicDataValue
> A single demographic data value
### Fields
- components: [`[DemographicDataComponent!]!`](API-Object#demographicdatacomponent)
> The individual components that make up the value
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The id of the demographic data value e.g. male
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the displayable text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized displayable text of the demographic data value e.g. Male

[Return to Top](#objects)


## DemographicRatings
### Fields
- aggregate: [`Float`](API-SCALAR#builtin-graphql-scalars)
- demographic: [`Demographic!`](API-Object#demographic)
- voteCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


## DirectContactDetails
### Fields
- emailAddress: [`String`](API-SCALAR#builtin-graphql-scalars)
- faxNumber: [`LocalizedString`](API-Object#localizedstring)
- phoneNumbers: [`[LocalizedString]`](API-Object#localizedstring)
- website: [`WebsiteLink`](API-Object#websitelink)

[Return to Top](#objects)


## Disambiguation
### Fields
- number: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## DisplayLabels
### Fields
- primaryLabel: [`String!`](API-SCALAR#builtin-graphql-scalars)
- secondaryLabel: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## DisplayableArticle
> Generic type for a display-ready article representation of the parent type
### Fields
- body: [`Markdown`](API-Object#markdown)
> An optional body for the article
- footer: [`Markdown`](API-Object#markdown)
> An optional footer for the article
- header: [`Markdown`](API-Object#markdown)
> An optional header for the article

[Return to Top](#objects)


## DisplayableAttribute
> Generic type for a concept which has display text and an optional ID
### Fields
- id: [`ID`](API-SCALAR#builtin-graphql-scalars)
> Type token
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## DisplayableAwardedEntity
### Fields
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableBirthNameProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableCountry
> Type for the display of a country
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The country code - either an ISO 3166 code or an internally defined code if no ISO code exists for that country.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the country (e.g. 'United States').

[Return to Top](#objects)


## DisplayableDate
### Fields
- date: [`Date`](API-Scalar#date)
> A date in ISO 8601.
- dateComponents: [`DateComponents`](API-Object#datecomponents)
> Details of the individual date components, usually when ISO date is not available.
- displayableProperty: [`DisplayableDateProperty!`](API-Object#displayabledateproperty)
> The date as a displayable property, e.g. '23 June 1970'

[Return to Top](#objects)


## DisplayableDateProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the displayed value.
- value: [`Markdown!`](API-Object#markdown)
> A complete, formatted date that can be displayed.

[Return to Top](#objects)


## DisplayableDateRange
### Fields
- endDate: [`DisplayableDate`](API-Object#displayabledate)
> Filming end date, use displayableProperty for localized value
- startDate: [`DisplayableDate`](API-Object#displayabledate)
> Filming start date, use displayableProperty for localized value

[Return to Top](#objects)


## DisplayableEpisodeNumber
### Fields
- displayableSeason: [`LocalizedDisplayableSeason!`](API-Object#localizeddisplayableseason)
> Displayable season number/text as a standardized localizedDisplayableConcept
- episodeNumber: [`LocalizedDisplayableEpisodeNumber!`](API-Object#localizeddisplayableepisodenumber)
> Displayable episode number as a standardized localizedDisplayableConcept

[Return to Top](#objects)


## DisplayableExternalLinkProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The external link as a markdown object

[Return to Top](#objects)


## DisplayableFeaturedCreditedRole
> Featured roles represents common roles associated with credit category.
> Can be used in search scenario to suggest role values for selected credit category.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


## DisplayableLanguage
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The language code - either an ISO 639 code or an internally defined code if no ISO code exists for the language.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the language (e.g. 'American English').

[Return to Top](#objects)


## DisplayableLocation
### Fields
- displayableProperty: [`DisplayableLocationProperty!`](API-Object#displayablelocationproperty)
> The location as a displayable property, e.g. 'Shawnee, Oklahoma, USA'
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> Location text.

[Return to Top](#objects)


## DisplayableLocationProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the displayed value.
- value: [`Markdown!`](API-Object#markdown)
> A complete, formatted location that can be displayed.

[Return to Top](#objects)


## DisplayableNameAgeDetailsProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> Name's age value that can be displayed

[Return to Top](#objects)


## DisplayableNameAkaProperty
> Name AKA as a Displayable Property
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The displayable name aka

[Return to Top](#objects)


## DisplayableNameDeathCause
### Fields
- displayableProperty: [`DisplayableNameDeathCauseProperty!`](API-Object#displayablenamedeathcauseproperty)
> The cause of death as a displayable property, e.g. 'accidental drowning'
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> The cause of death of a person.

[Return to Top](#objects)


## DisplayableNameDeathCauseProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the displayed value.
- value: [`Markdown!`](API-Object#markdown)
> The cause of death property that can be displayed.

[Return to Top](#objects)


## DisplayableNameFilmBiographyProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The biographical title about the person.

[Return to Top](#objects)


## DisplayableNameHeightProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableNameOtherWorkProperty
### Fields
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> The work qualifiers, e.g. \['2009', 'Stage'\]
- value: [`Markdown!`](API-Object#markdown)
> The details of the work this person was involved in

[Return to Top](#objects)


## DisplayableNamePortrayalProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The title in which the person was portrayed by an actor.

[Return to Top](#objects)


## DisplayableNamePrintBiographyProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The biographical book formatted as <Author>. <Title>. <Publisher>. ISBN: <ISBN>

[Return to Top](#objects)


## DisplayableNameSpouseProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> A list of qualifiers including the time range, number of children, e.g. (9 July 2009 - 16 October 2018) (1 child)
- value: [`Markdown!`](API-Object#markdown)
> The spouse name as plain text, or as nmconst link if person is an IMDb name

[Return to Top](#objects)


## DisplayableNickNameProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableProfession
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


## DisplayableProfessionCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


## DisplayableProfessionDescription
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


## DisplayablePrompt
### Fields
- constId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- display: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- promptType: [`PromptType!`](API-ENUM#prompttype)

[Return to Top](#objects)


## DisplayablePublicityListingProperty
### Fields
- key: [`Markdown!`](API-Object#markdown)
> The name and region of the publication. e.g The New York Post (US)
- value: [`Markdown!`](API-Object#markdown)
> The title of the publication, and optional date and authorship, in a display ready format

[Return to Top](#objects)


## DisplayableRelationNameProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The displayable relative name

[Return to Top](#objects)


## DisplayableSalaryProperty
### Fields
- key: [`Markdown!`](API-Object#markdown)
> The title for which this salary applies.
- value: [`Markdown!`](API-Object#markdown)
> The salary as a diplayable properity.

[Return to Top](#objects)


## DisplayableSongTitle
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Type token
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## DisplayableSpouseTimeRange
### Fields
- displayableProperty: [`DisplayableSpouseTimeRangeProperty!`](API-Object#displayablespousetimerangeproperty)
> The time range as a localised, displayable property, e.g. '12 janvier 2020 - présent'
- fromDate: [`DisplayableDate`](API-Object#displayabledate)
> The start date of this time range
- toDate: [`DisplayableDate`](API-Object#displayabledate)
> The end date of this time range

[Return to Top](#objects)


## DisplayableSpouseTimeRangeProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the displayed value.
- value: [`Markdown!`](API-Object#markdown)
> A complete, formatted time range that can be displayed.

[Return to Top](#objects)


## DisplayableTechnicalSpecificationLocalizedProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableTechnicalSpecificationProperty
### Fields
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableTitleAkaProperty
### Fields
- key: [`Markdown!`](API-Object#markdown)
> The country of the alternative title text
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of this title text
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> The alternative title text qualifiers such as 'Alternative Title' and 'Working Title'
- value: [`Markdown!`](API-Object#markdown)
> The alternative title text

[Return to Top](#objects)


## DisplayableTitleCompanyCreditProperty
> Company credit displayable property
### Fields
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> The company credit qualifiers, e.g. \['2009', 'Netherlands', 'Blu-ray'\]
- value: [`Markdown!`](API-Object#markdown)
> The company credit value as link in Markdown

[Return to Top](#objects)


## DisplayableTitleCountryOfOriginProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- value: [`Markdown!`](API-Object#markdown)
> The country of origin (e.g. 'United States')

[Return to Top](#objects)


## DisplayableTitleFilmingLocationProperty
> Filming location displayable property
### Fields
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of the localized text
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> The filming location qualifiers such as 'Butch in his car encounters Marsellus Wallace' and 'Exterior'
- value: [`Markdown!`](API-Object#markdown)
> The filming location localized text

[Return to Top](#objects)


## DisplayableTitleGenreProperty
> Genre displayable property
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- value: [`Markdown!`](API-Object#markdown)
> The genre Markdown

[Return to Top](#objects)


## DisplayableTitleReleaseDateProperty
### Fields
- key: [`Markdown!`](API-Object#markdown)
> The country in Markdown
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
> The release date qualifiers in Markdown such as internet, re-release, and Digital Film Festival
- value: [`Markdown!`](API-Object#markdown)
> The formatted release date in Markdown

[Return to Top](#objects)


## DisplayableTitleRuntimeProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- qualifiersInMarkdownList: [`[Markdown]`](API-Object#markdown)
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## DisplayableTitleSpokenLanguageProperty
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text.
- value: [`Markdown!`](API-Object#markdown)
> Display text for the language (e.g. 'English').

[Return to Top](#objects)


## DisplayableTitleTaglineProperty
> Tagline displayable property
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The tagline Markdown

[Return to Top](#objects)


## DisplayableTitleTypeProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)
> The title type Markdown

[Return to Top](#objects)


## DistanceToCinema
> The distance from a requested location to a cinema.
### Fields
- distanceInMeters: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Integer representing the distance from the requested location to the cinema in meters.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this distance.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the distance display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Localized text indicating the distance from the requested location to the cinema.
> e.g. `3 miles` or `4.8 km`.

[Return to Top](#objects)


## DistributionFormat
> The distribution format of a title
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The id of the distribution format.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the distribution format
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the distribution format (e.g. 'Blu-ray').

[Return to Top](#objects)


## EmailPreference
> Represents a user's preference for a specific type of email notification.
> Contains both the notification details (title, description) and the user's subscription status.
> Each preference represents a specific email topic that a user can subscribe to or opt out from.
### Fields
- description: [`LocalizedString!`](API-Object#localizedstring)
> Detailed explanation of what this email notification contains.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this email preference.
- subscribed: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates whether the user is currently subscribed to this email notification.
> true means the user will receive emails, false means the user has opted out.
- title: [`LocalizedString!`](API-Object#localizedstring)
> Display name of the email notification.

[Return to Top](#objects)


## EmailPreferences
> Represents all email notification preferences for a user.
> Contains a master marketing preference toggle and categorized lists of specific email preferences.
### Fields
- allMarketingPreference: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> User's overall marketing email preference.
> When false, the user is opted out of ALL marketing emails regardless of individual preferences.
> When true, individual marketing preferences determine which specific marketing emails the user receives.
- marketingPreferences: [`[EmailPreference!]!`](API-Object#emailpreference)
> List of marketing email preferences available to the user.
> These are promotional emails that are subject to the allMarketingPreference.
> Results are ordered alphabetically by email preference id.
- subscriptionPreferences: [`[EmailPreference!]!`](API-Object#emailpreference)
> List of subscription email preferences available to the user.
> These are subscription emails that are not affected by the allMarketingPreference toggle.
> Results are ordered alphabetically by email preference id.

[Return to Top](#objects)


## EmployeeBranchName
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique identifier for the branch name
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language that the text is in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the branch

[Return to Top](#objects)


## EngagementStatistics
### Fields
- followerStatistics: [`FollowerStatistics`](API-Object#followerstatistics)
> The follower statistics for a followable entity. Follower stats will not be vended if the count is below 1000.
- watchlistStatistics: [`WatchlistStatistics`](API-Object#watchliststatistics)
> The watchlist statistics for a title. Watchlist stats will not be vended if the count is below 1000.

[Return to Top](#objects)


## EpisodeNumberDisplayableProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


[Return to Top](#objects)


## Episodes
### Fields
- displayableSeasons: [`DisplayableSeasonConnection`](API-Object-Connection#displayableseasonconnection)
> Displayable season as a standardized localizedDisplayableConcept
> ​
>   Sorting is ascending by default.
- displayableYears: [`DisplayableYearConnection`](API-Object-Connection#displayableyearconnection)
> Displayable year as a standardized localizedDisplayableConcept
> 
> Sorting in ascending by default.
- episodes: [`EpisodeConnection`](API-Object-Connection#episodeconnection)
- isOngoing: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> A boolean flag that indicates if the series is ongoing (i.e. it has an unknown number of future episodes).

[Return to Top](#objects)


## EventEdition
> The instance of an event that took place in a specific year
### Fields
- awards: [`AwardDetailsConnection`](API-Object-Connection#awarddetailsconnection)
> A list of awards announced in an event edition e.g. 'Oscar'
- event: [`AwardsEvent!`](API-Object#awardsevent)
> The event where the event edition is happening e.g Academy Awards, USA
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A unique id prefixed with 'ee'
- instanceWithinYear: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> A number that defines the sequence of editions within a year, starting with 1
- trivia: [`[Markdown]`](API-Object#markdown)
> List of trivia items related to the event edition with potential markdown links for movies/people
- year: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The year this edition of the event took place

[Return to Top](#objects)


## EventEditionAward
> Data for a combination of Event Edition and Award.
### Fields
- awardName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Award Name. eg: 'Oscar'
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The compound ID key for an event edition and award combination
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- winners: [`[AwardNomination!]!`](API-Object#awardnomination)
> Award Nominations List. Sorted by win time order, most recent first.
> An empty array indicates no winners have been announced (yet).
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## EventLiveResults
### Fields
- displayDescription: [`LocalizedString`](API-Object#localizedstring)
> The optional localized string to display as subtext for the widget.
- displayTitle: [`LocalizedString!`](API-Object#localizedstring)
> The localized string to display as the title of the widget.
- eventEditionAward: [`EventEditionAward!`](API-Object#eventeditionaward)
> The event edition and award currently live on the site.
- eventId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The event id, e.g, ev0000003 for Oscars
- eventPageUrl: [`URL`](API-Scalar#url)
> URL for the event page on the consumer website, if there is one.
- noWinnersBlurb: [`LocalizedString!`](API-Object#localizedstring)
> The localized blurb to act as a placeholder if there are no winners yet.

[Return to Top](#objects)


[Return to Top](#objects)


## EventMetadata
### Fields
- event: [`AwardsEvent`](API-Object#awardsevent)
> Single event by evconst
- events: [`EventConnection`](API-Object-Connection#eventconnection)
> All the event Ids

[Return to Top](#objects)


## EventUrl
### Fields
- category: [`EventUrlCategory!`](API-Object#eventurlcategory)
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## EventUrlCategory
### Fields
- categoryId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The Url category Id, e.g. official
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Opaque URL category ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text for Url category, e.g. Official

[Return to Top](#objects)


## ExportDetail
### Fields
- expiresOn: [`DateTime`](API-Scalar#datetime)
> The date when the export becomes unavailable.
> After this date, the export will no longer be returned by the backend.
- exportType: [`ExportType!`](API-ENUM#exporttype)
- resultUrl: [`URL`](API-Scalar#url)
- startedOn: [`DateTime!`](API-Scalar#datetime)
- status: [`ExportStatus!`](API-Object#exportstatus)
- totalExportedObjects: [`Int`](API-SCALAR#builtin-graphql-scalars)
> number of objects in the export
### Possible Types
- [`ListExportDetail`](API-Object#listexportdetail)
- [`RatingsExportDetail`](API-Object#ratingsexportdetail)

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## ExportStatus
### Fields
- id: [`ExportStatusId`](API-ENUM#exportstatusid)
- name: [`ExportStatusName`](API-Object#exportstatusname)

[Return to Top](#objects)


## ExportStatusName
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ExternalLink
> External link details
### Fields
- displayableProperty: [`DisplayableExternalLinkProperty!`](API-Object#displayableexternallinkproperty)
> The external link as a displayable property
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- externalLinkCategory: [`ExternalLinkCategory!`](API-Object#externallinkcategory)
> The type of link
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- externalLinkLanguages: [`[DisplayableLanguage]`](API-Object#displayablelanguage)
> The languages supported by the site
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- externalLinkRegion: [`DisplayableCountry`](API-Object#displayablecountry)
> The user-supplied region of the site.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- label: [`String`](API-SCALAR#builtin-graphql-scalars)
> The link's label
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- labelLanguage: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of the link's label
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The URL of the site
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## ExternalLinkCategory
> External link type
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A token representing the link type.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the link type (e.g. 'Official Sites').

[Return to Top](#objects)


## ExternalLinkCategoryWithExternalLinks
### Fields
- category: [`ExternalLinkCategory`](API-Object#externallinkcategory)
- externalLinks: [`ExternalLinkConnection`](API-Object-Connection#externallinkconnection)
- restriction: [`ExternalLinkRestriction`](API-Object#externallinkrestriction)

[Return to Top](#objects)


## ExternalLinkCategoryWithFeaturedExternalLinks
> Group of external links from a single featured category
### Fields
- externalLinks: [`[ExternalLink!]!`](API-Object#externallink)
> Links in the featured category
- featuredCategory: [`ExternalLinkCategory!`](API-Object#externallinkcategory)
> Featured category of external link

[Return to Top](#objects)


## ExternalLinkRestriction
> Information about restrictions applied to external links
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## Faq
> Faq details
### Fields
- answer: [`Markdown`](API-Object#markdown)
> The answer text. Note that \[not all questions have answers\](https://www.imdb.com/title/tt10547784/quotes/qt4903101).
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> FAQ ID
- isSpoiler: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Is this faq item a spoiler
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language in which the FAQ was written. Note that each question-answer pair has the same language.
- question: [`Markdown!`](API-Object#markdown)
> The question text

[Return to Top](#objects)


## FeatureAccess
### Fields
- proAppFunctionality: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Signal that a customer can use the IMDb Pro App.
> Pro app access does not correspond 1-1 to any specific entitled API, which is why this field is needed.
> 
> Returns true if the customer can access the app, false if not.
> Returns false if customer is logged out.
> 
> Zuko does not support cache TTLs on customer-specific requests.
> When true, it is acceptable to cache this field during a user's session.
> When false, it is not acceptable to cache this field, so we do not withhold app access immediately after signup.
> 
> \@entitlement(PRO_PREMIUM)
- proBasicFunctionality: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Signal that a customer can use the IMDb Pro Basic functionality.
> Pro basic functionality does not correspond 1-1 to any specific entitled API, which is why this field is needed.
> 
> Returns true if the customer can access basic Pro features, false if not.
> Returns false if customer is logged out.
> 
> Zuko does not support cache TTLs on customer-specific requests.
> When true, it is acceptable to cache this field during a user's session.
> When false, it is not acceptable to cache this field, so we do not withhold access immediately after signup.
> 
> \@entitlement(PRO_BASIC)
- proPremiumFunctionality: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Signal that a customer can use the IMDb Pro Premium functionality.
> Pro premium functionality does not correspond 1-1 to any specific entitled API, which is why this field is needed.
> 
> Returns true if the customer can access premium Pro features, false if not.
> Returns false if customer is logged out.
> 
> Zuko does not support cache TTLs on customer-specific requests.
> When true, it is acceptable to cache this field during a user's session.
> When false, it is not acceptable to cache this field, so we do not withhold access immediately after signup.
> 
> \@entitlement(PRO_PREMIUM)
- showProPremiumUpsells: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Signal that a customer should see Pro Premium upsells.
> Returns true for users who should see premium upsells (those without PRO_PREMIUM entitlement).
> Returns false for PRO_PREMIUM users who should not see upsells.
> Returns true if customer is logged out.
> 
> Zuko does not support cache TTLs on customer-specific requests.
> When true, it is not acceptable to cache this field, so we do want to keep showing upsells immediately after signup.
> When false, it is acceptable to cache this field during a user's session.
> 
> \@entitlement(PRO_PREMIUM)

[Return to Top](#objects)


## FeedbackGiven
### Fields
- hasGivenFeedback: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether or not the user has given feedback for that feature

[Return to Top](#objects)


[Return to Top](#objects)


## FileMetadata
### Fields
- accountDataURL: [`URL!`](API-Scalar#url)
> Presigned URL containing file for account data
- creationDate: [`DateTime!`](API-Scalar#datetime)
> Date and time file was created
- expirationDate: [`DateTime!`](API-Scalar#datetime)
> Date and time file will expire
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Name of file returned from data access process
- sizeLabel: [`LocalizedString!`](API-Object#localizedstring)
> Formatted size of file

[Return to Top](#objects)


## FilmLength
> A film length or number of reels, or both, along with some flags and any attributes. For example, we could have a film
> that used 3447 meters of film using 8.5 reels in the US and Canada.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- countries: [`[DisplayableCountry]`](API-Object#displayablecountry)
> The countries where this film length applies
- displayableProperty: [`DisplayableTechnicalSpecificationLocalizedProperty!`](API-Object#displayabletechnicalspecificationlocalizedproperty)
> Film length as displayable property
- filmLength: [`Float`](API-SCALAR#builtin-graphql-scalars)
> The film length in meters
- isSplitReel: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates if a split reel is used
- numReels: [`Float`](API-SCALAR#builtin-graphql-scalars)
> The number of reels

[Return to Top](#objects)


## FilmLengths
> Film lengths for this title.
### Fields
- items: [`[FilmLength!]!`](API-Object#filmlength)
> The list of film length items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of film length items

[Return to Top](#objects)


## FilmingDates
### Fields
- dateRange: [`DisplayableDateRange`](API-Object#displayabledaterange)
> Displayable filming dates range from start to end date

[Return to Top](#objects)


## FilmingLocation
> Filming location details
### Fields
- attributes: [`[DisplayableAttribute]`](API-Object#displayableattribute)
> Optional. A list of filming location attributes, can contain:
> - Free text attributes e.g. { text: 'Butch in his car encounters Marsellus Wallace' }
> - Location properties e.g. { id: 'exterior', text: 'Exterior' }
- displayableProperty: [`DisplayableTitleFilmingLocationProperty!`](API-Object#displayabletitlefilminglocationproperty)
> Filming location as displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Filming location ID
- interestScore: [`InterestScore!`](API-Object#interestscore)
> Votes from users about whether this filming location is interesting.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- location: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The non-localized location, e.g. 'Los Alamos, New Mexico, USA'
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The filming location localized text

[Return to Top](#objects)


## FilmingLocationRestriction
> Information about restrictions applied to filming locations
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## FollowedEntity
> Follow entity type union.
### Possible Types
- [`Interest`](API-Object#interest)

[Return to Top](#objects)


## FollowerStatistics
### Fields
- displayableCount: [`LocalizedDisplayableCount!`](API-Object#localizeddisplayablecount)
> Displayable Count of total number of users who have followed a followable entity
- totalCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of users who have followed a followable entity

[Return to Top](#objects)


[Return to Top](#objects)


## ForgotPasswordRedirectURLOutput
### Fields
- redirectURL: [`URL!`](API-Scalar#url)
> Redirect URL for user forgot password flow

[Return to Top](#objects)


## GenderIdentity
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## GenreItem
### Fields
- displayableProperty: [`DisplayableTitleGenreProperty!`](API-Object#displayabletitlegenreproperty)
> Genre as displayable property
- genreId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A non-localized token representing the genre (e.g. 'Action').
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for the genre.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the genre (e.g. 'Action').

[Return to Top](#objects)


## GenreSummary
### Fields
- genre: [`GenreItem!`](API-Object#genreitem)
> The genre
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of credits for the genre

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## GetLatestUIWorkflowOutput
> Defines the output response type for the getLatestUIWorkflow query.
### Fields
- workflow: [`UIWorkflow`](API-Object#uiworkflow)
> The latest server-driven UI workflow model stored by the service for the requested input.
> In the future there may be other types of workflow such as a full-page workflow so for extensibility it is
> optional.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## Goof
> Details of a single goof
### Fields
- category: [`GoofCategory!`](API-Object#goofcategory)
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> Goof as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Goof ID
- interestScore: [`InterestScore!`](API-Object#interestscore)
> Votes from users about whether this goof item is interesting.
- isSpoiler: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Is this goof a spoiler
- text: [`Markdown!`](API-Object#markdown)
> The goof text

[Return to Top](#objects)


## GoofCategory
> A category of goofs describing the nature of a subset of goofs, e.g. 'Continuity'
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## GoofCategoryWithGoofs
### Fields
- category: [`GoofCategory!`](API-Object#goofcategory)
- goofs: [`GoofConnection`](API-Object-Connection#goofconnection)

[Return to Top](#objects)


## GranularConsentRecord
### Fields
- consentOperation: [`ConsentOperation!`](API-ENUM#consentoperation)
> User consent decision for this entity
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Identifier for the entity (currently purpose or vendor)

[Return to Top](#objects)


## GranularDirective
### Fields
- allow: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether or not to allow a given action for this entity
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Identifier for the entity (currently purpose or vendor)

[Return to Top](#objects)


[Return to Top](#objects)


## GuildAffiliationVerificationStatus
> The guild affiliation that includes the Company and verification status
### Fields
- company: [`Company!`](API-Object#company)
> The company that represents the guild
- isVerifiedByGuild: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether this affiliation has been verified by the guild

[Return to Top](#objects)


## GuildAffiliationVisibilityStatus
> The visibility configured for a specific guild affiliation company for a name
### Fields
- company: [`Company!`](API-Object#company)
> The company that represents the guild
- visibility: [`GuildAffiliationVisibilityLevel!`](API-ENUM#guildaffiliationvisibilitylevel)
> The visibility level configured for the guild

[Return to Top](#objects)


## GuildMembershipDetail
### Fields
- company: [`Company!`](API-Object#company)
> The company that represents the guild
- membershipId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The membershipId of the customer associated with the guild

[Return to Top](#objects)


## GuildStatus
> Additional metadata describing guild status
### Fields
- isActraApprentice: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Whether or not the name is Actra Apprentice
- isNonUnion: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Whether or not the name is non-union
- isSagEligible: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Whether or not the name is SAG eligible

[Return to Top](#objects)


## HelpLink
> Defines a link to a help article.
> Clients can show a relevant help icon such as a question mark, based on its type.
### Fields
- label: [`LocalizedString!`](API-Object#localizedstring)
> The localized label for the link, for example 'See help guide'
- url: [`URL!`](API-Scalar#url)
> The URL target for the link.
> E.g. https://help.imdb.com/article/contribution/contribution-information/user-review-guidelines/GABTWSNLDNFLPRRH

[Return to Top](#objects)


## Histogram
### Fields
- demographic: [`Demographic!`](API-Object#demographic)
- histogramValues: [`[HistogramValues!]!`](API-Object#histogramvalues)

[Return to Top](#objects)


## HistogramValues
### Fields
- rating: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- voteCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Image
> Image type
> Extends external type.
### Fields
- caption: [`Markdown`](API-Object#markdown)
> Image caption text
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- copyright: [`String`](API-SCALAR#builtin-graphql-scalars)
> Image copyright text
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- correctionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the 'correct this image' Link.
> Will be null if there is no correction Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- countries: [`[DisplayableCountry]`](API-Object#displayablecountry)
> Countries associated with the image
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- createdBy: [`String`](API-SCALAR#builtin-graphql-scalars)
> The creator of the image
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- createdOn: [`DisplayableDate`](API-Object#displayabledate)
> Date the photo was created
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- height: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Original height of the image resource, in pixels
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
- languages: [`[DisplayableLanguage]`](API-Object#displayablelanguage)
> Languages of text in the image
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- names: [`[Name]`](API-Object#name)
> Name IDs for people in the image
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- reportingLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the 'report this image' Link.
> Will be null if there is no report Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- source: [`Source`](API-Object#source)
> Image source and attribution data
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- titles: [`[Title]`](API-Object#title)
> Title IDs for titles related to the image
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- type: [`String`](API-SCALAR#builtin-graphql-scalars)
> Image type token
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- url: [`String`](API-SCALAR#builtin-graphql-scalars)
> URL for the image resource
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- width: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Original width of the image resource, in pixels
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## ImageAndLinkCallToAction
### Fields
- action: [`ActionLink!`](API-Object#actionlink)
> Contains the action link data
- backgroundImage: [`CallToActionImage`](API-Object#calltoactionimage)
> Provides data for background image resource.
- resultId: [`ResultID!`](API-Scalar#resultid)
> An identifier for the returned result of a CTA.
> A CTA will have multiple potential results, with each result having its own identifier.
> This value is only unique within the CTA. It is not globally unique.
> The resultId can be used as resultOverride input argument to specify a specific result
> should be returned for the requested CTA.

[Return to Top](#objects)


## ImageEditParameters
### Fields
- cropBox: [`CroppingParameters`](API-Object#croppingparameters)
> The cropping parameters to be applied to this name page's primary image
- rotation: [`Float`](API-SCALAR#builtin-graphql-scalars)
> The degree (0-360) by which the image should be rotated for display

[Return to Top](#objects)


## ImageFacets
### Fields
- galleries: [`ImageGalleryFacetConnection`](API-Object-Connection#imagegalleryfacetconnection)
> Paginatable list of galleries related to this const's images, with associated count of how many images match
- names: [`NameFacetConnection`](API-Object-Connection#namefacetconnection)
> Paginatable list of names related to this const's images, with associated count of how many images match
- titles: [`TitleFacetConnection`](API-Object-Connection#titlefacetconnection)
> Paginatable list of titles related to this const's images, with associated count of how many images match
- types: [`[ImageTypeFacet]`](API-Object#imagetypefacet)
> Image types with counts of how many images are of that type, sorted by their counts in descending order

[Return to Top](#objects)


## ImageGallery
### Fields
- galleryText: [`String`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- images: [`ImageConnection`](API-Object-Connection#imageconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## ImageRestriction
> Information about restrictions applied to images
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


[Return to Top](#objects)


## ImageType
> An ImageType provides meta information describing the type of a given image,
> such as whether it is a Poster or a photo from an Event.
> It includes a localized display label as well as a canonical non-localized imageTypeID,
> that can be used as input to image filter APIs.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID for this localized concept
- imageTypeId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The canonical ID for this image type, for use as inputs to other fields, e.g. still_frame
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display label returned in the text field
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display label for the image type, such as Still Frame

[Return to Top](#objects)


## ImageTypeFacet
> Provides information on how many images in a gallery match the specified image type
### Fields
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number of images of this type
- type: [`ImageType!`](API-Object#imagetype)
> Image Type information including display label

[Return to Top](#objects)


## ImageTypeWithImages
### Fields
- imageType: [`ImageType!`](API-Object#imagetype)
> The image type common for all of the associated images
- images: [`ImageTypesConnection`](API-Object-Connection#imagetypesconnection)
> The first page of images in each category

[Return to Top](#objects)


[Return to Top](#objects)


## Interest
> Interest type
> Extends external type.
### Fields
- category: [`InterestCategory`](API-Object#interestcategory)
> The Category for this specific interest.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- description: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> The displayable description of this interest, e.g. 'Psycological horror is a subgenre of horror and psychological
> fiction...'.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- engagementStatistics: [`EngagementStatistics`](API-Object#engagementstatistics)
> Return Engagement Statistics for an interest
> 
> ---------------------
> Graphlet Details:
> - Name: engagementData
> - CTI: IMDb/GraphQL/Engagement Data
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-core-tech
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: engagementData
> - CTI: IMDb/GraphQL/Engagement Data
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-core-tech
- primaryImage: [`Image`](API-Object#image)
> The primary image for this interest.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- primaryText: [`InterestText`](API-Object#interesttext)
> The displayable primary descriptor of this interest, e.g. 'Psychological Horror'.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- score: [`InterestImportanceScore`](API-Object#interestimportancescore)
> The current score for this interest. A higher value is better.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- secondaryText: [`InterestText`](API-Object#interesttext)
> The displayable secondary descriptor of this interest, e.g. 'subgenre'.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- similarInterests: [`InterestConnection`](API-Object-Connection#interestconnection)
> Paginated list of similar interests. Sorted by the number of users following
> the interest (most to least). Supports page size of at most 250.
> Requesting a page size larger than the maximum supported will result in the maximum size being returned.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- visibilityLevel: [`InterestVisibilityLevel`](API-ENUM#interestvisibilitylevel)
> Visibility status of the interest
> 
> Only when the below header values are satisfied
>   x-imdb-internal-client == true and
>   x-imdb-non-1p-client == false and
>   x-imdb-client-name == 'imdb-search-indexer'
> will we return both PUBLIC and HIDDEN interests
> Otherwise, we will only return PUBLIC interests
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public

[Return to Top](#objects)


## InterestCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for this InterestCategory.
> This can be used in InterestCategoriesFilter.categories to refine an interestCategories query, but should be assumed
> to be ephemeral like a pagination cursor.
- interests: [`InterestConnection`](API-Object-Connection#interestconnection)
> A paginated list of all interests in this category, sorted alphabetically. Supports page size of at most 250.
> Requesting a page size larger than the maximum supported will result in the maximum size being returned.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable description of this category, e.g. 'Horror'.

[Return to Top](#objects)


## InterestImportanceScore
### Fields
- currentScore: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## InterestScore
> Votes from users about whether an item is interesting.
### Fields
- usersInterested: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The number of users who found this interesting.
- usersVoted: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of users who have voted on this item being interesting or not.

[Return to Top](#objects)


## InterestText
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Interstitial
### Fields
- buttons: [`[InterstitialButtonComponent!]!`](API-Object#interstitialbuttoncomponent)
> Buttons to be rendered in the list order
> Client should always render them at the bottom of the page/view
- components: [`[InterstitialComponent!]!`](API-Object#interstitialcomponent)
> UI components to be rendered in the list order
> Currently, InterstitialButtonComponent are only returned in buttons field

[Return to Top](#objects)


## InterstitialButtonComponent
> Component representing an interactive button
### Fields
- action: [`InterstitialButtonAction!`](API-ENUM#interstitialbuttonaction)
> Action identifier for client handling when URL is not provided
- label: [`LocalizedString!`](API-Object#localizedstring)
> Button text
- style: [`InterstitialButtonStyle!`](API-ENUM#interstitialbuttonstyle)
> Visual style of the button

[Return to Top](#objects)


## InterstitialComponent
> Union of possible interstitial components
### Possible Types
- [`InterstitialButtonComponent`](API-Object#interstitialbuttoncomponent)
- [`InterstitialConsumerAccountInfoComponent`](API-Object#interstitialconsumeraccountinfocomponent)
- [`InterstitialDialogComponent`](API-Object#interstitialdialogcomponent)
- [`InterstitialProAccountInfoComponent`](API-Object#interstitialproaccountinfocomponent)

[Return to Top](#objects)


## InterstitialConsumerAccountInfoComponent
> Component displaying account information being converted in Consumer flow
### Fields
- displayName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> User's first name, or nickname if no first name was provided
- email: [`String`](API-SCALAR#builtin-graphql-scalars)
> Email address associated with the IMDb account
> Null if account conversion has partial failure (email was removed but conversion is not finished)
> Client should render view without email when null
- profile: [`UserProfile!`](API-Object#userprofile)
> Public profile information
> Client should render user's profile image if available

[Return to Top](#objects)


## InterstitialDialogComponent
> Component displaying dialog content
### Fields
- style: [`InterstitialDialogStyle`](API-ENUM#interstitialdialogstyle)
> Visual style of the dialog
- text: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Text content

[Return to Top](#objects)


## InterstitialProAccountInfoComponent
> Component displaying account information being converted in Pro flow
### Fields
- displayName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> User's full name, or nickname if no full name was provided
- imdbProMembershipTier: [`LocalizedString`](API-Object#localizedstring)
> IMDbPro membership tier
> Null if user does not have active IMDbPro subscription
> Client should render view without membership tier when null

[Return to Top](#objects)


[Return to Top](#objects)


## InvalidAuthProviderInterstitialOutput
### Fields
- interstitial: [`Interstitial!`](API-Object#interstitial)

[Return to Top](#objects)


## IsElementInList
### Fields
- isElementInList: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Returns true or false with respect to the presence of const in the list
- itemElementId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Returns const id
- itemIds: [`[ID!]!`](API-SCALAR#builtin-graphql-scalars)
> The list items that contain the const id

[Return to Top](#objects)


## JobCreditAttribute
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- job: [`String!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Keyword
### Fields
- category: [`KeywordCategory`](API-Object#keywordcategory)
> A category describing the nature of the keyword, e.g. 'plot related' or 'potentially offensive'
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- text: [`KeywordText`](API-Object#keywordtext)
> The display data for a keyword
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- titles: [`KeywordTitleConnection`](API-Object-Connection#keywordtitleconnection)
> The associated titles for a keyword
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## KeywordCategory
> Keyword Category details
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Category ID

[Return to Top](#objects)


## KeywordMetadata
### Fields
- keywordCategories: [`[KeywordCategory!]!`](API-Object#keywordcategory)
> All the valid keyword categories

[Return to Top](#objects)


## KeywordText
> The keyword itself. Can contain lower case characters and punctuation, but no uppercase characters or spaces.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Keyword ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Displayed keyword text

[Return to Top](#objects)


## KnownForV2
### Fields
- credits: [`[CreditV2!]!`](API-Object#creditv2)
- restriction: [`NameKnownForRestriction`](API-Object#nameknownforrestriction)
> Restriction related information if exists for the connection

[Return to Top](#objects)


## Laboratories
> Laboratories for this title.
### Fields
- items: [`[Laboratory!]!`](API-Object#laboratory)
> The list of laboratory items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of laboratory items

[Return to Top](#objects)


## Laboratory
> A lab used for a film, along with some flags and any attributes. For example, we could have a lab named ILM, which was
> credited as Industrial Light & Magic, and used for developing specific sequences.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- creditedAs: [`String`](API-SCALAR#builtin-graphql-scalars)
> The name of the laboratory as credited
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Laboratory as displayable property
- isUncredited: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates if the laboratory is uncredited
- laboratory: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The laboratory

[Return to Top](#objects)


[Return to Top](#objects)


## LengthMeasurement
### Fields
- unit: [`LengthUnit`](API-ENUM#lengthunit)
> Unit this measurement value is recorded in
- value: [`Float`](API-SCALAR#builtin-graphql-scalars)
> Numeric value for this measurement

[Return to Top](#objects)


## LinkCallToAction
### Fields
- action: [`ActionLink!`](API-Object#actionlink)
> Contains the action link data
- resultId: [`ResultID!`](API-Scalar#resultid)
> An identifier for the returned result of a CTA.
> A CTA will have multiple potential results, with each result having its own identifier.
> This value is only unique within the CTA. It is not globally unique.
> The resultId can be used as resultOverride input argument to specify a specific result
> should be returned for the requested CTA.

[Return to Top](#objects)


## LinkedAuthProvider
### Fields
- deprecationMessage: [`AuthProviderDeprecationMessage`](API-Object#authproviderdeprecationmessage)
> Returns a help message with an obfuscated email in regards to resetting a user's password for a certain deprecated linked auth provider.
> A message is only returned if the auth provider link exists and the user has last logged in with that auth provider.
> An empty response means no message needs to be shown.
- type: [`AuthProviderType!`](API-ENUM#authprovidertype)
> Returns the type of 3rd party linked auth provider.

[Return to Top](#objects)


## List
> List Type
> Entity for federation. Other implementing services can extend using field 'id'.
> Non key fields are all marked as optional since this is a federation entity.
### Fields
- areElementsInList: [`[IsElementInList]`](API-Object#iselementinlist)
> Are elements with id (e.g. tt1000, tt2000,  etc.,) present in this list
> Multiple ids can be passed at a time. There's a limit of 10000 ids
> If one of the id can’t be checked then it throws an exception
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- author: [`UserProfile`](API-Object#userprofile)
> Author of list.
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- createdDate: [`DateTime`](API-Scalar#datetime)
> Created time
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- description: [`ListDescription`](API-Object#listdescription)
> List description
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique id of list.
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
- isElementInList: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Is element with id (e.g. tt00000001, nm00000002) part of the list
> Only supported for authenticated users at this time.
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- isPredefined: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Gets whether the list is a predefined list.
> Predefined User Lists have a ListClass of CHECK_INS, FAVORITE_ACTORS,
> FAVORITE_THEATRES, NOT_INTERESTED, RESEARCH_NOTES, SEEN, or WATCH_LIST.
> They are automatically created for a user, and cannot be deleted or renamed.
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- items: [`ListConnection`](API-Object-Connection#listconnection)
> Returns list items by increasing position order.
>   
> jumpTo: option for token-based pagination following IMDbCommonGraphletSchema standards. Jumps to a specific list item
> ID and will return the "first" items starting with the provided item ID. If the provided item ID is not found, this
> option will be ignored and will have the returned ListConnection's jumpToFound be false.
> Will throw a BAD_USER_INPUT if used with after, last, before, or jumpToPosition.
>   
> jumpToPosition: option for index-based pagination. Jumps to a particular numerical, positive contextual position in
> the list (the position after taking ListItemFilter and ListItemSort into account), and will return the "first" items
> starting at the provided position value. Item positions are one-based.
> If the provided jumpToPosition is 1 and the list is empty, this option will be ignored and will have the returned
> ListConnection's jumpToFound be false while returning the empty list of items.
> Will throw a BAD_USER_INPUT if used with after, last, before, or jumpTo, or if there are no items at the provided
> position.
>   
> jumpToPosition should only be used when displaying only a single page at a time, and the entire list is not being
> loaded into memory. We recommend clients to use the standard token-based pagination mechanism whenever possible.
> This option is available to enable the following list features -
> 1. The ability to have bookmarks / links to specific points in a list for editing
> 2. The ability to grab list chunks in parallel
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- lastModifiedDate: [`DateTime`](API-Scalar#datetime)
> Last modified time
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- listClass: [`ListClass`](API-Object#listclass)
> List Class
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- listInteractionCounts: [`[ListInteractionCounts]`](API-Object#listinteractioncounts)
> Get list interaction counts (views, shares) for a list, for each time range (ex: one week ago, all time).
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- listType: [`ListType`](API-Object#listtype)
> List Type
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- name: [`ListName`](API-Object#listname)
> List Name
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- nameListItemSearch: [`NameListItemSearchConnection`](API-Object-Connection#namelistitemsearchconnection)
> InvalidParameterErrors would be thrown for non-name lists.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
- primaryImage: [`ListPrimaryImage`](API-Object#listprimaryimage)
> Primary Image image for List
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- titleListItemSearch: [`TitleListItemSearchConnection`](API-Object-Connection#titlelistitemsearchconnection)
> InvalidParameterErrors would be thrown for non-title lists.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
- visibility: [`ListVisibility`](API-Object#listvisibility)
> List Visibility
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech

[Return to Top](#objects)


## ListClass
### Fields
- id: [`ListClassId!`](API-ENUM#listclassid)
- name: [`ListClassName`](API-Object#listclassname)

[Return to Top](#objects)


## ListClassName
> The type of list
> Ex: Watchlist, check ins list
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the predefined list class name
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayed predefined list class name

[Return to Top](#objects)


## ListDescription
### Fields
- originalText: [`Markdown!`](API-Object#markdown)
> Markdown text for list item description.
> This field is editable by the list owner and is displayed under the item's image for each item on the list page.

[Return to Top](#objects)


## ListExportDetail
### Fields
- expiresOn: [`DateTime`](API-Scalar#datetime)
> The date when the export becomes unavailable.
> After this date, the export will no longer be returned by the backend.
- exportType: [`ExportType!`](API-ENUM#exporttype)
- listExportMetadata: [`ListExportMetadata`](API-Object#listexportmetadata)
> The metadata of the list being exported at the time of export request
- resultUrl: [`URL`](API-Scalar#url)
- startedOn: [`DateTime!`](API-Scalar#datetime)
- status: [`ExportStatus!`](API-Object#exportstatus)
- totalExportedObjects: [`Int`](API-SCALAR#builtin-graphql-scalars)
> number of objects in the export

[Return to Top](#objects)


## ListExportMetadata
### Fields
- authorNickname: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Nickname of the user who created the list being exported
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The list ID
- listClassId: [`ListClassId!`](API-ENUM#listclassid)
> Class of the list
- listType: [`ListTypeId!`](API-ENUM#listtypeid)
> Type of the list
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Name of the list at the time of export request
- primaryImage: [`Image`](API-Object#image)
> Primary image of the list at the time of export request

[Return to Top](#objects)


## ListFieldAttributeMetadata
> Attribute Metadata for List Fields
### Fields
- listDescription: [`ListTextFieldMetadata!`](API-Object#listtextfieldmetadata)
- listItemDescription: [`ListTextFieldMetadata!`](API-Object#listtextfieldmetadata)
- listName: [`ListTextFieldMetadata!`](API-Object#listtextfieldmetadata)

[Return to Top](#objects)


## ListInteractionCounts
### Fields
- clicks: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number of clicks this list has, or 0 if none.
- listId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- timeRange: [`ListInteractionCountTimeRange!`](API-ENUM#listinteractioncounttimerange)
> List interactions for the specified time range.
- views: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number of views this list has, or 0 if none.

[Return to Top](#objects)


## ListItem
> List Item Union type
### Possible Types
- [`Cinema`](API-Object#cinema)
- [`Image`](API-Object#image)
- [`Name`](API-Object#name)
- [`Title`](API-Object#title)
- [`Video`](API-Object#video)

[Return to Top](#objects)


## ListName
> String Text
### Fields
- originalText: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Original text

[Return to Top](#objects)


## ListPrimaryImage
### Fields
- image: [`Image!`](API-Object#image)

[Return to Top](#objects)


## ListTextFieldMetadata
> Attribute Metadata for a List Text Field
### Fields
- maxCharacters: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ListType
### Fields
- id: [`ListTypeId!`](API-ENUM#listtypeid)

[Return to Top](#objects)


## ListVisibility
### Fields
- id: [`ListVisibilityId`](API-ENUM#listvisibilityid)
- name: [`ListVisibilityName`](API-Object#listvisibilityname)

[Return to Top](#objects)


## ListVisibilityName
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the list visibility name
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayed list visibility name

[Return to Top](#objects)


## LocalizedDisplayableCount
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## LocalizedDisplayableCountry
> Generic type for a localized country, which has an ID or token, associated
> display text, and the language of the display text
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The country code - either an ISO 3166 code or an internally defined code if no ISO code exists for that country.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display country
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the country (e.g. 'United States').

[Return to Top](#objects)


## LocalizedDisplayableEpisodeNumber
### Fields
- displayableProperty: [`EpisodeNumberDisplayableProperty!`](API-Object#episodenumberdisplayableproperty)
> Episode number as a standardized displayableProperty
- episodeNumber: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Non localized episode number, can be used for sorting or filtering
> Returns 'unknown' if episode number is unknown
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for the displayable episode.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## LocalizedDisplayableEpisodeYear
### Fields
- displayableProperty: [`YearDisplayableProperty!`](API-Object#yeardisplayableproperty)
> Year as a standardized displayableProperty
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for the displayable year.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text
- year: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Non localized year, can be used for sorting or filtering
> Returns 'unknown' if release year is unknown

[Return to Top](#objects)


## LocalizedDisplayableSeason
### Fields
- displayableProperty: [`SeasonValueDisplayableProperty!`](API-Object#seasonvaluedisplayableproperty)
> Season number/text as a standardized displayableProperty
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for the displayable season.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- season: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Non localized Season, can be used for sorting or filtering
> Returns 'unknown' if season is unknown
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## LocalizedMarkdown
> An object composed of a displayable localized markdown along with the language it is in.
> 
> The language is determined by localization headers sent by the client, if the chosen language is available.
> Otherwise an `en-US` string will likely be returned by default.
> 
> More information on the x-imdb-user-country and x-imdb-user-language headers at
> https://w.amazon.com/bin/view/IMDb/Zuko/Headers/
### Fields
- language: [`Language!`](API-Scalar#language)
> The language of the returned markdown
- value: [`Markdown!`](API-Object#markdown)
> The displayable localized markdown

[Return to Top](#objects)


## LocalizedString
> An object composed of a displayable localized string along with the language it is in.
> 
> The language is determined by localization headers sent by the client, if the chosen language is available.
> Otherwise an `en-US` string will likely be returned by default.
> 
> More information on the x-imdb-user-country and x-imdb-user-language headers at
> https://w.amazon.com/bin/view/IMDb/Zuko/Headers/
### Fields
- language: [`Language!`](API-Scalar#language)
> The language of the returned string
- value: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable localized string

[Return to Top](#objects)


## Location
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The location/address string
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


[Return to Top](#objects)


## LogoutRedirectURLOutput
### Fields
- redirectURL: [`URL!`](API-Scalar#url)
> Redirect URL for user logout flow

[Return to Top](#objects)


## MainSearchEntity
### Possible Types
- [`Company`](API-Object#company)
- [`Interest`](API-Object#interest)
- [`Keyword`](API-Object#keyword)
- [`Name`](API-Object#name)
- [`NameProfession`](API-Object#nameprofession)
- [`ProfessionCategory`](API-Object#professioncategory)
- [`Title`](API-Object#title)

[Return to Top](#objects)


[Return to Top](#objects)


## ManagedClient
> Client managed by a customer
### Fields
- client: [`Name!`](API-Object#name)
- status: [`ManagedClientStatus!`](API-ENUM#managedclientstatus)

[Return to Top](#objects)


## ManagedCompanyData
> Data that company managers control, defined here since it is shared with multple files
### Fields
- knownFor: [`ManagedCompanyKnownForGroup`](API-Object#managedcompanyknownforgroup)
> Company known for conrolled by managers of this company

[Return to Top](#objects)


## ManagedCompanyKeyStaffCategory
> Company key staff that includes meta data needed to support managers. Intended for consumption by managers.
### Fields
- staff: [`CompanyKeyStaffConnection!`](API-Object-Connection#companykeystaffconnection)
> Key staff of this company
- status: [`CompanyKnownForStatus!`](API-ENUM#companyknownforstatus)
> The status of the key staff for this company, e.g. active vs blocked. Defaults to active.

[Return to Top](#objects)


## ManagedCompanyKeyStaffGroup
> Company key staff that company managers control
### Fields
- automatic: [`ManagedCompanyKeyStaffCategory!`](API-Object#managedcompanykeystaffcategory)
> Algorithmically calculated key staff for this company for consumption by company managers
- automaticHistory: [`ManagedCompanyKeyStaffHistory!`](API-Object#managedcompanykeystaffhistory)
> History of changes to algorithmically calculated key staff for this company for consumption by IMDb admins
- custom: [`ManagedCompanyKeyStaffCategory!`](API-Object#managedcompanykeystaffcategory)
> Custom key staff controlled by managers of this company for consumption by those managers
- customHistory: [`ManagedCompanyKeyStaffHistory!`](API-Object#managedcompanykeystaffhistory)
> History of changes to custom key staff for this company for consumption by IMDb admins
- sourcePreference: [`KnownForPreference!`](API-ENUM#knownforpreference)
> Source preference for key staf for this company, e.g. custom vs automatic. Defaults to automatic.

[Return to Top](#objects)


## ManagedCompanyKeyStaffHistory
> Company key staff history
### Fields
- keyStaffHistory: [`ManagedCompanyKeyStaffHistoryConnection!`](API-Object-Connection#managedcompanykeystaffhistoryconnection)
> History of changes to key staff for this company

[Return to Top](#objects)


## ManagedCompanyKnownForClientCategory
> Company known for client that includes meta data needed to support managers. Intended for consumption by managers.
### Fields
- clients: [`CompanyKnownForClientConnection!`](API-Object-Connection#companyknownforclientconnection)
> Clients this company is known for
- status: [`CompanyKnownForStatus!`](API-ENUM#companyknownforstatus)
> The status of the known for clients for this company, e.g. active vs blocked. Defaults to active.

[Return to Top](#objects)


## ManagedCompanyKnownForClientGroup
> Company known for client that company managers control
### Fields
- automatic: [`ManagedCompanyKnownForClientCategory!`](API-Object#managedcompanyknownforclientcategory)
> Algorithmically calculated known for client for this company for consumption by company managers
- automaticHistory: [`ManagedCompanyKnownForClientHistory!`](API-Object#managedcompanyknownforclienthistory)
> History of changes to algorithmically calculated known for client for this company for consumption by IMDb admins
- custom: [`ManagedCompanyKnownForClientCategory!`](API-Object#managedcompanyknownforclientcategory)
> Custom known for client controlled by managers of this company for consumption by those managers
- customHistory: [`ManagedCompanyKnownForClientHistory!`](API-Object#managedcompanyknownforclienthistory)
> History of changes to custom known for client for this company for consumption by IMDb admins
- sourcePreference: [`KnownForPreference!`](API-ENUM#knownforpreference)
> Source preference for known for client for this company, e.g. custom vs automatic. Defaults to automatic.

[Return to Top](#objects)


## ManagedCompanyKnownForClientHistory
> Company known for client history
### Fields
- clientHistory: [`ManagedCompanyKnownForClientHistoryConnection!`](API-Object-Connection#managedcompanyknownforclienthistoryconnection)
> History of changes to known for client for this company

[Return to Top](#objects)


## ManagedCompanyKnownForClientVersion
> A version snapshot of company known for client for consumption by IMDb admins
### Fields
- clients: [`CompanyKnownForClientConnection!`](API-Object-Connection#companyknownforclientconnection)
> The list of known for clients for this version snapshot
- createdDate: [`Date!`](API-Scalar#date)
> The time that the known for client version for this company was created
- modifiedBy: [`ModifiedBy`](API-Object#modifiedby)
> The user and role that modified the known for client version for this company if available
- status: [`CompanyKnownForStatus!`](API-ENUM#companyknownforstatus)
> The status of known for client version for this company, e.g. active vs blocked. Defaults to active.
- versionNumber: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The version number for the known for client version for this company

[Return to Top](#objects)


## ManagedCompanyKnownForGroup
> Company known for that company managers control
### Fields
- keyStaff: [`ManagedCompanyKeyStaffGroup!`](API-Object#managedcompanykeystaffgroup)
> Group of key staff for this company
- knownForClient: [`ManagedCompanyKnownForClientGroup!`](API-Object#managedcompanyknownforclientgroup)
> Group of known for client for this company
- knownForTitle: [`ManagedCompanyKnownForTitleGroup!`](API-Object#managedcompanyknownfortitlegroup)
> Group of known for title for this company

[Return to Top](#objects)


## ManagedCompanyKnownForKeyStaffVersion
> A version snapshot of company key staff for consumption by IMDb admins
### Fields
- createdDate: [`Date!`](API-Scalar#date)
> The time that the key staff version for this company was created
- modifiedBy: [`ModifiedBy`](API-Object#modifiedby)
> The user and role that modified the key staff version for this company if available
- staff: [`CompanyKeyStaffConnection!`](API-Object-Connection#companykeystaffconnection)
> The list of key staff for this version snapshot
- status: [`CompanyKnownForStatus!`](API-ENUM#companyknownforstatus)
> The status of key staff version for this company, e.g. active vs blocked. Defaults to active.
- versionNumber: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The version number for the key staff version entry for this company

[Return to Top](#objects)


## ManagedCompanyKnownForTitleCategory
> Company known for title that includes meta data needed to support managers. Intended for consumption by managers.
### Fields
- status: [`CompanyKnownForStatus!`](API-ENUM#companyknownforstatus)
> The status of the known for titles for this company, e.g. active vs blocked. Defaults to active.
- titles: [`CompanyKnownForTitleConnection!`](API-Object-Connection#companyknownfortitleconnection)
> Titles this company is known for

[Return to Top](#objects)


## ManagedCompanyKnownForTitleGroup
> Company known for title that company managers control
### Fields
- automatic: [`ManagedCompanyKnownForTitleCategory!`](API-Object#managedcompanyknownfortitlecategory)
> Algorithmically calculated known for title for this company for consumption by company managers
- automaticHistory: [`ManagedCompanyKnownForTitleHistory!`](API-Object#managedcompanyknownfortitlehistory)
> History of changes to algorithmically calculated known for title for this company for consumption by IMDb admins
- custom: [`ManagedCompanyKnownForTitleCategory!`](API-Object#managedcompanyknownfortitlecategory)
> Custom known for title controlled by managers for this company for consumption by those managers
- customHistory: [`ManagedCompanyKnownForTitleHistory!`](API-Object#managedcompanyknownfortitlehistory)
> History of changes to custom known for title for this company for consumption by IMDb admins
- sourcePreference: [`KnownForPreference!`](API-ENUM#knownforpreference)
> Source preference for known for title for this company, e.g. custom vs automatic. Defaults to automatic.

[Return to Top](#objects)


## ManagedCompanyKnownForTitleHistory
> Company known for title history
### Fields
- titleHistory: [`ManagedCompanyKnownForTitleHistoryConnection!`](API-Object-Connection#managedcompanyknownfortitlehistoryconnection)
> History of changes to known for title for this company

[Return to Top](#objects)


## ManagedCompanyKnownForTitleVersion
> A version snapshot of company known for title for consumption by IMDb admins
### Fields
- createdDate: [`Date!`](API-Scalar#date)
> The time that the known for title version for this company was created
- modifiedBy: [`ModifiedBy`](API-Object#modifiedby)
> The user and role that modified the known title for version for this company if available
- status: [`CompanyKnownForStatus!`](API-ENUM#companyknownforstatus)
> The status of known for title version for this company, e.g. active vs blocked. Defaults to active.
- titles: [`CompanyKnownForTitleConnection!`](API-Object-Connection#companyknownfortitleconnection)
> The list of known for titles for this version snapshot
- versionNumber: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The version number for the known for title version for this company

[Return to Top](#objects)


## ManagingRepresentative
> Representative that manages a customer
### Fields
- manager: [`Name!`](API-Object#name)
- status: [`ManagingRepresentativeStatus!`](API-ENUM#managingrepresentativestatus)

[Return to Top](#objects)


## Markdown
> Markdown type
> Extends external type.
### Fields
- expandedMarkdown: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Returns strings with markdown with \[link=titleNumber\]...\[/link\] embedded with rendered markdown so that links could be
> be displayed on mobile clients.
>   
> e.g. '\[link=tt0112022\]' returns '\[link=tt0112022\]JAG (1995)\[/link\]'
> 
> ---------------------
> Graphlet Details:
> - Name: markdown
> - CTI: IMDb/GraphQL/Markdown
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
- markdown: [`String!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
- plaidHtml: [`String`](API-SCALAR#builtin-graphql-scalars)
> HTML optimized for PLAID. Renders consts as links with the const display text. Titles are localized according to localization headers.
> 
> ---------------------
> Graphlet Details:
> - Name: markdown
> - CTI: IMDb/GraphQL/Markdown
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
- plainText: [`String`](API-SCALAR#builtin-graphql-scalars)
> The text with most formatting removed and const links replaced with const text. Titles are localized according to localization headers.
> 
> ---------------------
> Graphlet Details:
> - Name: markdown
> - CTI: IMDb/GraphQL/Markdown
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
- relatedEntities: [`[MarkdownEntity]`](API-Object#markdownentity)
> List related entities in the markdown string.
>   
> Note: this is limited to the first 100 entities in the markdown string.
>   
> Ex:
> renderedMarkdown(markdownString: "Remember \[link=nm0001094\] in \[link=tt0062512\]?") {
>     relatedEntities {
>         ... on Name { nameText { text } }
>         ... on Title { titleText { text } }
>     }
> }
> 
> ---------------------
> Graphlet Details:
> - Name: markdown
> - CTI: IMDb/GraphQL/Markdown
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external

[Return to Top](#objects)


## MarkdownEntity
### Possible Types
- [`Company`](API-Object#company)
- [`Name`](API-Object#name)
- [`Title`](API-Object#title)

[Return to Top](#objects)


## MarkdownSlotCallToAction
### Fields
- markdown: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Specifies the localized markdown content for this CTA
- resultId: [`ResultID!`](API-Scalar#resultid)
> An identifier for the returned result of a CTA.
> A CTA will have multiple potential results, with each result having its own identifier.
> This value is only unique within the CTA. It is not globally unique.
> The resultId can be used as resultOverride input argument to specify a specific result
> should be returned for the requested CTA.

[Return to Top](#objects)


## MarkdownTextAreaFieldConstraints
> Defines a standard shape for vending form constraints for a markdown-enabled text area input.
> Currently the same as text area constraints but in future may include markdown-specific constraints such as
> allowed/forbidden markdown tags.
### Fields
- isRequired: [`BooleanValidationConstraint`](API-Object-Constraint#booleanvalidationconstraint)
> Specifies if the customer must provide a non-empty (ie not null or empty string) value
- maximumCharacterLength: [`IntThresholdValidationConstraint`](API-Object-Constraint#intthresholdvalidationconstraint)
> Specifies the maximum allowed number of characters for this markdown text area input
- minimumCharacterLength: [`IntThresholdValidationConstraint`](API-Object-Constraint#intthresholdvalidationconstraint)
> Specifies the minimum allowed number of characters for this markdown text area input

[Return to Top](#objects)


## MediaServiceImage
> A generic implementation of the ImageObject
### Fields
- accessibilityText: [`CommonLocalizedDisplayableConcept`](API-Object#commonlocalizeddisplayableconcept)
> Text alternative description of the image for screen reader accessibility.
- fileType: [`ImageFileType`](API-ENUM#imagefiletype)
> Type delineation so that clients are able to determine how to handle the delivered asset.
- height: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Original height of the image resource, in pixels.
- url: [`String`](API-SCALAR#builtin-graphql-scalars)
> URL for the image resource.
- width: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Original height of the image resource, in pixels.

[Return to Top](#objects)


## Metacritic
### Fields
- metascore: [`Metascore!`](API-Object#metascore)
- reviews: [`MetacriticReviewConnection`](API-Object-Connection#metacriticreviewconnection)
- url: [`URL`](API-Scalar#url)

[Return to Top](#objects)


## MetacriticReview
### Fields
- quote: [`LocalizedString`](API-Object#localizedstring)
- reviewer: [`String`](API-SCALAR#builtin-graphql-scalars)
- score: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- site: [`String`](API-SCALAR#builtin-graphql-scalars)
- url: [`URL`](API-Scalar#url)

[Return to Top](#objects)


## Metascore
### Fields
- reviewCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- score: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## MeterEvent
> Event that should be noted with meter
### Fields
- title: [`Title`](API-Object#title)
> Title of an event that should be noted with meter
- type: [`LocalizedString`](API-Object#localizedstring)
> Type of event that occurred on a certain date and should be noted with meter

[Return to Top](#objects)


## MeterRankChange
### Fields
- changeDirection: [`MeterRankChangeDirection!`](API-ENUM#meterrankchangedirection)
> Indicates whether the current rank is better (UP), worse (DOWN),
> or unchanged (FLAT) from the previous rank
- difference: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> An integer indicating the difference between the current
> and previous rank

[Return to Top](#objects)


## MeterRankingHistoryEntry
### Fields
- date: [`Date`](API-Scalar#date)
> Timestamp of a meter ranking in the form of YYYY-MM-DD
- events: [`[MeterEvent]`](API-Object#meterevent)
> Events on a certain date that should be noted with meter
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> IMDbPro meter ranking of item on a certain date

[Return to Top](#objects)


## MeterRestriction
> Restriction information applied to Meter.
> By default, restriction will be based on IMDbPro entitlements.
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.

[Return to Top](#objects)


## MetricDimension
> A container for metric dimension data
### Fields
- name: [`String`](API-SCALAR#builtin-graphql-scalars)
- value: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## MiscellaneousCreditAttribute
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ModifiedBy
> The customer that modified the known for category and their role for consumption by IMDb admins
### Fields
- role: [`UserRole!`](API-ENUM#userrole)
> The role of the user modifying the known for of this company

[Return to Top](#objects)


## Money
### Fields
- amount: [`Float!`](API-SCALAR#builtin-graphql-scalars)
> Amount of money
- currency: [`String!`](API-SCALAR#builtin-graphql-scalars)
> ISO-4217 alphabetic currency codes.  See: http://www.currency-iso.org/

[Return to Top](#objects)


## MultiLinkCallToAction
> This is a multi-link CallToAction that may contain two action lists: abbreviatedActions and standardActions.
> The client will decide which action list to use when displaying the actions. For example, the client may choose
> to display the abbreviatedActions on devices with small screens, while using standardActions on devices with
> larger screens. A responsive solution may utilize both action lists.
### Fields
- abbreviatedActions: [`[NamedActionLink]`](API-Object#namedactionlink)
> Provides an abbreviated list of action links for this CallToAction.
> This is not necessarily a subset of "standardActions", but typically will be.
> The action links in this list may be less in number and/or contain shorter label text.
> Each action link contains a name, URL, and an optional label (localized text) associated with the URL.
> The name will uniquely identify each action link.
- resultId: [`ResultID!`](API-Scalar#resultid)
> An identifier for the returned result of a CTA.
> A CTA will have multiple potential results, with each result having its own identifier.
> This value is only unique within the CTA. It is not globally unique.
> The resultId can be used as resultOverride input argument to specify a specific result
> should be returned for the requested CTA.
- standardActions: [`[NamedActionLink]`](API-Object#namedactionlink)
> Provides the standard list of action links for this CallToAction.
> Each action link contains a name, URL, and an optional label (localized text) associated with the URL.
> The name will uniquely identify each action link.

[Return to Top](#objects)


## Name
> Name type
> Extends external type.
### Fields
- age: [`AgeDetails`](API-Object#agedetails)
> Person's age
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- akas: [`NameAkaConnection`](API-Object-Connection#nameakaconnection)
> A list of alternative names by which the person is also known
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- alexaTopQuestions: [`AlexaQuestionConnection`](API-Object-Connection#alexaquestionconnection)
> Alexa top questions.
> 
> ---------------------
> Graphlet Details:
> - Name: ziggy
> - CTI: IMDb/GraphQL/Ziggy
> - Affected by headers: x-imdb-user-language
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-ziggy
- autoSelectedProfessions: [`[NameProfession]`](API-Object#nameprofession)
> This is Pro exclusive feature
> 
> Returns the latest uncached auto selected user professions(default limit is 3).
> Return null if no automatic profession details are available for this name.
> Throws UNAUTHENTICATED if the requesting customer is not logged in.
> 
> \@entitlement(NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- awardNominations: [`AwardNominationConnection`](API-Object-Connection#awardnominationconnection)
> The awards that the person has won or been nominated for
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- bio: [`NameBio`](API-Object#namebio)
> Details of the person's bio
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- bios: [`NameBiosConnection`](API-Object-Connection#namebiosconnection)
> NameBio items for a name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- birthDate: [`DisplayableDate`](API-Object#displayabledate)
> Details of the person's date of birth.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- birthLocation: [`DisplayableLocation`](API-Object#displayablelocation)
> Details of the person's location of birth.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- birthName: [`BirthName`](API-Object#birthname)
> The person's birth name as it appears on IMDb.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- canonicalUrl: [`String`](API-SCALAR#builtin-graphql-scalars)
> A full URL to see the name on www.imdb.com
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- clients: [`NameRepresentationConnection`](API-Object-Connection#namerepresentationconnection)
> The names represented by this person in some capacity, like the names this
> person is the Talent Agent for or the Publicist for.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- contentWarnings: [`ContentWarnings`](API-Object#contentwarnings)
> This answers if the (name) is primarly considered as an adult actor by IMDb
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditCategories: [`[NameCreditCategoryWithCredits]`](API-Object#namecreditcategorywithcredits)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditGroupings: [`CreditGroupingConnection`](API-Object-Connection#creditgroupingconnection)
> Vends credits for this name on titles, grouped into groupings defined by input parameter.
> 
> We group credits into "groupings" in a way that best highlights a person's work.
> Appearances in a title where they were not directly involved, such as Archive Footage,
> are removed from their appearance credits and moved into separate groupings.
> Soundtrack credits are included within a name's credits as a separate category. This is different to a title-focused
> view, where Soundtrack credits are modelled as a separate data type.
> All other credit categories are presented 1-1 as groupings.
> 
> When a name has credits on individual episodes in a series, these are rolled up and presented at the series level
> as a single CreditV2 value, giving a summary of their contribution. Details of individual episodes are available
> from "episodeCredits" on a CreditedRole within a CreditV2 value.
> 
> When a credit has performed many roles on a title within a grouping, these are aggregated into a single CreditV2
> value, with each individual role represented as a separate CreditedRole within the CreditV2.
> 
> Credits on in-development titles are only available to clients providing a Pro tier entitlement.
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditSummary: [`NameCreditSummary`](API-Object#namecreditsummary)
> Summary for the name credits
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditedWithNames: [`CreditedWithNamesConnection`](API-Object-Connection#creditedwithnamesconnection)
> The names that are credited on titles with the parent name derived from their filmography.
> The results are in descending order by a relevance score calculated server side.
> 
> Throws UNAUTHENTICATED if the requesting customer is not logged in.
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: networking
> - CTI: IMDb/GraphQL/Networking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- credits: [`NameCreditConnection`](API-Object-Connection#namecreditconnection)
> The entire list of credits for the name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditsV2: [`CreditV2Connection`](API-Object-Connection#creditv2connection)
> The entire list of credits for a name.
> 
> When a name has credits on individual episodes in a series, these are rolled up and presented at the series level
> as a single CreditV2 value, giving a summary of their contribution. Details of individual episodes are available
> from "episodeCredits" on a CreditedRole within a CreditV2 value.
> 
> When a credit has performed many roles on a title, these are aggregated into a single CreditV2 value, with each
> individual role represented as a separate CreditedRole within the CreditV2.
> 
> Credits on in-development titles are only available to clients providing a Pro tier entitlement.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- currentProfessions: [`[NameProfession]`](API-Object#nameprofession)
> This is Pro exclusive feature
> 
> Returns a list of uncached professions for the name owner.
> This list will return userSelectedProfessions when available or fallback on autoSelectedProfessions otherwise.
> Returns null if no userSelectedProfessions/autoSelectedProfessions details are available for this name.
> Throws UNAUTHENTICATED if the requesting customer is not logged in.
> 
> \@entitlement(NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- deathCause: [`DisplayableNameDeathCause`](API-Object#displayablenamedeathcause)
> Details of the person's cause of death.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- deathDate: [`DisplayableDate`](API-Object#displayabledate)
> Details of the person's date of death.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- deathLocation: [`DisplayableLocation`](API-Object#displayablelocation)
> Details of the person's location of death.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- deathStatus: [`NameDeathStatus`](API-ENUM#namedeathstatus)
> Details of the person's death
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- demographicData: [`[DemographicDataItem]`](API-Object#demographicdataitem)
> The demographic data items for the given name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- directContact: [`DirectContactDetails`](API-Object#directcontactdetails)
> Ways to contact this name directly
> 
> Return null if no contact details are available for this name or
> if the entitlement criteria is not met.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- disambiguator: [`Disambiguation`](API-Object#disambiguation)
> Roman numeral used to differentiate between 2 people of the same name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- employment: [`EmploymentConnection`](API-Object-Connection#employmentconnection)
> Employment information for this name.
> 
> Return null if no employment information is available for this name or
> if the entitlement criteria is not met.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- engagementStatistics: [`EngagementStatistics`](API-Object#engagementstatistics)
> Return Engagement Statistics for a name
> 
> ---------------------
> Graphlet Details:
> - Name: engagementData
> - CTI: IMDb/GraphQL/Engagement Data
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-core-tech
- episodeCredits: [`EpisodeCreditConnection`](API-Object-Connection#episodecreditconnection)
> Credits for this name on episodes within a particular series. For access to more broad credit data, see
> name.creditsV2 and name.creditGroupings fields.
> 
> Each episode title is represented by a single CreditV2 value. When a name has performed multiple roles on the title,
> these are represented as separate CreditedRoles within one CreditV2 value.
> 
> Credits on in-development titles are only available to clients providing a Pro tier entitlement.
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- experimental_clients: [`Experimental_NameRepresentationConnection`](API-Object-Connection#experimental_namerepresentationconnection)
> \@experimental Experimental: DO NOT USE
> 
> The names represented by this person in some capacity, like the names this
> person is the Talent Agent for or the Publicist for.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- experimental_creditCategories: [`[ExperimentalNameCreditCategoryWithCredits]`](API-Object-Experimental#experimentalnamecreditcategorywithcredits)
> Experimental Field: DO NOT USE. The list of credits by category for the name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- experimental_credits: [`ExperimentalNameCreditConnection`](API-Object-Connection#experimentalnamecreditconnection)
> Experimental Field: DO NOT USE. The entire list of credits for the name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- experimental_directContact: [`Experimental_DirectContactDetails`](API-Object-Experimental#experimental_directcontactdetails)
> \@experimental Experimental: DO NOT USE
> 
> Ways to contact this name directly
> 
> Return null if no contact details are available for this name or
> if the entitlement criteria is not met.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- experimental_employment: [`Experimental_EmploymentConnection`](API-Object-Connection#experimental_employmentconnection)
> \@experimental Experimental: DO NOT USE
> 
> Employment information for this name.
> 
> Return null if no employment information is available for this name or
> if the entitlement criteria is not met.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- experimental_representation: [`Experimental_NameRepresentationConnection`](API-Object-Connection#experimental_namerepresentationconnection)
> \@experimental Experimental: DO NOT USE
> 
> Information about what companies and people represent this name, operating
> in capacities including legal, talent, management, and publicity
> 
> There will be one representation instance per combination
> of relationship type and agency/independent rep. For example,
> if someone is an actor's manager and talent agent, there will
> be one representation instance for each of those relationships.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- experimental_resume: [`Experimental_Resume`](API-Object-Experimental#experimental_resume)
> \@experimental experimental
> Resume data for a name page.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- experimental_trackNotificationPreferences: [`Experimental_TrackNotificationPreferences`](API-Object-Experimental#experimental_tracknotificationpreferences)
> The requesting user's track state with notification preferences for this const.
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- externalLinkCategories: [`[ExternalLinkCategoryWithExternalLinks]`](API-Object#externallinkcategorywithexternallinks)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- externalLinks: [`ExternalLinkConnection`](API-Object-Connection#externallinkconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- featuredExternalLinkCategories: [`[ExternalLinkCategoryWithFeaturedExternalLinks]`](API-Object#externallinkcategorywithfeaturedexternallinks)
> External links grouped by featured category
> Throws UNAUTHENTICATED if not logged in
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- featuredPolls: [`PollsConnection`](API-Object-Connection#pollsconnection)
> Featured polls for the name.
> Capped at <LIMIT> polls. No pagination
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- height: [`NameHeight`](API-Object#nameheight)
> Details of the person's height, default unit is centimeters
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
- imageTypes: [`[ImageTypeWithImages]`](API-Object#imagetypewithimages)
> Images related to the name, grouped by image types
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- imageUploadLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the 'upload url' Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- images: [`ImageConnection`](API-Object-Connection#imageconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isClaimed: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> True if this name page is considered claimed.
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- knownFor: [`NameKnownForConnection`](API-Object-Connection#nameknownforconnection)
> Titles this name is known for.
> This API is being superseded by Name.knownForV2 in 2025. Contact imdb-relevance-tech\@ before using this API.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- knownForV2: [`KnownForV2`](API-Object#knownforv2)
> Titles this name is known for.
> Returns an empty list if there are no known for titles.
> Titles are returned in order from most known for to least.
> 
> Each credit captures all of the roles performed by the name on a given title.
> Quentin Tarantino (nm0000233) was actor, writer and director for Reservoir Dogs (tt0105236).
> The Known For entry captures each of these as a separate creditedRole within the CreditV2 field.
> 
> Within a credit, creditedRoles are ordered by the category of the role. We prioritise categories linked
> to the person's professions, then follow a fixed ordering of categories as seen on Title Full Credits pages
> on imdb.com.
> 
> Within a category, creditedRoles are ordered by frequency of role (across episodes in a series), with alphabetical
> used as a tie-breaker. The same is true for characters on appearance credits.
> This behaviour differs from the ordering of creditedRoles and characters for other credits APIs (see CreditV2
> documentation). The idea is to highlight the work most frequently performed by a person, therefore capturing the
> work they are likely to be most recognised for on the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- managedData: [`NameManagedData`](API-Object#namemanageddata)
> Name data customer can customize or receive automatically generated data for.
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- meta: [`NameMeta`](API-Object#namemeta)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- meterRank: [`NameMeterRanking`](API-Object#namemeterranking)
> StarMeter rank information
> Ranking information beyond 5000 requires entitlement proving Pro subscription or Name ownership.
> Use useEntitlement = false to access non entitled version.
> \@entitlement(PREMIUM_OR_NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: ranking
> - CTI: IMDb/GraphQL/ProRanking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- meterRankingHistory: [`NameMeterRankingHistory`](API-Object#namemeterrankinghistory)
> History of IMDbPro STARmeter rankings of a name.
> Requires entitlement proving Pro subscription.
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: ranking
> - CTI: IMDb/GraphQL/ProRanking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- moreLikeThisNames: [`MoreLikeThisNameConnection`](API-Object-Connection#morelikethisnameconnection)
> Similar names to this name. The max similar names providable by the backend is 50.
>   
> Pagination not supported:
> Pagination may produce duplicate results as the ML model is not deterministic and ranking is affected
> by customer behavioral data. Clients are advised to retrieve names using a single request for now.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
- nameText: [`NameText`](API-Object#nametext)
> The person's name as it appears on IMDb.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- news: [`NewsConnection`](API-Object-Connection#newsconnection)
> News articles about a name
> 
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
- nickNames: [`[NickName]`](API-Object#nickname)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- nominations: [`NominationConnection`](API-Object-Connection#nominationconnection)
> The nominations that the person has won or been nominated for
> Default sort is done by sorting nomination id in ascending order
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- otherWorks: [`NameOtherWorkConnection`](API-Object-Connection#nameotherworkconnection)
> Other works for a name.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- prestigiousAwardSummary: [`PrestigiousAwardSummary`](API-Object#prestigiousawardsummary)
> The most prestigious awards that the person has won or been nominated for
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- primaryImage: [`Image`](API-Object#image)
> The primary image for the name.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- primaryProfessions: [`[PrimaryProfession]`](API-Object#primaryprofession)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- primaryVideos: [`VideoConnection`](API-Object-Connection#videoconnection)
> An ordered list of the primary videos related to a name.
> If the first argument exceeds 100, the results will be capped to 100.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- professions: [`[NameProfession]`](API-Object#nameprofession)
> Returns a list of profession for a name (default limit is 3).
> This list will return customerProfessions when available otherwise fallback to automaticProfessions.
> Returns null if no customerProfessions/automaticProfessions details are available for this name
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- publicityCategories: [`[PublicityCategoryWithListings]`](API-Object#publicitycategorywithlistings)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- publicityListings: [`PublicityListingConnection`](API-Object-Connection#publicitylistingconnection)
> Publicity Listings for a name.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- quotes: [`NameQuoteConnection`](API-Object-Connection#namequoteconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- recentlyViewedStatistics: [`RecentlyViewedStatistics`](API-Object#recentlyviewedstatistics)
> Returns page view statistics of this claimed Pro name page.
> Returns null if less than 5 people have viewed the page.
>   
> Throws UNAUTHENTICATED if not logged in.
> \@entitlement(PREMIUM_NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
- relatedLists: [`ListCollectionConnection`](API-Object-Connection#listcollectionconnection)
> Get lists related to a name
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- relations: [`NameRelationsConnection`](API-Object-Connection#namerelationsconnection)
> Details of the person's relations
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- representation: [`NameRepresentationConnection`](API-Object-Connection#namerepresentationconnection)
> Information about what companies and people represent this name, operating
> in capacities including legal, talent, management, and publicity
> 
> There will be one representation instance per combination
> of relationship type and agency/independent rep. For example,
> if someone is an actor's manager and talent agent, there will
> be one representation instance for each of those relationships.
> 
> \@entitlement(PRO_PREMIUM, NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: contactsGQL
> - CTI: IMDb/GraphQL/ContactsGQL
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-name-redesign-2024
- resume: [`Resume`](API-Object#resume)
> Resume data for a name page.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- searchIndexing: [`NameSearchIndexing`](API-Object#namesearchindexing)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- selfVerifiedData: [`SelfVerifiedNameData`](API-Object#selfverifiednamedata)
> Self-verified data for this person.
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- sharedNames: [`SharedNamesResult`](API-Object#sharednamesresult)
> The shared names that the input and the parent names have worked with derived from their filmography credits
> 
> ---------------------
> Graphlet Details:
> - Name: networking
> - CTI: IMDb/GraphQL/Networking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- sharedNamesSummary: [`SharedNamesSummary`](API-Object#sharednamessummary)
> Returns a summary object for the shared name connections between the currently logged in user and the name being queried.
> 
> Also returns a formatted string for displaying the name connection summary to customers.
> 
> ---------------------
> Graphlet Details:
> - Name: networking
> - CTI: IMDb/GraphQL/Networking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- sharedTitles: [`SharedTitlesConnection`](API-Object-Connection#sharedtitlesconnection)
> The shared titles between the input and the parent name derived from their filmography credits
> 
> ---------------------
> Graphlet Details:
> - Name: networking
> - CTI: IMDb/GraphQL/Networking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- spouses: [`[NameSpouse]`](API-Object#namespouse)
> Details of the person's spouses
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- titleSalaries: [`SalaryConnection`](API-Object-Connection#salaryconnection)
> Salary earned from a title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- trackNotificationPreferences: [`TrackNotificationPreferences`](API-Object#tracknotificationpreferences)
> The requesting user's track state with notification preferences for this const.
> Throws FORBIDDEN if customer does not hve a pro subscription
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- trademarks: [`TrademarkConnection`](API-Object-Connection#trademarkconnection)
> Details of the person's trademarks
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- trivia: [`NameTriviaConnection`](API-Object-Connection#nametriviaconnection)
> Trivia for a name.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- userSelectedProfessions: [`[NameProfession]`](API-Object#nameprofession)
> This is Pro exclusive feature
> 
> Returns the latest uncached user selected profession overides only
> Return null if no user selected profession details are available for this name.
> Throws UNAUTHENTICATED if the requesting customer is not logged in.
> 
> \@entitlement(PREMIUM_NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- vanityUrl: [`VanityUrl`](API-Object#vanityurl)
> The person's vanity URL
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- videoTypes: [`[VideoTypeWithVideos]`](API-Object#videotypewithvideos)
> Videos related to the name, grouped by video type
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- videos: [`VideoConnection`](API-Object-Connection#videoconnection)
> An ordered list of videos related to a name.
> If the first argument exceeds 100, the results will be capped to 100.
> When there is no sort passed in it, default to the current videos sort logic and behavior.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video

[Return to Top](#objects)


## NameAka
> Aka details
### Fields
- displayableProperty: [`DisplayableNameAkaProperty!`](API-Object#displayablenameakaproperty)
> The alternative name as a displayable property
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The alternative name

[Return to Top](#objects)


## NameBio
### Fields
- author: [`Markdown`](API-Object#markdown)
> The bio author. Optional as it will be null for auto generated bios
- category: [`NameBioCategory`](API-Object#namebiocategory)
> The category of bio
- displayableArticle: [`DisplayableArticle`](API-Object#displayablearticle)
> The bio as displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique ID for this bio item
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the bio text
- text: [`Markdown!`](API-Object#markdown)
> The bio text

[Return to Top](#objects)


## NameBioCategory
> A category of person's bio describing the type of bio, e.g. 'auto-generated', 'mini-bio'
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## NameCreditCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NameCreditCategoryWithCredits
### Fields
- category: [`CreditCategory!`](API-Object#creditcategory)
- credits: [`NameCreditConnection`](API-Object-Connection#namecreditconnection)

[Return to Top](#objects)


## NameCreditSummary
> Summary of the name credits.
### Fields
- categories: [`[CreditCategorySummary]`](API-Object#creditcategorysummary)
> List of categories the name has credits on
- genres: [`[GenreSummary]`](API-Object#genresummary)
> List of genres the name has credits on
- titleTypeCategories: [`[TitleTypeCategorySummary]`](API-Object#titletypecategorysummary)
> List of title type categories the name has credits on
- titleTypes: [`[TitleTypeSummary]`](API-Object#titletypesummary)
> List of title types the name has credits on
- totalCredits: [`TotalCredits`](API-Object#totalcredits)
> Total number of credits after restriction is applied and restriction info

[Return to Top](#objects)


## NameDisplayPreferences
> Page display preferences (e.g. whether to hide awards, biography, etc.)
### Fields
- akas: [`NameDisplayVisibilityLevel!`](API-ENUM#namedisplayvisibilitylevel)
> Visibility setting for 'also known as'
- awards: [`NameDisplayVisibilityLevel!`](API-ENUM#namedisplayvisibilitylevel)
> Visibility setting for self-verified awards
- biography: [`NameDisplayVisibilityLevel!`](API-ENUM#namedisplayvisibilitylevel)
> Visibility setting for biography
- height: [`NameDisplayVisibilityLevel!`](API-ENUM#namedisplayvisibilitylevel)
> Visibility setting for height

[Return to Top](#objects)


## NameFilmBiography
### Fields
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- displayableProperty: [`DisplayableNameFilmBiographyProperty!`](API-Object#displayablenamefilmbiographyproperty)
> The publicity listing as a displayable property
- title: [`Title!`](API-Object#title)
> A list of biographical titles about this person.

[Return to Top](#objects)


## NameHeight
### Fields
- displayableProperty: [`DisplayableNameHeightProperty!`](API-Object#displayablenameheightproperty)
> The name's height as a displayable property, e.g. '6′ 4″ (1.93 m)', with imperial provided for customers in the
> following countries: "US", "CA", "GB", "IN", "AU", "NZ", "IE", "HK", "MY"
- measurement: [`LengthMeasurement!`](API-Object#lengthmeasurement)
> The name's height measurement

[Return to Top](#objects)


## NameKnownFor
### Fields
- credit: [`Credit!`](API-Object#credit)
> The credit this name is known for
> The known for credit is selected based on the principal category
- title: [`Title!`](API-Object#title)
> The title this name is known for

[Return to Top](#objects)


## NameKnownForRestriction
> Restriction information applied to KnownFor
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


[Return to Top](#objects)


## NameManagedData
> Name data that provides additional context exclusively for name owner or authorized managers
### Fields
- automaticFeaturedImages: [`[Image]`](API-Object#image)
> Automatic featured images to use if customer does not manually select with max limit 6
> 
> Throws UNAUTHENTICATED if not logged in
> Throws FORBIDDEN if not entitled
- automaticKnownFor: [`[Title]`](API-Object#title)
> Automatic known for titles to use if customer does not manually select with max limit 4
> 
> Throws UNAUTHENTICATED if not logged in
> Throws FORBIDDEN if not entitled
- customFeaturedImages: [`CustomFeaturedImages`](API-Object#customfeaturedimages)
> Featured images that customer selected manually last time
> 
> Throws UNAUTHENTICATED if not logged in
> Throws FORBIDDEN if not entitled
- customKnownFor: [`CustomKnownFor`](API-Object#customknownfor)
> Known for titles that customer selected manually last time
> 
> Throws UNAUTHENTICATED if not logged in
> Returns null if not entitled
> 
> \@entitlement(PREMIUM_NAME_OWNER)
- customPrimaryImage: [`CustomPrimaryImage`](API-Object#customprimaryimage)
> Primary image settings configured by the name owner
> 
> Throws UNAUTHENTICATED if not logged in
> Throws FORBIDDEN if not entitled
- displayPreferences: [`NameDisplayPreferences`](API-Object#namedisplaypreferences)
> Page display preferences (e.g. whether to hide biography, akas, etc.)
> 
> Throws UNAUTHENTICATED if not logged in
> Throws FORBIDDEN if not entitled
- latestPrimaryImage: [`Image`](API-Object#image)
> Up-to-date primary image for customer
- managedClients: [`[ManagedClient]`](API-Object#managedclient)
> Managing permission statuses for the given clients
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PREMIUM_NAME_OWNER)
- managingRepresentatives: [`[ManagingRepresentative]`](API-Object#managingrepresentative)
> Managing permission statuses for the given representatives
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PREMIUM_NAME_OWNER)

[Return to Top](#objects)


## NameManagingPermissionRequestResponse
> A request sent from a rep to a client to ask for managing permission
> Notes: it is the return type of a query field
### Fields
- isValid: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if permission request is valid (not expired, not yet approved or denied by target, etc.)
- requester: [`Name!`](API-Object#name)
- target: [`Name!`](API-Object#name)

[Return to Top](#objects)


## NameMeta
### Fields
- canonicalId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- publicationStatus: [`PublicationStatus!`](API-ENUM#publicationstatus)

[Return to Top](#objects)


## NameMetadata
### Fields
- nameCreditCategories: [`[NameCreditCategory!]!`](API-Object#namecreditcategory)
> All the name credit categories

[Return to Top](#objects)


## NameMeterRanking
### Fields
- currentRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The current IMDbPro StarMeter ranking of the name. A lower value is better.
> Ranking information beyond 5000 requires entitlement proving Pro subscription.
- rankChange: [`MeterRankChange`](API-Object#meterrankchange)
> If a previous rank exists, this is a set of fields comparing the current rank
> to the previous rank

[Return to Top](#objects)


## NameMeterRankingHistory
### Fields
- bestRank: [`MeterRankingHistoryEntry`](API-Object#meterrankinghistoryentry)
> The best historical IMDbPro StarMeter ranking of a name. 
> A lower value is better. By default, returns the values over all time.
> Requires entitlement proving Pro subscription.
- ranks: [`[MeterRankingHistoryEntry]`](API-Object#meterrankinghistoryentry)
> History of IMDbPro STARmeter rankings of a name.
> Requires entitlement proving Pro subscription.
- restriction: [`MeterRestriction`](API-Object#meterrestriction)

[Return to Top](#objects)


[Return to Top](#objects)


## NameOtherWork
### Fields
- category: [`NameOtherWorkCategory`](API-Object#nameotherworkcategory)
> Type of the Other Work item
- displayableProperty: [`DisplayableNameOtherWorkProperty!`](API-Object#displayablenameotherworkproperty)
> Other work as displayable property
- fromDate: [`Date`](API-Scalar#date)
> Start date of the OtherWork item
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`Markdown!`](API-Object#markdown)
> The details of the work this person was involved in
- toDate: [`Date`](API-Scalar#date)
> End date of the OtherWork item

[Return to Top](#objects)


## NameOtherWorkCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> id will be the same as text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NamePersonalLocation
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ID of the location
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- latitude: [`String!`](API-SCALAR#builtin-graphql-scalars)
- longitude: [`String!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text of the location, e.g. 'Sydney, Australia'

[Return to Top](#objects)


## NamePersonalLocationMetadata
### Fields
- limit: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The maximum number of values a customer can have for personal locations
- validValues: [`[NamePersonalLocation!]!`](API-Object#namepersonallocation)
> All valid values for personal locations

[Return to Top](#objects)


## NamePersonalLocations
### Fields
- locations: [`[NamePersonalLocation!]!`](API-Object#namepersonallocation)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of personal locations

[Return to Top](#objects)


## NamePortrayal
### Fields
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- displayableProperty: [`DisplayableNamePortrayalProperty!`](API-Object#displayablenameportrayalproperty)
> The publicity listing as a displayable property
- title: [`Title!`](API-Object#title)
> A list of titles in which this person was portrayed by an actor, not including biographical titles about this person.

[Return to Top](#objects)


## NamePrintBiography
### Fields
- authors: [`[Markdown]`](API-Object#markdown)
> Text describing the authors for this book
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- displayableProperty: [`DisplayableNamePrintBiographyProperty!`](API-Object#displayablenameprintbiographyproperty)
> The biographical book as a displayable property
- isbn: [`String`](API-SCALAR#builtin-graphql-scalars)
> The ISBN number, without hyphens, corresponding to the biography book. Can be ISBN-10 or ISBN-13.
- publisher: [`String`](API-SCALAR#builtin-graphql-scalars)
> Information about the publisher.
- title: [`PublicityListingTitleText`](API-Object#publicitylistingtitletext)
> The title of the biographical book.

[Return to Top](#objects)


## NameProfession
> A NameProfession is a type of work that someone wants to be known for doing on an ongoing basis.
> For example a “Makeup Artist”.
> 
> All fields are marked as nullable in case of invalid graphlet cross-link - in practice these should never be null.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The profession ID e.g. amzn1.imdb.profession.1.2.3
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isCustomerSelectable: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Flags whether this profession can be selected by customers in menus during contribution or search.
> Staff-only professions like 'Monarch of the United Kingdom' are false. 
> Undefined values will be treated as false
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- profession: [`DisplayableProfession`](API-Object#displayableprofession)
> Details of the Profession
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- professionCategory: [`ProfessionCategory`](API-Object#professioncategory)
> Details of the Profession Category
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- shortDescription: [`DisplayableProfessionDescription`](API-Object#displayableprofessiondescription)
> short description of the Profession
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## NameQuote
### Fields
- displayableArticle: [`DisplayableArticle`](API-Object#displayablearticle)
> The quote as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- text: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## NameRecommendation
### Fields
- explanation: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Explanation for why we recommend this name, to comply with privacy laws
- name: [`Name!`](API-Object#name)

[Return to Top](#objects)


## NameRecommendations
### Fields
- names: [`NameRecommendationConnection`](API-Object-Connection#namerecommendationconnection)
- refTag: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NameRelation
### Fields
- birthDate: [`DisplayableDate`](API-Object#displayabledate)
> Date of Birth for the related person
- genderIdentity: [`GenderIdentity`](API-Object#genderidentity)
> Gender of the related person
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Relation ID, e.g. rs0023922
- relationName: [`RelationName`](API-Object#relationname)
> Details of the relative of this name.
- relationshipType: [`NameRelationType!`](API-Object#namerelationtype)
> Relationship type, e.g. parent

[Return to Top](#objects)


## NameRelationType
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NameRepresentation
### Fields
- agency: [`Agency`](API-Object#agency)
> The company representing this name, if there is one
> 
> Either agency or independentRepresentative will have data but not both
- client: [`Name!`](API-Object#name)
> The name being represented
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An obfuscated persistent id to uniquely identify this data
- independentRepresentative: [`Name`](API-Object#name)
> Someone representing this name but not associated with a company.
> 
> Either agency or independentRepresentative will have data but not both
- relationshipType: [`RepresentationRelationshipType!`](API-Object#representationrelationshiptype)
> The type of relationship this representation has with the name

[Return to Top](#objects)


## NameSearchIndexing
### Fields
- disableIndexing: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> A boolean flag that indicates whether IMDb should set the `noIndex` tag on pages for this name.

[Return to Top](#objects)


## NameSpouse
### Fields
- attributes: [`[SpouseAttributes]`](API-Object#spouseattributes)
> Attributes that describe the spouse relationship
- current: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates if this is the current spouse
- displayableProperty: [`DisplayableNameSpouseProperty!`](API-Object#displayablenamespouseproperty)
> Spouse displayable property
- spouse: [`SpouseName`](API-Object#spousename)
> Details of the spouse of this name.
- timeRange: [`DisplayableSpouseTimeRange`](API-Object#displayablespousetimerange)
> Spouse time range as a formatted string eg '12 January 2020 - present'

[Return to Top](#objects)


## NameText
### Fields
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NameToTitleAttachment
> Details about an attachment event, i.e. when a name is attached to a title
### Fields
- attachmentTime: [`DateTime!`](API-Scalar#datetime)
> The time (in ISO 8601 format) that the name-to-title attachment was published
> 
> e.g. '2020-06-23T15:41:18.243Z'
- characterList: [`[String!]!`](API-SCALAR#builtin-graphql-scalars)
> If the attached name is in the cast of the title, this list contains the
> names of the characters they are credited as
- creditCategories: [`[CreditCategory!]!`](API-Object#creditcategory)
> The attached name's credited professions in the title
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique Id associated with this attachment event
- name: [`Name!`](API-Object#name)
> The name in this name to title attachment
- title: [`Title!`](API-Object#title)
> The title in this name to title attachment

[Return to Top](#objects)


## NameTrivia
### Fields
- date: [`Date`](API-Scalar#date)
> Date of the Trivia item
- displayableArticle: [`DisplayableArticle`](API-Object#displayablearticle)
> The trivia as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- interestScore: [`InterestScore!`](API-Object#interestscore)
> trivia Voting summary
- text: [`Markdown!`](API-Object#markdown)
> The trivia text

[Return to Top](#objects)


## NameWeight
### Fields
- unit: [`WeightUnit!`](API-ENUM#weightunit)
- value: [`Float!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NamedActionLink
> Generic type for an action link which has a unique name, url, and optionally associated label (localized text)
### Fields
- actionName: [`ActionLinkName!`](API-Scalar#actionlinkname)
> The name for this action link. Each action link in a list will have a unique name assigned.
> This name will persist, allowing client to identify the action link by its name.
- label: [`CallToActionText`](API-Object#calltoactiontext)
> Optional label (localized text) to associate with URL.
> The label could be used with a button, text link, or other UI component.
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The URL for the action link

[Return to Top](#objects)


## NegativeFormat
> A negative format, along with any attributes. For example, we could have 70MM film that was used for the IMAX and IMAX3D
> versions.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Negative format as displayable property
- negativeFormat: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The negative format

[Return to Top](#objects)


## NegativeFormats
> Negative formats for this title.
### Fields
- items: [`[NegativeFormat!]!`](API-Object#negativeformat)
> The list of negative format items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of negative format items

[Return to Top](#objects)


## News
> News details
### Fields
- articleTitle: [`Markdown!`](API-Object#markdown)
> The title text of this news article
- byline: [`String`](API-SCALAR#builtin-graphql-scalars)
> The byline of this news article
- date: [`Date!`](API-Scalar#date)
> The date of this news article
- externalUrl: [`String`](API-SCALAR#builtin-graphql-scalars)
> A direct link to the article on an external news site (if available)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique persistent ID for this news article
- image: [`Image`](API-Object#image)
> An image associated with this news article
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of this news article
- similarNewsItems: [`[News]`](API-Object#news)
> Duplicate or very similar news articles are aggregated here
- source: [`NewsSource!`](API-Object#newssource)
> Name and link to homepage for the source website of this news article
- text: [`Markdown!`](API-Object#markdown)
> The lead paragraph of this news article

[Return to Top](#objects)


[Return to Top](#objects)


## NewsCategoryMetadata
> Additional metadata about NewsCategory enum values
### Fields
- category: [`NewsCategory!`](API-ENUM#newscategory)
> The NewsCategory enum value that corresponds to this metadata
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NewsEntity
### Possible Types
- [`Company`](API-Object#company)
- [`Name`](API-Object#name)
- [`Title`](API-Object#title)

[Return to Top](#objects)


## NewsLink
### Fields
- label: [`String`](API-SCALAR#builtin-graphql-scalars)
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## NewsRestriction
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## NewsSource
> A news source
### Fields
- description: [`String`](API-SCALAR#builtin-graphql-scalars)
> Text description of the source, which is only populated if homepage is undefined
- homepage: [`NewsLink`](API-Object#newslink)
> Link to the homepage of the site (if available)
- icon: [`NewsSourceIconImage`](API-Object#newssourceiconimage)
> The icon associated with this news source
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique persistent ID for this news source
- trustedSource: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Field to indicate that this news source has been verified to be a trusted news source by IMDb

[Return to Top](#objects)


## NewsSourceIconImage
### Fields
- height: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Height of the icon image, in pixels
- url: [`String`](API-SCALAR#builtin-graphql-scalars)
> URL of the NewsSource icon image
- width: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Width of the icon image, in pixels

[Return to Top](#objects)


## NickName
### Fields
- displayableProperty: [`DisplayableNickNameProperty!`](API-Object#displayablenicknameproperty)
> The nickname as a displayable property
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Nomination
### Fields
- award: [`NominationAward`](API-Object#nominationaward)
> The award this nomination is associated with
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- awardedEntities: [`NominationAwardedEntities`](API-Object#nominationawardedentities)
> Company/Companies, Title(s) and/or name(s) the award is for
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- category: [`AwardCategory`](API-Object#awardcategory)
> The category in which the award was given. Example: Best Motion Picture of the Year.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- event: [`NominationEvent`](API-Object#nominationevent)
> The event this nomination is associated with
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- eventEdition: [`NominationEventEdition`](API-Object#nominationeventedition)
> The event edition this nomination associated with
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- forEpisodes: [`[Title]`](API-Object#title)
> Optional specific episode(s) for which the nomination is associated with
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- forSongTitles: [`[DisplayableSongTitle]`](API-Object#displayablesongtitle)
> Optional song title(s) for which the nomination is associated with
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isWinner: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Did the awarded entities win this award
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- notes: [`Markdown`](API-Object#markdown)
> Additional notes associated with the award.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- winAnnouncementDate: [`DisplayableDate`](API-Object#displayabledate)
> Optional date and time when the award win was officially announced.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- winningRank: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The ranking of this nomination, when applicable.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## NominationAward
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Award Id
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- nominationCategories: [`NominationsWithCategoryConnection`](API-Object-Connection#nominationswithcategoryconnection)
> Nominations for an award grouped by its category
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Award name

[Return to Top](#objects)


## NominationAwardedEntities
### Possible Types
- [`AwardedCompanies`](API-Object#awardedcompanies)
- [`AwardedNames`](API-Object#awardednames)
- [`AwardedTitles`](API-Object#awardedtitles)

[Return to Top](#objects)


## NominationEvent
### Fields
- akas: [`[NominationEventAka!]!`](API-Object#nominationeventaka)
> Other Event names by which this Event is known, default sort order is alphabetically
- awards: [`[NominationAward!]!`](API-Object#nominationaward)
> A list of all distinct awards across event's editions sorted alphabetically
- editions: [`[NominationEventEdition!]!`](API-Object#nominationeventedition)
> A list of all the event's editions sorted by year, followed by
> instanceWithinYear, with the most recent first (e.g. 2023, 2022 edition 2,
> 2022 edition 1, ...)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- location: [`DisplayableLocation`](API-Object#displayablelocation)
> The location of the event
- name: [`NominationEventName!`](API-Object#nominationeventname)
> Event name
- trivia: [`[Markdown!]!`](API-Object#markdown)
> List of trivia items related to the event with potential markdown links for movies/people
- urls: [`[EventUrl!]!`](API-Object#eventurl)
> The urls for the event

[Return to Top](#objects)


## NominationEventAka
### Fields
- endYear: [`Int`](API-SCALAR#builtin-graphql-scalars)
> End year associated with the event name
- name: [`NominationEventName!`](API-Object#nominationeventname)
> Name of the event
- startYear: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Start year associated with the event name

[Return to Top](#objects)


## NominationEventEdition
### Fields
- awards: [`[NominationAward!]!`](API-Object#nominationaward)
> A list of awards announced in an event edition e.g. 'Oscar'
- dateRange: [`DisplayableDateRange`](API-Object#displayabledaterange)
> Dates over which this event edition occurred or will occur. Field is null means the date(s) of the event are not known.
> If event was a 1 day event endDate will be null.
- event: [`NominationEvent!`](API-Object#nominationevent)
> The event to which this edition is a part of, e.g. Academy Awards
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- instanceWithinYear: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> A number that defines the sequence of editions within a year, starting with 1
- trivia: [`[Markdown!]!`](API-Object#markdown)
> List of trivia items related to the event edition with potential markdown links for movies/people
- year: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The year this edition of the event took place

[Return to Top](#objects)


## NominationEventName
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Type token
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text

[Return to Top](#objects)


## NominationsWithCategory
### Fields
- category: [`AwardCategory`](API-Object#awardcategory)
> The category of the nomination e.g. 'Best Picture'. If no category exist for a nomination, category is returns null.
- nominations: [`NominationConnection`](API-Object-Connection#nominationconnection)
> Nominations belong to the category

[Return to Top](#objects)


## OccupationValue
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## OpeningWeekendGross
### Fields
- boxOfficeAreaType: [`BoxOfficeAreaType!`](API-Object#boxofficeareatype)
> The BoxOfficeAreaType the gross is related to.
- gross: [`BoxOfficeGross!`](API-Object#boxofficegross)
> The opening weekend gross for the title within the area, between the start and end dates.
- theaterCount: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The theater count for the title within the area, between the start and end dates.
- weekendEndDate: [`Date!`](API-Scalar#date)
> The last day of the opening weekend for the title within the area.
- weekendStartDate: [`Date`](API-Scalar#date)
> The first day of the opening weekend for the title within the area.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## PaginatedTitles
### Fields
- paginationToken: [`String`](API-SCALAR#builtin-graphql-scalars)
- titles: [`[Title!]!`](API-Object#title)

[Return to Top](#objects)


## PaginatedVideos
### Fields
- paginationToken: [`String`](API-SCALAR#builtin-graphql-scalars)
> The pagination token. Use this value as the token parameter on the
> next call to get the next page of results
- videos: [`[Video!]!`](API-Object#video)
> List of Video Entities returned by a query

[Return to Top](#objects)


## ParentsGuide
> Parents guides for a given title
### Fields
- categories: [`[ParentsGuideCategorySummary]`](API-Object#parentsguidecategorysummary)
- guideItems: [`ParentsGuideConnection`](API-Object-Connection#parentsguideconnection)

[Return to Top](#objects)


## ParentsGuideCategory
> Parents guide category details
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Parents guide category ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable text type of the parents guide category, e.g. 'Violence & Gore'

[Return to Top](#objects)


## ParentsGuideCategorySummary
> Parents guide severity summary
### Fields
- category: [`ParentsGuideCategory!`](API-Object#parentsguidecategory)
> Category for the guide, e.g. 'Violence & Gore'
- guideItems: [`ParentsGuideConnection`](API-Object-Connection#parentsguideconnection)
> Parents guides for a given category
- severity: [`SeverityLevel`](API-Object#severitylevel)
> Displayable severity of this category
- severityBreakdown: [`[SeverityLevel]`](API-Object#severitylevel)
> A breakdown of the severity levels for this category
- totalSeverityVotes: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of users who voted on the severity levels in this category

[Return to Top](#objects)


## ParentsGuideItem
### Fields
- category: [`ParentsGuideCategory!`](API-Object#parentsguidecategory)
> The category of parents guide, e.g. 'violenceGuide'
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- correctionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the parental guide correction link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isSpoiler: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Is this guide a spoiler
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- reportingLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the parental guide reporting link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- text: [`Markdown!`](API-Object#markdown)
> The parents guide text, including markdown if present
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- title: [`Title`](API-Object#title)
> The title related to the parental guide
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## PersonalDetailsOutput
### Fields
- countryOfResidence: [`ID`](API-SCALAR#builtin-graphql-scalars)
> Current country or region of user's residence. ID in ISO 3166 format.
- dateOfBirth: [`Date`](API-Scalar#date)
> User's date of birth in ISO-8601 format (YYYY-MM-DD)
- gender: [`String`](API-SCALAR#builtin-graphql-scalars)
> Currently set gender of user.

[Return to Top](#objects)


## PersonalEmployment
### Fields
- branch: [`CompanyBranch`](API-Object#companybranch)
- company: [`Company!`](API-Object#company)
- employeeContact: [`CompanyContactDetails`](API-Object#companycontactdetails)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- jobTitle: [`LocalizedString`](API-Object#localizedstring)
- name: [`Name!`](API-Object#name)
- occupation: [`OccupationValue`](API-Object#occupationvalue)

[Return to Top](#objects)


[Return to Top](#objects)


## PlaidOverride
> Key-value pair for PLAID overrides, formatted as a PLAID CSS property and its value
> (e.g. { key: "baseAltShade1", value: "#0f0f0f" })
### Fields
- key: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The key for the PLAID override
- value: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The value for the PLAID override

[Return to Top](#objects)


## PlaybackURL
> Represents a single URL that can be used for video playback. Contains the mime type and
> definition of content behind the URL.
### Fields
- displayName: [`LocalizedString!`](API-Object#localizedstring)
> A description of playback experience suitable for displaying to the customer to
> set expectations or be leveraged in via in player URL selection.
> Examples include short qualitative descriptions like 780p, SD, or Ultra HD
- metricDimensions: [`[MetricDimension]`](API-Object#metricdimension)
> Metric dimensions about the playback URL. Maximum of 5 metric dimensions.
- url: [`URL!`](API-Scalar#url)
> The URL that can be given to the player to view this videos content. It may or may
> not be valid for a limited time and thus is intended for immediate use by the caller.
- videoDefinition: [`VideoDefinition!`](API-ENUM#videodefinition)
> Describes the resolution of the content behind the URL.
- videoMimeType: [`VideoMimeType!`](API-ENUM#videomimetype)
> Mime type in the enum format that describes the content behind the URL. Suitable for
> supplying to the browser or video player.

[Return to Top](#objects)


## Plot
### Fields
- author: [`String`](API-SCALAR#builtin-graphql-scalars)
> The name of the plot's author. This field is not required as it can be null for an anonymous author.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- correctionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the plot correction link or null if a non-english plot or a plot synopsis.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isSpoiler: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Whether this plot contains spoilers
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
> The language of the plot text
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- plotText: [`Markdown`](API-Object#markdown)
> The plot text
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- plotType: [`PlotType`](API-ENUM#plottype)
> The type of the plot
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- reportingLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the plot reporting link or null if a non-english plot or a plot synopsis.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- restriction: [`PlotRestriction`](API-Object#plotrestriction)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- title: [`Title`](API-Object#title)
> Title related to the plot
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## PlotRestriction
> Information about restrictions applied to plot
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.

[Return to Top](#objects)


## Poll
### Fields
- answers: [`PollAnswersConnection!`](API-Object-Connection#pollanswersconnection)
> Answers for the poll, by default it returns the list in a consistent order defined by the author.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- author: [`UserProfile!`](API-Object#userprofile)
> Author of this poll.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- createDate: [`DateTime`](API-Scalar#datetime)
> The date when the poll was created.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- createdFromListId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The id of the list that the poll is created from.
> Required for legacy pollId to listId redirection.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- currentCustomerVote: [`PollVote`](API-Object#pollvote)
> Vote from the current logged in customer (if x-imdb-customer-id header is present).
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- description: [`Markdown`](API-Object#markdown)
> Description of the poll.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- isClosed: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether the poll is closed for voting.
> Closed polls and its results can be viewed but not voted on.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- primaryImage: [`PollPrimaryImage`](API-Object#pollprimaryimage)
> Primary image for poll, nullable response
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- question: [`PollQuestion!`](API-Object#pollquestion)
> Poll question, E.g., Favorite 'TITLE' Character.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- recentVotes: [`PollVoteConnection`](API-Object-Connection#pollvoteconnection)
> Returns most recent votes on this poll, from latest to earliest.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- relatedPolls: [`PollsConnection`](API-Object-Connection#pollsconnection)
> Returns the list of related polls to this poll in random order.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- totalVotes: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total vote count on the poll across all answers.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- type: [`PollAnswerItemType!`](API-ENUM#pollansweritemtype)
> Entity Type of the poll answer item (Title/Name/Image).
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video

[Return to Top](#objects)


## PollAdminActivity
> Entity type to represent a poll admin activity on the poll.
### Fields
- action: [`PollAdminAction!`](API-ENUM#polladminaction)
> The actual action made on the poll (create/sync).
- actionTime: [`DateTime!`](API-Scalar#datetime)
> Time when the action was made on the poll.
- admin: [`UserProfile!`](API-Object#userprofile)
> Admin User who made the action on the poll.
- poll: [`Poll!`](API-Object#poll)
> The poll on which the action was made.

[Return to Top](#objects)


## PollAnswer
### Fields
- answerIndex: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Integer index of this answer in the poll. Defined by the poll author.
> Answer indices are not subject to ever change.
- description: [`Markdown`](API-Object#markdown)
> Optional description of the answer.
- item: [`AnswerItem!`](API-Object#answeritem)
- votePercentage: [`Float!`](API-SCALAR#builtin-graphql-scalars)
> Percentage of total votes on this answer.
- votes: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of votes for this answer.

[Return to Top](#objects)


## PollPrimaryImage
### Fields
- image: [`Image!`](API-Object#image)

[Return to Top](#objects)


## PollQuestion
### Fields
- originalText: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## PollVote
> Entity type to represent a vote on the poll.
### Fields
- answer: [`AnswerItem!`](API-Object#answeritem)
> The answer item of vote.
- answerIndex: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Integer index of this answer in the poll.
- poll: [`Poll!`](API-Object#poll)
> The poll on which the vote was made.
- user: [`UserProfile!`](API-Object#userprofile)
> User who voted on the poll.
- voteTime: [`DateTime!`](API-Scalar#datetime)
> Time when the vote was made on the poll.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## PrestigiousAwardSummary
### Fields
- awardNomination: [`AwardNomination!`](API-Object#awardnomination)
- nominations: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- wins: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## PrimaryProfession
### Fields
- category: [`CreditCategory!`](API-Object#creditcategory)
- profession: [`Profession`](API-Object#profession)

[Return to Top](#objects)


## PrimaryWatchOption
### Fields
- additionalWatchOptionsCount: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Number provided when there are multiple watch options
- watchOption: [`WatchOption!`](API-Object#watchoption)

[Return to Top](#objects)


## PrincipalCreditsForCategory
### Fields
- category: [`CreditCategory!`](API-Object#creditcategory)
> Category (e.g. 'Producer' or 'Actor')
- credits: [`[Credit!]!`](API-Object#credit)
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the category
- totalCredits: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of (principal and non-principal) credits in this category including uncredited credits

[Return to Top](#objects)


## PrincipalCreditsForGrouping
### Fields
- credits: [`[CreditV2!]!`](API-Object#creditv2)
> Returns credits within this grouping.
> 
> The API is optimized for retrieving principal credits with max-limit 30 (default 10 credits per grouping).
> For complete credit lists, please use the title.creditGroupings API.
> 
> Handles both TV series and standard credits with specialized logic. For episode based titles like 
> TV series, podcast etc. episode credits are consolidated to series level while preserving episode counts
> and consistent role details. Multiple character appearances are unified into single
> credit entries, with characters ordered by frequency and first appearance. Includes
> gap detection for optimal credit sequence display.
> 
> See TitleCreditsV2Sort for how credits are ordered.
- grouping: [`CreditGrouping!`](API-Object#creditgrouping)
> Credit Grouping details.
> Credit groupings are ordered according to a predefined sequence.
> Groupings not in the predefined list are sorted after all listed groupings.
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the grouping
- totalCredits: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of (principal and non-principal) credits in this grouping

[Return to Top](#objects)


## PrintedFormat
> A printed format, along with any attributes. For example, the BluRay version is 1080p.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Printed format as displayable property
- printedFormat: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The printed format

[Return to Top](#objects)


## PrintedFormats
> Printed formats for this title.
### Fields
- items: [`[PrintedFormat!]!`](API-Object#printedformat)
> The list of printed format items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of printed format items

[Return to Top](#objects)


## PrivacyDirectives
### Fields
- avlTcfString: [`String`](API-SCALAR#builtin-graphql-scalars)
> Encoded consent token using amazon vendor list.
- crossUseString: [`String`](API-SCALAR#builtin-graphql-scalars)
> Encoded token for data sharing and cross-use.
- directivesCookie: [`String!`](API-SCALAR#builtin-graphql-scalars)
> base64 encoded json representation of the privacy directives
> e.g. eyJkZWNpc2lvbiI6ICJBQ0NFUFRfQUxMIiwicHVycG9zZXMiOiBbMSwgMiwgM10sInZlbmRvcnMiOiBbMywgNSwgN119
>      Decoded: {"gvlTcfString":"ABCD","avlTcfString":"EFGH",etc}
- expirationDate: [`DateTime!`](API-Scalar#datetime)
> The time after which the privacy directives need to be refreshed.
- gvlTcfString: [`String`](API-SCALAR#builtin-graphql-scalars)
> Encoded IAB TCFv2 (Transparency and Consent Framework) token. Uses IAB global vendor list.
- purposes: [`[GranularDirective]`](API-Object#granulardirective)
> Granular purpose-level directives from customized privacy preferences
> If null, do not suppress any purposes
- vendors: [`[GranularDirective]`](API-Object#granulardirective)
> Granular vendor-level directives from customized privacy preferences
> If null, do not suppress any vendors

[Return to Top](#objects)


## PrivacyDirectivesOutput
### Fields
- directives: [`PrivacyDirectives`](API-Object#privacydirectives)
> Contains the privacy directives that must be enforced for the user
> May be empty, in which case there are no privacy directives to enforce.
> May also return null if privacy enforcement is not launched

[Return to Top](#objects)


## PrivacyPrompt
### Fields
- acceptButtonLabel: [`PrivacyPromptText!`](API-Object#privacyprompttext)
> Localized text for the accept button. Button sets PrivacyPromptAction in `respondToPrivacyPrompt` mutation
- customizeButtonLabel: [`PrivacyPromptText`](API-Object#privacyprompttext)
> Localized text for the customize button. If is null do not display button
- customizeUrl: [`URL!`](API-Scalar#url)
> A url from which the user can customize their associated privacy preferences.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the privacy prompt and its associated terms
- promptMarkdown: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Gives the localized markdown for this privacy prompt.
- rejectButtonLabel: [`PrivacyPromptText!`](API-Object#privacyprompttext)
> Localized text for the reject button. Button sets PrivacyPromptAction in `respondToPrivacyPrompt` mutation
- showPromptOnPageLoad: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether or not the prompt should be shown on page load.

[Return to Top](#objects)


[Return to Top](#objects)


## PrivacyPromptOutput
### Fields
- expirationDate: [`DateTime!`](API-Scalar#datetime)
> This is the time at which we should
> re-evaluate whether or not we should prompt the user
> Clients should consider this response to be stale
> after this time as an upper limit.
- privacyPrompt: [`PrivacyPrompt`](API-Object#privacyprompt)
> The consent requirement or empty if the requested consent type is not required
> for the given user

[Return to Top](#objects)


## PrivacyPromptText
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ProStatus
> ProStatus: contains related pro subscription information.
> 
> Note: the Pro subscription status is published via Pro subscription service,
> and may be out of sync with the customer's actual subscription
### Fields
- hasSubscription: [`Boolean`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Process
> A process used for the film, along with any attributes. For example, CinemaScope may have been used for the IMAX and
> IMAX3D versions.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Process as displayable property
- process: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The process

[Return to Top](#objects)


## Processes
> Processes for this title.
### Fields
- items: [`[Process!]!`](API-Object#process)
> The list of process items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of process items

[Return to Top](#objects)


## ProductionAnnouncement
> Official announcements related to a title
### Fields
- comment: [`ProductionAnnouncementComment`](API-Object#productionannouncementcomment)
- date: [`Date!`](API-Scalar#date)

[Return to Top](#objects)


## ProductionAnnouncementComment
> Additional information relating to a title's announcement (e.g. a press release link)
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ProductionBudget
### Fields
- budget: [`Money!`](API-Object#money)

[Return to Top](#objects)


## ProductionDate
### Fields
- attributes: [`[DisplayableAttribute]`](API-Object#displayableattribute)
> Additional attributes (e.g. 'live broadcast')
- endDate: [`DisplayableDate`](API-Object#displayabledate)
> Production end date
- startDate: [`DisplayableDate`](API-Object#displayabledate)
> Production start date

[Return to Top](#objects)


## ProductionStage
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Production stage text, e.g. 'In Development', 'Pre-Production', 'Released', etc.

[Return to Top](#objects)


## ProductionStatus
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Production status text, e.g. 'Filming', 'Development Unknown', 'Abandoned', etc.

[Return to Top](#objects)


## ProductionStatusDetails
### Fields
- announcements: [`[ProductionAnnouncement]`](API-Object#productionannouncement)
- currentProductionStage: [`ProductionStage!`](API-Object#productionstage)
- productionStatusHistory: [`[ProductionStatusHistory]`](API-Object#productionstatushistory)
- restriction: [`ProductionStatusHistoryRestriction`](API-Object#productionstatushistoryrestriction)

[Return to Top](#objects)


## ProductionStatusHistory
### Fields
- comment: [`ProductionStatusHistoryComment`](API-Object#productionstatushistorycomment)
> An optional user-displayable string providing additional information or
> context about the status (e.g., 'According to a June casting call, filming
> will commence in November 2006.')
- date: [`Date!`](API-Scalar#date)
> The date when the production status was updated
- stage: [`ProductionStage!`](API-Object#productionstage)
> Production stage corresponding to the status
- status: [`ProductionStatus!`](API-Object#productionstatus)
> Production status at a given point in time (excludes 'announced' statuses)

[Return to Top](#objects)


## ProductionStatusHistoryComment
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for the displayable comment
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The comment display text

[Return to Top](#objects)


## ProductionStatusHistoryRestriction
> Information about restrictions applied to production status
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## Profession
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The primary profession
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


## ProfessionCategory
> Each NameProfession belongs to a ProfessionCategory.
> For example, the Makeup Artist profession belongs to the “Makeup Department” ProfessionCategory.
> 
> All fields are marked as nullable in case of invalid graphlet cross-link - in practice these should never be null.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The profession category ID e.g. amzn1.imdb.professionCategory.1.2.3
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- linkedCreditCategory: [`CreditCategory`](API-Object#creditcategory)
> Details of the credit category mapped to profession category
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- listOrder: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The order to display this profession category when displaying a list of profession categories
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- text: [`DisplayableProfessionCategory`](API-Object#displayableprofessioncategory)
> Details of the Profession Category
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- traits: [`[String]`](API-SCALAR#builtin-graphql-scalars)
> The unordered set of traits associated with this profession category.
> Traits are intended to be used as functional categorization markers for applying business logic.
> 
> Current possible values:
> - `WORK_TYPE_CREDIT_TRAIT`. Profession categories that are typically credited on titles.
> - `WORK_TYPE_EMPLOYMENT_TRAIT`. Profession categories that are linked to employment roles (e.g. Executives).
> - `WORK_TYPE_REPRESENTATION_TRAIT`. Profession categories where the employed name represents clients (e.g. Talent Agents).
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## ProfessionCount
> Maps a number to a profession
### Fields
- profession: [`NameProfession!`](API-Object#nameprofession)
- totalCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ProfessionCountsSummary
### Fields
- displayableCounts: [`LocalizedString!`](API-Object#localizedstring)
> Display text associated with the map of profession counts
> e.g. "2 talent agents and 1 producer."
- professionCounts: [`[ProfessionCount!]!`](API-Object#professioncount)
> A list of professions mapped to the number of people (of that profession)
> that have viewed the  page

[Return to Top](#objects)


[Return to Top](#objects)


## PromotedVideoAd
### Fields
- adFeedbackUrl: [`URL`](API-Scalar#url)
> Ad feedback URL to be linked in the sponsored label of the ad
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The video id (viconst) associated with the Promoted Video Ad
- thirdPartyTrackers: [`ThirdPartyTrackers!`](API-Object#thirdpartytrackers)
> Third Party trackers as defined by the advertising customer
- video: [`Video!`](API-Object#video)
> The video object associated with the Promoted Video Ad
> Throws RESOURCE_NOT_FOUND if the associated video is not available

[Return to Top](#objects)


[Return to Top](#objects)


## PublicityArticle
### Fields
- authors: [`[Markdown]`](API-Object#markdown)
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- date: [`Date`](API-Scalar#date)
- displayableProperty: [`DisplayablePublicityListingProperty!`](API-Object#displayablepublicitylistingproperty)
> The publicity listing as a displayable property
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- publication: [`String`](API-SCALAR#builtin-graphql-scalars)
- reference: [`String`](API-SCALAR#builtin-graphql-scalars)
- region: [`DisplayableCountry`](API-Object#displayablecountry)
- title: [`PublicityListingTitleText`](API-Object#publicitylistingtitletext)

[Return to Top](#objects)


## PublicityCategoryWithListings
### Fields
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- publicityListings: [`PublicityListingConnection`](API-Object-Connection#publicitylistingconnection)

[Return to Top](#objects)


## PublicityInterview
### Fields
- authors: [`[Markdown]`](API-Object#markdown)
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- date: [`Date`](API-Scalar#date)
- displayableProperty: [`DisplayablePublicityListingProperty!`](API-Object#displayablepublicitylistingproperty)
> The publicity listing as a displayable property
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- publication: [`String`](API-SCALAR#builtin-graphql-scalars)
- reference: [`String`](API-SCALAR#builtin-graphql-scalars)
- region: [`DisplayableCountry`](API-Object#displayablecountry)
- title: [`PublicityListingTitleText`](API-Object#publicitylistingtitletext)

[Return to Top](#objects)


## PublicityListingCategory
> A category of publicity listings describing the nature of a subset of listings, e.g. 'Article'
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## PublicityListingTitleText
### Fields
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- text: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## PublicityListingType
### Fields
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
### Possible Types
- [`NameFilmBiography`](API-Object#namefilmbiography)
- [`NamePortrayal`](API-Object#nameportrayal)
- [`NamePrintBiography`](API-Object#nameprintbiography)
- [`PublicityArticle`](API-Object#publicityarticle)
- [`PublicityInterview`](API-Object#publicityinterview)
- [`PublicityMagazineCover`](API-Object#publicitymagazinecover)
- [`PublicityPictorial`](API-Object#publicitypictorial)

[Return to Top](#objects)


## PublicityMagazineCover
### Fields
- authors: [`[Markdown]`](API-Object#markdown)
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- date: [`Date`](API-Scalar#date)
- displayableProperty: [`DisplayablePublicityListingProperty!`](API-Object#displayablepublicitylistingproperty)
> The publicity listing as a displayable property
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- publication: [`String`](API-SCALAR#builtin-graphql-scalars)
- reference: [`String`](API-SCALAR#builtin-graphql-scalars)
- region: [`DisplayableCountry`](API-Object#displayablecountry)
- title: [`PublicityListingTitleText`](API-Object#publicitylistingtitletext)

[Return to Top](#objects)


## PublicityPictorial
### Fields
- authors: [`[Markdown]`](API-Object#markdown)
- category: [`PublicityListingCategory!`](API-Object#publicitylistingcategory)
- date: [`Date`](API-Scalar#date)
- displayableProperty: [`DisplayablePublicityListingProperty!`](API-Object#displayablepublicitylistingproperty)
> The publicity listing as a displayable property
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- publication: [`String`](API-SCALAR#builtin-graphql-scalars)
- reference: [`String`](API-SCALAR#builtin-graphql-scalars)
- region: [`DisplayableCountry`](API-Object#displayablecountry)
- title: [`PublicityListingTitleText`](API-Object#publicitylistingtitletext)

[Return to Top](#objects)


## PushNotificationUserSettings
> Push notification metadata for an authenticated user.
### Fields
- pushNotificationUserId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Push notification ID for the authenticated user.

[Return to Top](#objects)


## QueryStubs
### Fields
- matrix: [`Title`](API-Object#title)

[Return to Top](#objects)


## RadioGroupFieldConstraints
> Defines standard form constraints for a radio group type of input.
### Fields
- isRequired: [`BooleanValidationConstraint`](API-Object-Constraint#booleanvalidationconstraint)
> Specifies if the customer must select an option in the radio group

[Return to Top](#objects)


## RankChange
### Fields
- changeDirection: [`RankChangeDirection!`](API-ENUM#rankchangedirection)
> Indicates whether the current rank is better (UP), worse (DOWN), or unchanged (FLAT) from the previous rank
- difference: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> A non-negative integer indicating the difference between the current and the previous ranks

[Return to Top](#objects)


## RankedLifetimeBoxOfficeGross
> The lifetime gross for the title within the relevant area.
### Fields
- boxOfficeAreaType: [`BoxOfficeAreaType!`](API-Object#boxofficeareatype)
> The BoxOfficeAreaType the gross is related to.
- rank: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The all-time rank for the title.
- total: [`Money!`](API-Object#money)
> The total amount the title made at the box office.

[Return to Top](#objects)


[Return to Top](#objects)


## Rating
### Fields
- date: [`DateTime!`](API-Scalar#datetime)
- value: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## RatingsBody
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The ratings body code.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the rating body.

[Return to Top](#objects)


[Return to Top](#objects)


## RatingsExportDetail
### Fields
- expiresOn: [`DateTime`](API-Scalar#datetime)
> The date when the export becomes unavailable.
> After this date, the export will no longer be returned by the backend.
- exportType: [`ExportType!`](API-ENUM#exporttype)
- resultUrl: [`URL`](API-Scalar#url)
- startedOn: [`DateTime!`](API-Scalar#datetime)
- status: [`ExportStatus!`](API-Object#exportstatus)
- totalExportedObjects: [`Int`](API-SCALAR#builtin-graphql-scalars)
> number of objects in the export

[Return to Top](#objects)


## RatingsPrivacy
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the ratings privacy setting
- setting: [`RatingsPrivacySetting!`](API-ENUM#ratingsprivacysetting)
> The ratings privacy setting.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Localized string value of ratings privacy setting.

[Return to Top](#objects)


## RatingsResult
### Fields
- title: [`Title!`](API-Object#title)
- userRating: [`Rating`](API-Object#rating)
> Retrieve user's rating data for the associated title. A null value is supported here
> in case a rating does not exist.
> Error cases:
> - Throws FORBIDDEN if requesting user is not authorized to view this rating
> This field intentionally mirrors Title.userRating's behavior to maintain
> consistency across the API. While the same information could be accessed via
> title.userRating, this field provides better performance when retrieving multiple ratings

[Return to Top](#objects)


## RatingsSummary
### Fields
- aggregateRating: [`Float`](API-SCALAR#builtin-graphql-scalars)
- notificationText: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Optional notification text to be displayed about ratings summary.
> Notification language will default to English for now
- topRanking: [`TopRanking`](API-Object#topranking)
- voteCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## RatingsSummaryByCountry
### Fields
- aggregate: [`Float!`](API-SCALAR#builtin-graphql-scalars)
- country: [`Country!`](API-ENUM#country)
- displayText: [`LocalizedString!`](API-Object#localizedstring)
> Defaults to English for now
- voteCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Reaction
> Defines the base Reaction type, holding a description and ID
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Obfuscated identifier for the localized reaction
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the display text
- reactionId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique, readable identifier for the reaction
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> User-visible description of the reaction

[Return to Top](#objects)


## ReactionSummary
> Holds a reaction and its current count
### Fields
- count: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Current reaction count
- displayCount: [`LocalizedString!`](API-Object#localizedstring)
> Count used for display purposes, utilizes truncation. For example '3200' will be truncated to '3.2k'
- reaction: [`Reaction!`](API-Object#reaction)
> The entity reaction

[Return to Top](#objects)


## ReactionSummaryGroup
> Defines a group of reactions
### Fields
- aggregateCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Sum of all reaction counts in the group
- displayCount: [`LocalizedString!`](API-Object#localizedstring)
> Count used for display purposes, utilizes truncation. For example '3200' will be truncated to '3.2k'
- groupId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the group.
- reactionSummaries: [`[ReactionSummary!]!`](API-Object#reactionsummary)
> List of reactions in the group, and their individual counts
- selectionType: [`ReactionsGroupSelectionType!`](API-ENUM#reactionsgroupselectiontype)
> Denotes if a given ReactionsGroup should allow a SINGLE reaction to be selected, or MULTIPLE

[Return to Top](#objects)


## ReactionsSummary
> Defines list of Reaction Summary Groups
### Fields
- reactionSummaryGroups: [`[ReactionSummaryGroup!]!`](API-Object#reactionsummarygroup)
> Array of multiple groups of reactions
> Sorted by aggregate count, descending
> Groups each set of reactions, defines how many reactions can be selected from
> the group at a time, and provides an aggregate count for all reactions in the group

[Return to Top](#objects)


## RecentlyViewedItem
### Possible Types
- [`Company`](API-Object#company)
- [`Name`](API-Object#name)
- [`Title`](API-Object#title)

[Return to Top](#objects)


## RecentlyViewedStatistics
> Recent page view statistics for a given Pro claimed name page,
> including a more detailed breakdown if available
### Fields
- professionCountsSummary: [`ProfessionCountsSummary`](API-Object#professioncountssummary)
> Summary of profession counts of people who viewed the page
- uniquePageViewCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number of unique customers who viewed the page

[Return to Top](#objects)


## RecommendationExplanation
### Fields
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


## RedirectLink
### Fields
- label: [`LocalizedString!`](API-Object#localizedstring)
> The text to display for the link
- url: [`URL!`](API-Scalar#url)
> The URL to redirect to

[Return to Top](#objects)


## RefTag
### Fields
- ep13nReftag: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


## RelatedNews
> Details of news items related to a particular article
### Fields
- entity: [`NewsEntity!`](API-Object#newsentity)
> Entity of the title, name, or company mentioned in the input article
- items: [`[News!]!`](API-Object#news)
> List of most recent items about the entity

[Return to Top](#objects)


## RelationName
### Fields
- displayableProperty: [`DisplayableRelationNameProperty!`](API-Object#displayablerelationnameproperty)
> Relative displayable property as Markdown
- name: [`Name`](API-Object#name)
> Name association to the relative if the relative has an IMDb Name that is known
- nameText: [`String`](API-SCALAR#builtin-graphql-scalars)
> Display name text as plain text

[Return to Top](#objects)


## ReleaseDate
### Fields
- attributes: [`[DisplayableAttribute]`](API-Object#displayableattribute)
> Additional attributes
- country: [`LocalizedDisplayableCountry`](API-Object#localizeddisplayablecountry)
- day: [`Int`](API-SCALAR#builtin-graphql-scalars)
- displayableProperty: [`DisplayableTitleReleaseDateProperty!`](API-Object#displayabletitlereleasedateproperty)
> The release date displayable property
- month: [`Int`](API-SCALAR#builtin-graphql-scalars)
- restriction: [`ReleaseDateRestriction`](API-Object#releasedaterestriction)
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ReleaseDateRestriction
> Information about restrictions applied to release date
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.

[Return to Top](#objects)


## RepresentationRelationshipType
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An obfuscated persistent id to uniquely identify this data
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- relationshipTypeId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A non-localized, somewhat human readable string representing this relationship
> type
> 
> Intended to support filtering or search behavior where we need a unique
> way to represent this relationship type
> 
> Example: 'talentAgent'
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text for this relationship type - 'Talent Agent'

[Return to Top](#objects)


## RestrictionExplanation
> Restriction explanations
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Explanation id
- reason: [`ContentRestrictionReason!`](API-ENUM#contentrestrictionreason)
> Restriction reason for which explanation is about.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A human readable text string, intended to provide details of what is being
> restricted e.g. Cast is limited to 5 for in-development titles.

[Return to Top](#objects)


## Resume
> All fields under this type are considered self-verified. This means that we accept the Pro customer's submission for
>   their own name page at face value and display it on their page without any guarantees of its validity.
### Fields
- additionalAwards: [`SelfVerifiedAwardConnection`](API-Object-Connection#selfverifiedawardconnection)
> Self verified additional awards for this name.
- additionalCreditCategories: [`ResumeAdditionalCreditsCategories`](API-Object#resumeadditionalcreditscategories)
> Self verified additional credits data for this name.
- additionalResumeInfo: [`AdditionalResumeInfoConnection`](API-Object-Connection#additionalresumeinfoconnection)
> Self verified additional resume sections for this name.
- education: [`SelfVerifiedEducationConnection`](API-Object-Connection#selfverifiededucationconnection)
> Self verified training history data for this name.
- performerProfile: [`[ResumeDataItem]`](API-Object#resumedataitem)
> Self verified performer profile data for this name.
- personalDetails: [`[ResumeDataItem]`](API-Object#resumedataitem)
> Self verified personal details data for this name.
- professionalBackground: [`[ResumeDataItem]`](API-Object#resumedataitem)
> Self verified profession background data for this name.
- references: [`SelfVerifiedReferenceConnection`](API-Object-Connection#selfverifiedreferenceconnection)
> Self verified references for this name.
- skills: [`[ResumeDataItem]`](API-Object#resumedataitem)
> Self verified skills data for this name.
- training: [`SelfVerifiedTrainingConnection`](API-Object-Connection#selfverifiedtrainingconnection)
> Self verified training history data for this name.

[Return to Top](#objects)


## ResumeAdditionalCreditsCategories
### Fields
- categories: [`[ResumeAdditionalCreditsCategory!]!`](API-Object#resumeadditionalcreditscategory)
> A list of categories for additional credits on a name page.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of categories returned.

[Return to Top](#objects)


## ResumeAdditionalCreditsCategory
> These categories differ from normal credit categories and are specific to the
>   unvetted additional credits pro customers can add to their resume.
### Fields
- credits: [`[AdditionalCreditItem!]!`](API-Object#additionalcredititem)
> A list of credits belonging to this category.
> 
> Ordered by ascending contribution date.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique identifier for the credit category.
- title: [`LocalizedString!`](API-Object#localizedstring)
> The displayable title for the category.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of credits in this category.

[Return to Top](#objects)


## ResumeDataItem
### Fields
- label: [`LocalizedString!`](API-Object#localizedstring)
> The label for the data item.
- values: [`[LocalizedString]`](API-Object#localizedstring)
> The value for the data item.

[Return to Top](#objects)


[Return to Top](#objects)


## RetrieveAccountDataOutput
### Fields
- fileMetadata: [`[FileMetadata!]!`](API-Object#filemetadata)
> Returns the file metadata for the requested data. Will return one file.
- message: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
- success: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- title: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)

[Return to Top](#objects)


## Review
> Cacheable except when query includes correctionLink and/or deletionLink fields.
### Fields
- author: [`UserProfile`](API-Object#userprofile)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- authorRating: [`Int`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- correctionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the Contribute Site link for the requesting user to edit the review if they authored it.
> Returns null if the requesting user did not author the review.
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- deletionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the Contribute Site link for the requesting user to delete the review if they authored it.
> Returns null if the requesting user did not author the review.
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- helpfulness: [`ReviewHelpfulness`](API-Object#reviewhelpfulness)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- language: [`Language`](API-Scalar#language)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- reportingLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the review reporting link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- spoiler: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- submissionDate: [`Date`](API-Scalar#date)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- summary: [`ReviewSummary`](API-Object#reviewsummary)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- text: [`ReviewText`](API-Object#reviewtext)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- title: [`Title`](API-Object#title)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video

[Return to Top](#objects)


## ReviewHelpfulness
### Fields
- downVotes: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- score: [`Float!`](API-SCALAR#builtin-graphql-scalars)
- upVotes: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ReviewSummary
### Fields
- originalText: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## ReviewText
### Fields
- originalText: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## Runtime
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- country: [`DisplayableCountry`](API-Object#displayablecountry)
- displayableProperty: [`DisplayableTitleRuntimeProperty!`](API-Object#displayabletitleruntimeproperty)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- seconds: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Salary
### Fields
- amount: [`Money`](API-Object#money)
- attributes: [`[DisplayableAttribute]`](API-Object#displayableattribute)
> The attributes/qualifiers of that salary
- displayableProperty: [`DisplayableSalaryProperty!`](API-Object#displayablesalaryproperty)
> The salary as a displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- title: [`Title!`](API-Object#title)
> The title for which this salary applies.

[Return to Top](#objects)


## SavedSearchFilter
### Fields
- createdTimestamp: [`DateTime!`](API-Scalar#datetime)
> The time when the filter was created
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the saved filter
- saveId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Generated field, this will be unique under the same user and filter type.
- type: [`SavedSearchFilterType!`](API-ENUM#savedsearchfiltertype)
> The domain the filter applies to, such as Names, Titles etc.
> The types available are defined in SavedSearchFilterType
- updatedTimestamp: [`DateTime!`](API-Scalar#datetime)
> The time when the filter was last updated
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Url of the filter

## ScreeningDateTime
> Date and time of a screening.
> The screening time will be in the timezone of the Cinema.
### Fields
- dateTime: [`DateTime!`](API-Scalar#datetime)
> DateTime of the screening in ISO 8601 format.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this ScreeningDateTime.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the display text for the time of the screening.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the time of the screening.

[Return to Top](#objects)


## SearchAwardCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Search-specific identifier for the award category for use in search filtering.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the display text returned for the award category
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Localized displayable name for the award category.

[Return to Top](#objects)


## SearchAwardEvent
### Fields
- awardCategories: [`[SearchAwardCategory]`](API-Object#searchawardcategory)
> A selection of award categories specific to this event to be displayed as additional search filtering options.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The event const. For example, `ev0000003` is the id for Oscars.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the display text returned for the event
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Localized displayable name for the event.

[Return to Top](#objects)


## SearchAwardEventOptions
### Fields
- events: [`[SearchAwardEvent!]!`](API-Object#searchawardevent)
> Collection of events and specific award categories to display as options for search.

[Return to Top](#objects)


## SearchFacet
### Fields
- filterId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The value which can be used in a search constraint
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A globally unique identifier for this facet
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The count of entities associated with this facet

[Return to Top](#objects)


## SearchMetadata
### Fields
- advancedSearchAwardOptions: [`SearchAwardEventOptions!`](API-Object#searchawardeventoptions)
> Curated list of award events and categories to use as filters for advanced search.

[Return to Top](#objects)


## SeasonValueDisplayableProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## SectionCallToAction
### Fields
- action: [`ActionLink!`](API-Object#actionlink)
> Contains the action link data
- resultId: [`ResultID!`](API-Scalar#resultid)
> An identifier for the returned result of a CTA.
> A CTA will have multiple potential results, with each result having its own identifier.
> This value is only unique within the CTA. It is not globally unique.
> The resultId can be used as resultOverride input argument to specify a specific result
> should be returned for the requested CTA.
- sectionContent: [`CallToActionText`](API-Object#calltoactiontext)
> Provides the secondary localized text for a CTA.
- sectionTitle: [`CallToActionText`](API-Object#calltoactiontext)
> Provides the primary localized text for a CTA.

[Return to Top](#objects)


## SelectFieldConstraints
> Defines standard form constraints for a select / dropdown type of input,
### Fields
- isRequired: [`BooleanValidationConstraint`](API-Object-Constraint#booleanvalidationconstraint)
> Specifies if the customer must select an option in the dropdown/select menu

[Return to Top](#objects)


## SelfVerified
### Fields
- isSelfVerified: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Returns true if the item has been verified by the name owner

[Return to Top](#objects)


## SelfVerifiedAward
### Fields
- awardTitle: [`LocalizedString`](API-Object#localizedstring)
> The title of the award.
- details: [`LocalizedString`](API-Object#localizedstring)
> Additional details about the award.
- event: [`LocalizedString`](API-Object#localizedstring)
> The name of the event for the award.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A unique identifier for a resume self-verified award.
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The year in which the award was received.

[Return to Top](#objects)


## SelfVerifiedEducation
### Fields
- degree: [`LocalizedString`](API-Object#localizedstring)
> The degree that the person received.
- details: [`LocalizedString`](API-Object#localizedstring)
> Additional details about their education.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A unique identifier for the resume education item.
- location: [`LocalizedString`](API-Object#localizedstring)
> The location of the school
- school: [`LocalizedString`](API-Object#localizedstring)
> The name of the school.
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The year in which they completed their education.

[Return to Top](#objects)


## SelfVerifiedNameAttribute
### Fields
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of individual values (different than values length, if it is constrained by 'limit' argument)
- values: [`[SelfVerifiedNameAttributeValue!]!`](API-Object#selfverifiednameattributevalue)
> The individual values matching input arguments (e.g. 'limit')

[Return to Top](#objects)


## SelfVerifiedNameAttributeMetadata
### Fields
- allowFreeFormText: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether this attribute allows free-form text value
- limit: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The maximum number of values a customer can have for this attribute. A null value means no limit
- validValues: [`[SelfVerifiedNameAttributeValue]`](API-Object#selfverifiednameattributevalue)
> All valid values for this attribute

[Return to Top](#objects)


## SelfVerifiedNameAttributeValue
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## SelfVerifiedNameAward
### Fields
- details: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
> Any additional details of the award
- event: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique ID of this award item
- name: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- year: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## SelfVerifiedNameCredit
### Fields
- companyOrDirector: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique ID of this credit item
- projectTitle: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- roleOrPosition: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
- type: [`SelfVerifiedNameCreditType!`](API-Object#selfverifiednamecredittype)

[Return to Top](#objects)


## SelfVerifiedNameCreditMetadata
### Fields
- creditTypes: [`[SelfVerifiedNameCreditType!]!`](API-Object#selfverifiednamecredittype)
> All credit types
- limit: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The maximum number of credits a customer can have for each credit type

[Return to Top](#objects)


## SelfVerifiedNameCreditType
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## SelfVerifiedNameCreditTypeWithCredits
### Fields
- creditType: [`SelfVerifiedNameCreditType!`](API-Object#selfverifiednamecredittype)
- credits: [`SelfVerifiedNameCreditConnection`](API-Object-Connection#selfverifiednamecreditconnection)

[Return to Top](#objects)


## SelfVerifiedNameData
### Fields
- accents: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's accents
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- agePlayingRange: [`AgePlayingRange`](API-Object#ageplayingrange)
> The age range of characters that the person can play
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- athleticSkills: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's athletic skills
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- awards: [`SelfVerifiedNameAwardConnection`](API-Object-Connection#selfverifiednameawardconnection)
> The person's self-verified awards
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- blog: [`BlogLink`](API-Object#bloglink)
> Link for the person's blog
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- creditTypes: [`[SelfVerifiedNameCreditTypeWithCredits]`](API-Object#selfverifiednamecredittypewithcredits)
> The person's self-verified credits grouped by credit types
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- danceSkills: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The types of the person's dance skills
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- educationalHistory: [`SelfVerifiedNameEducationalHistoryConnection`](API-Object-Connection#selfverifiednameeducationalhistoryconnection)
> The person's educational history
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- ethnicAppearances: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's ethnic appearances, i.e. ethnicities the person appears to be in
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- eyeColor: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
> The person's eye color
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- guildAffiliationVisibilities: [`GuildAffiliationVisibilitiesConnection`](API-Object-Connection#guildaffiliationvisibilitiesconnection)
> The person's guild affiliation visibilities
- guildAffiliations: [`GuildAffiliationsConnection`](API-Object-Connection#guildaffiliationsconnection)
> The person's guild affiliations
- guildStatus: [`GuildStatus`](API-Object#guildstatus)
> The person's guild status
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- hairColor: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
> The person's hair color
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- hairLength: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
> The person's hair length
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- hasValidPassport: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> True if the person has valid passport
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- isWillingToWorkUnpaid: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> True if the person is willing to work unpaid
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- jobCategories: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's self-verified job categories
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- jobTitles: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's job titles
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- musicalInstruments: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> Musical instruments that the person can play
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- performerSkills: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's performer skills
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- personalLocations: [`NamePersonalLocations`](API-Object#namepersonallocations)
> The person's personal locations
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- physique: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
> The person's physique
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- primaryCitizenship: [`LocalizedDisplayableCountry`](API-Object#localizeddisplayablecountry)
> The person's primary citizenship
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- references: [`SelfVerifiedNameReferenceConnection`](API-Object-Connection#selfverifiednamereferenceconnection)
> The person's references from other people
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- resumeCustomSections: [`SelfVerifiedResumeCustomSectionConnection`](API-Object-Connection#selfverifiedresumecustomsectionconnection)
> The person's custom sections in resume
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- resumeDetails: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
> The person's additional resume details
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- spokenLanguages: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> Languages that the person can speak
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- trainings: [`SelfVerifiedNameTrainingConnection`](API-Object-Connection#selfverifiednametrainingconnection)
> The person's training experiences
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- twitter: [`TwitterLink`](API-Object#twitterlink)
> Link for the person's twitter
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- uniqueTraits: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's unique traits
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- voiceTypes: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The person's voice types
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- weight: [`NameWeight`](API-Object#nameweight)
> The person's weight
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- workAuthorizationCountries: [`WorkAuthorizationCountries`](API-Object#workauthorizationcountries)
> The person's work authorization information in countries
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)
- workHistoryCreditTypes: [`SelfVerifiedNameAttribute`](API-Object#selfverifiednameattribute)
> The credit types the person has ever worked as
> 
> Throws UNAUTHENTICATED if not logged in
> \@entitlement(PRO_ANY_TIER)

[Return to Top](#objects)


## SelfVerifiedNameEducation
### Fields
- degree: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- details: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique ID of this education item
- location: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- school: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- year: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## SelfVerifiedNameMetadata
> Metadata for some self-verified name data attributes
### Fields
- accent: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- athleticSkill: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- award: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- credit: [`SelfVerifiedNameCreditMetadata`](API-Object#selfverifiednamecreditmetadata)
- danceSkill: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- educationalHistory: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- ethnicAppearance: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- eyeColor: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- guildAffiliation: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- hairColor: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- hairLength: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- jobCategory: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- jobTitle: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- musicalInstrument: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- performerSkill: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- personalLocation: [`NamePersonalLocationMetadata`](API-Object#namepersonallocationmetadata)
- physique: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- primaryCitizenship: [`CountryAttributeMetadata`](API-Object#countryattributemetadata)
- reference: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- resumeCustomSection: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- spokenLanguage: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- training: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- uniqueTrait: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- voiceType: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)
- workAuthorizationCountry: [`CountryAttributeMetadata`](API-Object#countryattributemetadata)
- workHistoryCreditType: [`SelfVerifiedNameAttributeMetadata`](API-Object#selfverifiednameattributemetadata)

[Return to Top](#objects)


## SelfVerifiedNameReference
### Fields
- contactInfo: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique ID of this reference item
- name: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- relationship: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)

[Return to Top](#objects)


## SelfVerifiedNameTraining
### Fields
- details: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique ID of this training item
- instructor: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- location: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- school: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- type: [`SelfVerifiedNameAttributeValue`](API-Object#selfverifiednameattributevalue)
- year: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## SelfVerifiedReference
### Fields
- contact: [`LocalizedString`](API-Object#localizedstring)
> A contact value for this reference, can be a phone number, email address, etc.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A unique identifier for this reference item.
- name: [`LocalizedString`](API-Object#localizedstring)
> The name of their reference.
- relationship: [`LocalizedString`](API-Object#localizedstring)
> Their relationship to this reference.

[Return to Top](#objects)


## SelfVerifiedResumeCustomSection
### Fields
- body: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The unique ID of this custom section item
- title: [`SelfVerifiedNameAttributeValue!`](API-Object#selfverifiednameattributevalue)

[Return to Top](#objects)


## SelfVerifiedTraining
### Fields
- details: [`LocalizedString`](API-Object#localizedstring)
> Additional details about the training.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A unique identifier for this resume training item.
- instructor: [`LocalizedString`](API-Object#localizedstring)
> The name of the person who instructed them.
- location: [`LocalizedString`](API-Object#localizedstring)
> The location of the school.
- school: [`LocalizedString`](API-Object#localizedstring)
> The name of the school or place where they received training.
- training: [`LocalizedString`](API-Object#localizedstring)
> The type of training they received.
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The year in which they completed the training.

[Return to Top](#objects)


## Series
### Fields
- displayableEpisodeNumber: [`DisplayableEpisodeNumber!`](API-Object#displayableepisodenumber)
- nextEpisode: [`Title`](API-Object#title)
> The next episode of this series, if there is one
- previousEpisode: [`Title`](API-Object#title)
> The previous episode of this series, if there is one
- series: [`Title!`](API-Object#title)

[Return to Top](#objects)


## SeriesCreditAttribute
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque unique identifier for the displayable SeriesCreditAttribute.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of episodes this attribute appears on

[Return to Top](#objects)


## SeverityLevel
> The severity level of a particular title, together with the number of users
> who voted for this level of severity.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Severity ID
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Severity text, e.g. 'Mild', 'Moderate', 'Severe'
- voteType: [`SeverityVote!`](API-ENUM#severityvote)
> The SeverityVote type used in voteForSeverityTitleParentGuide mutation
- votedFor: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The number of users who voted for this level of severity

[Return to Top](#objects)


## SharedCreditCategorySummary
> Count for a CreditCategory, used to fiter the name connections data
### Fields
- creditCategory: [`CreditCategory!`](API-Object#creditcategory)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Number of shared names connections for this Credit Category

[Return to Top](#objects)


## SharedNameItem
> A shared name item containing all the data related to mutual nmconst
### Fields
- mutualName: [`Name!`](API-Object#name)
> The name of the mutual nmconst
- sharedTitlesWithNameInput: [`[SharedTitle!]!`](API-Object#sharedtitle)
> Bounded list of titles shared between the input and mutual nmconsts.
> The default number of titles returned is 2.
> The titles are returned in the default order (ie. matching tango).
- sharedTitlesWithNamePage: [`[SharedTitle!]!`](API-Object#sharedtitle)
> Bounded list of titles shared between the parent and mutual nmconsts.
> The default number of titles returned is 2.
> The titles are returned in the default order (ie. matching tango).
- totalSharedTitlesWithNameInput: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of shared titles between the input and mutual nmconsts
- totalSharedTitlesWithNamePage: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of shared titles between the parent and mutual nmconsts.

[Return to Top](#objects)


[Return to Top](#objects)


## SharedNamesResult
### Fields
- sharedCreditCategorySummary: [`[SharedCreditCategorySummary]`](API-Object#sharedcreditcategorysummary)
- sharedNames: [`SharedNamesConnection`](API-Object-Connection#sharednamesconnection)
> A connection of shared names
- statusMessage: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Null if customer has connections, otherwise contains messaging for customer.

[Return to Top](#objects)


## SharedNamesSummary
### Fields
- inNetwork: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether or not the current user is in the same network as this name.
- summaryText: [`LocalizedString`](API-Object#localizedstring)
> Displayable text for the connections summary. Is null if there are no shared connections.
> 
> ex. "In your network" or "7 shared connections"
- totalSharedConnections: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of shared connection the current user has with this name.

[Return to Top](#objects)


## SharedTitle
### Fields
- nameInputCreditedJobCategories: [`[CreditCategory!]!`](API-Object#creditcategory)
> The job categories the input name is credited with on this title.
> Results are sorted with the acting credit always first, followed by the default crew credit sort order.
- namePageCreditedJobCategories: [`[CreditCategory!]!`](API-Object#creditcategory)
> The job categories the name page is credited with on this title.
> Results are sorted with the acting credit always first, followed by the default crew credit sort order.
- title: [`Title!`](API-Object#title)
> The title that is shared between two name pages

[Return to Top](#objects)


[Return to Top](#objects)


## Showtime
> A single showtime for a title at a particular cinema.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this showtime.
- primaryTicketing: [`ShowtimeTicketing`](API-Object#showtimeticketing)
> The primary ticketing information for this showtime.
> A null `ticketing` value indicates that there is no ticketing information available.
- screeningStart: [`ScreeningDateTime!`](API-Object#screeningdatetime)
> Date and time of the screening.
- screeningType: [`ShowtimeScreeningType!`](API-Object#showtimescreeningtype)
> The screening type of this showing (e.g., standard, 3D, IMAX).

[Return to Top](#objects)


## ShowtimeScreeningType
> The type of showtime screening with displayable text.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this showtime screening type.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the showtime screening type display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Localized text indicating the showtime screening type.

[Return to Top](#objects)


## ShowtimeTicketing
> Ticketing information for a showtime.
### Fields
- link: [`URL!`](API-Scalar#url)
> URL for purchasing tickets for this showtime.

[Return to Top](#objects)


## ShowtimesByScreeningType
> List of showtimes for this screening type and title at this cinema.
### Fields
- screeningType: [`ShowtimeScreeningType!`](API-Object#showtimescreeningtype)
> The screening type of the showtimes contained in this object (e.g., standard, 3D, IMAX).
- showtimes: [`[Showtime!]!`](API-Object#showtime)
> List of showtimes for this screening type and title at this cinema.
> Ordered by ascending date time of the showtime/screening.
> If no limit is provided, all showtimes will be provided for this Title/Cinema and date range.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## SignInOption
### Fields
- redirectURL: [`URL!`](API-Scalar#url)
> Redirect URL for the sign in option
- type: [`AuthProviderType!`](API-ENUM#authprovidertype)
> Type of authentication provider

[Return to Top](#objects)


[Return to Top](#objects)


## SignInOptionRedirectURLOutput
### Fields
- signInOption: [`SignInOption!`](API-Object#signinoption)
> Option for a user to sign in through IMDb or a Third Party Provider based on association handle provided in input

[Return to Top](#objects)


[Return to Top](#objects)


## SignInOptionsRedirectURLsOutput
### Fields
- signInOptions: [`[SignInOption!]!`](API-Object#signinoption)
> Options for a user to sign in through IMDb or a Third Party Provider

[Return to Top](#objects)


[Return to Top](#objects)


## SoundMix
> A sound mix, along with any attributes. For example, we could have a DTS sound that used an RCA sound system.
### Fields
- attributes: [`[DisplayableAttribute!]!`](API-Object#displayableattribute)
- displayableProperty: [`DisplayableTechnicalSpecificationProperty!`](API-Object#displayabletechnicalspecificationproperty)
> Sound mix as displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An ID for this sound mix, suitable for use in URLs
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text for this sound mix

[Return to Top](#objects)


## SoundMixes
> Sound mixes for this title.
### Fields
- items: [`[SoundMix!]!`](API-Object#soundmix)
> The list of sound mix items
- restriction: [`TechnicalSpecificationsRestriction`](API-Object#technicalspecificationsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of sound mix items

[Return to Top](#objects)


## SoundtrackRestriction
> Restriction information applied to Soundtracks
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## Source
> Image source details, including attribution requirements.
### Fields
- attributionUrl: [`String`](API-SCALAR#builtin-graphql-scalars)
> Link provided by the image source, if required by the license
- banner: [`Banner`](API-Object#banner)
> Attribution banner image, if required by the license
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The image source ID
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> Displayable text for the image source, if required by the license

[Return to Top](#objects)


## SpokenLanguage
### Fields
- displayableProperty: [`DisplayableTitleSpokenLanguageProperty!`](API-Object#displayabletitlespokenlanguageproperty)
> Spoken language as displayable property.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The language code - either an ISO 639 code or an internally defined code if no ISO code exists for the language.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Display text for the language (e.g. 'English').

[Return to Top](#objects)


## SpokenLanguages
### Fields
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> DEPRECATED - DO NOT USE
- spokenLanguages: [`[SpokenLanguage!]!`](API-Object#spokenlanguage)

[Return to Top](#objects)


## SpouseAttributes
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The spouse attribute
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the localized text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The localized text

[Return to Top](#objects)


## SpouseName
### Fields
- asMarkdown: [`Markdown!`](API-Object#markdown)
> Display name text as plain text, or nmconst link if person is an IMDb name
- name: [`Name`](API-Object#name)
> Name association to the spouse if the spouse has an IMDb Name that is known

[Return to Top](#objects)


## StaffStatus
> StaffStatus: contains related staff information
### Fields
- category: [`StaffCategory!`](API-ENUM#staffcategory)

[Return to Top](#objects)


## StreamingTitle
### Fields
- refTag: [`String!`](API-SCALAR#builtin-graphql-scalars)
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


## StreamingTitles
### Fields
- provider: [`WatchProvider`](API-Object#watchprovider)
> The place where a customer can stream the given titles; for example, "primeVideo".
>   
> Please note given the federated nature of this API there is a chance that this value may be null;
> in those cases you should assume that the returned titles should not be displayed to customers.
- titles: [`StreamingTitleConnection`](API-Object-Connection#streamingtitleconnection)
> Returns a paginated view of the titles that are currently streaming on the provider. Again, if the above
> provider is requested and null, then these probably should not be shown to customers.

[Return to Top](#objects)


[Return to Top](#objects)


## SuggestionSearchItem
### Fields
- constId: [`ID`](API-SCALAR#builtin-graphql-scalars)
- displayLabels: [`DisplayLabels`](API-Object#displaylabels)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- image: [`MediaServiceImage`](API-Object#mediaserviceimage)
- rank: [`Int`](API-SCALAR#builtin-graphql-scalars)
- refTagFragment: [`String`](API-SCALAR#builtin-graphql-scalars)
> Partial ref tag suffix for overrides.
> Ex: 'gnr_act' could be used to represent the Action genre override,
> which would then be used to generate a full ref tag such as 'andp_srch_sg_gnr_act'.
- releaseYear: [`YearRange`](API-Object#yearrange)
- titleTypeId: [`String`](API-SCALAR#builtin-graphql-scalars)
- topVideos: [`[VideoMedia]`](API-Object#videomedia)
- url: [`String`](API-SCALAR#builtin-graphql-scalars)
> Url path of the IMDb destination page
- videoCount: [`Int`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## SymphonyArgument
### Fields
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
- value: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## SymphonyMetadata
### Fields
- contentId: [`ID`](API-SCALAR#builtin-graphql-scalars)
- creativeId: [`ID`](API-SCALAR#builtin-graphql-scalars)
- multiSlotGroupName: [`String`](API-SCALAR#builtin-graphql-scalars)
> The name of the multi-slot optimization group name. Null if it is not part of an MSO group
- multiSlotOrder: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The order of the slot in it's multi-slot group. Null if it is not part of an MSO group
- placementId: [`ID`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


## SymphonyPlacement
### Fields
- componentArguments: [`[SymphonyArgument!]!`](API-Object#symphonyargument)
> The key-value pair arguments defined in the symphony component/creative
- componentMetadata: [`SymphonyMetadata`](API-Object#symphonymetadata)
> The metadata of the Symphony placement.
- componentName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the widget
- slot: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the slot
> eg. "center-1"

[Return to Top](#objects)


## Tagline
> Tagline details
### Fields
- displayableProperty: [`DisplayableTitleTaglineProperty!`](API-Object#displayabletitletaglineproperty)
> The tagline displayable property
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The tagline text

[Return to Top](#objects)


## TechnicalSpecifications
> A set of technical specifications
### Fields
- aspectRatios: [`AspectRatios!`](API-Object#aspectratios)
- cameras: [`Cameras!`](API-Object#cameras)
- colorations: [`Colorations!`](API-Object#colorations)
- filmLengths: [`FilmLengths!`](API-Object#filmlengths)
- laboratories: [`Laboratories!`](API-Object#laboratories)
- negativeFormats: [`NegativeFormats!`](API-Object#negativeformats)
- printedFormats: [`PrintedFormats!`](API-Object#printedformats)
- processes: [`Processes!`](API-Object#processes)
- soundMixes: [`SoundMixes!`](API-Object#soundmixes)

[Return to Top](#objects)


## TechnicalSpecificationsRestriction
> Information about restrictions applied to technicalSpecifications
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## Test
### Fields
- error: [`String`](API-SCALAR#builtin-graphql-scalars)
- experimental: [`String`](API-SCALAR#builtin-graphql-scalars)
> \@experimental experimental field
- result: [`String`](API-SCALAR#builtin-graphql-scalars)
- testItems: [`[TestItem]`](API-Object#testitem)

[Return to Top](#objects)


## TestAuth
### Fields
- cacheableResult: [`String`](API-SCALAR#builtin-graphql-scalars)
- cacheableResultWithNoCacheCustomerId: [`String`](API-SCALAR#builtin-graphql-scalars)
- cacheableResultWithNoCacheUserId: [`String`](API-SCALAR#builtin-graphql-scalars)
- clientIp: [`String`](API-SCALAR#builtin-graphql-scalars)
- detectedCountry: [`String`](API-SCALAR#builtin-graphql-scalars)
- hasAuthenticationHeaders: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
- hasGatewayName: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
- hasTransitiveAuthenticationHeaders: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
- isInternalClient: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
- isNon1PInternalClient: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
- nonCacheableResult: [`String`](API-SCALAR#builtin-graphql-scalars)
- operationName: [`String`](API-SCALAR#builtin-graphql-scalars)
- result: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TestAuthTimer
### Fields
- authTimer: [`String`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TestEntitlement
### Fields
- entitlement: [`String!`](API-SCALAR#builtin-graphql-scalars)
- result: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TestItem
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TextAreaFieldConstraints
> Defines a standard shape for vending form constraints for a text area input.
> Currently the same as text constraints but in future may include text-area
> specific constraints such as maximum lines or rows.
### Fields
- isRequired: [`BooleanValidationConstraint`](API-Object-Constraint#booleanvalidationconstraint)
> Specifies if the customer must provide a non-empty (ie not null or empty string) value
- maximumCharacterLength: [`IntThresholdValidationConstraint`](API-Object-Constraint#intthresholdvalidationconstraint)
> Specifies the maximum allowed number of characters for this text area input
- minimumCharacterLength: [`IntThresholdValidationConstraint`](API-Object-Constraint#intthresholdvalidationconstraint)
> Specifies the minimum allowed number of characters for this text area input

[Return to Top](#objects)


## TextFieldConstraints
> Defines a standard shape for vending form constraints for a text input.
### Fields
- isRequired: [`BooleanValidationConstraint`](API-Object-Constraint#booleanvalidationconstraint)
> Specifies if the customer must provide a non-empty (ie not null or empty string) value
- maximumCharacterLength: [`IntThresholdValidationConstraint`](API-Object-Constraint#intthresholdvalidationconstraint)
> Specifies the maximum allowed number of characters for this text input
- minimumCharacterLength: [`IntThresholdValidationConstraint`](API-Object-Constraint#intthresholdvalidationconstraint)
> Specifies the minimum allowed number of characters for this text input

[Return to Top](#objects)


## ThirdPartyTrackers
### Fields
- impressionTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the ad is displayed
- titlePosterClickTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the title poster image is clicked
- videoCompleteTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the video completes
- videoFirstQuartileTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the video reaches the first quartile
- videoMidpointTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the video reaches the midpoint
- videoStartTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the video starts
- videoThirdQuartileTrackers: [`[URL!]!`](API-Scalar#url)
> Third Party trackers to fire when the video reaches the third quartile

[Return to Top](#objects)


## Thumbnail
### Fields
- height: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
- width: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## Title
> Title type
> Extends external type.
### Fields
- aggregateRatingsBreakdown: [`AggregateRatingsBreakdown`](API-Object#aggregateratingsbreakdown)
> Aggregate Ratings Breakdown for the title
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- akas: [`AkaConnection`](API-Object-Connection#akaconnection)
> Other title texts by which this Title is known
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- alexaTopQuestions: [`AlexaQuestionConnection`](API-Object-Connection#alexaquestionconnection)
> Alexa top questions.
> 
> ---------------------
> Graphlet Details:
> - Name: ziggy
> - CTI: IMDb/GraphQL/Ziggy
> - Affected by headers: x-imdb-user-language
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-ziggy
- alternateVersions: [`AlternateVersionConnection`](API-Object-Connection#alternateversionconnection)
> Alternate versions for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- amazonMusicAlbums: [`[AmazonMusicProduct]`](API-Object#amazonmusicproduct)
> Album products of Amazon Music related to this title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- awardNominations: [`AwardNominationConnection`](API-Object-Connection#awardnominationconnection)
> The awards that the title has won or been nominated for
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- canRate: [`CanRate`](API-Object#canrate)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- canonicalUrl: [`String`](API-SCALAR#builtin-graphql-scalars)
> A full URL to see the title on www.imdb.com
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- certificate: [`Certificate`](API-Object#certificate)
> The localized certificate for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- certificates: [`CertificatesConnection`](API-Object-Connection#certificatesconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- cinemaShowtimesByScreeningType: [`TitleCinemaShowtimesByScreeningTypeConnection`](API-Object-Connection#titlecinemashowtimesbyscreeningtypeconnection)
> For a given Title, returns the Title's showtimes grouped by cinema and screening type.
>   
> Notes:
> - Only cinemas with showtimes for the requested title will be returned.
> - If both lat/long and postal code are provided to `filter.location`, the location will default to using lat/long.
> - It's strongly recommended to explicitly provide startTime to avoid timezone mismatches between server and client, but if `filter.dateRange` is not provided, the startTime will default to the server's 'now' and the endTime will default to `3000-01-01T00:00:00Z`.
> - If `filter.dateRange.endTime` is not provided, the endTime will default to `3000-01-01T00:00:00Z`.
> - Backwards pagination is not currently supported.
> - If `fallback` is not provided, there will be no fallback logic applied to the response.
> - If `fallback` has `NEXT_AVAILABLE_DATE`  as it's value and the original result contains no data, the graphlet will attempt to fallback the results to the showtimes for the next available date from the provided `filter.dateRange.startTime` input value. If fallback results are found, the `fallback` results field will be non-null and provide information about the fallback result set.
>   
> Sorting:
> - If `filter.location` provided, sorting will be in ascending distance from the provided location.
> - If `filter.anyCinemaIds` provided, the sort order will not be guaranteed. Currently, there is no requirement to support any sort for the resulting cinemaShowtimes, since the only use case we have is for a singular cinema, which will only return a single node.
>   
> Errors:
> - Throws `BAD_USER_INPUT` with symbol `filter.location.postalCode` if the location is unknown.
> - Throws `BAD_USER_INPUT` if lat/long is too precise. See `LatLong` input.
> - Throws `BAD_USER_INPUT` if `filter.location.radiusInMeters` is null.
> - Throws `BAD_USER_INPUT` if both or neither `filter.anyCinemaIds` and `filter.location` are provided. Exactly one must be provided.
> - Throws `BAD_USER_INPUT` if both `filter.anyCinemaIds` and `fallback` are provided.
> - Throws `BAD_USER_INPUT` if more than 400 unique cinemas are provided in `filter.anyCinemaIds`.
>   
> Limits:
> - `first` is limited to a maximum of 100. If the `first` argument exceeds the maximum, the results will be capped to the maximum.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- companyCreditCategories: [`[CompanyCreditCategoryWithCompanyCredits]`](API-Object#companycreditcategorywithcompanycredits)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- companyCredits: [`CompanyCreditConnection`](API-Object-Connection#companycreditconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- connectionCategories: [`[ConnectionCategoryWithConnections]`](API-Object#connectioncategorywithconnections)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- connections: [`TitleConnectionConnection`](API-Object-Connection#titleconnectionconnection)
> The connections for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- countriesOfOrigin: [`CountriesOfOrigin`](API-Object#countriesoforigin)
> A list of the countries of origin for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- crazyCredits: [`CrazyCreditConnection`](API-Object-Connection#crazycreditconnection)
> Crazy credits for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditCategories: [`[TitleCreditCategoryWithCredits]`](API-Object#titlecreditcategorywithcredits)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditGroupings: [`CreditGroupingConnection`](API-Object-Connection#creditgroupingconnection)
> Vends name credits for this title, grouped into "Groupings" in a way that best represents a title's end credits.
> Actor and Actress credits are grouped together in a 'Cast' grouping.
> Archive Footage and similar roles where the person was not directly involved, are kept within this 'Cast' grouping
> (which differs to how name.creditGroupings vends credits).
> All other credit categories are presented 1-1 as groupings.
> 
> Groupings are presented in a fixed order, presenting groupings in an order similar to that seen
> on movie or TV end credits. This field is suitable for building experiences that highlight work on a title separately
> across disciplines, such as displaying all credits for a title.
> 
> When a name has credits on individual episodes in a series, these are rolled up and presented at the series level
> as a single CreditV2 value, giving a summary of their contribution. Details of individual episodes are available
> from "episodeCredits" on a CreditedRole within a CreditV2 value, or on the CreditV2 value.
> 
> When a credit has performed many roles on a title, these are aggregated into a single CreditV2 value, with each
> individual role represented as a separate CreditedRole within the CreditV2.
> This makes this field useful for building experiences where you want to show each name for a title only once.
> For example, credits for The Office (2005-2013) (tt0386676) would include Mindy Kaling (nm1411676) once per grouping.
> All of their roles as producer (co-executive producer, producer, and so on) are vended as a single CreditV2 value,
> and separate values are given for their roles as actress, writer and director.
> Note that the aggregateBy parameter can be used to disable aggregation for specific groupings.
> 
> Credits on in-development titles are only available to clients providing a Pro tier entitlement.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- credits: [`CreditConnection`](API-Object-Connection#creditconnection)
> The entire list of cast & crew members
> 
> Default sort is done by billing order
> If there is no billing order it is done alphabetically
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- creditsV2: [`CreditV2Connection`](API-Object-Connection#creditv2connection)
> Vends name credits for this title.
> 
> When a name has credits on individual episodes in a series, these are rolled up and presented at the series level
> as a single CreditV2 value, giving a summary of their contribution. Details of individual episodes are available
> from "episodeCredits" on a CreditedRole within a CreditV2 value.
> 
> When a credit has performed many roles on a title, these are aggregated into a single CreditV2 value, with each
> individual role represented as a separate CreditedRole within the CreditV2.
> For example, credits for The Office (2005-2013) (tt0386676) would include Mindy Kaling (nm1411676) once,
> listing all of their roles as producer (co-executive producer, producer, and so on), actress, writer and director
> as a single CreditV2.
> This makes this field useful for building experiences where you want to show each name for a title only once.
> Note that the aggregateBy parameter can be used to disable aggregation for specific groupings.
> 
> Related field title.creditGroupings allows fetching credits for a title, grouped in a way that best represents
> a title's end credits. When a single grouping contains large numbers of credits, additional pages of those credits
> can be fetched using this field (and providing `filter.creditLevelFilter.groupings` to restrict to the grouping
> being paginated).
> 
> Credits on in-development titles are only available to clients providing a Pro tier entitlement.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- engagementStatistics: [`EngagementStatistics`](API-Object#engagementstatistics)
> Return Engagement Statistics for a title
> 
> ---------------------
> Graphlet Details:
> - Name: engagementData
> - CTI: IMDb/GraphQL/Engagement Data
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-core-tech
- episodeCredits: [`EpisodeCreditConnection`](API-Object-Connection#episodecreditconnection)
> Credits for episodes of this title by a single name. For access to more broad credit data, see
> title.creditsV2 and title.creditGroupings fields.
> 
> Each episode title is represented by a single CreditV2 value. When a name has performed multiple roles on the title,
> these are represented as separate CreditedRoles within one CreditV2 value.
> 
> Credits on in-development titles are only available to clients providing a Pro tier entitlement.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- episodes: [`Episodes`](API-Object#episodes)
> For titles which are a series, provides information about the episodes of that series
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- experimental_credits: [`ExperimentalCreditConnection`](API-Object-Connection#experimentalcreditconnection)
> Experimental Field: DO NOT USE. The entire list of credits for the title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- experimental_trackNotificationPreferences: [`Experimental_TrackNotificationPreferences`](API-Object-Experimental#experimental_tracknotificationpreferences)
> The requesting user's notification preferences for this title.
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- externalLinkCategories: [`[ExternalLinkCategoryWithExternalLinks]`](API-Object#externallinkcategorywithexternallinks)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- externalLinks: [`ExternalLinkConnection`](API-Object-Connection#externallinkconnection)
> External links for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- faqs: [`FaqConnection`](API-Object-Connection#faqconnection)
> Frequently asked questions (FAQs) for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- featuredPolls: [`PollsConnection`](API-Object-Connection#pollsconnection)
> Featured polls for the title.
> Capped at <LIMIT> polls. No pagination
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- featuredReviews: [`ReviewsConnection`](API-Object-Connection#reviewsconnection)
> Featured reviews for the title.
> Capped at 5 reviews. No pagination
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- filmingDates: [`FilmingDatesConnection`](API-Object-Connection#filmingdatesconnection)
> All FilmingDates for the title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- filmingLocations: [`FilmingLocationConnection`](API-Object-Connection#filminglocationconnection)
> Title filming locations
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- goofCategories: [`[GoofCategoryWithGoofs]`](API-Object#goofcategorywithgoofs)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- goofs: [`GoofConnection`](API-Object-Connection#goofconnection)
> Goofs for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
- imageTypes: [`[ImageTypeWithImages]`](API-Object#imagetypewithimages)
> Images related to the title, grouped by image types
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- imageUploadLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the 'upload url' Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- images: [`ImageConnection`](API-Object-Connection#imageconnection)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- interests: [`InterestConnection`](API-Object-Connection#interestconnection)
> Paginated list of interests directly tagged to this title. Sorted alphabetically. Supports page size of at most 250.
> Requesting a page size larger than the maximum supported will result in the maximum size being returned.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- isAdult: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> A boolean flag that indicates whether IMDb considers this title to be primarily pornographic or adult genre.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isWGAVerified: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> if the writer credits have been verified for this title. WGA is the Writers
> Guild of America they ensure that writers are credited correctly for a given title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- keywordItemCategories: [`[TitleKeywordItemCategoryWithKeywords]`](API-Object#titlekeyworditemcategorywithkeywords)
> Title keywords grouped by item scope category
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- keywords: [`TitleKeywordConnection`](API-Object-Connection#titlekeywordconnection)
> Title keywords.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- latestTrailer: [`Video`](API-Object#video)
> The latest trailer for a title
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- latestTrailerWebviewPlayer: [`WebviewVideoPlayer`](API-Object#webviewvideoplayer)
> The latest trailer (player not video) for a title.
> It's different from 'latestTrailer'. This one is used for querying a title's 
> latest trailer's webviewUrl by filter.
>   
> Optionally, country, preferredAudioLanguage and maturityLevel can be provided in filter to be used to
> search for the videos of specific region and with specific language, and filter out 
> videos with mature content. If none are provided, we will set them according to the description 
> in LatestTrailerFilter.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- lifetimeGross: [`BoxOfficeGross`](API-Object#boxofficegross)
> Liftime gross for this title
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
- meta: [`TitleMeta`](API-Object#titlemeta)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- metacritic: [`Metacritic`](API-Object#metacritic)
> ---------------------
> Graphlet Details:
> - Name: metacritic
> - CTI: IMDb/GraphQL/Metacritic
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 10800 seconds
> - Slack Channel: #imdb-community-and-video
- meterRank: [`TitleMeterRanking`](API-Object#titlemeterranking)
> Returns either the MovieMeter or TVMeter value depending on the title type.
> Ranking information beyond 5000 requires entitlement proving Pro subscription.
> Use TITLE_METER in input to get a ranking across both TV Show and movies.
> Use useEntitlement = false to access non entitled version.
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: ranking
> - CTI: IMDb/GraphQL/ProRanking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- meterRankingHistory: [`TitleMeterRankingHistory`](API-Object#titlemeterrankinghistory)
> History of IMDbPro Title meter rankings of a title.
> Requires entitlement proving Pro subscription.
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: ranking
> - CTI: IMDb/GraphQL/ProRanking
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- moreLikeThisTitles: [`MoreLikeThisConnection`](API-Object-Connection#morelikethisconnection)
> Similar titles to this title. Clients may request a max of 100 similar titles. Number of titles returned may be fewer.
>   
> Pagination not supported:
> Pagination may produce duplicate title results as the ML model is not deterministic and ranking is affected
> by customer behavioral data. Clients are advised to retrieve titles using a single request for now.
>   
> For the 'after' parameter, please use 'PageInfo.endCursor' instead of 'MoreLikeThisEdge.cursor'.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
- news: [`NewsConnection`](API-Object-Connection#newsconnection)
> News articles about a title
> 
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
- nominations: [`NominationConnection`](API-Object-Connection#nominationconnection)
> The nominations that the title has won or been nominated for
> Default sort is done by sorting nomination id in ascending order
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- openingWeekendGross: [`OpeningWeekendGross`](API-Object#openingweekendgross)
> Opening weekend gross for this title.
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
- openingWeekendGrosses: [`OpeningWeekendBoxOfficeGrossConnection`](API-Object-Connection#openingweekendboxofficegrossconnection)
> Opening weekend grosses for this title.
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
- originalTitleText: [`TitleText`](API-Object#titletext)
> The original text for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- parentsGuide: [`ParentsGuide`](API-Object#parentsguide)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- parentsGuideContributionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the parental guide contribution link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- plot: [`Plot`](API-Object#plot)
> The plot for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- plotContributionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the plot contribution link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- plots: [`PlotConnection`](API-Object-Connection#plotconnection)
> The plots for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- prestigiousAwardSummary: [`PrestigiousAwardSummary`](API-Object#prestigiousawardsummary)
> The most prestigious awards that the title has won or been nominated for
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- primaryImage: [`Image`](API-Object#image)
> The primary image for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- primaryVideos: [`VideoConnection`](API-Object-Connection#videoconnection)
> An ordered list of the primary videos related to a title.
> If the first argument exceeds 100, the results will be capped to 100.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- primaryWatchOption: [`PrimaryWatchOption`](API-Object#primarywatchoption)
> Primary watch option determined by ordering the providers based on an order defined by business.
>   
> If the location is included, returns any location-specific watch options (will be required in the future)
> Promoted provider feature is no longer supported by the Ads team - https://sim.amazon.com/issues/W2W-170. Passing value onto the optional parameter will not have any effect.
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- principalCredits: [`[PrincipalCreditsForCategory]`](API-Object#principalcreditsforcategory)
> Array of most important credit categories and credits in that category
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- principalCreditsV2: [`[PrincipalCreditsForGrouping]`](API-Object#principalcreditsforgrouping)
> Principal Credits gives the primary creative contributors to a title, organized by groupings.
> 
> We group credits in a way that highlights the primary creative roles on a title.
> Showrunner, Creator and Head Writer roles are moved out of their original categories
> (typically 'Producer' and 'Writer') and presented in a separate grouping per role type.
> For all other credits, the grouping strategy on title.creditGroupings is followed.
> Note that we label the 'Cast' grouping as 'Stars'.
> Also when the TOP_CAST mode is used (see filter parameter), we vend a "Top X" or "Key X" text per grouping,
> replacing the standard text.
> 
> The number of credits per grouping we vend is limited to 30, to reflect that most use cases 
> looking for a summary of principal credits want a limited subset of data. 
> For fuller data see title.creditGroupings.
> 
> Clients can control the maximum number of groupings returned using the `filter` input. 
> The specific groupings returned will depend on the title type 
> (for example giving Showrunner for TV series but not for movies, and Director for movies but not for TV series). 
> 
> Note that the returned groupings may change over time, as our set of supported credit categories evolves.
> 
> Principal credits for in-development titles only available when a Pro entitlement is provided. 
> Without this, we only provide access to a count per grouping.
> 
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- productionBudget: [`ProductionBudget`](API-Object#productionbudget)
> Estimated amount of money spent on the entire film project
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
- productionDates: [`ProductionDatesConnection`](API-Object-Connection#productiondatesconnection)
> All productionDates for the title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- productionStatus: [`ProductionStatusDetails`](API-Object#productionstatusdetails)
> Current production stage of the title, and the status history.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- quotes: [`TitleQuoteConnection`](API-Object-Connection#titlequoteconnection)
> Quotes in this Title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- rankedLifetimeGross: [`RankedLifetimeBoxOfficeGross`](API-Object#rankedlifetimeboxofficegross)
> The lifetime box office gross for this title within the specified area. Rank
> is compared to the lifetime grosses of other titles within the specified area.
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
- rankedLifetimeGrosses: [`RankedLifetimeBoxOfficeGrossConnection`](API-Object-Connection#rankedlifetimeboxofficegrossconnection)
> The lifetime box office grosses for this title within the specified areas. 
> Rank is compared to the lifetime grosses of other titles within the specified area.
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
- ratingsSummary: [`RatingsSummary`](API-Object#ratingssummary)
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- relatedInterests: [`InterestConnection`](API-Object-Connection#interestconnection)
> Paginated list of interests related to this title's interests. Sorted alphabetically. Supports page size of at most 250.
> Requesting a page size larger than the maximum supported will result in the maximum size being returned.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
- relatedLists: [`ListCollectionConnection`](API-Object-Connection#listcollectionconnection)
> Get lists related to a title
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
- releaseDate: [`ReleaseDate`](API-Object#releasedate)
> The earliest localized release date of the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- releaseDates: [`ReleaseDateConnection`](API-Object-Connection#releasedateconnection)
> All release dates of the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- releaseYear: [`YearRange`](API-Object#yearrange)
> The year of the title. The existing IMDb concept of a year that is independent of the release
> date.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- reviewContributionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the review contribution link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- reviewSummary: [`TitleReviewSummary`](API-Object#titlereviewsummary)
> A summary of user reviews for this title, including themes.
> 
> ---------------------
> Graphlet Details:
> - Name: ziggy
> - CTI: IMDb/GraphQL/Ziggy
> - Affected by headers: x-imdb-user-language
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-ziggy
- reviews: [`ReviewsConnection`](API-Object-Connection#reviewsconnection)
> All Reviews for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- runtime: [`Runtime`](API-Object#runtime)
> The runtime for the title, in seconds
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- runtimes: [`RuntimeConnection`](API-Object-Connection#runtimeconnection)
> All runtimes for the title, in seconds
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- series: [`Series`](API-Object#series)
> For titles which are part of a series, provides information about its position within the series
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- soundtrack: [`SoundtrackConnection`](API-Object-Connection#soundtrackconnection)
> Sound track for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- spokenLanguages: [`SpokenLanguages`](API-Object#spokenlanguages)
> A list of the languages spoken in the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- taglines: [`TaglineConnection`](API-Object-Connection#taglineconnection)
> Taglines for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- technicalSpecifications: [`TechnicalSpecifications`](API-Object#technicalspecifications)
> Technical specifications for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- titleGenres: [`TitleGenres`](API-Object#titlegenres)
> The genres for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- titleText: [`TitleText`](API-Object#titletext)
> The localized text for the title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- titleType: [`TitleType`](API-Object#titletype)
> The type of a given title
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- trackNotificationPreferences: [`TrackNotificationPreferences`](API-Object#tracknotificationpreferences)
> The requesting user's notification preferences for this title.
> Throws FORBIDDEN if customer does not hve a pro subscription
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
- trivia: [`TriviaConnection`](API-Object-Connection#triviaconnection)
> Trivia for a title.
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- triviaCategories: [`[TriviaCategoryWithTrivia]`](API-Object#triviacategorywithtrivia)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- triviaContributionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the 'trivia' Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- userRating: [`Rating`](API-Object#rating)
> Retrieve user's rating on a title. Returns null if rating does not exist.
> Error returned identifying specific error cases.
> - Throws FORBIDDEN for non-authenticated requests or if requesting user is not authorized to retrieve the rating.
> - Throws BAD_USER_INPUT if userId parameter is invalid.
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- userWatchedStatus: [`WatchedStatus`](API-Object#watchedstatus)
> Returns this customer's watched status of this title.
> CustomerId will be taken from x-imdb-customer-id header.
> - Throws AuthenticationError for non-authenticated requests.
> 
> ---------------------
> Graphlet Details:
> - Name: watched
> - CTI: IMDb/GraphQL/Watched
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- videoStrip: [`VideoConnection`](API-Object-Connection#videoconnection)
> An ordered list of prominent videos related to a title
> If the first argument exceeds 100, the results will be capped to 100.
> When there is no sort passed in it, default to the current videoStrip sort logic and behavior.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- videoTypes: [`[VideoTypeWithVideos]`](API-Object#videotypewithvideos)
> Videos related to the title, grouped by video type
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- watchOption: [`WatchOption`](API-Object#watchoption)
> Returns the watch option from the given provider/location for this title if it is available.
>   
> The location is required for some providers.
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- watchOptionsByCategory: [`CategorizedWatchOptionsList`](API-Object#categorizedwatchoptionslist)
> Watch options for a given titleId.
> The options are ordered in an order defined by business and grouped by the watch option category.
>   
> If the location is included, returns any location-specific watch options (will be required in the future)
> Promoted provider feature is no longer supported by the Ads team - https://sim.amazon.com/issues/W2W-170. Passing value onto the optional parameter will not have any effect.
>   
> Returns a list with the maximum number of watch option categories based on the filters. NO PAGINATION
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech

[Return to Top](#objects)


## TitleChartMetadata
### Fields
- chartDescription: [`LocalizedString!`](API-Object#localizedstring)
- chartName: [`LocalizedString!`](API-Object#localizedstring)

[Return to Top](#objects)


[Return to Top](#objects)


## TitleCinemaShowtimesByScreeningType
> Showtimes grouped by screening type for a specific title and cinema.
### Fields
- cinema: [`Cinema!`](API-Object#cinema)
> The cinema related to the set of showtimes given in this object.
- distanceToCinema: [`DistanceToCinema`](API-Object#distancetocinema)
> Distance from the requested location to this cinema.
> If no location input is provided, this field will be null.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for this TitleCinemaShowtimes.
- showtimesByScreeningType: [`[ShowtimesByScreeningType!]!`](API-Object#showtimesbyscreeningtype)
> List of showtimes for this title at this cinema by screening type.
- title: [`Title!`](API-Object#title)
> The title related to the set of showtimes given in this object.

[Return to Top](#objects)


## TitleCinemaShowtimesFallbackResult
> Contains information about fallback results when the original query returned no showtimes data.
> Only populated when fallback option is specified and fallback results are found.
> See calling field for more information.
### Fields
- fallbackDate: [`Date!`](API-Scalar#date)
> The ISO 8601 date that the graphlet fell back to.

[Return to Top](#objects)


## TitleConnectionCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TitleCreditCategoryWithCredits
### Fields
- category: [`CreditCategory!`](API-Object#creditcategory)
> Returns the credit category for the grouping, default is singular version.
- credits: [`CreditConnection`](API-Object-Connection#creditconnection)

[Return to Top](#objects)


[Return to Top](#objects)


## TitleDisplayOutput
### Fields
- country: [`ID`](API-SCALAR#builtin-graphql-scalars)
> Current user's country or region selection for title display. ID in ISO 3166 format.
- language: [`ID`](API-SCALAR#builtin-graphql-scalars)
> Current user's language selection for title display. ISO 639 format.
- prefersReferenceView: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Current user's reference view selection for contributors.

[Return to Top](#objects)


## TitleGenre
### Fields
- genre: [`GenreItem!`](API-Object#genreitem)
- relevanceRanking: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- subGenres: [`[TitleKeyword!]!`](API-Object#titlekeyword)

[Return to Top](#objects)


## TitleGenreRecommendation
### Fields
- explanation: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Text to be displayed as a subheading for the carousel, explaining why we recommend those titles
- label: [`LocalizedString!`](API-Object#localizedstring)
> Text to be displayed as the title for the carousel
- refTag: [`String!`](API-SCALAR#builtin-graphql-scalars)
- titles: [`TitleGenreRecommendationConnection`](API-Object-Connection#titlegenrerecommendationconnection)

[Return to Top](#objects)


## TitleGenres
### Fields
- genres: [`[TitleGenre!]!`](API-Object#titlegenre)

[Return to Top](#objects)


## TitleKeyword
> TitleKeyword details
### Fields
- interestScore: [`InterestScore!`](API-Object#interestscore)
> Votes from users about whether this keyword item is interesting
- itemCategory: [`TitleKeywordItemCategory`](API-Object#titlekeyworditemcategory)
> Item scope keyword category, i.e. category assigned for keyword inside title
- keyword: [`Keyword!`](API-Object#keyword)
> The keyword
- legacyId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Legacy identifier intended for search

[Return to Top](#objects)


## TitleKeywordItemCategory
> TitleKeyword item scope category details
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> An opaque ID, suitable for caching the concept
- itemCategoryId: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Not localized category value, e.g. plot-detail, can be used for search and filters
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Category display text

[Return to Top](#objects)


## TitleKeywordItemCategoryWithKeywords
### Fields
- itemCategory: [`TitleKeywordItemCategory!`](API-Object#titlekeyworditemcategory)
> Keyword item scope category
- keywords: [`TitleKeywordConnection!`](API-Object-Connection#titlekeywordconnection)
> List of categorized keywords with the same category

[Return to Top](#objects)


[Return to Top](#objects)


## TitleMeta
### Fields
- canonicalId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- publicationStatus: [`PublicationStatus!`](API-ENUM#publicationstatus)
- restrictions: [`TitleMetaRestrictions`](API-Object#titlemetarestrictions)

[Return to Top](#objects)


## TitleMetaRestrictions
> Information about restrictions applied to meta
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.

[Return to Top](#objects)


## TitleMetadata
### Fields
- externalLinkCategories: [`[ExternalLinkCategory!]!`](API-Object#externallinkcategory)
> All the valid external link categories
- goofCategories: [`[GoofCategory!]!`](API-Object#goofcategory)
> All the valid goof types
- titleConnectionCategories: [`[TitleConnectionCategory!]!`](API-Object#titleconnectioncategory)
> All the connection categories
- titleGenres: [`[GenreItem!]!`](API-Object#genreitem)
> All title Genres.
- titleTypeCategories: [`[TitleTypeCategoryWithTitleTypes!]!`](API-Object#titletypecategorywithtitletypes)
> All title type categories with title types.
- titleTypes: [`[TitleType!]!`](API-Object#titletype)
> All title types, or all title types filtered by category.

[Return to Top](#objects)


## TitleMeterRanking
### Fields
- currentRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The current IMDbPro meter ranking of the title. A lower value is better.
> Ranking information beyond 5000 requires entitlement proving Pro subscription.
- meterType: [`TitleMeterType`](API-ENUM#titlemetertype)
> The Pro Meter type that this rank represents
- rankChange: [`MeterRankChange`](API-Object#meterrankchange)
> If a previous rank exists, this is a set of fields comparing the current rank
> to the previous rank

[Return to Top](#objects)


## TitleMeterRankingHistory
> Requires entitlement proving Pro subscription.
### Fields
- bestRank: [`MeterRankingHistoryEntry`](API-Object#meterrankinghistoryentry)
> The best historical IMDbPro Title Meter ranking of a title.
> A lower value is better. By default, returns the values over all time.
> Requires entitlement proving Pro subscription.
- ranks: [`[MeterRankingHistoryEntry]`](API-Object#meterrankinghistoryentry)
> History of IMDbPro Title meter rankings of a name.
- restriction: [`MeterRestriction`](API-Object#meterrestriction)

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## TitleQuote
> Quote details
### Fields
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> The quote as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Title Quote ID
- interestScore: [`InterestScore!`](API-Object#interestscore)
> Votes from users about whether this Quote is interesting
- isSpoiler: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Is this Title Quote a spoiler
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of this Title Quote
- lines: [`[TitleQuoteLine!]!`](API-Object#titlequoteline)
> The verbal and/or non-verbal lines that make up this Title Quote

[Return to Top](#objects)


## TitleQuoteCharacter
> A character speaking a line in a Title Quote
### Fields
- character: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the character in the Title
- name: [`Name`](API-Object#name)
> The Name behind that character

[Return to Top](#objects)


## TitleQuoteLine
> A specific line in the Title Quote. Can be a verbal line with characters speaking or stage directions
### Fields
- characters: [`[TitleQuoteCharacter]`](API-Object#titlequotecharacter)
> The characters who speak this line, e.g.  'Rick'. Not required: a line may be non-verbal
- stageDirection: [`String`](API-SCALAR#builtin-graphql-scalars)
> Stage direction, e.g. 'Rick gently places his hand under her chin and raises it so their eyes meet'. Not required.
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> The body of the quotation line, e.g 'Here's looking at you kid. '.  Not
> required: you may have stage directions with no dialogue.

[Return to Top](#objects)


## TitleRecommendation
### Fields
- explanations: [`[RecommendationExplanation!]!`](API-Object#recommendationexplanation)
- refTag: [`String!`](API-SCALAR#builtin-graphql-scalars)
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


## TitleReviewExcerpt
> A review that mentions a theme, and an excerpt from it.
### Fields
- excerpt: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> The excerpt from the review (optional)
- review: [`Review!`](API-Object#review)
> The review

[Return to Top](#objects)


## TitleReviewSentimentSection
> Review summaries at different length levels for a particular sentiment
### Fields
- long: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Long summary
- medium: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Medium length summary
- short: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Short summary

[Return to Top](#objects)


## TitleReviewSummary
> Summary and themes of reviews for a title
### Fields
- negative: [`TitleReviewSentimentSection`](API-Object#titlereviewsentimentsection)
> Summary focused on negative reviews (optional)
- overall: [`TitleReviewSentimentSection!`](API-Object#titlereviewsentimentsection)
> Overall summary of reviews across all sentiments
- positive: [`TitleReviewSentimentSection`](API-Object#titlereviewsentimentsection)
> Summary focused on positive reviews (optional)
- themes: [`[TitleReviewTheme]`](API-Object#titlereviewtheme)
> Common themes discussed across reviews

[Return to Top](#objects)


## TitleReviewTheme
> A theme identified across multiple reviews
### Fields
- label: [`LocalizedString!`](API-Object#localizedstring)
> Displayable label for the theme, e.g. ('Intense')
- reviews: [`[TitleReviewExcerpt!]!`](API-Object#titlereviewexcerpt)
> Reviews/excerpts related to this theme
- sentiment: [`TitleReviewThemeSentiment!`](API-ENUM#titlereviewthemesentiment)
> The sentiment classification for this theme e.g. POSITIVE
- summary: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Summary text describing this theme's presence in reviews.
- themeId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Identifier for the theme, e.g. ('intense')

[Return to Top](#objects)


[Return to Top](#objects)


## TitleText
### Fields
- country: [`DisplayableCountry`](API-Object#displayablecountry)
- isOriginalTitle: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- language: [`DisplayableLanguage`](API-Object#displayablelanguage)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TitleTrivia
### Fields
- category: [`TriviaCategory!`](API-Object#triviacategory)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- correctionLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the trivia correction Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> The trivia as a displayable article
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- interestScore: [`InterestScore!`](API-Object#interestscore)
> trivia Voting summary
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- isSpoiler: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Is this trivia item a spoiler
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- relatedNames: [`[Name]`](API-Object#name)
> trivia Related Name IDs
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- reportingLink: [`ContributionLink`](API-Object#contributionlink)
> Returns the trivia reporting Link.
> 
> ---------------------
> Graphlet Details:
> - Name: kahlo
> - CTI: IMDb/GraphQL/Kahlo
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-contributors-tech
- text: [`Markdown!`](API-Object#markdown)
> The trivia text
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- title: [`Title`](API-Object#title)
> Title related to the trivia
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
- trademark: [`Markdown`](API-Object#markdown)
> trivia Trademark text
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api

[Return to Top](#objects)


## TitleType
### Fields
- canHaveEpisodes: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether this title type can have episodes.
> It does not guarantee that a title of this type actually has episodes, only that it can have episodes.
- categories: [`[TitleTypeCategory!]!`](API-Object#titletypecategory)
> The categories the title type is in.
- displayableProperty: [`DisplayableTitleTypeProperty!`](API-Object#displayabletitletypeproperty)
> Title type as displayable property
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Title type ID
- isEpisode: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> A boolean flag asserting whether this title type is an episode.
- isSeries: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> A boolean flag asserting whether this title type is a series.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language the text is written in
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The displayable title type, e.g. 'TV Series'

[Return to Top](#objects)


## TitleTypeCategory
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A token representing the title type category.
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> The language of the display text.
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The display text for the title type category (e.g. 'TV').
- value: [`TitleTypeCategoryValue!`](API-ENUM#titletypecategoryvalue)
> The enum value representing the title type category.

[Return to Top](#objects)


## TitleTypeCategorySummary
### Fields
- titleTypeCategory: [`TitleTypeCategory!`](API-Object#titletypecategory)
> The title type category
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of credits for the title type category

[Return to Top](#objects)


## TitleTypeCategoryWithTitleTypes
### Fields
- category: [`TitleTypeCategory!`](API-Object#titletypecategory)
> A category of title types.
- titleTypes: [`[TitleType!]!`](API-Object#titletype)
> All title types in the category.

[Return to Top](#objects)


## TitleTypeSummary
### Fields
- titleType: [`TitleType!`](API-Object#titletype)
> The title type
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of credits for the title type

[Return to Top](#objects)


## TitleWatchedStatus
### Fields
- title: [`Title!`](API-Object#title)
- watchedStatus: [`WatchedStatus!`](API-Object#watchedstatus)
> Watched status of this title.

[Return to Top](#objects)


## TitleWatchlistRecommendation
### Fields
- explanation: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Title text to be displayed per recommended title, explaining why a title was recommended
- title: [`Title!`](API-Object#title)

[Return to Top](#objects)


[Return to Top](#objects)


## TopRanking
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A combination of all dimensions of ranking is used to generate an unique id value for each title.
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- text: [`LocalizedString!`](API-Object#localizedstring)
> TODO: There might be changes based on ongoing discussion pertaining to Naming and using DisplaybleConcept

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## TotalCredits
### Fields
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for credits
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of credits after the restriction is applied

[Return to Top](#objects)


## Track
### Fields
- amazonMusicProducts: [`[AmazonMusicProduct]`](API-Object#amazonmusicproduct)
> Products of Amazon Music for this soundtrack
- comments: [`[Markdown]`](API-Object#markdown)
> Comments for this track
- displayableArticle: [`DisplayableArticle!`](API-Object#displayablearticle)
> The track as a displayable article
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A token representing the track.
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> Optional display text for the track (e.g. 'Danger Zone').

[Return to Top](#objects)


## TrackNotificationPreference
### Fields
- interested: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> True if requesting customer receives notifications for this preference type
- type: [`TrackNotificationPreferenceType!`](API-Object#tracknotificationpreferencetype)
> Preference type

[Return to Top](#objects)


## TrackNotificationPreferenceType
> Preference type for a tracked page
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the notification preference type
- language: [`DisplayableLanguage!`](API-Object#displayablelanguage)
> Language of the text
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Text describing the notification preference type
- typeId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The notification preference type identifier, this value should be used when submitting mutations to trackConst

[Return to Top](#objects)


## TrackNotificationPreferences
### Fields
- isTracking: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates if current user is tracking given const
- notificationPreferences: [`[TrackNotificationPreference]`](API-Object#tracknotificationpreference)
> The requesting user's notification preferences for this const.

[Return to Top](#objects)


[Return to Top](#objects)


## TrackerConsent
### Fields
- avlTcfString: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Encoded consent token using amazon vendor list.
- consentInfo: [`String`](API-SCALAR#builtin-graphql-scalars)
> base64 encoded json representation of the consent information
> e.g. eyJkZWNpc2lvbiI6ICJBQ0NFUFRfQUxMIiwicHVycG9zZXMiOiBbMSwgMiwgM10sInZlbmRvcnMiOiBbMywgNSwgN119
>      Decoded: {"decision":"ACCEPT_ALL","is_required":true}
- consentOperation: [`ConsentOperation!`](API-ENUM#consentoperation)
- consentType: [`ConsentType!`](API-ENUM#consenttype)
- crossUseString: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Encoded token for data sharing and cross-use.
- expirationDate: [`DateTime!`](API-Scalar#datetime)
- gvlTcfString: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Encoded IAB TCFv2 (Transparency and Consent Framework) token. Uses IAB global vendor list.
- purposes: [`[GranularConsentRecord]`](API-Object#granularconsentrecord)
> Granular purpose-level consent decisions for custom consent
- vendors: [`[GranularConsentRecord]`](API-Object#granularconsentrecord)
> Granular vendor-level consent decisions for custom consent

[Return to Top](#objects)


## Trademark
### Fields
- displayableArticle: [`DisplayableArticle`](API-Object#displayablearticle)
> The trademark as a displayable article
- text: [`Markdown!`](API-Object#markdown)
> Details of the person's trademarks

[Return to Top](#objects)


## TrendingCollectionOption
### Fields
- country: [`DisplayableCountry!`](API-Object#displayablecountry)
- dataWindow: [`TrendingDataWindow!`](API-ENUM#trendingdatawindow)
- trafficSource: [`TrendingTrafficSource!`](API-ENUM#trendingtrafficsource)

[Return to Top](#objects)


## TrendingNameCollection
### Fields
- items: [`TrendingNameConnection!`](API-Object-Connection#trendingnameconnection)
- option: [`TrendingCollectionOption!`](API-Object#trendingcollectionoption)

[Return to Top](#objects)


## TrendingNameCollectionOptions
### Fields
- options: [`[TrendingCollectionOption!]!`](API-Object#trendingcollectionoption)
- selectedItem: [`TrendingNameCollection!`](API-Object#trendingnamecollection)

[Return to Top](#objects)


## TrendingTitleCollection
### Fields
- items: [`TrendingTitleConnection!`](API-Object-Connection#trendingtitleconnection)
- option: [`TrendingCollectionOption!`](API-Object#trendingcollectionoption)

[Return to Top](#objects)


## TrendingTitleCollectionOptions
### Fields
- options: [`[TrendingCollectionOption!]!`](API-Object#trendingcollectionoption)
- selectedItem: [`TrendingTitleCollection!`](API-Object#trendingtitlecollection)

[Return to Top](#objects)


## TriviaCategory
> A category of trivia describing the nature of a subset of trivia, e.g. 'Director Trademark'. Not all trivia has a category.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- text: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## TriviaCategoryWithTrivia
### Fields
- category: [`TriviaCategory`](API-Object#triviacategory)
- restriction: [`TriviaRestriction`](API-Object#triviarestriction)
- trivia: [`TriviaConnection`](API-Object-Connection#triviaconnection)

[Return to Top](#objects)


## TriviaRestriction
> Information about restrictions applied to trivia
### Fields
- explanations: [`[RestrictionExplanation!]!`](API-Object#restrictionexplanation)
> Explanation(s) for the restriction
- reasons: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
- restrictionReason: [`[ContentRestrictionReason!]!`](API-ENUM#contentrestrictionreason)
> DEPRECATED: Renamed, use `reasons` instead.
- unrestrictedTotal: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of items if there was no restriction

[Return to Top](#objects)


## TwitterLink
### Fields
- label: [`String`](API-SCALAR#builtin-graphql-scalars)
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
- username: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Twitter username

[Return to Top](#objects)


## UIWorkflow
> The top-level model for a server-driven UI-based workflow editing experience.
### Fields
- actionTray: [`UIWorkflowActionTray!`](API-Object#uiworkflowactiontray)
> Contains the actions available to display in the action tray
- body: [`UIWorkflowBody!`](API-Object#uiworkflowbody)
> Contains the main form elements or menu of options available within this workflow
- contentHeader: [`UIWorkflowContentHeader!`](API-Object#uiworkflowcontentheader)
> Contains information about the specific content the customer is affecting in this specific workflow, e.g. 'Add an FAQ'
- contextHeader: [`UIWorkflowContextHeader!`](API-Object#uiworkflowcontextheader)
> Contains information about the subject of the workflow, the context within
> which the user is taking some action, e.g. a title being edited
- globalMenu: [`UIWorkflowGlobalMenu`](API-Object#uiworkflowglobalmenu)
> Contains any Global Menu controls, if required, such as links to alternative experiences
- workflowState: [`UIWorkflowExecutionState!`](API-Object#uiworkflowexecutionstate)
> Contains information about the current workflow execution state
- workflowType: [`UIWorkflowType!`](API-ENUM#uiworkflowtype)
> Indicates the type of operation this workflow is intended for, so that clients can choose appropriate icons etc

[Return to Top](#objects)


## UIWorkflowAction
> Represents an actionable button within a UI workflow.
> Contains all the necessary information to render and handle a workflow action.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the action
- label: [`LocalizedString!`](API-Object#localizedstring)
> Display text for the action
- navigationDirection: [`UIWorkflowActionNavigationDirection`](API-ENUM#uiworkflowactionnavigationdirection)
> Specifies the direction of navigation through a workflow when a customer triggers this action. A client
> can use this field to animate the transition with a horizontal/vertical slide in the direction suggestion,
> if they wish.
> If not provided, the action is assumed to have no inherent direction, ie the action leaves the workflow
> in the same overall state, so clients should not animate the transition beyond showing a loading indicator.
- requiresFormData: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates whether the action needs form data to be submitted in calls to updateUIWorkflow
- type: [`UIWorkflowActionType!`](API-ENUM#uiworkflowactiontype)
> Visual style and importance level of the action

[Return to Top](#objects)


## UIWorkflowActionTray
> Represents the action tray component of a UI workflow.
> Contains the available actions that can be performed in the current workflow state.
### Fields
- actions: [`[UIWorkflowAction!]!`](API-Object#uiworkflowaction)
> The bounded and ordered list of available actions that can be performed in the current workflow state.
> The number of actions available is not expected to be more than three.

[Return to Top](#objects)


## UIWorkflowBody
> Represents the main body content of a UI workflow.
> Contains an ordered collection of UI elements that form the workflow's content.
### Fields
- elements: [`[UIWorkflowElementOrGroup!]!`](API-Object#uiworkflowelementorgroup)
> The bounded and ordered list of UI elements that make up the workflow's body content.
> Clients should always show all workflow body elements, and in the order determined by the server, to ensure the
> workflow is able to be completed correctly. The number of elements is usually less than 5, but a very complex
> workflow may have more.

[Return to Top](#objects)


## UIWorkflowCheckboxFormElement
> Represents a checkbox form element in the UI workflow.
### Fields
- checkboxConstraints: [`CheckboxFieldConstraints`](API-Object#checkboxfieldconstraints)
> Optional checkbox constraints
- checkboxValue: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> The current checkbox 'checked' boolean value
- feedback: [`[UIWorkflowFeedbackElement]`](API-Object#uiworkflowfeedbackelement)
> Optional ordered and bound list of feedback messages associated with this form element (typically 0 or 1 entries).
> Null or 0 entries means there is no feedback to display.
> Clients must respect the order the feedback is returned in.
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the checkbox
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The label text to display next to the checkbox

[Return to Top](#objects)


## UIWorkflowContentHeader
> Represents the content header section of a UI workflow.
> Contains the main heading and optional help resources for the workflow.
### Fields
- heading: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The heading to display as part of the main content panel and its controls
- helpLink: [`HelpLink`](API-Object#helplink)
> An optional help link to display in the Content Header for the customer to get help

[Return to Top](#objects)


## UIWorkflowContextHeader
> Represents the context header section of a UI workflow.
> Provides contextual information about the current workflow being performed.
### Fields
- heading: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The heading to display to the customer to contextualize the workflow, such as 'FAQs' or 'New Title'.
- subject: [`UIWorkflowSubject`](API-Object#uiworkflowsubject)
> The subject const of the workflow (optional).
> In the future we will need to support workflows that create new primaries, so a subject entity will not yet exist.

[Return to Top](#objects)


## UIWorkflowElement
> Union type for all possible UI workflow body elements excluding nested groups.
> Combines all interactive and display elements that can appear in a workflow body or within a nested group.
### Possible Types
- [`UIWorkflowCheckboxFormElement`](API-Object#uiworkflowcheckboxformelement)
- [`UIWorkflowFeedbackCheckboxFormElement`](API-Object#uiworkflowfeedbackcheckboxformelement)
- [`UIWorkflowFeedbackDisplayElement`](API-Object#uiworkflowfeedbackdisplayelement)
- [`UIWorkflowMarkdownDisplayElement`](API-Object#uiworkflowmarkdowndisplayelement)
- [`UIWorkflowMarkdownTextAreaFormElement`](API-Object#uiworkflowmarkdowntextareaformelement)
- [`UIWorkflowRadioGroupFormElement`](API-Object#uiworkflowradiogroupformelement)
- [`UIWorkflowSelectFormElement`](API-Object#uiworkflowselectformelement)
- [`UIWorkflowTextAreaFormElement`](API-Object#uiworkflowtextareaformelement)
- [`UIWorkflowTextFormElement`](API-Object#uiworkflowtextformelement)
- [`UIWorkflowTitleRatingElement`](API-Object#uiworkflowtitleratingelement)

[Return to Top](#objects)


## UIWorkflowElementGroup
> Represents a group of related UI workflow elements.
> Allows for logical grouping and organization of form elements.
### Fields
- elements: [`[UIWorkflowElement!]!`](API-Object#uiworkflowelement)
> The ordered and bound list of UI elements contained in this group
- heading: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Optional heading for the group
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance for this group
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the element group

[Return to Top](#objects)


## UIWorkflowElementOrGroup
> Union type for all possible UI workflow body elements including nested groups.
### Possible Types
- [`UIWorkflowCheckboxFormElement`](API-Object#uiworkflowcheckboxformelement)
- [`UIWorkflowElementGroup`](API-Object#uiworkflowelementgroup)
- [`UIWorkflowFeedbackCheckboxFormElement`](API-Object#uiworkflowfeedbackcheckboxformelement)
- [`UIWorkflowFeedbackDisplayElement`](API-Object#uiworkflowfeedbackdisplayelement)
- [`UIWorkflowMarkdownDisplayElement`](API-Object#uiworkflowmarkdowndisplayelement)
- [`UIWorkflowMarkdownTextAreaFormElement`](API-Object#uiworkflowmarkdowntextareaformelement)
- [`UIWorkflowRadioGroupFormElement`](API-Object#uiworkflowradiogroupformelement)
- [`UIWorkflowSelectFormElement`](API-Object#uiworkflowselectformelement)
- [`UIWorkflowTextAreaFormElement`](API-Object#uiworkflowtextareaformelement)
- [`UIWorkflowTextFormElement`](API-Object#uiworkflowtextformelement)
- [`UIWorkflowTitleRatingElement`](API-Object#uiworkflowtitleratingelement)

[Return to Top](#objects)


## UIWorkflowExecutionState
### Fields
- executionId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A globally unique ID for a customer's specific run through the chosen server-driven workflow
- interactionId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A globally unique ID for the most recent interaction/request regarding this workflow execution
- status: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A debug-friendly string describing the current status of the server-driven workflow being run
- workflowId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A canonical ID assigned to the server-driven UI workflow the customer is interacting with

[Return to Top](#objects)


## UIWorkflowFeedbackCheckboxFormElement
> Represents an element to display in the UI workflow body containing feedback that requires checking of a box by the
> customer to acknowledge the feedback. The current checked or unchecked state is provided within the booleanValue field.
### Fields
- checkboxValue: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Current checked or unchecked state of the acknowledgement checkbox
- feedback: [`ValidationFeedbackGroup!`](API-Object#validationfeedbackgroup)
> Feedback to show the customer
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the feedback element
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Label to show the customer alongside the acknowledgement checkbox

[Return to Top](#objects)


## UIWorkflowFeedbackDisplayElement
> Represents an element to display in the UI workflow body containing feedback about the customer's workflow.
### Fields
- feedback: [`ValidationFeedbackGroup!`](API-Object#validationfeedbackgroup)
> Feedback about the customer's content
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the feedback element

[Return to Top](#objects)


## UIWorkflowFeedbackElement
> Union type for all possible feedback elements in the UI workflow.
> Combines both interactive and display-only feedback elements.
### Possible Types
- [`UIWorkflowFeedbackCheckboxFormElement`](API-Object#uiworkflowfeedbackcheckboxformelement)
- [`UIWorkflowFeedbackDisplayElement`](API-Object#uiworkflowfeedbackdisplayelement)

[Return to Top](#objects)


## UIWorkflowGlobalMenu
> Represents the global menu structure for the UI workflow system.
> Contains navigation items that appear in the global header.
### Fields
- menuItems: [`[UIWorkflowGlobalMenuItem!]!`](API-Object#uiworkflowglobalmenuitem)
> Bounded list of menu items to show in the global header.
> Number of items is not expected to grow beyond just a few entries.

[Return to Top](#objects)


## UIWorkflowGlobalMenuItem
> The set of possible menu item entry types
### Possible Types
- [`UIWorkflowGlobalMenuItemLink`](API-Object#uiworkflowglobalmenuitemlink)

[Return to Top](#objects)


## UIWorkflowGlobalMenuItemLink
### Fields
- label: [`LocalizedString!`](API-Object#localizedstring)
> The localized label for the link
- linkType: [`UIWorkflowGlobalMenuItemLinkType!`](API-ENUM#uiworkflowglobalmenuitemlinktype)
> The type of link, such as navigation
- url: [`URL!`](API-Scalar#url)
> The target URL for the link

[Return to Top](#objects)


## UIWorkflowLocalizedStringInputOption
> Represents a localized string for an input option in a multi-option form component such as a dropdown menu
> or a radio button group.
### Fields
- text: [`LocalizedString!`](API-Object#localizedstring)
> The text to display for this option in the form element
- value: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The value to set for the form element if this option is chosen by the customer

[Return to Top](#objects)


## UIWorkflowMarkdownDisplayElement
> Represents a block of markdown text to display within the body of UI workflow form.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the element
- markdown: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The markdown content to display

[Return to Top](#objects)


## UIWorkflowMarkdownTextAreaFormElement
> Represents a markdown-enabled text area input form element in the UI workflow.
### Fields
- feedback: [`[UIWorkflowFeedbackElement]`](API-Object#uiworkflowfeedbackelement)
> Optional ordered and bound list of feedback messages associated with this form element (typically 0 or 1 entries).
> Null or 0 entries means there is no feedback to display.
> Clients must respect the order the feedback is returned in.
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the text input
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The label text to display above the text input
- markdownTextAreaConstraints: [`MarkdownTextAreaFieldConstraints`](API-Object#markdowntextareafieldconstraints)
> Optional validation constraints for the markdown text area input
- markdownTextAreaValue: [`Markdown`](API-Object#markdown)
> The current markdown text area value, if present

[Return to Top](#objects)


## UIWorkflowRadioGroupFormElement
> Represents a radio button group form element in a UI workflow.
### Fields
- feedback: [`[UIWorkflowFeedbackElement]`](API-Object#uiworkflowfeedbackelement)
> Optional ordered and bound list of feedback messages associated with this form element (typically 0 or 1 entries).
> Null or 0 entries means there is no feedback to display.
> Clients must respect the order the feedback is returned in.
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the form element
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The label text to display for this radio group element
- radioGroupConstraints: [`RadioGroupFieldConstraints`](API-Object#radiogroupfieldconstraints)
> Optional validation constraints for this radio group
- radioGroupOptions: [`[UIWorkflowRadioOption!]!`](API-Object#uiworkflowradiooption)
> The available radio button options
- radioGroupValue: [`String`](API-SCALAR#builtin-graphql-scalars)
> The value of the currently selected radio button option, if present

[Return to Top](#objects)


## UIWorkflowRadioOption
> The set of possible radio group option types. Currently just one is available, but in the future we anticipate
> Title, Name and Company-entity option types, so using a Union for extensibility.
### Possible Types
- [`UIWorkflowLocalizedStringInputOption`](API-Object#uiworkflowlocalizedstringinputoption)

[Return to Top](#objects)


## UIWorkflowSelectFormElement
> Represents a select dropdown form element in a UI workflow.
### Fields
- feedback: [`[UIWorkflowFeedbackElement]`](API-Object#uiworkflowfeedbackelement)
> Optional ordered and bound list of feedback messages associated with this form element (typically 0 or 1 entries).
> Null or 0 entries means there is no feedback to display.
> Clients must respect the order the feedback is returned in.
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the form element
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The label text to display for this select dropdown element
- selectConstraints: [`SelectFieldConstraints`](API-Object#selectfieldconstraints)
> Optional validation constraints for this select dropdown
- selectOptions: [`[UIWorkflowSelectOption!]!`](API-Object#uiworkflowselectoption)
> The available options a customer can select from
- selectValue: [`String`](API-SCALAR#builtin-graphql-scalars)
> The value of the currently selected option, if present

[Return to Top](#objects)


## UIWorkflowSelectOption
> The set of possible select option types. Currently just one is available, but in the future we anticipate
> Title, Name and Company-entity option types, so using a Union for extensibility.
### Possible Types
- [`UIWorkflowLocalizedStringInputOption`](API-Object#uiworkflowlocalizedstringinputoption)

[Return to Top](#objects)


## UIWorkflowSubject
> The set of possible workflow subjects
### Possible Types
- [`Company`](API-Object#company)
- [`Name`](API-Object#name)
- [`Title`](API-Object#title)

[Return to Top](#objects)


## UIWorkflowTextAreaFormElement
> Represents a text area input form element in the UI workflow.
### Fields
- feedback: [`[UIWorkflowFeedbackElement]`](API-Object#uiworkflowfeedbackelement)
> Optional ordered and bound list of feedback messages associated with this form element (typically 0 or 1 entries).
> Null or 0 entries means there is no feedback to display.
> Clients must respect the order the feedback is returned in.
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the text input
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The label text to display above the text input
- textAreaConstraints: [`TextAreaFieldConstraints`](API-Object#textareafieldconstraints)
> Optional validation constraints for the text area input
- textAreaValue: [`String`](API-SCALAR#builtin-graphql-scalars)
> The current text area value, if present

[Return to Top](#objects)


## UIWorkflowTextFormElement
> Represents a text input form element in the UI workflow.
### Fields
- feedback: [`[UIWorkflowFeedbackElement]`](API-Object#uiworkflowfeedbackelement)
> Optional ordered and bound list of feedback messages associated with this form element (typically 0 or 1 entries).
> Null or 0 entries means there is no feedback to display.
> Clients must respect the order the feedback is returned in.
- helpLink: [`HelpLink`](API-Object#helplink)
> Optional help link providing additional guidance
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the text input
- label: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> The label text to display above the text input
- textConstraints: [`TextFieldConstraints`](API-Object#textfieldconstraints)
> Optional validation constraints for the text input
- textValue: [`String`](API-SCALAR#builtin-graphql-scalars)
> The current text value, if present

[Return to Top](#objects)


## UIWorkflowTitleRatingElement
> Represents an element in the form to let a customer rate the title specified.
> Clients are expected to use their idiomatic title rating control and to make calls to update the customer's
> rating on-demand rather than treat this as part of a larger workflow form submission.
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique identifier for the rating element
- title: [`Title!`](API-Object#title)
> The title being rated

[Return to Top](#objects)


## UpdateUserProfileFeedback
### Fields
- validationFeedback: [`ValidationFeedback`](API-Object#validationfeedback)
> Validation feedback on a user's profile update.
> Null is returned when there is no validationFeedback.

[Return to Top](#objects)


## User
> User Type available only for authenticated users
> Includes private info.
> Also includes public info in profile field.
> Includes optional ProStatus and StaffStatus fields.
### Fields
- displayName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> User's first name, or nickname if no first name was provided
- feedbackGiven: [`FeedbackGiven!`](API-Object#feedbackgiven)
> Returns whether the user has given feedback for that particular feature
- fullName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> User's full name, or empty string if no name provided
- interests: [`UserInterestsConnection!`](API-Object-Connection#userinterestsconnection)
> Returns the current user's list of interests. Currently only 50 interests can be stored.
- isAmazonAccount: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Returns if account is Amazon Account Pool (AAP) account or already converted to AAP account.
- linkedAuthProviders: [`[LinkedAuthProvider!]!`](API-Object#linkedauthprovider)
> Returns the linked providers available for the authenticated customer.
- preferredLanguage: [`String`](API-SCALAR#builtin-graphql-scalars)
> A setting of the users preferred language, composed of ISO 369-1 code dash ISO 3166-1/UN M.49 code
> or null if no such preferred language is defined.
- preferredStreamingProviders: [`UserPreferredStreamingProvidersOutput!`](API-Object#userpreferredstreamingprovidersoutput)
> Returns the list of watch providers of user
- proStatus: [`ProStatus`](API-Object#prostatus)
- profile: [`UserProfile!`](API-Object#userprofile)
- ratingsPrivacy: [`RatingsPrivacy`](API-Object#ratingsprivacy)
> Returns the current user's ratings privacy setting.
- staffStatus: [`StaffStatus`](API-Object#staffstatus)
> If staffStatus is null, the user account is not marked as staff
- titleDisplay: [`TitleDisplayOutput!`](API-Object#titledisplayoutput)
> Returns the current user's title display settings.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## UserConsentOutput
### Fields
- consent: [`Consent`](API-Object#consent)
> Detailed consent information.
- consentOperation: [`ConsentOperation`](API-ENUM#consentoperation)
> Whether the user has opted in or out of the consent.
> Is a required return field for all but TRACKING_COOKIE consent operations
- consentType: [`ConsentType!`](API-ENUM#consenttype)
> The type of consent a user has opted in or out of.

[Return to Top](#objects)


[Return to Top](#objects)


## UserLinkedAuthProviderStatusesOutput
### Fields
- providers: [`[AuthProviderStatus!]!`](API-Object#authproviderstatus)

[Return to Top](#objects)


## UserNotification
> Entity type of a single notification in the Notification Center.
### Fields
- header: [`LocalizedString!`](API-Object#localizedstring)
> Header text of the notification. Could be the notification type like Now Streaming, New Trailer.
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Unique id of the notification returned from Notification Service.
- image: [`MediaServiceImage`](API-Object#mediaserviceimage)
> Attached image of the notification. Returns null if it does not have an image (e.g., system notification).
- lastUpdated: [`DateTime!`](API-Scalar#datetime)
> Last updated time of the notification.
- primaryContent: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Main content of the notification. e.g., XXX from your watchlist is streaming on YYY.
- secondaryContent: [`LocalizedString`](API-Object#localizedstring)
> Secondary text of the notification, e.g., Because you followed XXX. Returns null if it has no value.
- url: [`URL`](API-Scalar#url)
> URL deep link/navigate to when the notification is clicked. Returns null if it has no link.

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## UserPreferredStreamingProvidersOutput
### Fields
- streamingProviders: [`WatchProviderConnection!`](API-Object-Connection#watchproviderconnection)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Returns the total number of streaming providers stored

[Return to Top](#objects)


## UserProfile
> User type
> Extends external type.
### Fields
- bio: [`UserProfileBio`](API-Object#userprofilebio)
> The user's profile biography
> 
> ---------------------
> Graphlet Details:
> - Name: userProfile
> - CTI: IMDb/GraphQL/UserProfile
> - Affected by headers: x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- creationDate: [`DateTime`](API-Scalar#datetime)
> The date that this IMDb User Profile was created.
> There are some active users whose accounts do not have a creation date. Field will return null response for those cases.
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
- primaryImage: [`UserProfileImage`](API-Object#userprofileimage)
> The user's profile primary image
> 
> ---------------------
> Graphlet Details:
> - Name: userProfile
> - CTI: IMDb/GraphQL/UserProfile
> - Affected by headers: x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- userId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: contributor
> - CTI: IMDb/GraphQL/Contributor
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-contributors-tech
- username: [`UserProfileUsername`](API-Object#userprofileusername)
> The user's profile username aka nickname
> 
> ---------------------
> Graphlet Details:
> - Name: userProfile
> - CTI: IMDb/GraphQL/UserProfile
> - Affected by headers: x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video

[Return to Top](#objects)


## UserProfileBio
### Fields
- status: [`UserProfileBioUpdateStatus`](API-Object#userprofilebioupdatestatus)
> The status of any PENDING or REJECTED updates to a user's profile bio when a user is viewing their own profile.
> This will return null if a user is not logged in OR if a logged in user is viewing someone else's profile.
- text: [`Markdown`](API-Object#markdown)
> When a user is viewing someone else's profile this will return the live published profile bio aka the most recently
> ACCEPTED update.
> 
> When a user is logged in AND viewing their own profile AND they have a PENDING update this will return the pending
> profile bio, otherwise this will return the live published profile bio.

[Return to Top](#objects)


## UserProfileBioUpdateStatus
### Fields
- lastUpdated: [`DateTime`](API-Scalar#datetime)
> A UTC timestamp of when the user profile bio update status was most recently updated
- modifiedItem: [`Markdown`](API-Object#markdown)
> The user profile bio submitted for update.
> 
> This field will always be returned as part of the mutation response as well as when the updateStatus is PENDING.
- updateFeedback: [`[UpdateUserProfileFeedback]`](API-Object#updateuserprofilefeedback)
> Feedback regarding the user profile bio update
- updateStatus: [`UserProfileUpdateStatus!`](API-ENUM#userprofileupdatestatus)
> The status of the user profile bio update.

[Return to Top](#objects)


## UserProfileImage
### Fields
- image: [`Image`](API-Object#image)
> When a user is viewing someone else's profile this will return the live published profile image aka the most
> recently ACCEPTED update.
> 
> When a user is logged in AND viewing their own profile AND they have a PENDING update this will return the pending
> profile image, otherwise this will return the live published profile image.
- status: [`UserProfileImageUpdateStatus`](API-Object#userprofileimageupdatestatus)
> The status of any PENDING or REJECTED updates to a user's profile image when a user is viewing their own profile.
> This will return null if a user is not logged in OR if a logged in user is viewing someone else's profile.

[Return to Top](#objects)


## UserProfileImageUpdateStatus
### Fields
- lastUpdated: [`DateTime`](API-Scalar#datetime)
> A UTC timestamp of when the user profile image update status was most recently updated
- modifiedItem: [`Image`](API-Object#image)
> The user profile image submitted for update.
> 
> This field will only be returned as part of the mutation response when the updateStatus is ACCEPTED or PENDING.
> When the updateStatus is REJECTED, modifiedItem will be null
- updateFeedback: [`[UpdateUserProfileFeedback]`](API-Object#updateuserprofilefeedback)
> Feedback regarding the user profile image update
- updateStatus: [`UserProfileUpdateStatus!`](API-ENUM#userprofileupdatestatus)
> The status of the user profile image update

[Return to Top](#objects)


[Return to Top](#objects)


## UserProfileUsername
### Fields
- status: [`UserProfileUsernameUpdateStatus`](API-Object#userprofileusernameupdatestatus)
> The status of any PENDING or REJECTED updates to a user's profile bio when a user is viewing their own profile.
> This will return null if a user is not logged in OR if a logged in user is viewing someone else's profile.
- text: [`String`](API-SCALAR#builtin-graphql-scalars)
> When a user is viewing someone else's profile this will return the live published username aka the most recently
> ACCEPTED update.
> 
> When a user is logged in AND viewing their own profile AND they have a PENDING update this will return the pending
> username, otherwise this will return the live published username.
> 
> Null is returned when a user has no username.

[Return to Top](#objects)


## UserProfileUsernameUpdateStatus
### Fields
- lastUpdated: [`DateTime`](API-Scalar#datetime)
> A UTC timestamp of when the user profile username update status was most recently updated
- modifiedItem: [`String`](API-SCALAR#builtin-graphql-scalars)
> The user profile username submitted for update.
> 
> This field will always be returned as part of the mutation response as well as when the updateStatus is PENDING.
- updateFeedback: [`[UpdateUserProfileFeedback]`](API-Object#updateuserprofilefeedback)
> Feedback regarding the user profile username update
- updateStatus: [`UserProfileUpdateStatus!`](API-ENUM#userprofileupdatestatus)
> The status of the user profile username update.

[Return to Top](#objects)


## UserReaction
> Defines a reaction made by a user
### Fields
- entityId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The entity id that the user reacted upon, e.g. a viconst
- lastUpdated: [`DateTime!`](API-Scalar#datetime)
> Timestamp of when the user last performed this reaction on an entity
- reaction: [`Reaction!`](API-Object#reaction)
> The user's reaction

[Return to Top](#objects)


[Return to Top](#objects)


[Return to Top](#objects)


## ValidationFeedback
### Fields
- message: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Localized message of validation feedback, providing further detail for the user
- status: [`ValidationFeedbackStatus!`](API-ENUM#validationfeedbackstatus)
> Status of the validation feedback
- title: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Localized displayable title for validation feedback.
> Null is returned when there is no detailed message.

[Return to Top](#objects)


## ValidationFeedbackContent
> Represents the localized feedback content to be displayed to the customer within a given feedback dialog/alert
### Fields
- helpLink: [`HelpLink`](API-Object#helplink)
> An optional help link, to provide additional guidance to customers on how to deal with this specific feedback.
> Not all validation messages will have a dedicated help link available.
- message: [`LocalizedMarkdown`](API-Object#localizedmarkdown)
> Localized message of validation feedback, providing further detail for the user.
> Null is returned when there is no detailed message.
- title: [`LocalizedMarkdown!`](API-Object#localizedmarkdown)
> Localized displayable title for validation feedback.

[Return to Top](#objects)


## ValidationFeedbackGroup
> Represents multiple validation feedback messages of the same status/severity level.
> Enables clients to more easily aggregate/group a list of related messages under the same message dialog/alert.
### Fields
- feedbackItems: [`[ValidationFeedbackContent!]!`](API-Object#validationfeedbackcontent)
> Bounded, ordered list of feedback messages sharing the same status, to show the customer.
> Should never be more than a few feedback messages.
- status: [`ValidationFeedbackStatus!`](API-ENUM#validationfeedbackstatus)
> The common status for all feedback messages in this group

[Return to Top](#objects)


## VanityUrl
### Fields
- label: [`String`](API-SCALAR#builtin-graphql-scalars)
- name: [`Name!`](API-Object#name)
> The name page associated with this vanity URL
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The full vanity URL, e.g. https://imdb.me/abc
- urlPath: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The path of the vanity URL excluding the leading slash.
> For example, if full vanity URL is 'https://imdb.me/abc', then 'urlPath' will be 'abc'.

[Return to Top](#objects)


## Video
> Video type
> Extends external type.
### Fields
- appAdURL: [`URL`](API-Scalar#url)
> Fetches the ad URL for a video ad on app clients
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
- appAdURLV2: [`URL`](API-Scalar#url)
> Fetches the ad URL for a video ad on app clients
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
- contentType: [`VideoContentType`](API-Object#videocontenttype)
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- createdDate: [`DateTime`](API-Scalar#datetime)
> The date the video was uploaded. Not all videos may have the createdDate datum.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- description: [`LocalizedString`](API-Object#localizedstring)
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
- isMature: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether this video contains content inappropriate for more sensitive viewers
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- name: [`LocalizedString!`](API-Object#localizedstring)
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- personalizedSuggestedVideos: [`PersonalizedSuggestedVideosConnection`](API-Object-Connection#personalizedsuggestedvideosconnection)
> Personalized suggested videos for a given videoId. Unique per user. Limit of 50.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
- playbackURLs: [`[PlaybackURL!]!`](API-Object#playbackurl)
> The URLs that can be used by video players to playback the content of the video.
> This is a very finite set of known encodings thus there is no pagination available
> to the caller, but if the caller only supports a particular mime type(s) or
> resolution(s) it can filter to those criteria.
> 
> ---------------------
> Graphlet Details:
> - Name: videoPlayback
> - CTI: IMDb/GraphQL/Video Playback
> - Affected by headers: x-imdb-detected-country
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-community-and-video
- previewURLs: [`[PlaybackURL!]!`](API-Object#playbackurl)
> The URLs containing the preview manifest of the video.
> Currently the list will only have HLS preview manifest.
> 
> ---------------------
> Graphlet Details:
> - Name: videoPlayback
> - CTI: IMDb/GraphQL/Video Playback
> - Affected by headers: x-imdb-detected-country
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-community-and-video
- primaryTitle: [`Title`](API-Object#title)
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- providerType: [`VideoProviderType!`](API-Object#videoprovidertype)
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- reactionsSummary: [`ReactionsSummary`](API-Object#reactionssummary)
> Cacheable
> Sorted by aggregate count, descending
> Vends the list of the current reactions, and their associated counts, for this entity
> 
> ---------------------
> Graphlet Details:
> - Name: reactions
> - CTI: IMDb/GraphQL/Reactions
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-video
- recommendedTimedTextTrack: [`VideoTimedTextTrack`](API-Object#videotimedtexttrack)
> Returns a recommended VideoTimedTextTrack for a given videoId. To be used in situations clients want to display a
> VideoTimedTextTrack but a user hasn't made an explicit language selection (ex. auto-play). The recommended
> VideoTimedTextTrack is determined using the header x-imdb-user-language and criteria defined by business.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- relatedNames: [`VideoNameRelationConnection`](API-Object-Connection#videonamerelationconnection)
> Names related to the given video. Results capped to first 100
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- relatedTitles: [`VideoTitleRelationConnection`](API-Object-Connection#videotitlerelationconnection)
> Titles related to the given video. Results capped to first 100
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- relatedVideos: [`VideoConnection`](API-Object-Connection#videoconnection)
> Videos related to the current video. The results will be capped to 100.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- runtime: [`VideoRuntime`](API-Object#videoruntime)
> Runtime is required for vi consts but not for vc consts
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- thumbnail: [`Thumbnail!`](API-Object#thumbnail)
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- timedTextTracks: [`[VideoTimedTextTrack]`](API-Object#videotimedtexttrack)
> Returns a list of available VideoTimedTextTracks for a given videoId, sorted alphabetically.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- userReactions: [`[UserReaction]`](API-Object#userreaction)
> Not cacheable
> Sorted by most recently reacted
> Vends the list of reactions the user has already provided
> Requires the x-imdb-customer-id header from a logged-in user
> 
> ---------------------
> Graphlet Details:
> - Name: reactions
> - CTI: IMDb/GraphQL/Reactions
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-video
- videoDimensions: [`VideoDimensions`](API-Object#videodimensions)
> Dimension sizing information for this video
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
- webAdURL: [`URL`](API-Scalar#url)
> Fetches the ad URL for a video ad on web (desktop and mobile web) clients
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
- webAdURLV2: [`URL`](API-Scalar#url)
> Fetches the ad URL for a video ad on web (desktop and mobile web) clients
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public

[Return to Top](#objects)


[Return to Top](#objects)


## VideoContentType
### Fields
- displayName: [`LocalizedString!`](API-Object#localizedstring)
> A localized version of the content type for display purposes
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The ID of the content type. This should not be hard-coded, and should always be fetched at runtime.
> These IDs may change over time

[Return to Top](#objects)


## VideoDimensions
### Fields
- appearance: [`VideoAppearance!`](API-ENUM#videoappearance)
> The bucketed classification of the video's aspect ratio, either VERTICAL HORIZONTAL or SQUARE
> This value is primarily meant for logging metadata, and as such these buckets are subject to change
> and should not be assumed to apply to any particular aspect ratio
- aspectRatio: [`Float!`](API-SCALAR#builtin-graphql-scalars)
> The aspect ratio of the video expressed as a value X where X:1 is the aspect ratio
- height: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The height of the source uploaded video file in pixels. Note that individual encodings may have smaller values due to scaling
- width: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The width of the source uploaded video file in pixels. Note that individual encodings may have smaller values due to scaling

[Return to Top](#objects)


## VideoFacets
> Response facets are impacted by the VideosQueryFilter. All types, nameConstraints, and titleConstraints filter options
> will be included in the facet results, even if just set to a count of 0
### Fields
- names: [`[VideoNameFacet]`](API-Object#videonamefacet)
> Video names with counts of how many videos are of that name, sorted by their counts in descending order
- titles: [`[VideoTitleFacet]`](API-Object#videotitlefacet)
> Video titles with counts of how many videos are of that title, sorted by their counts in descending order
- types: [`[VideoTypeFacet]`](API-Object#videotypefacet)
> Video types with counts of how many videos are of that type, sorted by their counts in descending order

[Return to Top](#objects)


## VideoMedia
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> IMDb viconst
- name: [`LocalizedString!`](API-Object#localizedstring)
- primaryImage: [`MediaServiceImage`](API-Object#mediaserviceimage)
- runtime: [`VideoRuntime`](API-Object#videoruntime)

[Return to Top](#objects)


## VideoNameFacet
> Provides information on how many videos in a gallery match the specified video name
### Fields
- name: [`Name!`](API-Object#name)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


## VideoProviderType
### Fields
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> The ID representing the Video source provider type. eg: 'amzn1.imdb.video.providertype.staff'

[Return to Top](#objects)


## VideoRecommendationsAdItem
> Clients are to request the corresponding ad data. See VideoRecommendationsAdType documentation for corresponding queries.
> Any other metadata for ads in this context goes here
### Fields
- adType: [`VideoRecommendationsAdType!`](API-ENUM#videorecommendationsadtype)
- transitionDelay: [`Float`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


## VideoRecommendationsItem
### Possible Types
- [`VideoRecommendationsAdItem`](API-Object#videorecommendationsaditem)
- [`VideoRecommendationsVideoItem`](API-Object#videorecommendationsvideoitem)

[Return to Top](#objects)


## VideoRecommendationsVideoItem
> The video to be displayed to customers
> Any other metadata for the video in this context goes here
> 
> 'video' will be null when we try to return a video that is unavailable (e.g. availability block, geo-block)
### Fields
- video: [`Video`](API-Object#video)

[Return to Top](#objects)


## VideoRuntime
> Types
### Fields
- unit: [`TimeUnit!`](API-ENUM#timeunit)
- value: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## VideoTimedTextTrack
> Represents a single VideoTimedTextTrack that can be used to display text that is synced with a video's audio during
> video playback. Contains a URL, language, and a descriptive displayName. For a given video language (ex. en-US) pairing
> only a single VideoTimedTextTrack will be returned, based on accessibility criteria defined by business.
### Fields
- displayName: [`LocalizedString!`](API-Object#localizedstring)
> A short description of the VideoTimedTextTrack experience suitable for displaying to the customer to set
> expectations. This may be used in the video player menu. The displayName language is the language of the
> VideoTimedTextTrack. (Ex. `English` for `en-US`, `Française` for`fr-FR`)
- language: [`Language!`](API-Scalar#language)
> The language for a VideoTimedTextTrack
- refTagFragment: [`String!`](API-SCALAR#builtin-graphql-scalars)
> A fragment to include in ref markers that references this VideoTimedTextTrack, for example 'cc-es-SP'.
> The length of this string will not exceed 11 characters.
- type: [`VideoTimedTextTrackType!`](API-ENUM#videotimedtexttracktype)
> The type for a VideoTimedTextTrack
- url: [`URL!`](API-Scalar#url)
> A URL that can be used in a video player to display the contents of the VideoTimedTextTrack.
> It may or may not be valid for a limited time and thus is intended for immediate use by the caller.

[Return to Top](#objects)


## VideoTitleFacet
> Provides information on how many videos in a gallery match the specified video title
### Fields
- title: [`Title!`](API-Object#title)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


[Return to Top](#objects)


## VideoTypeFacet
> Provides information on how many videos in a gallery match the specified video type
### Fields
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- type: [`VideoContentType!`](API-Object#videocontenttype)
> Video Type information including display label

[Return to Top](#objects)


## VideoTypeWithVideos
### Fields
- videoType: [`VideoContentType!`](API-Object#videocontenttype)
> The video type common for all of the associated videos
- videos: [`VideoTypesConnection`](API-Object-Connection#videotypesconnection)
> The first page of videos in each category

[Return to Top](#objects)


[Return to Top](#objects)


## WatchOption
### Fields
- description: [`LocalizedString`](API-Object#localizedstring)
> Description of the watch option with more details.
- link: [`URL!`](API-Scalar#url)
> Returns a link that navigates either to the content or a landing page for the content.
- promoted: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Returns true if the watch option's provider is promoted. False or null means that it is not promoted
> Promoted provider feature is no longer supported by the Ads team - https://sim.amazon.com/issues/W2W-170. The field will always return false.
- provider: [`WatchProvider!`](API-Object#watchprovider)
> Provider of the watch option
- providerName: [`LocalizedString!`](API-Object#localizedstring)
> The name of the provider for the watch option.
- providerRefTagFragment: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The provider suffix that can be added to the refTag attached to the link
- shortDescription: [`LocalizedString`](API-Object#localizedstring)
> Description of the watch option with shortened details.
- shortTitle: [`LocalizedString!`](API-Object#localizedstring)
> The short display text for the watch option. (call to action for the button)
> This can be used for buttons where concise naming is required.
- title: [`LocalizedString!`](API-Object#localizedstring)
> The display text for the watch option. (call to action for the button)
> This can be used for a descriptive call to action.

[Return to Top](#objects)


[Return to Top](#objects)


## WatchProvider
### Fields
- description: [`LocalizedString`](API-Object#localizedstring)
> Description of the watch option with more details.
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
- isPopular: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates whether the provider is a popular one in the client's region
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- isSupported: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Indicates whether the watch provider is supported for the client's location and platform
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- logos: [`WatchProviderLogos`](API-Object#watchproviderlogos)
> Watch provider logos.
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- name: [`LocalizedString!`](API-Object#localizedstring)
> The name of this watch option provider, for example 'Prime Video'
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- refTagFragment: [`String!`](API-SCALAR#builtin-graphql-scalars)
> Fragment to include in ref markers that reference this WatchProvider, for example 'netflix'
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
- watchOptionCategoryType: [`WatchOptionCategoryType`](API-ENUM#watchoptioncategorytype)
> Category type which describes the watch provider so client can categorize
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech

[Return to Top](#objects)


## WatchProviderLogos
> Types
### Fields
- icon: [`MediaServiceImage`](API-Object#mediaserviceimage)
> Square image. Ex. It may be used in front of providers in the WatchOptions dialog
- slate: [`MediaServiceImage`](API-Object#mediaserviceimage)
> Rectangular image. Ex. It may be used as a slate in the WatchOptions carousel

[Return to Top](#objects)


## WatchedStatus
### Fields
- firstWatched: [`DateTime`](API-Scalar#datetime)
> The time the first watch signal was received.
- isWatched: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether this title has been watched before.
- remainingWatchedSourceTypes: [`[TitleWatchedSourceType]`](API-ENUM#titlewatchedsourcetype)
> Lists all the sources of the remaining watch signals.

[Return to Top](#objects)


## WatchlistStatistics
### Fields
- displayableCount: [`LocalizedDisplayableCount`](API-Object#localizeddisplayablecount)
> Displayable Count of total number of users who have added the title to their watchlist
- totalCount: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The total number of users who have added the title to their watchlist

[Return to Top](#objects)


## WebAdCreativeInfo
> AdCreativeInfo with additional web-specific fields.
> This should be merged with the AdSlot type used for apps in future schema consolidation.
### Fields
- aaxAdType: [`String`](API-SCALAR#builtin-graphql-scalars)
> Type of ad product, provided if ad contains creative from Amazon Ad Exchange
- adProductType: [`AdProductType`](API-Object#adproducttype)
> Ad product type information, provided if ad contains creative
- creativeId: [`String`](API-SCALAR#builtin-graphql-scalars)
> ID of the creative, provided if ad contains creative
- isEligibleFor3pAd: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag that determines if the ad slot is eligible to run 3p auction
- isEligibleForRefresh: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag that determines if the slot is eligible for automatic ad refresh
- isPremium: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag used to communicate if the ad returned is premium
- size: [`CreativeSize!`](API-Object#creativesize)
> Height and width of the returned creative
- slotMarkup: [`String!`](API-SCALAR#builtin-graphql-scalars)
> HTML markup for the slot containing the ad creative

[Return to Top](#objects)


## WebAdSlot
> AdSlot with additional web-specific fields.
> This should be merged with the AdSlot type used for apps in future schema consolidation.
### Fields
- adFeedbackUrl: [`URL`](API-Scalar#url)
> Ad feedback URL to be linked in the sponsored label of the ad.
> This will be null for ad slots not containing a creative, such as the SIS pixel or placeholders.
- creativeInfo: [`WebAdCreativeInfo!`](API-Object#webadcreativeinfo)
> The creative metadata and slotsMarkup returned for the given ad slot
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the ad slot

[Return to Top](#objects)


[Return to Top](#objects)


## WebAdsConfigOutput
> Output from the webAdsConfig operation containing all information needed to request ads
### Fields
- apsSlotInfoMap: [`[WebApsSlotInfo!]!`](API-Object#webapsslotinfo)
> APS slot information for Amazon Publisher Services integration
- areSlotsEnabled: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag indicating if ads slots are enabled on the page.
> This can be false if ads are blocked by targeting, not allowed on a specific page,
> or if the BigRedButton is used to disable display ads.
- hasPremiumAd: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag indicating if the page has premium ads
- headerMarkup: [`String!`](API-SCALAR#builtin-graphql-scalars)
> HTML markup to be included in the head of the document
- isAdRefreshEnabled: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag indicating if ad refresh is enabled
- plaidOverrides: [`[PlaidOverride!]!`](API-Object#plaidoverride)
> PLAID overrides for the page
- responsiveSlotSizes: [`[WebResponsiveSlotSize!]!`](API-Object#webresponsiveslotsize)
> Breakpoint to ad size mappings for responsive AdSlot
- slots: [`[WebAdSlot!]!`](API-Object#webadslot)
> List of ad slots available on the page

[Return to Top](#objects)


[Return to Top](#objects)


## WebAdsOutput
> Output for the webAds query
### Fields
- hasPremiumAd: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag indicating if any premium ads are present
- isRefreshRequest: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Flag indicating if request was for automatic ad refresh.
> The resolver will set this as true if refreshableSlots input was populated.
- responsiveResizingDisabledSlots: [`[WebResponsiveResizingDisabledSlot!]!`](API-Object#webresponsiveresizingdisabledslot)
> Mapping of slots with resizing re-fetch disabled to their blocked breakpoints
- slots: [`[WebAdSlot!]!`](API-Object#webadslot)
> A list of ad slots and their creative info

[Return to Top](#objects)


## WebApsSlotInfo
> Information about an APS slot for Amazon Publisher Services integration
### Fields
- apsSlot: [`ApsSlot!`](API-Object#apsslot)
> Identifiers for the ad slot
- apsSlotParams: [`[ApsSlotParam!]!`](API-Object#apsslotparam)
> Parameters for the ad slot
- slotName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the ad slot

[Return to Top](#objects)


## WebResponsiveResizingDisabledBreakpoint
> Viewport breakpoint with disabled flag
### Fields
- breakpoint: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The width in pixels of the breakpoint
- isDisabled: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether responsive resizing is disabled for this breakpoint

[Return to Top](#objects)


## WebResponsiveResizingDisabledSlot
> Slot with responsive resizing disabled
### Fields
- breakpoints: [`[WebResponsiveResizingDisabledBreakpoint!]!`](API-Object#webresponsiveresizingdisabledbreakpoint)
> The breakpoints for which responsive resizing is disabled
- name: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the slot

[Return to Top](#objects)


## WebResponsiveSlotSize
> Mapping between slot names and their size configurations for different viewport breakpoints
### Fields
- breakpoints: [`[WebViewportBreakpointSlotSize!]!`](API-Object#webviewportbreakpointslotsize)
> List of viewport breakpoints and corresponding ad sizes
- slotName: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The name of the ad slot

[Return to Top](#objects)


## WebViewportBreakpointSlotSize
> Viewport breakpoint configuration for responsive ad sizing
### Fields
- breakpoint: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The maximum window width to serve this ad size
- slotSize: [`CreativeSize!`](API-Object#creativesize)
> The ad size for this breakpoint (e.g. 728x90)

[Return to Top](#objects)


## WebsiteLink
### Fields
- label: [`String`](API-SCALAR#builtin-graphql-scalars)
- url: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#objects)


## WebviewVideoPlayer
### Fields
- audioLanguage: [`Language!`](API-Scalar#language)
> Audio language of the video.
- burnedInCaptionsLanguage: [`Language`](API-Scalar#language)
> Language of the burned-in captions. Returns null if there is no burned-in captions.
- description: [`LocalizedString`](API-Object#localizedstring)
> Description of the video.
- webviewUrl: [`String!`](API-SCALAR#builtin-graphql-scalars)
> The customized webview Url.
> Client's info, which is got from the header, will be used to customize this Url
> to contain client-related params.

[Return to Top](#objects)


## WorkAuthorizationCountries
### Fields
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of work authorization items for the person
- workAuthorizations: [`[WorkAuthorizationInCountry!]!`](API-Object#workauthorizationincountry)
> The work authorization items matching input arguments (e.g. 'limit')

[Return to Top](#objects)


## WorkAuthorizationInCountry
### Fields
- country: [`LocalizedDisplayableCountry!`](API-Object#localizeddisplayablecountry)
> A country
- isAuthorized: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
> Whether authorized to work in this country

[Return to Top](#objects)


## YearDisplayableProperty
### Fields
- value: [`Markdown!`](API-Object#markdown)

[Return to Top](#objects)


## YearRange
> A range of years
### Fields
- endYear: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The end year
- year: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The start year

[Return to Top](#objects)


