# API Overview
The following documentation is unofficial. Anything listed in the API files here may change.
See [IMDb Developer](https://developer.imdb.com/documentation/api-documentation/) for the official documentation.

# Endpoints
- Realtime: https://api.graphql.imdb.com/
- Cached: https://caching.graphql.imdb.com/

# Base information
- Brackets, `[ ]`, indicate list
- Exclamation, `!`, indicates non-null
- Supports alias names
- Fragment notation is `... on Type { field1 field2 }`
- Custom Scalars are strings, see the respective description for the format.
- Variables can be used in queries

# Headers
These headers can be set to alter the responses. Many responses are not impacted by these being present or not.
- `x-amzn-customer-id`
- `x-amzn-sessionid`
- `x-amzn-transitive-authentication-token`
- `x-auth-session-customer-id`
- `x-coordinate`
- `x-imdb-adsystem-overrides`
- `x-imdb-client-ip`
- `x-imdb-client-name`
- `x-imdb-client-version`
- `x-imdb-consent-info`
- `x-imdb-customer-id`
- `x-imdb-detected-country`
- `x-imdb-detected-country-region`
- `x-imdb-detected-time-zone`
- `x-imdb-internal-client`
- `x-imdb-non-1p-client`
- `x-imdb-normalized-languages`
- `x-imdb-user-country`
- `x-imdb-user-language`



# Query
These are able to be called against the above endpoints.

### accountDataDialog(input: [AccountDataDialogInput!](API-ENUM#accountdatadialoginput))

Returns: [`AccountDataDialogOutput`](API-Object#accountdatadialogoutput)


> Retrieves the data for displaying account data access dialogs. The function
> returns the text to be displayed for REQUEST, CONFIRM
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### advancedNameSearch(after: [String](API-SCALAR#builtin-graphql-scalars), constraints: [AdvancedNameSearchConstraints](API-Object#advancednamesearchconstraints), first: [Int!](API-SCALAR#builtin-graphql-scalars), jumpToPosition: [Int](API-SCALAR#builtin-graphql-scalars), sort: [AdvancedNameSearchSort](API-Object-Sort#advancednamesearchsort))

Returns: [`AdvancedNameSearchConnection`](API-Object-Connection#advancednamesearchconnection)


> Search all IMDb names based on a wide variety of constraints
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### advancedTitleSearch(after: [String](API-SCALAR#builtin-graphql-scalars), constraints: [AdvancedTitleSearchConstraints](API-Object#advancedtitlesearchconstraints), first: [Int!](API-SCALAR#builtin-graphql-scalars), jumpToPosition: [Int](API-SCALAR#builtin-graphql-scalars), sort: [AdvancedTitleSearchSort](API-Object-Sort#advancedtitlesearchsort))

Returns: [`AdvancedTitleSearchConnection`](API-Object-Connection#advancedtitlesearchconnection)


> Search all IMDb titles based on a wide variety of constraints.
> 
> If a Pro-only constraint is used, the x-imdb-customer-id header is required.
> 
> The following errors can occur if a Pro-only constraint is used:
>   Throws UNAUTHENTICATED if not logged in
>   Throws FORBIDDEN if customer w/o any IMDbPro subscription
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### appAdsInfo

Returns: [`AppAdsInfoOutput`](API-Object#appadsinfooutput)


> Used to fetch advertising related information for IMDb mobile apps.
> Returns an object containing eligibility for apps to serve 3p ads and a configuration map for the slots on each page.
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### appAdsInfoV2

Returns: [`AppAdsInfoOutput`](API-Object#appadsinfooutput)


> Used to fetch advertising related information for IMDb mobile apps.
> Returns an object containing eligibility for apps to serve 3p ads and a configuration map for the slots on each page.
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### badgeGuideEntries(first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`BadgeGuideEntryConnection`](API-Object-Connection#badgeguideentryconnection)


> Get all available badge guide help entries in the system which represent one
> or more badges for providing awarding instructions and context
> e.g. Oscars yearly badges are represented by the Oscars badge guide entry.
> Some entries only represent a single badge, like the IMDb Staff badge.
> Ordering handled by service ranking.
> 
> 22 badge guide entries are supported initially.
> 
> Throws UNSUPPORTED_IMAGE_TYPE if service cannot provide the requested image type
> 
> ---------------------
> Graphlet Details:
> - Name: badges
> - CTI: IMDb/GraphQL/Badges
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pwr-public
### bornToday(first: [Int!](API-SCALAR#builtin-graphql-scalars), today: [MonthDay!](API-Scalar#monthday))

Returns: [`NameSearchConnection`](API-Object-Connection#namesearchconnection)


> At most 30 Names born on the given date, ordered by STARmeter, excluding adult and controversial names.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### boxOfficeWeekendChart(limit: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`BoxOfficeWeekendChart`](API-Object#boxofficeweekendchart)


> Highest-grossing titles at the domestic box office over the most recent weekend.  At most 10 titles.
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
### callToAction(context: [CallToActionContextInput](API-Object#calltoactioncontextinput))

Returns: [`CallToAction`](API-Object#calltoaction)


> Query used to fetch specified CTAs.
> Each CTA is defined as an individual field in CallToAction
> 
> ---------------------
> Graphlet Details:
> - Name: callToAction
> - CTI: IMDb/GraphQL/Call To Action
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### canClaimNamePage

Returns: [`Boolean`](API-SCALAR#builtin-graphql-scalars)


> True if this customer can claim a name page
> 
> Throws UNAUTHENTICATED if customer not authenticated
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### changeLoginSecurityRedirectURL(input: [ChangeLoginSecurityRedirectURLInput!](API-Object#changeloginsecurityredirecturlinput))

Returns: [`ChangeLoginSecurityRedirectURLOutput`](API-Object#changeloginsecurityredirecturloutput)


> \@maxAuthAge=900
> Returns a URL to redirect to for user login & security page
> Throws UNAUTHENTICATED if user needs to reauthenticate
> Throws GRAPHQL_VALIDATION_FAILED if an invalid association handle is provided.
> Throws GRAPHQL_VALIDATION_FAILED if returnURL is not an absolute URL or not an IMDb domain (ends with 'imdb.com') if passed
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### chartNames(after: [String](API-SCALAR#builtin-graphql-scalars), chart: [ChartNameOptions!](API-Object#chartnameoptions), filter: [AdvancedNameSearchConstraints](API-Object#advancednamesearchconstraints), first: [Int!](API-SCALAR#builtin-graphql-scalars), sort: [AdvancedNameSearchSort](API-Object-Sort#advancednamesearchsort))

Returns: [`ChartNameSearchConnection`](API-Object-Connection#chartnamesearchconnection)


> Retrieves data associated with specific ranking chart in ordered ranking by default.
> It supports all filters and sorts, as needed by the Chart pages.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### chartTitles(after: [String](API-SCALAR#builtin-graphql-scalars), chart: [ChartTitleOptions!](API-Object#charttitleoptions), filter: [AdvancedTitleSearchConstraints](API-Object#advancedtitlesearchconstraints), first: [Int!](API-SCALAR#builtin-graphql-scalars), sort: [AdvancedTitleSearchSort](API-Object-Sort#advancedtitlesearchsort))

Returns: [`ChartTitleSearchConnection`](API-Object-Connection#charttitlesearchconnection)


> Retrieves data associated with specific ranking chart in ordered ranking by default.
> It supports all filters and sorts, as needed by the Chart pages.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### cinema(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Cinema`](API-Object#cinema)


> Get a Cinema by it's `ci` const.
>   
> Notes:
>  - Returns null if the cinema doesn't exist.
>   
> Errors:
> - Throws `BAD_USER_INPUT` if `id` isn't a valid `ci` const
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
### claimedName

Returns: [`ClaimedName`](API-Object#claimedname)


> The requesting customer's claimed name information
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### comingSoon(after: [ID](API-SCALAR#builtin-graphql-scalars), comingSoonType: [ComingSoonType!](API-ENUM#comingsoontype), disablePopularityFilter: [Boolean](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), regionOverride: [String](API-SCALAR#builtin-graphql-scalars), releasingOnOrAfter: [Date!](API-Scalar#date), releasingOnOrBefore: [Date](API-Scalar#date), sort: [\[ComingSoonSort\]](API-SCALAR#builtin-graphql-scalars))

Returns: [`TitleSearchConnection`](API-Object-Connection#titlesearchconnection)


> At most 100 titles releasing wide within 45 days of the given Date, ordered by MOVIEmeter, excluding adult titles.
> NOTE: This will return data for the US no matter what x-imdb-user-country value is passed in.
> SEE: https://t.corp.amazon.com/V362117929/communication
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### companies(ids: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Company]`](API-Object#company)


> Output will be in the same order as input, including remapped (returned as
> mapped id) and non-existent consts (returned with null fields)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### company(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Company`](API-Object#company)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### companyMetadata

Returns: [`CompanyMetadata`](API-Object#companymetadata)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### contributorLeaderboards

Returns: [`ContributorLeaderboards`](API-Object#contributorleaderboards)


> Contributor leaderboard queries
> 
> ---------------------
> Graphlet Details:
> - Name: contributor
> - CTI: IMDb/GraphQL/Contributor
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-contributors-tech
### contributorRankings(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [ContributorRankingsFilter!](API-Object-Filter#contributorrankingsfilter), first: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`ContributorLeaderboardRankConnection`](API-Object-Connection#contributorleaderboardrankconnection)


> Return contributor ranking for 1 or more leaderboards in reverse chronological order
> 
> ---------------------
> Graphlet Details:
> - Name: contributor
> - CTI: IMDb/GraphQL/Contributor
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-contributors-tech
### createAccountRedirectURL(input: [CreateAccountRedirectURLInput!](API-Object#createaccountredirecturlinput))

Returns: [`CreateAccountRedirectURLOutput`](API-Object#createaccountredirecturloutput)


> Returns a URL to redirect to for user account creation
> Throws GRAPHQL_VALIDATION_FAILED if an invalid association handle is provided.
> Throws GRAPHQL_VALIDATION_FAILED if returnURL is not an absolute URL or not an IMDb domain (ends with 'imdb.com') if passed
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### creditCategory(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`CreditCategory`](API-Object#creditcategory)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### deletionDialog(input: [DeletionDialogInput!](API-ENUM#deletiondialoginput))

Returns: [`DeletionDialogOutput`](API-Object#deletiondialogoutput)


> Retrieves the data for displaying deletion dialogs. The function returns the
> text to be displayed and, if it's for a deletion REQUEST dialog, a requestId as well.
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### displayAdsForApp(input: [DisplayAdsForAppInput!](API-Object#displayadsforappinput))

Returns: [`AdSlot`](API-Object#adslot)


> Query used to fetch one or more ads for an IMDb app.
> Returns an array of ad slots and their creative info returned from the AAX call
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### displayAdsForAppV2(input: [DisplayAdsForAppInput!](API-Object#displayadsforappinput))

Returns: [`AdSlot`](API-Object#adslot)


> Query used to fetch one or more ads for an IMDb app.
> Returns an array of ad slots and their creative info returned from the AAX call
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### displayablePrompt(constId: [ID!](API-SCALAR#builtin-graphql-scalars), promptType: [PromptType!](API-ENUM#prompttype))

Returns: [`DisplayablePrompt`](API-Object#displayableprompt)


> Determine if a prompt should be displayed
> constId: const id of item to determine if prompt should be displayed for
> promptType: the type of prompt to be displayed
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### emailPreferences(domain: [BusinessDomain](API-ENUM#businessdomain))

Returns: [`EmailPreferences`](API-Object#emailpreferences)


> Retrieves all email preferences for the authenticated user.
>   
> The customer ID is automatically determined from the x-imdb-customer-id header.
> Returns the master marketing preference toggle and all individual email preferences
> categorized by type (marketing and subscription).
>   
> \@throws UNAUTHENTICATED if the customer is not logged in
> 
> ---------------------
> Graphlet Details:
> - Name: notificationPreferences
> - CTI: IMDb/GraphQL/Notification Preferences
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-core-tech
### eventLiveResults(override: [EventLiveResultsOverrideInput](API-Object#eventliveresultsoverrideinput))

Returns: [`EventLiveResults`](API-Object#eventliveresults)


> Data for displaying the live winners for an ongoing award event. If there is no current ongoing event, returns null.
> Server Cache TTL is 15 minutes when null is returned, 30 seconds when data is returned.
> 
> Optionally specify event override to return data for past events or events to be used for testing.
> 
> ---------------------
> Graphlet Details:
> - Name: winnersWidget
> - CTI: IMDb/GraphQL/Winners Widget
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### eventMetadata

Returns: [`EventMetadata`](API-Object#eventmetadata)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### experimental_webAds(input: [Experimental_WebAdsInput!](API-Object-Experimental#experimental_webadsinput))

Returns: [`Experimental_WebAdsOutput`](API-Object-Experimental#experimental_webadsoutput)


> \@experimental Query used to fetch ads for a specific web page.
> Returns ad slots and their creative info for the requested slots.
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### experimental_webAdsConfig(input: [Experimental_WebAdsInput!](API-Object-Experimental#experimental_webadsinput))

Returns: [`Experimental_WebAdsConfigOutput`](API-Object-Experimental#experimental_webadsconfigoutput)


> \@experimental Get configuration information for web ads on a specific page.
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### fanPicksTitles(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [FanPicksFilter](API-Object-Filter#fanpicksfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`FanPicksConnection`](API-Object-Connection#fanpicksconnection)


> Retrieves Fan Picks titles. Max batch size is 100 titles.
>   
> Providing filter input params filters fan picks titles response based on filtering criteria. Currently we support
> filtering by title type movie or tv.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### featureAccess

Returns: [`FeatureAccess`](API-Object#featureaccess)


> Query used to determine if a customer has access to a given feature.
> 
> Each field returns true if the feature access is allowed, false if not.
> Each field will return its default state for logged out customers, and will state its default in its comments.
> 
> This field by itself does not grant access to any data, it just signals to the
> client that they should attempt to access a feature.
> It is intended for low latency gating checks that cannot otherwise be determined by using an entitled API directly,
> for example due to an entitled API being expensive to call at scale, or that there is no corresponding entitled API.
> 
> ---------------------
> Graphlet Details:
> - Name: callToAction
> - CTI: IMDb/GraphQL/Call To Action
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### followedEntities(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [FollowFilter](API-Object-Filter#followfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars), sort: [FollowSort](API-Object-Sort#followsort))

Returns: [`FollowedEntitiesConnection`](API-Object-Connection#followedentitiesconnection)


> Returns a paginated list of the requesting a logged in customer's followed
> entities. By default, the list is sorted by last updated date.
> 
> In this context, entities refers to content the user has followed with a
> unique ID.  This could be publicly available content like an Interest or Name,
> or in the future a user could follow a conversation or a topic.
> 
> Supports page size of at most 250.  Requesting a page size larger than the
> maximum supported will result in the maximum size being returned.
> 
> Throws UNAUTHENTICATED if not logged in as determined via the x-imdb-customer-id header.
> 
> ---------------------
> Graphlet Details:
> - Name: follows
> - CTI: IMDb/GraphQL/Follows
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### forgotPasswordRedirectURL(input: [ForgotPasswordRedirectURLInput!](API-Object#forgotpasswordredirecturlinput))

Returns: [`ForgotPasswordRedirectURLOutput`](API-Object#forgotpasswordredirecturloutput)


> Returns a URL to redirect to for user account forgot password flow
> Throws GRAPHQL_VALIDATION_FAILED if an invalid association handle is provided.
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### getExports(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [ExportFilterByInput](API-Object#exportfilterbyinput), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [GetExportsInput!](API-Object#getexportsinput), sort: [ExportSortByInput](API-Object#exportsortbyinput))

Returns: [`ExportDetailConnection`](API-Object-Connection#exportdetailconnection)


> Retrieves the details of all exports based on the provided input. The identity
> of the owner of the exports is determined by the x-amzn-sessionid header for
> non-logged in users or the x-imdb-customer-id header for logged in users.
> If sort is not provided, export details are sorted by the export's StartedOn
> value in descending order, from the most recent to the oldest.
> Relevant headers: 'x-amzn-sessionid', 'x-imdb-customer-id'
> 
> If the operation fails to complete, a SERVICE_UNAVAILABLE_ERROR will be thrown.
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### getLatestUIWorkflow(input: [GetLatestUIWorkflowInput!](API-Object#getlatestuiworkflowinput))

Returns: [`GetLatestUIWorkflowOutput`](API-Object#getlatestuiworkflowoutput)


> Provide a way for a client to re-fetch the last UI workflow model for a given
> workflow execution, to support recovery from an error, or debugging tools.
> Throws UNAUTHENTICATED if the requesting customer is not logged in.
> Throws FORBIDDEN if the requesting customer is not entitled to view the workflow execution requested.
> Throws RESOURCE_NOT_FOUND if the workflow execution ID requested does not exist.
> 
> ---------------------
> Graphlet Details:
> - Name: contributionSDUI
> - CTI: IMDb/GraphQL/ContributionSDUI
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-sdui
### guildMembershipDetail(companyId: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`GuildMembershipDetail`](API-Object#guildmembershipdetail)


> Retrieve guild membership detail for the currently logged in customer for the 
> input companyId. Returns null if the guild membership detail record does not exist
> 
> Throws UNAUTHENTICATED if customer is not authenticated
> Throws FORBIDDEN if the customer does not have access to retrieve the membership detail
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### image(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Image`](API-Object#image)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### imageGalleries(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[ImageGallery]`](API-Object#imagegallery)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### imageGallery(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`ImageGallery`](API-Object#imagegallery)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### images(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Image]`](API-Object#image)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### interest(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Interest`](API-Object#interest)


> Metadata about a single interest.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
### interestCategories(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [InterestCategoriesFilter](API-Object-Filter#interestcategoriesfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`InterestCategoryConnection`](API-Object-Connection#interestcategoryconnection)


> A paginated list of all available interest categories, sorted alphabetically. Supports page size of at most 250.
> Requesting a page size larger than the maximum supported will result in the maximum size being returned.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
### interests(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Interest]`](API-Object#interest)


> Metadata about an array of interests.
> 
> ---------------------
> Graphlet Details:
> - Name: interests
> - CTI: IMDb/GraphQL/Interests
> - Affected by headers: x-imdb-client-name, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 600 seconds
> - Slack Channel: #imdb-pwr-public
### invalidAuthProviderInterstitial(input: [InvalidAuthProviderInterstitialInput!](API-Object#invalidauthproviderinterstitialinput))

Returns: [`InvalidAuthProviderInterstitialOutput`](API-Object#invalidauthproviderinterstitialoutput)


> Throws GRAPHQL_VALIDATION_FAILED if an invalid provider is provided.
> If a user with an existing linkage reaches this page, they will have to try login again.
> Returns an error page when user attempts to sign in with Google or Apple and does not have an existing linkage.
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### keyword(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Keyword`](API-Object#keyword)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### keywordMetadata

Returns: [`KeywordMetadata`](API-Object#keywordmetadata)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### keywords(ids: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Keyword]`](API-Object#keyword)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### latestNameToTitleAttachments(after: [String](API-SCALAR#builtin-graphql-scalars), attachmentConstraint: [AttachmentSearchConstraint](API-Object-Constraint#attachmentsearchconstraint), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NameToTitleAttachmentConnection`](API-Object-Connection#nametotitleattachmentconnection)


> Paginated list of latest attachments sorted by attachment time (most recent first).
> 
> An attachment is when a name is attached to a title.
> 
> Supports page size of at most 250. Requesting a page size larger than the
> maximum supported will result in the maximum size being returned.
> 
> Throws UNAUTHENTICATED if not logged in
> Throws FORBIDDEN if customer w/o any IMDbPro subscription
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### list(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`List`](API-Object#list)


> Return single list.
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### listFieldAttributeMetadata

Returns: [`ListFieldAttributeMetadata`](API-Object#listfieldattributemetadata)


> Returns attribute metadata about the different fields of a list, allowing for users to determine the proper
> structure/standards for these fields (i.e. what is the maximum number of characters that a list name could be)
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### lists(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [ListFilter!](API-Object-Filter#listfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars), listOwnerUserId: [ID](API-SCALAR#builtin-graphql-scalars), sort: [ListSort](API-Object-Sort#listsort))

Returns: [`ListCollectionConnection`](API-Object-Connection#listcollectionconnection)


> Returns lists for the requested user filtered on provided input.
> The requested user is in the optional input listOwnerUserId if provided.
> Otherwise the requested user is the current authenticated user.
> listOwnerUserId can be omitted only when request is made with authenticated user.
> If listOwnerUserId is provided, whether user is currently authenticated or not, the result includes only public lists belongs to the listOwnerUserId.
> Otherwise the result includes lists with all visibilities belongs to the current authenticated user.
> If there's no matching list, it returns empty result.
> Default sort order is most recently modified first.
>   
> This query is cacheable except when authenticated user loading their own lists (query made with authenticated user and without providing listOwnerUserId).
>   
> Throws UNAUTHENTICATED if user is not logged in and listOwnerUserId is not provided.
> Throws BAD_USER_INPUT if the listOwnerUserId is not valid.
> Throws RESOURCE_NOT_FOUND if the listOwnerUserId doesn't exist.
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### logoutRedirectURL(input: [LogoutRedirectURLInput!](API-Object#logoutredirecturlinput))

Returns: [`LogoutRedirectURLOutput`](API-Object#logoutredirecturloutput)


> Returns a URL to redirect to for user account log out
> Throws GRAPHQL_VALIDATION_FAILED if an invalid association handle is provided.
> Throws GRAPHQL_VALIDATION_FAILED if returnURL is not an absolute URL or not an IMDb domain (ends with 'imdb.com') if passed
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### mainSearch(after: [String](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), options: [MainSearchOptions!](API-Object#mainsearchoptions))

Returns: [`MainSearchConnection`](API-Object-Connection#mainsearchconnection)


> Main search, searches one or multiple data types to find a mixed result set of answers.
> 
> Note: Forward Pagination currently only works if you ask for one data type (eg, just NAMEs).
> Multi-index pagination might be added in the future.
> 
> See: https://quip-amazon.com/Nsb2Ad66R8xF/Main-Search-Design
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### name(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Name`](API-Object#name)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nameChartRankings(first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [NameChartRankingsInput!](API-Object#namechartrankingsinput))

Returns: [`NameChartRankingsConnection`](API-Object-Connection#namechartrankingsconnection)


> Retrieves data associated with a specifc ranking chart in ordered ranking
> first: number of rankings to return for that chart. max is 250.
> input: type for querying certain ranking chart. Only India STARmeter chart is currently supported.
> 
> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### nameManagingPermissionRequest(id: [ID!](API-SCALAR#builtin-graphql-scalars), token: [String!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NameManagingPermissionRequestResponse`](API-Object#namemanagingpermissionrequestresponse)


> Details of a request to be a manager of a name page, identified by id and token
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### nameMetadata

Returns: [`NameMetadata`](API-Object#namemetadata)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nameRecommendations

Returns: [`NameRecommendations`](API-Object#namerecommendations)


> Names recommended to the customer based on titles/names/other signals that the customer has shown interest in.
>   
> Only for logged in customers (x-imdb-customer-id header; the gateway determines this from the request).
>   
> Max returned count is 20. Pagination is currently not supported.
>   
> For use in features recommending Names for the customer to favorite.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### names(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Name]`](API-Object#name)


> Output will be in the same order as input, including remapped (returned as
> mapped id) and non-existent consts (returned with null fields)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nearbyCinemas(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [NearbyCinemasFilter!](API-Object-Filter#nearbycinemasfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`CinemaConnection`](API-Object-Connection#cinemaconnection)


> Get cinemas in ascending distance from the request location.
>   
> Notes:
> - If `filter.favorites` is specified as `ONLY_FAVORITES`, `filter.location.radiusInMeters` can be left as null to get all of a user's favorite cinemas.
> - If both lat/long and postal code are provided to `filter.location`, the location will default to using lat/long.
> - It's strongly recommended to explicitly provide startTime to avoid timezone mismatches between server and client, but if `filter.dateRange` is not provided, the startTime will default to server's 'now' and the endTime will default to `3000-01-01T00:00:00Z`.
> - If `filter.dateRange.endTime` is not provided, the endTime will default to `3000-01-01T00:00:00Z`.
> - Backwards pagination is not currently supported.
>   
> Errors:
> - Throws `BAD_USER_INPUT` if `filter.location.radiusInMeters` is null AND filter.favorites` is not set to `ONLY_FAVORITES.
> - Throws `BAD_USER_INPUT` with symbol `filter.location.postalCode` if the location is unknown.
> - Throws `BAD_USER_INPUT` if lat/long is too precise. See `LatLong` input.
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
### news(after: [String](API-SCALAR#builtin-graphql-scalars), category: [NewsCategory!](API-ENUM#newscategory), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NewsConnection`](API-Object-Connection#newsconnection)


> Paginated list of latest news articles.
> Supports both Consumer and Pro news categories.
> 
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
### newsArticle(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`News`](API-Object#news)


> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
### newsCategories(constraints: [NewsCategoryConstraints](API-Object#newscategoryconstraints))

Returns: [`NewsCategoryMetadata`](API-Object#newscategorymetadata)


> List of news categories along with additional metadata.
> 
> The returned categoryIds can be used as inputs to the news() query.
> 
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
### newsSource(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NewsSource`](API-Object#newssource)


> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
### nomination(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Nomination`](API-Object#nomination)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nominationEvent(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NominationEvent`](API-Object#nominationevent)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nominationEventEdition(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NominationEventEdition`](API-Object#nominationeventedition)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nominationEventEditions(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[NominationEventEdition]`](API-Object#nominationeventedition)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nominationEvents(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[NominationEvent]`](API-Object#nominationevent)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### nominations(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Nomination]`](API-Object#nomination)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### notifications(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), sort: [UserNotificationsSortOrder](API-Object#usernotificationssortorder))

Returns: [`UserNotificationConnection`](API-Object-Connection#usernotificationconnection)


> Returns a paginated list of the requesting customer's notifications. By default, the list is sorted by last updated time.
> 
> Supports page size of at most 250.  Requesting a page size larger than the
> maximum supported will result in the maximum size being returned.
> 
> Throws UNAUTHENTICATED if neither x-imdb-customer-id nor x-amzn-sessionid is present in the header.
> 
> ---------------------
> Graphlet Details:
> - Name: notificationcenter
> - CTI: IMDb/GraphQL/NotificationCenter
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language, x-imdb-client-name, x-imdb-client-ip, user-agent
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### outstreamVideoAdApp(input: [OutstreamAdParametersApp!](API-Object#outstreamadparametersapp))

Returns: [`URL`](API-Scalar#url)


> Query used to fetch a video ad that plays as outstream on an IMDb app
> Outstream video definition: Video ad not directly tied to IMDb video content (no related viconst)
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### personalDetails

Returns: [`PersonalDetailsOutput`](API-Object#personaldetailsoutput)


> \@maxAuthAge=900 
> Returns current settings for user's personal details.
> Throws UNAUTHENTICATED if customer needs to re-authenticate.
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### poll(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Poll`](API-Object#poll)


> Returns the detail of a poll.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### pollAdminActivities(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), useEntitlement: [Boolean](API-SCALAR#builtin-graphql-scalars))

Returns: [`PollAdminActivityConnection`](API-Object-Connection#polladminactivityconnection)


> Returns the list of poll admin activities (poll created/synced), from latest to earliest.
> Customer needs to have POLL_ADMIN entitlement to call this.
>   
> Throws UNAUTHENTICATED if not logged in.
> \@entitlement(POLL_ADMIN)
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### polls(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [PollFilter](API-Object-Filter#pollfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars), jumpToPosition: [Int](API-SCALAR#builtin-graphql-scalars), sort: [PollSort](API-Object-Sort#pollsort))

Returns: [`PollsConnection`](API-Object-Connection#pollsconnection)


> Returns a paginated list of the polls on IMDb. By default, the list is sorted by create time in descending order.
> Supports page size of at most 250. Requesting a page size larger than the maximum supported will result in the maximum size being returned.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### popularInterests(after: [String](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`InterestSearchConnection`](API-Object-Connection#interestsearchconnection)


> Paginated list of most popular interests.
> Supports page size of at most 250. Requesting a page size larger than the
> maximum supported will result in the maximum size being returned.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### popularTitles(limit: [Int!](API-SCALAR#builtin-graphql-scalars), paginationToken: [String](API-SCALAR#builtin-graphql-scalars), queryFilter: [PopularTitlesQueryFilter](API-Object-Filter#populartitlesqueryfilter))

Returns: [`PaginatedTitles`](API-Object#paginatedtitles)


> The most popular released movie or TV series titles, as determined by the movie meter ranking.
> If the specified limit is over the query's page limit (100), the limit will be capped at the query's limit
> To be replaced by topMeterTitles, which follows the Relay spec.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### predefinedList(classType: [ListClassId!](API-ENUM#listclassid), userId: [ID](API-SCALAR#builtin-graphql-scalars))

Returns: [`List`](API-Object#list)


> Retrieve predefined user lists. Predefined User Lists have a ListClass of CHECK_INS, FAVORITE_ACTORS,
> FAVORITE_THEATRES, NOT_INTERESTED, RESEARCH_NOTES, SEEN, or WATCH_LIST. They are automatically created for a user,
> and cannot be deleted or renamed.
> Predefined lists can be accessed by userId and list class pair as there can only be one per user for a type.
> userId can be omitted only when the request is made while the authenticated user is present in the context (e.g., the user is logged in).
> If the predefined list does not exist for the user, it returns null instead of throwing an exception.
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### privacyDirectives

Returns: [`PrivacyDirectivesOutput`](API-Object#privacydirectivesoutput)


> Gets the privacy directives that must be enforced for the user
> Relevant headers: 'x-amzn-sessionid', 'x-imdb-customer-id', 'x-imdb-client-ip', 'x-imdb-client-name'
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### privacyPrompt(input: [PrivacyPromptInput!](API-Object#privacypromptinput))

Returns: [`PrivacyPromptOutput`](API-Object#privacypromptoutput)


> If applicable, fetch the privacy prompt information that must be displayed to the user
> Relevant headers: 'x-amzn-sessionid', 'x-imdb-customer-id', 'x-imdb-client-ip', 'x-imdb-client-name'
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### profession(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NameProfession`](API-Object#nameprofession)


> Query used to fetch profession detail
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### professionCategories(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[ProfessionCategory]`](API-Object#professioncategory)


> Query used to fetch profession Category detail.
> Output will be in the same order as input with non-existent consts being removed from response
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### professionCategory(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`ProfessionCategory`](API-Object#professioncategory)


> Query used to fetch profession Category detail
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### professionNameTrackRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars), input: [TrackRecommendationsInput!](API-Object#trackrecommendationsinput))

Returns: [`NameTrackRecommendationsConnection`](API-Object-Connection#nametrackrecommendationsconnection)


> Names people in a particular profession tend to track
> 
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### professionTitleTrackRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars), input: [TrackRecommendationsInput!](API-Object#trackrecommendationsinput))

Returns: [`TitleTrackRecommendationsConnection`](API-Object-Connection#titletrackrecommendationsconnection)


> Titles people in a particular profession tend to track
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### professions(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[NameProfession]`](API-Object#nameprofession)


> Query used to fetch profession detail.
> Output will be in the same order as input with non-existent consts being removed from response
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### promotedVideoAd(input: [PromotedVideoAdParameters!](API-Object#promotedvideoadparameters))

Returns: [`PromotedVideoAd`](API-Object#promotedvideoad)


> This query is used to fetch the Promoted Video Ad if one exists for the client
> If there is an adOverrideCreativeId or x-imdb-adsystem-overrides, it will instead fetch that Promoted Video Ad
> Relevant headers: 'user-agent', 'x-amzn-sessionid', 'x-imdb-adsystem-overrides', 'x-imdb-client-ip', 'x-imdb-customer-id'
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### promotedVideoAdV2(input: [PromotedVideoAdParameters!](API-Object#promotedvideoadparameters))

Returns: [`PromotedVideoAd`](API-Object#promotedvideoad)


> This query is used to fetch the Promoted Video Ad if one exists for the client
> If there is an adOverrideCreativeId or x-imdb-adsystem-overrides, it will instead fetch that Promoted Video Ad
> Relevant headers: 'user-agent', 'x-amzn-sessionid', 'x-imdb-adsystem-overrides', 'x-imdb-client-ip', 'x-imdb-customer-id'
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### pushNotificationUserSettings

Returns: [`PushNotificationUserSettings`](API-Object#pushnotificationusersettings)


> Field exposing push notification information for authenticated users. 
> Does not expose any param.
> Returns null if user not signed in.
> 
> ---------------------
> Graphlet Details:
> - Name: pushNotification
> - CTI: IMDb/GraphQL/Push Notification
> - Affected by headers: x-imdb-customer-id
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-core-tech
### recentVideos(limit: [Int!](API-SCALAR#builtin-graphql-scalars), paginationToken: [String](API-SCALAR#builtin-graphql-scalars), queryFilter: [RecentVideosQueryFilter](API-Object-Filter#recentvideosqueryfilter))

Returns: [`PaginatedVideos`](API-Object#paginatedvideos)


> Retrieves the latest videos that has been added to the video catalog.
>   
> If the limit exceeds the maximum, the results will be capped to 100.
> Optionally, a list of VideoContentType can be provided to be used as a filter. If none are provided,
> we will return all results. When a pagination token is provided, the query filter will be ignored.
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### recentlyViewedItems(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [RecentlyViewedItemsFilter](API-Object-Filter#recentlyvieweditemsfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`RecentlyViewedConnection`](API-Object-Connection#recentlyviewedconnection)


> Retrieves RecentlyViewed items.
> Can query views for specific site (default is Consumer site).
>   
> For Consumer page views:
> - Based on SessionId for all users
> - Max batch size is 100 items
> - Returns name and title consts
>   
> For Pro page views:
> - Based on CustomerId for all users
> - Max batch size is 20 items
> - Returns name, title, and company consts
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### relatedNews(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`RelatedNews`](API-Object#relatednews)


> Returns news articles related to names, titles, and/or companies
> mentioned in the article.
> 
> A maximum of 3 total related name, title, and/or company consts will be returned.
> For each related const, a maximum of 3 news items will be returned.
> 
> For example, for an article that mentions Keanu Reeves and The Matrix,
> the response could include a list of 3 articles related to Keanu Reeves
> and a list of 3 articles related to The Matrix.
> 
> ---------------------
> Graphlet Details:
> - Name: bugle
> - CTI: IMDb/GraphQL/Bugle
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 900 seconds
> - Slack Channel: #imdb-coverage-tech
### renderedMarkdown(markdownString: [String!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Markdown`](API-Object#markdown)


> Accepts any markdown string to be rendered
> 
> ---------------------
> Graphlet Details:
> - Name: markdown
> - CTI: IMDb/GraphQL/Markdown
> - Affected by headers: x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### retrieveAccountData(input: [RetrieveAccountDataInput!](API-Object#retrieveaccountdatainput))

Returns: [`RetrieveAccountDataOutput`](API-Object#retrieveaccountdataoutput)


> \@maxAuthAge=900
> Retrieves the requested account data after data processing triggered by `confirmAccountDataRequest` mutation is complete.
> Relevant headers: 'x-imdb-customer-id'
> If re-authentication is successful, the function returns the downloadable data
> information through fileMetadata, success will be true,
> and a success text will be in message and a success title text in title.
> If it was unsuccessful, success will be false and an error text will be in message 
> and an error title text will be in title. fileMetadata will have its values set to empty.
> Throws UNAUTHENTICATED if the user is not logged in or fails 15 minute maxAuthAge check.
> Throws FORBIDDEN if logged in user doesn't match the customerID from the initial request.
> Throws INVALID_INPUT_EXCEPTION if dataRequestId provided is invalid.
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### review(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Review`](API-Object#review)


> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### savedSearchFilters(after: [String](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), type: [SavedSearchFilterType!](API-ENUM#savedsearchfiltertype))

Returns: [`SavedSearchFiltersConnection`](API-Object-Connection#savedsearchfiltersconnection)


> Get paginated saved search filters, of a given input SavedSearchFilterType, for a customerId.
> Sorted by updatedTimestamp, descending.
> Customer ID is taken from the request header, not as part of this input.
> 
> Supports page size of at most 250. Requesting a page size larger than the
> maximum supported will result in the maximum size being returned.
> 
> Throws UNAUTHENTICATED if user is not logged in.
> Throws BAD_USER_INPUT if the customerId is not valid.
> Throws RESOURCE_NOT_FOUND if the customerId doesn't exist.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### searchMetadata

Returns: [`SearchMetadata`](API-Object#searchmetadata)


> Data that can be useful for crafting search queries.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### selfVerifiedNameMetadata

Returns: [`SelfVerifiedNameMetadata`](API-Object#selfverifiednamemetadata)


> Metadata for some self-verified name data attributes
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### showtimesTitles(first: [Int!](API-SCALAR#builtin-graphql-scalars), location: [ShowtimesLocation!](API-Object#showtimeslocation), queryMetadata: [ShowtimesTitlesQueryMetadata!](API-Object#showtimestitlesquerymetadata))

Returns: [`ShowtimesTitleConnection`](API-Object-Connection#showtimestitleconnection)


> Retrieves Showtimes titles. Max batch size is 100 titles. We currently do not support pagination in existing
> showtimes API but hope to in the future.
>   
> Throws if `location.radiusInMeters` is null.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
### showtimesTitlesByCinemas(cinemasMetadata: [ShowtimesTitlesCinemasMetadata!](API-Object#showtimestitlescinemasmetadata), first: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`ShowtimesTitleConnection`](API-Object-Connection#showtimestitleconnection)


> Retrieves titles currently showing in the specified cinemas.
>   
> Notes:
> - It's strongly recommended to explicitly provide startTime to avoid timezone mismatches between server and client, but if `filter.dateRange` is not provided, the startTime will default to server's 'now' and the endTime will default to `3000-01-01T00:00:00Z`.
> - If `filter.dateRange.endTime` is not provided, the endTime will default to `3000-01-01T00:00:00Z`.
> - We currently do not support pagination in existing showtimes API but hope to in the future.
>   
> Sorting:
> - There is no guaranteed sort order for results returned.
>   
> Throws:
> - Throws `GRAPHQL_VALIDATION_FAILED` if `cinemasMetadata.anyCinemaIds` is null.
> - Throws `BAD_USER_INPUT` if more than 400 unique cinemas are provided in `cinemasMetadata.anyCinemaIds`.
> 
> ---------------------
> Graphlet Details:
> - Name: titleAppointments
> - CTI: IMDb/GraphQL/Title Appointments
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
### signInOptionRedirectURL(input: [SignInOptionRedirectURLInput!](API-Object#signinoptionredirecturlinput))

Returns: [`SignInOptionRedirectURLOutput`](API-Object#signinoptionredirecturloutput)


> Returns a single sign in option redirect URL based on association handle from login context
> The associationHandle in the input will affect the single sign in option returned
> Throws GRAPHQL_VALIDATION_FAILED if an invalid association handle is provided.
> Throws GRAPHQL_VALIDATION_FAILED if returnURL is not an absolute URL or not an IMDb domain (ends with 'imdb.com') if passed
> Throws GRAPHQL_VALIDATION_FAILED if no additionalWebAuthContext is given and associationHandle in input is an association handle
>     used in AAP (Amazon account pool) creation/conversion i.e. 'imdb_amazon', 'imdb_pro_amazon', etc.
> Throws GRAPHQL_VALIDATION_FAILED if an invalid signInPrefilledEmail is provided.
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### signInOptionsRedirectURLs(input: [SignInOptionsRedirectURLsInput!](API-Object#signinoptionsredirecturlsinput))

Returns: [`SignInOptionsRedirectURLsOutput`](API-Object#signinoptionsredirecturlsoutput)


> Returns sign in options redirect URLs based on association handle from login context
> The associationHandle in the input will only affect the 1P IMDb sign in option, all of the other 3P logins will be configured with their own association handles
> Throws GRAPHQL_VALIDATION_FAILED if an invalid association handle is provided.
> Throws GRAPHQL_VALIDATION_FAILED if returnURL is not an absolute URL or not an IMDb domain (ends with 'imdb.com') if passed
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### similarNameTrackRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`NameTrackRecommendationsConnection`](API-Object-Connection#nametrackrecommendationsconnection)


> Names people that tend to track similar pages track
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### similarTitleTrackRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`TitleTrackRecommendationsConnection`](API-Object-Connection#titletrackrecommendationsconnection)


> Titles people that tend to track similar pages track
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### staticSchemaTest

Returns: [`Test`](API-Object#test)


> ---------------------
> Graphlet Details:
> - Name: zukoTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### streamingTitles(filter: [StreamingTitlesFilter](API-Object-Filter#streamingtitlesfilter))

Returns: [`StreamingTitles`](API-Object#streamingtitles)


> Gets the StreamingTitles for the providers applicable for this user/territory
> Since this is a personalized selection it will always be a finite size (typically
> less than 15 providers worth)
> Caller may optionally filter to only a select set of providers if the IDs have
> already been obtained
> Throws InvalidParameterError if filter is for TitleTypeCategoryValue other than tv or movie
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### stubQuery

Returns: [`QueryStubs`](API-Object#querystubs)


> ---------------------
> Graphlet Details:
> - Name: zukoStubs
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: None
> - Cache TTL: 300 seconds
> - Slack Channel: #imdb-api-gateway-external
### suggestionSearch(filter: [SuggestionSearchFilter](API-Object-Filter#suggestionsearchfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars), options: [SuggestionSearchOptions](API-Object#suggestionsearchoptions), searchTerm: [String!](API-SCALAR#builtin-graphql-scalars), shouldShowOriginalTitles: [Boolean](API-SCALAR#builtin-graphql-scalars))

Returns: [`SuggestionSearchConnection`](API-Object-Connection#suggestionsearchconnection)


> Top search suggestions
> 
> This suggestionSearch query is used by IMDb Consumer and "Pro" products for filling in suggestions for the search bar.
> More info at https://w.amazon.com/bin/view/IMDb/Search/Suggestion/
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### symphonyPlacements(cached: [Boolean](API-SCALAR#builtin-graphql-scalars), input: [GetPlacementsInput!](API-Object#getplacementsinput))

Returns: [`SymphonyPlacement`](API-Object#symphonyplacement)


> Retrieves a list of placements from Content Symphony.
>   
> This graphlet utilizes dynamic caching (https://w.amazon.com/bin/view/IMDb/Zuko/DynamicGraphletResponseCaching)
> The cached flag is false by default, customer and session IDs WILL be used to fetch placements,
> and the response WILL NOT be cached. If the cached flag is true,
> then customer and session IDs WILL NOT be used, and the response WILL be cached.
> 
> ---------------------
> Graphlet Details:
> - Name: contentSymphony
> - CTI: IMDb/GraphQL/ContentSymphony
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-detected-country, x-imdb-client-name, x-imdb-client-ip, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-foundation-web-platform-office-hours
### test

Returns: [`Test`](API-Object#test)


> ---------------------
> Graphlet Details:
> - Name: zukoTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testAuth

Returns: [`TestAuth`](API-Object#testauth)


> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testAuthTimer

Returns: [`TestAuthTimer`](API-Object#testauthtimer)


> \@maxAuthAge=120
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testCombinedEntitlement

Returns: [`Boolean`](API-SCALAR#builtin-graphql-scalars)


> True if granted entitlement
> \@entitlement(PREMIUM_OR_NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testContextEntitlement(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Boolean]`](API-SCALAR#builtin-graphql-scalars)


> Each entry responds to input array, true if granted entitlement
> \@entitlement(NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testEntitlement

Returns: [`Boolean`](API-SCALAR#builtin-graphql-scalars)


> True if granted entitlement
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testEntitlementWithOptIn(id: [String!](API-SCALAR#builtin-graphql-scalars), useEntitlement: [Boolean](API-SCALAR#builtin-graphql-scalars))

Returns: [`String`](API-SCALAR#builtin-graphql-scalars)


> Test field with useEntitlement defaulting to false (query author can opt in)
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testEntitlementWithOptOut(id: [String!](API-SCALAR#builtin-graphql-scalars), useEntitlement: [Boolean](API-SCALAR#builtin-graphql-scalars))

Returns: [`String`](API-SCALAR#builtin-graphql-scalars)


> Test field with useEntitlement defaulting to true (query author can opt out)
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testEntitlements

Returns: [`TestEntitlement`](API-Object#testentitlement)


> All received entitlements.
> \@entitlement(NAME_OWNER,PRO_ANY_TIER,PRO_PREMIUM,PREMIUM_OR_NAME_OWNER)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testProAnyTierEntitlement

Returns: [`Boolean`](API-SCALAR#builtin-graphql-scalars)


> True if granted entitlement
> \@entitlement(PRO_ANY_TIER)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### testProPremiumEntitlement

Returns: [`Boolean`](API-SCALAR#builtin-graphql-scalars)


> True if granted entitlement
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: zukoAuthTest
> - CTI: IMDb/GraphQL/Gateway
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-ip, x-imdb-detected-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-api-gateway-external
### title(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Title`](API-Object#title)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### titleChartRankings(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [TitleChartRankingsInput!](API-Object#titlechartrankingsinput))

Returns: [`TitleChartRankingsConnection`](API-Object-Connection#titlechartrankingsconnection)


> Retrieves data associated with a specifc ranking chart in ordered ranking
> first: number of rankings to return for that chart
> after: pagination token to begin returning ranking set (Optional)
> input: type for querying certain ranking chart
> 
> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### titleGenreRecommendations

Returns: [`TitleGenreRecommendation`](API-Object#titlegenrerecommendation)


> Titles recommended based on title genre a customer has shown interest in. Only for logged in customers.
> Max batch size is 30 items.
> Will return an UNAUTHENTICATED error code if no customer associated with the request.
>   
> For use in Genre recommendation features.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### titleMetadata

Returns: [`TitleMetadata`](API-Object#titlemetadata)


> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### titleRecommendations(after: [String](API-SCALAR#builtin-graphql-scalars), filter: [TitleRecommendationsFilter](API-Object-Filter#titlerecommendationsfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars), placementContext: [PlacementContext](API-Object#placementcontext))

Returns: [`TitleRecommendationConnection`](API-Object-Connection#titlerecommendationconnection)


> Titles recommended based on activity, either by user id when available, or session id otherwise.
>   
> For use in Top Picks features.
>   
> Providing placement context in request generates different title recommendations based on input. If no placement
> context is provided, or pageType passed in is not supported, the default behavior is optimized for home page
> placement, which is today's behavior. Currently supported page types are: home, title.
>   
> Providing filter input params filters title recommendations response based on filtering criteria. Currently we support
> filtering by title type movie or tv.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### titleWatchlistRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`TitleWatchlistRecommendationConnection`](API-Object-Connection#titlewatchlistrecommendationconnection)


> Returns personalized watchlist title recommendations for a logged in customer (x-imdb-customer-id header; the gateway determines this from the request).
>   
> For a customer with zero watchlist titles (cold start behavior), there will be no recommended titles returned. Cold start recommendations may be added in the future.
>   
> Max returned count is 10. Pagination is currently not supported, but will be supported later.
>   
> Recommendations returned as sorted by title aggregate rating in descending order.
>   
> Will return an UNAUTHENTICATED error code if no customer associated with the request.
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### titles(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Title]`](API-Object#title)


> Output will be in the same order as input, including remapped (returned as
> mapped id) and non-existent consts (returned with null fields)
> 
> ---------------------
> Graphlet Details:
> - Name: janet
> - CTI: IMDb/GraphQL/Janet
> - Affected by headers: x-imdb-client-name, x-imdb-normalized-languages, x-imdb-user-country, x-imdb-user-language, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-content-api
### topGrossingReleases(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [TopGrossingReleasesFilter!](API-Object-Filter#topgrossingreleasesfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`TopGrossingReleasesConnection`](API-Object-Connection#topgrossingreleasesconnection)


> Top grossing releases at the Box Office for the specified filter.
> Currently there will be at most 10 releases.
> 
> ---------------------
> Graphlet Details:
> - Name: mojo
> - CTI: IMDb/GraphQL/Mojo
> - Affected by headers: x-imdb-client-name
> - Cache TTL: 3600 seconds
> - Slack Channel: #imdb-coverage-tech
### topListsForItem(first: [Int!](API-SCALAR#builtin-graphql-scalars), itemId: [String!](API-SCALAR#builtin-graphql-scalars), topListType: [TopListType!](API-ENUM#toplisttype))

Returns: [`ListCollectionConnection`](API-Object-Connection#listcollectionconnection)


> Returns a collection of top Lists
> first can have a maximum value of <LIMIT>
> 
> ---------------------
> Graphlet Details:
> - Name: list
> - CTI: IMDb/GraphQL/List
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### topMeterNames(after: [String](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`NameSearchConnection`](API-Object-Connection#namesearchconnection)


> The most popular names, sorted by StarMeter.
> Max page size supported is 250.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### topMeterTitles(after: [String](API-SCALAR#builtin-graphql-scalars), filter: [TopMeterTitlesFilter](API-Object-Filter#topmetertitlesfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`TitleSearchConnection`](API-Object-Connection#titlesearchconnection)


> The most popular titles, sorted by MovieMeter.
> Max page size supported is 250.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### topPicksTitles(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`TopPicksConnection`](API-Object-Connection#toppicksconnection)


> Prefer titleRecommendations, which includes recommendation explanations
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### topTrendingNames(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [TopTrendingInput!](API-Object#toptrendinginput))

Returns: [`TrendingNameConnection`](API-Object-Connection#trendingnameconnection)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### topTrendingSetsPredefined(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [TopTrendingSetsPredefinedInput!](API-Object#toptrendingsetspredefinedinput))

Returns: [`TrendingTitleConnection`](API-Object-Connection#trendingtitleconnection)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### topTrendingTitles(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [TopTrendingInput!](API-Object#toptrendinginput))

Returns: [`TrendingTitleConnection`](API-Object-Connection#trendingtitleconnection)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### topTrendingVideos(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [TopTrendingInput!](API-Object#toptrendinginput))

Returns: [`TrendingVideoConnection`](API-Object-Connection#trendingvideoconnection)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### trackedNames(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`TrackedNamesConnection`](API-Object-Connection#trackednamesconnection)


> The requesting user's tracked names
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
### trackedTitles(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars))

Returns: [`TrackedTitlesConnection`](API-Object-Connection#trackedtitlesconnection)


> The requesting user's tracked titles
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
### trendingNamesCollectionOptions

Returns: [`TrendingNameCollectionOptions`](API-Object#trendingnamecollectionoptions)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### trendingTitles(limit: [Int!](API-SCALAR#builtin-graphql-scalars), paginationToken: [String](API-SCALAR#builtin-graphql-scalars))

Returns: [`PaginatedTitles`](API-Object#paginatedtitles)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### trendingTitlesCollectionOptions

Returns: [`TrendingTitleCollectionOptions`](API-Object#trendingtitlecollectionoptions)


> ---------------------
> Graphlet Details:
> - Name: trending
> - CTI: IMDb/GraphQL/Trending
> - Affected by headers: x-imdb-detected-country, x-imdb-user-country
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-core-tech
### unreadNotificationCount

Returns: [`Int`](API-SCALAR#builtin-graphql-scalars)


> Query to return the unread notification count for the customer. 0 means no unread notification.
> 
> The unread status is determined by the last time a customer visited their notification center. Clients should call
> updateNotificationCenterAccess to update it at proper times.
> 
> Throws UNAUTHENTICATED if neither x-imdb-customer-id nor x-amzn-sessionid is present in the header.
> 
> ---------------------
> Graphlet Details:
> - Name: notificationcenter
> - CTI: IMDb/GraphQL/NotificationCenter
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-language, x-imdb-client-name, x-imdb-client-ip, user-agent
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### unreleasedTitleTrackRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars), input: [TrackRecommendationsInput!](API-Object#trackrecommendationsinput))

Returns: [`TitleTrackRecommendationsConnection`](API-Object-Connection#titletrackrecommendationsconnection)


> Unreleased titles people in a particular profession tend to track
> Throws UNAUTHENTICATED if logged out
> \@entitlement(PRO_PREMIUM)
> 
> ---------------------
> Graphlet Details:
> - Name: track
> - CTI: IMDb/GraphQL/Track
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### user

Returns: [`User`](API-Object#user)


> Field exposing information for requestingUserId. Does not expose any param
> Includes private information for signed in user
> Returns null if user not signed in
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### userBadges(first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [UserBadgesInput!](API-Object#userbadgesinput))

Returns: [`BadgeConnection`](API-Object-Connection#badgeconnection)


> Get all earned badges, for either the authenticated user or for the optionally given userid
> Ordering handled by service ranking.
> 
> 100 badges are supported initially.
> 
> Throws UNAUTHENTICATED if userId is not provided and the x-imdb-customer-id header is empty.
> Throws UNSUPPORTED_IMAGE_TYPE if service cannot provide the requested image type
> 
> ---------------------
> Graphlet Details:
> - Name: badges
> - CTI: IMDb/GraphQL/Badges
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pwr-public
### userConsent(input: [UserConsentInput!](API-Object#userconsentinput))

Returns: [`UserConsentOutput`](API-Object#userconsentoutput)


> Fetch whether the current user is opted in or out of a consent.
> 
> ---------------------
> Graphlet Details:
> - Name: privacy
> - CTI: IMDb/GraphQL/Privacy
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-detected-country-region, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### userLinkedAuthProviderStatuses(input: [UserLinkedAuthProviderStatusesInput](API-Object#userlinkedauthproviderstatusesinput))

Returns: [`UserLinkedAuthProviderStatusesOutput`](API-Object#userlinkedauthproviderstatusesoutput)


> \@maxAuthAge=900
> Returns status and linking information for all auth providers for the current user.
> Throws UNAUTHENTICATED if customer needs to re-authenticate.
> Throws GRAPHQL_VALIDATION_FAILED if returnURL is not an absolute URL or not an IMDb domain (ends with 'imdb.com') if passed
> 
> ---------------------
> Graphlet Details:
> - Name: identity
> - CTI: IMDb/GraphQL/Identity
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-client-ip, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-trust
### userListSearch(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [ListSearchFilter](API-Object-Filter#listsearchfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars), listOwnerUserId: [ID](API-SCALAR#builtin-graphql-scalars), sort: [ListSearchSort](API-Object-Sort#listsearchsort))

Returns: [`ListCollectionConnection`](API-Object-Connection#listcollectionconnection)


> Returns a filtered and sorted list of lists for a user
> 
> There are two behaviors
>   1. authenticated user - retrun private and public lists
>   2. listOwnerUserId - return public lists owned by the user
>   Note: listOwnerUserId takes precendence over the authenticated user
> 
> This query currently uses non-cached endpoint as IMDbSearchGraphlet does not support caching for List now.
> This query is designed for search scenarios, leveraging the search index to deliver eventual consistency while
> offering an efficient and cost effective approach to filtering and sorting user lists.
> 
> For strict consistency requirements, the following APIs offer direct access to lists from the primary data store:
> 1. lists API: Retrieves the lists for a user.
> 2. predefinedList API: Retrieves a specific predefined list for a user.
> 3. list API: Retrieves a single list for a list id.
> 
> Throws UNAUTHENTICATED if user is not logged in and listOwnerUserId is not provided.
> Throws BAD_USER_INPUT if the listOwnerUserId is not valid.
> Throws RESOURCE_NOT_FOUND if the listOwnerUserId doesn't exist.
> 
> ---------------------
> Graphlet Details:
> - Name: search
> - CTI: IMDb/GraphQL/Search
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-user-country, x-imdb-user-language, x-imdb-normalized-languages
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-disco
### userProfile(input: [UserProfileInput](API-Object#userprofileinput))

Returns: [`UserProfile`](API-Object#userprofile)


> Returns a user's profile.
> 
> When the optional userId is omitted, authentication is required and the current user's profile is returned.
> When the userId is provided, the public version of the user profile is returned.
> This query is not cacheable when the userId is omitted for authenticated users viewing their own profile.
> 
> Possible Errors:
> - Throws UNAUTHENTICATED if the user is not logged-in and no userId is provided.
> - Throws BAD_USER_INPUT if the userId is not valid.
> - Throws RESOURCE_NOT_FOUND if the userId doesn't exist.
> 
> ---------------------
> Graphlet Details:
> - Name: userProfile
> - CTI: IMDb/GraphQL/UserProfile
> - Affected by headers: x-imdb-client-name, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### userRatings(after: [String](API-SCALAR#builtin-graphql-scalars), constraints: [RatingsConstraints](API-Object#ratingsconstraints), first: [Int!](API-SCALAR#builtin-graphql-scalars), sort: [RatingsSort](API-Object-Sort#ratingssort), userId: [ID](API-SCALAR#builtin-graphql-scalars))

Returns: [`RatingsConnection`](API-Object-Connection#ratingsconnection)


> Find a user's title ratings based on a variety of constraints
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### userReviews(after: [String](API-SCALAR#builtin-graphql-scalars), first: [Int](API-SCALAR#builtin-graphql-scalars), input: [UserReviewsInput](API-Object#userreviewsinput))

Returns: [`ReviewsConnection`](API-Object-Connection#reviewsconnection)


> Find a user's title reviews based on a variety of constraints
> 
> ---------------------
> Graphlet Details:
> - Name: ratings
> - CTI: IMDb/GraphQL/Ratings Reviews
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### userVotedPolls(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), userId: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`PollsConnection`](API-Object-Connection#pollsconnection)


> Returns the list of polls a customer has voted on, from latest to earliest.
> 
> ---------------------
> Graphlet Details:
> - Name: polls
> - CTI: IMDb/GraphQL/Polls
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### userWatchedTitles(after: [ID](API-SCALAR#builtin-graphql-scalars), first: [Int!](API-SCALAR#builtin-graphql-scalars), input: [UserWatchedTitlesInput](API-Object#userwatchedtitlesinput))

Returns: [`WatchedTitlesConnection`](API-Object-Connection#watchedtitlesconnection)


> Returns all the titles this customer has watched. first would have a maximum 
> value of 1000. CustomerId will be taken from x-imdb-customer-id header.
> - Throws AuthenticationError for non-authenticated requests.
> 
> ---------------------
> Graphlet Details:
> - Name: watched
> - CTI: IMDb/GraphQL/Watched
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### vanityUrl(urlPath: [String](API-SCALAR#builtin-graphql-scalars))

Returns: [`VanityUrl`](API-Object#vanityurl)


> Information about a vanity URL
> 
> ---------------------
> Graphlet Details:
> - Name: managedName
> - CTI: IMDb/GraphQL/Managed Name
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-pro-brand-networking
### video(id: [ID!](API-SCALAR#builtin-graphql-scalars))

Returns: [`Video`](API-Object#video)


> Retrieves a Video by its Id
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### videoAdFeedbackUrl(input: [VideoAdFeedbackUrlInput!](API-Object#videoadfeedbackurlinput))

Returns: [`URL`](API-Scalar#url)


> This query is used to fetch an ad feedback URL for a given video ad
> 
> ---------------------
> Graphlet Details:
> - Name: adsProvider
> - CTI: IMDb/GraphQL/Advertising Provider
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### videoAdFeedbackUrlV2(input: [VideoAdFeedbackUrlInput!](API-Object#videoadfeedbackurlinput))

Returns: [`URL`](API-Scalar#url)


> This query is used to fetch an ad feedback URL for a given video ad
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### videoRecommendations(after: [ID](API-SCALAR#builtin-graphql-scalars), context: [VideoRecommendationsContext!](API-Object#videorecommendationscontext), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`VideoRecommendationsConnection`](API-Object-Connection#videorecommendationsconnection)


> Returns video items, with ad display indicators intermixed
> This query considers customer and session states
>   
> first: number of items requested
> after: cursor for pagination. the value is from previous page's endCursor
> context: additional context used to generate the response
> 
> ---------------------
> Graphlet Details:
> - Name: personalization
> - CTI: IMDb/GraphQL/Personalized Picks
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-sessionid, x-imdb-client-name, x-imdb-detected-country, x-imdb-user-country, x-imdb-user-language
> - Cache TTL: 0 seconds
> - Slack Channel: #imdb-pwr-public
### videos(ids: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

Returns: [`[Video]`](API-Object#video)


> Retrieves Videos for all given video Ids. Maximum batch size is 100 videos
> 
> ---------------------
> Graphlet Details:
> - Name: video
> - CTI: IMDb/GraphQL/Video
> - Affected by headers: x-imdb-detected-country, x-imdb-adsystem-overrides, x-imdb-user-language, x-imdb-client-name
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-community-and-video
### watchProviders(after: [ID](API-SCALAR#builtin-graphql-scalars), filter: [WatchProvidersQueryFilter](API-Object-Filter#watchprovidersqueryfilter), first: [Int!](API-SCALAR#builtin-graphql-scalars))

Returns: [`WatchProviderConnection`](API-Object-Connection#watchproviderconnection)


> Paginated list of all available watch providers in the requester's location, sorted alphabetically.
> Maximum page size supported is 250.
> 
> ---------------------
> Graphlet Details:
> - Name: watch
> - CTI: IMDb/GraphQL/Watch
> - Affected by headers: x-imdb-client-name, x-imdb-client-version, x-imdb-detected-country, x-imdb-detected-time-zone, x-imdb-user-language
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-coverage-tech
### webAds(input: [WebAdsInput!](API-Object#webadsinput))

Returns: [`WebAdsOutput`](API-Object#webadsoutput)


> Query used to fetch display ads for a specific web page.
> Returns ad slots and their creative info for the requested slots.
> Throws SERVICE_UNAVAILABLE_ERROR if unable to render page header markup template.
> Throws BAD_USER_INPUT if bid request to PAS fails input validation.
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public
### webAdsConfig(input: [WebAdsInput!](API-Object#webadsinput))

Returns: [`WebAdsConfigOutput`](API-Object#webadsconfigoutput)


> Get configuration information for web ads on a specific page.
> Throws SERVICE_UNAVAILABLE_ERROR if unable to render ad creative markup template.
> Fails open on other dependency failures, returning minimal ad response.
> 
> ---------------------
> Graphlet Details:
> - Name: advertising
> - CTI: IMDb/GraphQL/Advertising
> - Affected by headers: x-amzn-transitive-authentication-token, x-imdb-customer-id, x-amzn-customer-id, x-auth-session-customer-id, x-amzn-sessionid, x-imdb-adsystem-overrides, x-imdb-client-ip, x-imdb-client-name, x-imdb-client-version, x-imdb-consent-info, x-imdb-detected-country, x-imdb-user-language, user-agent
> - Cache TTL: Varies. Reach out to graphlet owner
> - Slack Channel: #imdb-adtech-public