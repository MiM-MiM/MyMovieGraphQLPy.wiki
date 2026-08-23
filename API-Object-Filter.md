# Filters
These are used solely for the purpose of filtering selections.

## AdParametersApp

> Required and optional parameters used to form the VAES request URL that come from the context of the app client.
> Optional params default to null when not present.

- AdParametersApp(autoStartVideo: [Boolean](API-Scalar#builtin-graphql-scalars), context: [String](API-Scalar#builtin-graphql-scalars), deviceId: [String](API-Scalar#builtin-graphql-scalars), deviceInfo: [DeviceInfo!](API-Object-Filter#deviceinfo), idfa: [String](API-Scalar#builtin-graphql-scalars), pageType: [String](API-Scalar#builtin-graphql-scalars), subPageType: [String](API-Scalar#builtin-graphql-scalars), userAgent: [String](API-Scalar#builtin-graphql-scalars), viewportSize: [ViewPortSize](API-Object-Filter#viewportsize))

[Return to Top](#filters)


## AdParametersWeb

> Optional parameters used to form the VAES request URL that come from the context of the web client.
> All params default to null when not present.

- AdParametersWeb(autoStartVideo: [Boolean](API-Scalar#builtin-graphql-scalars), context: [String](API-Scalar#builtin-graphql-scalars), pageType: [String](API-Scalar#builtin-graphql-scalars), subPageType: [String](API-Scalar#builtin-graphql-scalars), userAgent: [String](API-Scalar#builtin-graphql-scalars), viewportSize: [ViewPortSize](API-Object-Filter#viewportsize))

[Return to Top](#filters)


## AdditionalCreditCategoriesInput

- AdditionalCreditCategoriesInput(excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## AdditionalWebAuthContext

- AdditionalWebAuthContext(clientContext: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## AdvancedNameSearchConstraints

- AdvancedNameSearchConstraints(awardConstraint: [AwardSearchConstraint](API-Object-Filter#awardsearchconstraint), biographyConstraint: [BiographySearchConstraint](API-Object-Filter#biographysearchconstraint), birthDateConstraint: [BirthDateSearchConstraint](API-Object-Filter#birthdatesearchconstraint), birthPlaceConstraint: [BirthPlaceSearchConstraint](API-Object-Filter#birthplacesearchconstraint), deathDateConstraint: [DeathDateSearchConstraint](API-Object-Filter#deathdatesearchconstraint), deathPlaceConstraint: [DeathPlaceSearchConstraint](API-Object-Filter#deathplacesearchconstraint), explicitContentConstraint: [ExplicitContentSearchConstraint](API-Object-Filter#explicitcontentsearchconstraint), filmographyConstraint: [FilmographySearchConstraint](API-Object-Filter#filmographysearchconstraint), genderIdentityConstraint: [GenderIdentitySearchConstraint](API-Object-Filter#genderidentitysearchconstraint), listConstraint: [ListSearchConstraint](API-Object-Filter#listsearchconstraint), nameTextConstraint: [NameTextSearchConstraint](API-Object-Filter#nametextsearchconstraint), professionCategoryConstraint: [NameProfessionCategorySearchConstraint](API-Object-Filter#nameprofessioncategorysearchconstraint), professionConstraint: [NameProfessionSearchConstraint](API-Object-Filter#nameprofessionsearchconstraint), quoteMatchingConstraint: [NameQuoteMatchingSearchConstraint](API-Object-Filter#namequotematchingsearchconstraint), triviaMatchingConstraint: [NameTriviaMatchingSearchConstraint](API-Object-Filter#nametriviamatchingsearchconstraint), withNameDataConstraint: [WithNameDataSearchConstraint](API-Object-Filter#withnamedatasearchconstraint))

[Return to Top](#filters)


## AdvancedNameSearchSort

- AdvancedNameSearchSort(sortBy: [AdvancedNameSearchSortBy!](API-ENUM#advancednamesearchsortby), sortOrder: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## AdvancedTitleSearchConstraints

- AdvancedTitleSearchConstraints(alternateVersionMatchingConstraint: [AlternateVersionMatchingSearchConstraint](API-Object-Filter#alternateversionmatchingsearchconstraint), awardConstraint: [AwardSearchConstraint](API-Object-Filter#awardsearchconstraint), certificateConstraint: [CertificateSearchConstraint](API-Object-Filter#certificatesearchconstraint), characterConstraint: [CharacterSearchConstraint](API-Object-Filter#charactersearchconstraint), colorationConstraint: [ColorationSearchConstraint](API-Object-Filter#colorationsearchconstraint), crazyCreditMatchingConstraint: [CrazyCreditMatchingSearchConstraint](API-Object-Filter#crazycreditmatchingsearchconstraint), creditedCompanyConstraint: [CreditedCompanySearchConstraint](API-Object-Filter#creditedcompanysearchconstraint), creditedNameConstraint: [CreditedNameConstraint](API-Object-Filter#creditednameconstraint), currentProductionStatusStageConstraint: [CurrentProductionStatusStageConstraint](API-Object-Filter#currentproductionstatusstageconstraint), episodicConstraint: [EpisodicSearchConstraint](API-Object-Filter#episodicsearchconstraint), experimental_boxOfficeEarningsConstraint: [Experimental_BoxOfficeEarningsSearchConstraint](API-Object-Filter#experimental_boxofficeearningssearchconstraint), experimental_occupationCreditConstraint: [Experimental_OccupationCreditSearchConstraint](API-Object-Filter#experimental_occupationcreditsearchconstraint), experimental_professionCatagoryConstraint: [Experimental_ProfessionCatagorySearchConstraint](API-Object-Filter#experimental_professioncatagorysearchconstraint), explicitContentConstraint: [ExplicitContentSearchConstraint](API-Object-Filter#explicitcontentsearchconstraint), filmingLocationConstraint: [FilmingLocationSearchConstraint](API-Object-Filter#filminglocationsearchconstraint), genreConstraint: [GenreSearchConstraint](API-Object-Filter#genresearchconstraint), goofMatchingConstraint: [GoofMatchingSearchConstraint](API-Object-Filter#goofmatchingsearchconstraint), inTheatersConstraint: [InTheatersSearchConstraint](API-Object-Filter#intheaterssearchconstraint), interestConstraint: [InterestSearchConstraint](API-Object-Filter#interestsearchconstraint), keywordConstraint: [KeywordSearchConstraint](API-Object-Filter#keywordsearchconstraint), languageConstraint: [LanguageSearchConstraint](API-Object-Filter#languagesearchconstraint), listConstraint: [ListSearchConstraint](API-Object-Filter#listsearchconstraint), myRatingConstraint: [MyRatingSearchConstraint](API-Object-Filter#myratingsearchconstraint), originCountryConstraint: [OriginCountrySearchConstraint](API-Object-Filter#origincountrysearchconstraint), plotMatchingConstraint: [PlotMatchingSearchConstraint](API-Object-Filter#plotmatchingsearchconstraint), quoteMatchingConstraint: [TitleQuoteMatchingSearchConstraint](API-Object-Filter#titlequotematchingsearchconstraint), rankedTitleListConstraint: [RankedTitleListSearchConstraint](API-Object-Filter#rankedtitlelistsearchconstraint), releaseDateConstraint: [ReleaseDateSearchConstraint](API-Object-Filter#releasedatesearchconstraint), runtimeConstraint: [RuntimeSearchConstraint](API-Object-Filter#runtimesearchconstraint), singleUserRatingConstraint: [SingleUserRatingSearchConstraint](API-Object-Filter#singleuserratingsearchconstraint), soundMixConstraint: [SoundMixSearchConstraint](API-Object-Filter#soundmixsearchconstraint), soundtrackMatchingConstraint: [SoundtrackMatchingSearchConstraint](API-Object-Filter#soundtrackmatchingsearchconstraint), titleCreditsConstraint: [TitleCreditsConstraint](API-Object-Filter#titlecreditsconstraint), titleMeterConstraint: [TitleMeterSearchConstraint](API-Object-Filter#titlemetersearchconstraint), titleTextConstraint: [TitleTextSearchConstraint](API-Object-Filter#titletextsearchconstraint), titleTypeConstraint: [TitleTypeSearchConstraint](API-Object-Filter#titletypesearchconstraint), triviaMatchingConstraint: [TitleTriviaMatchingSearchConstraint](API-Object-Filter#titletriviamatchingsearchconstraint), userRatingsConstraint: [UserRatingsSearchConstraint](API-Object-Filter#userratingssearchconstraint), watchOptionsConstraint: [WatchOptionsSearchConstraint](API-Object-Filter#watchoptionssearchconstraint), withTitleDataConstraint: [WithTitleDataSearchConstraint](API-Object-Filter#withtitledatasearchconstraint))

[Return to Top](#filters)


## AdvancedTitleSearchSort

- AdvancedTitleSearchSort(sortBy: [AdvancedTitleSearchSortBy!](API-ENUM#advancedtitlesearchsortby), sortOrder: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## AkaSort

- AkaSort(by: [AkaSortBy!](API-ENUM#akasortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## AlternateVersionMatchingSearchConstraint

> Example: if you want to match titles of alternate version 'car chase' OR 'excessive', PLUS
> the title must contain 'omits nudity', specify anyAlternateTextTerms: \['car chase', 'excessive'\] plus
> allAlternateTextTerms: \['omits nudity'\]. Note that this is term match rather than
> phrase match. 'omits nudity' would match titles that contain 'omits the nudity'; 'chase car' would
> match titles that contain 'car chase'.

- AlternateVersionMatchingSearchConstraint(allAlternateVersionTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyAlternateVersionTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## AttachmentSearchConstraint

> Filter search by broad groups of professions
> 
> Example:
> AttachmentSearchConstraint: {
>     attachmentGroup: 'CASTING_DIRECTORS'
> }

- AttachmentSearchConstraint(attachmentGroup: [AttachmentGroup!](API-ENUM#attachmentgroup))

[Return to Top](#filters)


## AwardEventNominationSearchInput

- AwardEventNominationSearchInput(eventId: [ID!](API-Scalar#builtin-graphql-scalars), searchAwardCategoryId: [ID](API-Scalar#builtin-graphql-scalars), winnerFilter: [AwardWinnerSearchFilter](API-ENUM#awardwinnersearchfilter))

[Return to Top](#filters)


## AwardNominationCategoriesFilter

- AwardNominationCategoriesFilter(categories: [NominationCategoriesFilter](API-Object-Filter#nominationcategoriesfilter))

[Return to Top](#filters)


## AwardNominationsFilter

- AwardNominationsFilter(awards: [\[ID\]](API-Scalar#builtin-graphql-scalars), events: [\[ID\]](API-Scalar#builtin-graphql-scalars), wins: [WinsFilter](API-ENUM#winsfilter))

[Return to Top](#filters)


## AwardNominationsSort

- AwardNominationsSort(by: [AwardNominationsSortBy!](API-ENUM#awardnominationssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## AwardSearchConstraint

> Constrain title search results based on the awards they have been nominated for and/or won.
> Any combination of `any`, `all`, and `exclude` inputs can be specified.

- AwardSearchConstraint(allEventNominations: [\[AwardEventNominationSearchInput\]](API-Object-Filter#awardeventnominationsearchinput), anyEventNominations: [\[AwardEventNominationSearchInput\]](API-Object-Filter#awardeventnominationsearchinput), excludeEventNominations: [\[AwardEventNominationSearchInput\]](API-Object-Filter#awardeventnominationsearchinput), experimental_awardDateRange: [DateRange](API-Object-Filter#daterange), experimental_numAwardsRange: [IntRangeInput](API-Object-Filter#intrangeinput), experimental_numNominationsRange: [IntRangeInput](API-Object-Filter#intrangeinput))

[Return to Top](#filters)


## AwardsFilter

- AwardsFilter(excludeAwards: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeAwards: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## BiographySearchConstraint

- BiographySearchConstraint(anyBiographyAuthors: [\[String\]](API-Scalar#builtin-graphql-scalars), searchText: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## BirthDateSearchConstraint

> The constraints here are combined (AND), using both allows matching names born on a certain date in a certain range.
> example: 
> birthDateConstraint: {
>     birthday: "--09-02",
>     birthDateRange: {
>         start:"1996-01-01",
>         end: "2022-12-31"
>     }
> }
> the above constraint will match names born on September 2nd, between 1996 and 2022.

- BirthDateSearchConstraint(birthDateRange: [DateRange](API-Object-Filter#daterange), birthday: [MonthDay](API-Scalar#monthday))

[Return to Top](#filters)


## BirthPlaceSearchConstraint

> Matches names based on where they were born.
> There is no fuzzy matching.
> For example: 'Venice Italy' will be matched by 'Venice' and 'Italy' but not 'Venice Ita'

- BirthPlaceSearchConstraint(birthPlace: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## BoxOfficeReleasesAreaFilter

> Box Office Area Filter for box office results. Please provide either the Box Office Area or the Country, not both.
> Throws GRAPHQL_VALIDATION_FAILED if both boxOfficeArea and country code fields are not empty.

- BoxOfficeReleasesAreaFilter(boxOfficeArea: [String](API-Scalar#builtin-graphql-scalars), country: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CallToActionContextInput

- CallToActionContextInput(constId: [ID](API-Scalar#builtin-graphql-scalars), isLoggedIn: [Boolean](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CertificateSearchConstraint

> Match titles that are assigned the specified certificates

- CertificateSearchConstraint(anyRegionCertificateRatings: [\[RegionCertificateRatingInput\]](API-Object-Filter#regioncertificateratinginput), excludeRegionCertificateRatings: [\[RegionCertificateRatingInput\]](API-Object-Filter#regioncertificateratinginput))

[Return to Top](#filters)


## CertificatesFilter

- CertificatesFilter(excludeCountries: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeCountries: [\[ID\]](API-Scalar#builtin-graphql-scalars), ratingsBody: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ChangeLoginSecurityRedirectURLInput

- ChangeLoginSecurityRedirectURLInput(associationHandle: [String!](API-Scalar#builtin-graphql-scalars), clientContext: [String!](API-Scalar#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url), subPageType: [ChangeLoginSecuritySubPageType](API-ENUM#changeloginsecuritysubpagetype))

[Return to Top](#filters)


## CharacterSearchConstraint

> Example:
> 1. if you want to match titles with character name ('Micky Mouse' OR 'Pluto')
> specify anyCharacterName: \['Micky Mouse', 'Pluto'\].
> 
> 2. if you want to match titles where name const ('nm0000138') played a character called ('Jordan')
> specify characterSearchConstraint: { anyCharacterName: \['Jordan'\], shouldLimitToCreditedNameIds: true } and
> creditedNameConstraint: { anyNameIds: \['nm0000138'\] }

- CharacterSearchConstraint(anyCharacterNames: [\[String\]](API-Scalar#builtin-graphql-scalars), shouldLimitToCreditedNameIds: [Boolean](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ChartNameOptions

- ChartNameOptions(chartType: [ChartNameType!](API-ENUM#chartnametype))

[Return to Top](#filters)


## ChartTitleOptions

- ChartTitleOptions(chartType: [ChartTitleType!](API-ENUM#charttitletype))

[Return to Top](#filters)


## ClientSort

- ClientSort(by: [ClientSortBy](API-ENUM#clientsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## ColorationSearchConstraint

> Example: if you want to match titles of colorations COLOR OR ACES AND NOT BLACK_AND_WHITE,
> specify anyColorationTypes: \[COLOR,ACES\] plus excludeColorationTypes: \[BLACK_AND_WHITE\]

- ColorationSearchConstraint(anyColorationTypes: [\[ColorationType\]](API-ENUM#colorationtype), excludeColorationTypes: [\[ColorationType\]](API-ENUM#colorationtype))

[Return to Top](#filters)


## ComingSoonSort

- ComingSoonSort(sortBy: [ComingSoonSortBy!](API-ENUM#comingsoonsortby), sortOrder: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## CompanyAffiliationSort

> Sort options for company affiliations

- CompanyAffiliationSort(by: [CompanyAffiliationSortBy!](API-ENUM#companyaffiliationsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## CompanyCreditsFilter

- CompanyCreditsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CompanyImagesFilter

- CompanyImagesFilter(types: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CompanyMeterRankingHistoryInput

- CompanyMeterRankingHistoryInput(endDate: [Date](API-Scalar#date), startDate: [Date](API-Scalar#date))

[Return to Top](#filters)


## ConnectionsFilter

- ConnectionsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributionContext

> All of the context required to render a contribution link.

- ContributionContext(business: [String](API-Scalar#builtin-graphql-scalars), isInIframe: [Boolean](API-Scalar#builtin-graphql-scalars), returnUrl: [URL!](API-Scalar#url))

[Return to Top](#filters)


## ContributorLeaderboardRankingsFilter

- ContributorLeaderboardRankingsFilter(maximumRank: [Int](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributorLeaderboardsByMonthFilter

- ContributorLeaderboardsByMonthFilter(months: [\[Int\]](API-Scalar#builtin-graphql-scalars), years: [\[Int\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributorLeaderboardsByYearFilter

- ContributorLeaderboardsByYearFilter(years: [\[Int\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributorRankSort

- ContributorRankSort(by: [ContributorRankSortBy](API-ENUM#contributorranksortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## ContributorRankingsFilter

- ContributorRankingsFilter(contributorId: [ID!](API-Scalar#builtin-graphql-scalars), months: [\[Int\]](API-Scalar#builtin-graphql-scalars), period: [\[ContributorLeaderboardPeriodTypeId\]](API-ENUM#contributorleaderboardperiodtypeid), years: [\[Int\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CountInterval

> Closed interval of a countable value

- CountInterval(max: [Int](API-Scalar#builtin-graphql-scalars), min: [Int](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CrazyCreditMatchingSearchConstraint

> Example: if you want to match titles of crazy credit 'Ian Underwood' OR 'Ian Underworld', PLUS
> the title must contain 'incorrectly', specify anyCrazyCreditTextTerms: \['Ian Underwood', 'Ian Underworld'\] plus
> allCrazyCreditTextTerms: \['incorrectly'\]. Note that this is term match rather than
> phrase match, e.g., 'Ian Underwood' would match titles that contain 'Underwood, Ian'

- CrazyCreditMatchingSearchConstraint(allCrazyCreditTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyCrazyCreditTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CreateAccountRedirectURLInput

- CreateAccountRedirectURLInput(associationHandle: [String!](API-Scalar#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url), signInPrefilledEmail: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CreditAggregation

- CreditAggregation(aggregationType: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CreditGroupingSort

- CreditGroupingSort(by: [String](API-Scalar#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## CreditLevelCreditsFilterSet

> Filters that apply to credits at the contributed credit level.
> Each specified filter is AND-ed together.
> For filters that accept a list of values, the filter is an OR across that list, so any
> credit matching one value meets the filter's criteria.

- CreditLevelCreditsFilterSet(archived: [ArchivedOrUnarchivedFilter](API-ENUM#archivedorunarchivedfilter), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), creditedRole: [String](API-Scalar#builtin-graphql-scalars), excludeGroupings: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeTraits: [\[CreditCategoryTrait\]](API-ENUM#creditcategorytrait), groupings: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeTraits: [\[CreditCategoryTrait\]](API-ENUM#creditcategorytrait), professions: [ProfessionsFilter](API-ENUM#professionsfilter))

[Return to Top](#filters)


## CreditedCompanySearchConstraint

> Example: if you want to match titles with companyIds ('co0764707' OR 'co0854530') PLUS 'co0005073' PLUS NOT 'co0921192',
> specify anyCompanyIds: \['co0764707', 'co0854530'\] plus allCompanyIds: \['co0005073'\] plus excludeCompanyIds: \['co0921192'\]

- CreditedCompanySearchConstraint(allCompanyIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyCompanyCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyCompanyIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeCompanyIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CreditedNameConstraint

> Example: if you want to match titles with nameIds ('nm0634240' OR 'nm5397459') AND 'nm1139258' AND NOT 'nm0331516',
> specify anyNameIds: \['nm0634240', 'nm5397459'\], allNameIds: \['nm1139258'\], and excludeNameIds: \[nm0331516'\]

- CreditedNameConstraint(allNameIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyNameIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeNameIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CreditedRoleSort

- CreditedRoleSort(by: [String](API-Scalar#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## CreditsCompletenessStatusFilter

- CreditsCompletenessStatusFilter(excludeValues: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## CurrentProductionStatusStageConstraint

> Example: if you want to match titles with production status stages
> ('in_development' OR 'pre_production') AND NOT 'abandoned',
> specify anyProductionStageIds: \['in_development', 'pre_production'\], and excludeProductionStageIds: \['abandoned'\]

- CurrentProductionStatusStageConstraint(anyProductionStageIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeProductionStageIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## DateRange

- DateRange(end: [Date](API-Scalar#date), start: [Date](API-Scalar#date))

[Return to Top](#filters)


## DeathDateSearchConstraint

- DeathDateSearchConstraint(deathDateRange: [DateRange!](API-Object-Filter#daterange))

[Return to Top](#filters)


## DeathPlaceSearchConstraint

> Matches names based on where they died.
> There is no fuzzy matching.
> For example: 'Venice Italy' will be matched by 'Venice' and 'Italy' but not 'Venice Ita'

- DeathPlaceSearchConstraint(deathPlace: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## DemographicDataFilter

> Common input type for filtering demographic data items

- DemographicDataFilter(excludeTypes: [\[DemographicDataTypeValue\]](API-ENUM#demographicdatatypevalue), includeTypes: [\[DemographicDataTypeValue\]](API-ENUM#demographicdatatypevalue), selfVerified: [Boolean](API-Scalar#builtin-graphql-scalars), visibility: [VisibilityLevel](API-ENUM#visibilitylevel))

[Return to Top](#filters)


## DemographicFilter

- DemographicFilter(age: [Age](API-ENUM#age), country: [Country](API-ENUM#country), gender: [Gender](API-ENUM#gender), userCategory: [UserCategory](API-ENUM#usercategory))

[Return to Top](#filters)


## DeviceInfo

> Device info used in the display and video ads flows for apps.
> This information is used upstream in Amazon Advertising systems for targeting and metrics.

- DeviceInfo(carrier: [String](API-Scalar#builtin-graphql-scalars), make: [String!](API-Scalar#builtin-graphql-scalars), model: [String!](API-Scalar#builtin-graphql-scalars), os: [String!](API-Scalar#builtin-graphql-scalars), osVersion: [String](API-Scalar#builtin-graphql-scalars), scalingFactor: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## DisplayAdTargetingParameters

> Required and optional parameters used to make an AAX request that come from the context of the client.

- DisplayAdTargetingParameters(adLayout: [String!](API-Scalar#builtin-graphql-scalars), pageConst: [ID](API-Scalar#builtin-graphql-scalars), refreshableSlots: [\[String\]](API-Scalar#builtin-graphql-scalars), subSectionType: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## DisplayAdsForAppInput

> Required parameters used to make an AAX request that come from the context of the app client.
> Includes app-specific parameters and general targeting parameters.

- DisplayAdsForAppInput(adParametersApp: [AdParametersApp!](API-Object-Filter#adparametersapp), displayAdTargetingParameters: [DisplayAdTargetingParameters!](API-Object-Filter#displayadtargetingparameters))

[Return to Top](#filters)


## DisplayableSeasonsSort

- DisplayableSeasonsSort(order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## DisplayableYearsSort

- DisplayableYearsSort(order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## EpisodeCreditsFilter

- EpisodeCreditsFilter(episodes: [EpisodesFilter](API-Object-Filter#episodesfilter))

[Return to Top](#filters)


## EpisodeCreditsSort

- EpisodeCreditsSort(by: [EpisodeCreditsSortBy!](API-ENUM#episodecreditssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## EpisodeReleaseDate

- EpisodeReleaseDate(day: [Int](API-Scalar#builtin-graphql-scalars), month: [Int](API-Scalar#builtin-graphql-scalars), year: [Int!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## EpisodesFilter

- EpisodesFilter(excludeSeasons: [\[String\]](API-Scalar#builtin-graphql-scalars), includeSeasons: [\[String\]](API-Scalar#builtin-graphql-scalars), releasedOnOrAfter: [EpisodeReleaseDate](API-Object-Filter#episodereleasedate), releasedOnOrBefore: [EpisodeReleaseDate](API-Object-Filter#episodereleasedate), unknownReleaseDate: [UnknownReleaseDateFilter](API-ENUM#unknownreleasedatefilter))

[Return to Top](#filters)


## EpisodesSort

- EpisodesSort(by: [EpisodesSortBy!](API-ENUM#episodessortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## EpisodicSearchConstraint

> Inputs here are AND'd together
> 
> If the same input is specified in the any and exclude constraints,
> then the results should be empty.
> 
> Example: To match the Season 8, Episode 6 of tt0944947 you can search
> anySeriesIds: \["tt0944947"\], anySeasons: \["8"\], anyEpisodeNumbers: \["6"\]
> 
> Example: To exclude the Season 8, Episode 6 of tt0944947 you can search
> excludeSeriesIds: \["tt0944947"\], excludeSeasons: \["8"\], excludeEpisodeNumbers: \["6"\]

- EpisodicSearchConstraint(anyEpisodeNumbers: [\[String\]](API-Scalar#builtin-graphql-scalars), anySeasons: [\[String\]](API-Scalar#builtin-graphql-scalars), anySeriesIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeEpisodeNumbers: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeSeasons: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeSeriesIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## EventLiveResultsOverrideInput

- EventLiveResultsOverrideInput(enableOverride: [Boolean!](API-Scalar#builtin-graphql-scalars), overrideEvent: [OverrideLiveEventInput](API-Object-Filter#overrideliveeventinput))

[Return to Top](#filters)


## EventsFilter

- EventsFilter(excludeEvents: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeEvents: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ExperimentalTitleCreditsFilter

> Experimental Field: DO NOT USE.

- ExperimentalTitleCreditsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), copy_jobs: [Boolean](API-Scalar#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludePrincipal: [Boolean](API-Scalar#builtin-graphql-scalars), names: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## Experimental_AdditionalCreditCategoriesInput

- Experimental_AdditionalCreditCategoriesInput(excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## Experimental_AdditionalCreditsInput

- Experimental_AdditionalCreditsInput(includeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## Experimental_BoxOfficeEarningsSearchConstraint

> \@experimental Inputs for constraining titles for earnings

- Experimental_BoxOfficeEarningsSearchConstraint(experimental_boxOfficePerformanceRange: [FloatRangeInput](API-Object-Filter#floatrangeinput), experimental_productionBudgetRange: [FloatRangeInput](API-Object-Filter#floatrangeinput))

[Return to Top](#filters)


## Experimental_OccupationCreditSearchConstraint

> \@experimental Inputs for constraining searches for occupation credits

- Experimental_OccupationCreditSearchConstraint(experimental_anyOccupationCreditKeywords: [\[String\]](API-Scalar#builtin-graphql-scalars), experimental_excludeOccupationCreditKeywords: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## Experimental_ProfessionCatagorySearchConstraint

> \@experimental Inputs for constraining searches for profession catagories

- Experimental_ProfessionCatagorySearchConstraint(experimental_anyProfessionCategoryIDs: [\[ID\]](API-Scalar#builtin-graphql-scalars), experimental_excludeProfessionCategoryIDs: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## Experimental_SlotSize

> Entry in the slots size map.

- Experimental_SlotSize(height: [Int!](API-Scalar#builtin-graphql-scalars), name: [String!](API-Scalar#builtin-graphql-scalars), width: [Int!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## Experimental_WebAdTargetingParameters

> Parameters specific to web ad targeting.

- Experimental_WebAdTargetingParameters(abpAcceptable: [Boolean!](API-Scalar#builtin-graphql-scalars), site: [Experimental_Site!](API-ENUM#experimental_site), slotSizeMap: [\[Experimental_SlotSize\]](API-Object-Filter#experimental_slotsize), url: [URL](API-Scalar#url))

[Return to Top](#filters)


## Experimental_WebAdsInput

> Parameters used to make an ad request for web pages.

- Experimental_WebAdsInput(adParameters: [AdParametersWeb!](API-Object-Filter#adparametersweb), adTargetingParameters: [Experimental_WebAdTargetingParameters!](API-Object-Filter#experimental_webadtargetingparameters), displayAdTargetingParameters: [DisplayAdTargetingParameters!](API-Object-Filter#displayadtargetingparameters))

[Return to Top](#filters)


## ExplicitContentSearchConstraint

- ExplicitContentSearchConstraint(explicitContentFilter: [ExplicitContentFilter](API-ENUM#explicitcontentfilter))

[Return to Top](#filters)


## ExportFilterByInput

- ExportFilterByInput(status: [\[ExportStatusId\]](API-ENUM#exportstatusid))

[Return to Top](#filters)


## ExportSortByInput

- ExportSortByInput(by: [ExportSortByField!](API-ENUM#exportsortbyfield), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## ExternalLinksFilter

- ExternalLinksFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## FanPicksFilter

- FanPicksFilter(includeTitleTypes: [\[TitleTypeCategoryValue\]](API-ENUM#titletypecategoryvalue))

[Return to Top](#filters)


## FaqsFilter

- FaqsFilter(hasAnswer: [Boolean](API-Scalar#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## FeedbackGivenInput

- FeedbackGivenInput(featureType: [FeedbackGivenFeatureType!](API-ENUM#feedbackgivenfeaturetype))

[Return to Top](#filters)


## FilmingLocationSearchConstraint

> Example: if you want to match titles of locations 'Los Angeles' OR 'Paris', PLUS
> the title must contain 'Austin', specify anyKeywords: \['Los Angeles', 'Paris'\] plus
> allKeywords: \['Austin'\]

- FilmingLocationSearchConstraint(allLocations: [\[String\]](API-Scalar#builtin-graphql-scalars), anyLocations: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## FilmographySearchConstraint

> The constraints here are combined (AND).
> 
> example: 
> 
> filmographyConstraint: {
>     allTitleIds: \["tt0133093", "tt0209144"\],
>     anyTitleIds: \["tt0457572", "tt2357547"\]
>     excludeTitleIds: \["tt0468569"\]
> }
> will match names that are credited in ("tt0133093" AND "tt0209144") AND ("tt0457572" OR "tt2357547") AND NOT "tt0468569"

- FilmographySearchConstraint(allTitleIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyTitleIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeTitleIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## FilterPlots

- FilterPlots(spoilers: [FilterSpoilers](API-ENUM#filterspoilers), type: [\[PlotType\]](API-ENUM#plottype))

[Return to Top](#filters)


## FloatRangeInput

- FloatRangeInput(max: [Float](API-Scalar#builtin-graphql-scalars), min: [Float](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## FollowFilter

> Follow filter options.

- FollowFilter(followTypeConstraints: [FollowTypeFilterConstraints](API-Object-Filter#followtypefilterconstraints), interestConstraints: [FollowInterestFilterConstraints](API-Object-Filter#followinterestfilterconstraints))

[Return to Top](#filters)


## FollowInterestFilterConstraints

- FollowInterestFilterConstraints(anyInterestIds: [\[ID!\]!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## FollowSort

- FollowSort(by: [FollowSortBy!](API-ENUM#followsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## FollowTypeFilterConstraints

- FollowTypeFilterConstraints(anyFollowTypes: [\[FollowedEntityType!\]!](API-ENUM#followedentitytype))

[Return to Top](#filters)


## ForgotPasswordRedirectURLInput

- ForgotPasswordRedirectURLInput(associationHandle: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## GenderIdentitySearchConstraint

- GenderIdentitySearchConstraint(anyGender: [\[NameGenderIdentity\]](API-ENUM#namegenderidentity), excludeGender: [\[NameGenderIdentity\]](API-ENUM#namegenderidentity))

[Return to Top](#filters)


## GenreSearchConstraint

> Available genres https://tiny.amazon.com/1ch8tksjf/codeamazpackIMDbblobmainsrc

- GenreSearchConstraint(allGenreIds: [\[String\]](API-Scalar#builtin-graphql-scalars), anyGenreIds: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeGenreIds: [\[String\]](API-Scalar#builtin-graphql-scalars), maxRelevantGenres: [Int](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## GenreSort

- GenreSort(by: [GenreSortBy](API-ENUM#genresortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## GetExportsInput

- GetExportsInput(exportTypes: [\[ExportType!\]!](API-ENUM#exporttype))

[Return to Top](#filters)


## GetLatestUIWorkflowInput

- GetLatestUIWorkflowInput(executionId: [ID!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## GetNameWeightInput

- GetNameWeightInput(unit: [WeightUnit](API-ENUM#weightunit))

[Return to Top](#filters)


## GetPlacementsInput

- GetPlacementsInput(additionalPageTargetingCriteria: [\[SymphonyMultiValueMapEntry\]](API-Object-Filter#symphonymultivaluemapentry), containerId: [String!](API-Scalar#builtin-graphql-scalars), containerType: [String!](API-Scalar#builtin-graphql-scalars), queryParams: [\[SymphonyMultiValueMapEntry\]](API-Object-Filter#symphonymultivaluemapentry), slotNames: [\[String!\]!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## GoofCategoryWithGoofsFilter

- GoofCategoryWithGoofsFilter(spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## GoofMatchingSearchConstraint

> Example: if you want to match titles of goof 'no handcuffs visible' OR 're-appear', PLUS
> the title must contain 'military building', specify anyGoofTextTerms: \['no handuffs visible',
>  're-appear'\] plus allGoofsTextTerms: \['military building'\]. Note that this is term match rather than
> phrase match, e.g., 'no handcuffs visible' would match titles that contain 'no handcuffs are visible'

- GoofMatchingSearchConstraint(allGoofTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyGoofTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## GoofsFilter

- GoofsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## GroupingTextInput

> Input object for specifying how the grouping name should be displayed.

- GroupingTextInput(format: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## GuildAffiliationsFilter

> Filter to specify the data verification type to include

- GuildAffiliationsFilter(includeDataVerificationTypes: [\[GuildDataVerificationType\]](API-ENUM#guilddataverificationtype))

[Return to Top](#filters)


## ImageGalleryFilterConstraints

- ImageGalleryFilterConstraints(allGalleryIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyGalleryIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ImageNameFilterConstraints

- ImageNameFilterConstraints(allNameIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyNameIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ImageTitleFilterConstraints

- ImageTitleFilterConstraints(allTitleIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyTitleIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ImagesFilter

- ImagesFilter(galleryConstraints: [ImageGalleryFilterConstraints](API-Object-Filter#imagegalleryfilterconstraints), nameConstraints: [ImageNameFilterConstraints](API-Object-Filter#imagenamefilterconstraints), namesCount: [CountInterval](API-Object-Filter#countinterval), titleConstraints: [ImageTitleFilterConstraints](API-Object-Filter#imagetitlefilterconstraints), types: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## InTheatersSearchConstraint

- InTheatersSearchConstraint(allTheaterAttributes: [\[SearchTheaterAttribute\]](API-ENUM#searchtheaterattribute), anyCinemaIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), dateTimeRange: [ShowtimesTitlesDateTimeRangeFilter](API-Object-Filter#showtimestitlesdatetimerangefilter), location: [ShowtimesLocation](API-Object-Filter#showtimeslocation), myFavoriteTheaters: [MyFavoriteTheaterSearchFilter](API-ENUM#myfavoritetheatersearchfilter))

[Return to Top](#filters)


## IntRangeInput

- IntRangeInput(max: [Int](API-Scalar#builtin-graphql-scalars), min: [Int](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## InterestCategoriesFilter

> Filter options for interest categories.

- InterestCategoriesFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## InterestSearchConstraint

> Match titles based on their tagged interests.
> Any combination of `all`, `any`, and `exclude` inputs can be specified.
> Note that a title tagged with both an included and excluded interest would
> still be excluded.

- InterestSearchConstraint(allInterestIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyInterestIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeInterestIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## InvalidAuthProviderInterstitialInput

- InvalidAuthProviderInterstitialInput(type: [AuthProviderType!](API-ENUM#authprovidertype))

[Return to Top](#filters)


## KeyStaffFilter

> Filter options for company key staff

- KeyStaffFilter(occupations: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## KeyStaffSort

> Input for sorting key staff

- KeyStaffSort(by: [KeyStaffSortBy!](API-ENUM#keystaffsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## KeywordSearchConstraint

> Example: if you want to match titles of sub-genre 'martial-arts' OR 'cyberpunk', AND
> the title must contain 'cat' AND the title must NOT contain 'dog', specify anyKeywords: \['martial-arts', 'cyberpunk'\],
> allKeywords: \['cat'\], and excludeKeywords: \['dog'\]

- KeywordSearchConstraint(allKeywords: [\[String\]](API-Scalar#builtin-graphql-scalars), anyKeywords: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeKeywords: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## LanguageSearchConstraint

> Language contribution guidelines:
> https://help.imdb.com/article/contribution/titles/languages/GSCRBZYEH5NX5SXL

- LanguageSearchConstraint(allLanguages: [\[String\]](API-Scalar#builtin-graphql-scalars), anyLanguages: [\[String\]](API-Scalar#builtin-graphql-scalars), anyPrimaryLanguages: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeLanguages: [\[String\]](API-Scalar#builtin-graphql-scalars), excludePrimaryLanguages: [\[String\]](API-Scalar#builtin-graphql-scalars), isSilent: [Boolean](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## LatLong

> Represents a location in the latitude/longitude format.
> Values should not be more precise than one hundredth of a degree. More precise inputs will be
> treated as invalid inputs.

- LatLong(lat: [LocationDecimal!](API-Scalar#locationdecimal), long: [LocationDecimal!](API-Scalar#locationdecimal))

[Return to Top](#filters)


## LatestTrailerFilter

- LatestTrailerFilter(country: [String](API-Scalar#builtin-graphql-scalars), maturityLevel: [MaturityLevel](API-ENUM#maturitylevel), preferredAudioLanguage: [Language](API-Scalar#language))

[Return to Top](#filters)


## ListFilter

- ListFilter(classTypes: [\[ListClassId\]](API-ENUM#listclassid), listElementType: [ListTypeId](API-ENUM#listtypeid))

[Return to Top](#filters)


## ListItemFilter

> Filter options

- ListItemFilter(rated: [FilterInclusion](API-ENUM#filterinclusion), released: [FilterInclusion](API-ENUM#filterinclusion))

[Return to Top](#filters)


## ListItemSort

> Sort input for list items

- ListItemSort(by: [ListItemSortBy](API-ENUM#listitemsortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## ListSearchConstraint

> List filtering restriction. Matched entities must be in at least one of the
> `inAnyList` lists and not in any of the `notInAnyList` lists.
> Matched entities must also be in all of `inAllLists` lists. If multiple filters are provided entities returned
> must satisfy all of the filters.
> 
> Note the total count of the lsconsts, included in `inAnyList`, `notInAnyList`,
> and `inAllLists`, must not exceed 10,000 (limit of OpenSearch).
> If the total count exceeds 10,000 then `GRAPHQL_VALIDATION_FAILED` will be thrown.
> 
> Note that IMDb supports lists of multiple list types: Titles, Names, etc -- if
> a list specified here is of a type incompatible with the expected context
> then `GRAPHQL_VALIDATION_FAILED` will be thrown.
> 
> If the requesting user does not have permission to access any
> list identified here then `FORBIDDEN` will be thrown.

- ListSearchConstraint(inAllLists: [\[ID\]](API-Scalar#builtin-graphql-scalars), inAllPredefinedLists: [\[PredefinedListInput\]](API-Object-Filter#predefinedlistinput), inAnyList: [\[ID\]](API-Scalar#builtin-graphql-scalars), inAnyPredefinedList: [\[PredefinedListInput\]](API-Object-Filter#predefinedlistinput), notInAnyList: [\[ID\]](API-Scalar#builtin-graphql-scalars), notInAnyPredefinedList: [\[PredefinedListInput\]](API-Object-Filter#predefinedlistinput))

[Return to Top](#filters)


## ListSearchFilter

- ListSearchFilter(anyClassTypes: [\[ListClassId\]](API-ENUM#listclassid), anyListTypes: [\[ListTypeId\]](API-ENUM#listtypeid), anyVisibilities: [\[ListVisibilityId\]](API-ENUM#listvisibilityid))

[Return to Top](#filters)


## ListSearchSort

- ListSearchSort(by: [ListSearchSortBy!](API-ENUM#listsearchsortby), order: [SortSearchOrder!](API-ENUM#sortsearchorder))

[Return to Top](#filters)


## ListSort

> Sort input for lists

- ListSort(by: [ListSortBy](API-ENUM#listsortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## LogoutRedirectURLInput

- LogoutRedirectURLInput(associationHandle: [String!](API-Scalar#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url))

[Return to Top](#filters)


## MainSearchOptions

- MainSearchOptions(includeAdult: [Boolean](API-Scalar#builtin-graphql-scalars), isExactMatch: [Boolean](API-Scalar#builtin-graphql-scalars), professionSearchOptions: [ProfessionSearchOptions](API-Object-Filter#professionsearchoptions), searchTerm: [String!](API-Scalar#builtin-graphql-scalars), titleSearchOptions: [TitleSearchOptions](API-Object-Filter#titlesearchoptions), type: [\[MainSearchType\]](API-ENUM#mainsearchtype))

[Return to Top](#filters)


## MyRatingSearchConstraint

> Rating that the requesting user has given to the title.
> Customer is determined by x-imdb-customer-id header  (gateway determines from request)

- MyRatingSearchConstraint(filterType: [MyRatingSearchFilterType!](API-ENUM#myratingsearchfiltertype), ratingRange: [IntRangeInput](API-Object-Filter#intrangeinput))

[Return to Top](#filters)


## NameBiosFilter

- NameBiosFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeAllLocales: [Boolean](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameChartRankingsInput

- NameChartRankingsInput(rankingsChartType: [NameChartRankingsType](API-ENUM#namechartrankingstype))

[Return to Top](#filters)


## NameCreditAggregation

- NameCreditAggregation(aggregationType: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameCreditCategoryFilter

- NameCreditCategoryFilter(archived: [ArchivedOrUnarchivedFilter](API-ENUM#archivedorunarchivedfilter), categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeGenres: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeProductionStage: [\[ProductionStageFilter\]](API-ENUM#productionstagefilter), excludeTitleType: [\[ID\]](API-Scalar#builtin-graphql-scalars), genres: [\[ID\]](API-Scalar#builtin-graphql-scalars), productionStage: [\[ProductionStageFilter\]](API-ENUM#productionstagefilter), professions: [ProfessionsFilter](API-ENUM#professionsfilter), projectStatus: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleType: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleTypeCategory: [\[TitleTypeCategoryValue\]](API-ENUM#titletypecategoryvalue), titles: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameCreditSort

- NameCreditSort(by: [NameCreditSortBy!](API-ENUM#namecreditsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## NameCreditV2Sort

- NameCreditV2Sort(by: [String](API-Scalar#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## NameCreditsFilter

> In name.credits API, filters only applied to top level credits. Episodes under series have their own filters

- NameCreditsFilter(archived: [ArchivedOrUnarchivedFilter](API-ENUM#archivedorunarchivedfilter), categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeGenres: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeGroupings: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeProductionStage: [\[ProductionStageFilter\]](API-ENUM#productionstagefilter), excludeTitleType: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeTraits: [\[String\]](API-Scalar#builtin-graphql-scalars), genres: [\[ID\]](API-Scalar#builtin-graphql-scalars), groupings: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeTraits: [\[String\]](API-Scalar#builtin-graphql-scalars), productionStage: [\[ProductionStageFilter\]](API-ENUM#productionstagefilter), projectStatus: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleType: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleTypeCategory: [\[TitleTypeCategoryValue\]](API-ENUM#titletypecategoryvalue), titles: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameCreditsV2Filter

- NameCreditsV2Filter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object-Filter#creditlevelcreditsfilterset), titleLevelFilter: [TitleLevelCreditsFilterSet](API-Object-Filter#titlelevelcreditsfilterset))

[Return to Top](#filters)


## NameEpisodeCreditsFilter

- NameEpisodeCreditsFilter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object-Filter#creditlevelcreditsfilterset), episodeLevelFilter: [EpisodesFilter](API-Object-Filter#episodesfilter), titleLevelFilter: [TitleLevelCreditsFilterSet](API-Object-Filter#titlelevelcreditsfilterset))

[Return to Top](#filters)


## NameImagesFilter

- NameImagesFilter(featured: [FeaturedImagesOption](API-ENUM#featuredimagesoption), galleryConstraints: [ImageGalleryFilterConstraints](API-Object-Filter#imagegalleryfilterconstraints), nameConstraints: [ImageNameFilterConstraints](API-Object-Filter#imagenamefilterconstraints), namesCount: [CountInterval](API-Object-Filter#countinterval), titleConstraints: [ImageTitleFilterConstraints](API-Object-Filter#imagetitlefilterconstraints), types: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameLevelCreditsFilterSet

> Filters that apply to credits at the name level.
> Each specified filter is AND-ed together.
> For filters that accept a list of values, the filter is an OR across that list, so any
> credit matching one value meets the filter's criteria.

- NameLevelCreditsFilterSet(nameId: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameListSearchSort

- NameListSearchSort(by: [NameListSearchSortBy!](API-ENUM#namelistsearchsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## NameMeterRankingHistoryInput

- NameMeterRankingHistoryInput(endDate: [Date](API-Scalar#date), startDate: [Date](API-Scalar#date))

[Return to Top](#filters)


## NameProfessionCategorySearchConstraint

> The constraints here are combined (AND).
> 
> example:
> 
> professionCategoryConstraint: {
>     allProfessionCategoryIds: \["amzn1.imdb.concept.profession_category.0001...",
> "amzn1.imdb.concept.profession_category.0002..."\],
>     anyProfessionCategoryIds: \["amzn1.imdb.concept.profession_category.0003...",
> "amzn1.imdb.concept.profession_category.0004..."\]
>     excludeProfessionCategoryIds: \["amzn1.imdb.concept.profession_category.0005..."\]
> }
> will match names that have the profession categories ("...0001..." AND
> "...0002...") AND ("...0003..." OR "...0004...") AND NOT "...0005..."

- NameProfessionCategorySearchConstraint(allProfessionCategoryIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyProfessionCategoryIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeProfessionCategoryIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameProfessionSearchConstraint

> The constraints here are combined (AND).
> 
> example:
> 
> professionConstraint: {
>     allProfessionIds: \["amzn1.imdb.concept.profession.0001...", "amzn1.imdb.concept.profession.0002..."\],
>     anyProfessionIds: \["amzn1.imdb.concept.profession.0003...", "amzn1.imdb.concept.profession.0004..."\]
>     excludeProfessionIds: \["amzn1.imdb.concept.profession.0005..."\]
> }
> will match names that have the professions ("...0001..." AND "...0002...") AND
> ("...0003..." OR "...0004...") AND NOT "...0005..."

- NameProfessionSearchConstraint(allProfessionIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), anyProfessionIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeProfessionIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameQuoteMatchingSearchConstraint

- NameQuoteMatchingSearchConstraint(allQuoteTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyQuoteTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameRelationsFilter

- NameRelationsFilter(excludeRelationshipTypes: [\[RelationshipTypeFilter\]](API-ENUM#relationshiptypefilter), relationshipTypes: [\[RelationshipTypeFilter\]](API-ENUM#relationshiptypefilter))

[Return to Top](#filters)


## NameTextSearchConstraint

- NameTextSearchConstraint(searchTerm: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NameTriviaMatchingSearchConstraint

- NameTriviaMatchingSearchConstraint(allTriviaTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyTriviaTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NearbyCinemasFilter

- NearbyCinemasFilter(favorites: [FavoriteFilterOption](API-ENUM#favoritefilteroption), location: [ShowtimesLocation!](API-Object-Filter#showtimeslocation))

[Return to Top](#filters)


## NewsCategoryConstraints

> Specifies which types of news categories we want to return.
> 
> domain can be used to return only Consumer or only Pro categories.

- NewsCategoryConstraints(domain: [BusinessDomain](API-ENUM#businessdomain))

[Return to Top](#filters)


## NominationCategoriesFilter

- NominationCategoriesFilter(excludeCategories: [\[String\]](API-Scalar#builtin-graphql-scalars), includeCategories: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NominationEventEditionAwardsFilter

- NominationEventEditionAwardsFilter(awards: [AwardsFilter](API-Object-Filter#awardsfilter))

[Return to Top](#filters)


## NominationEventEditionFilter

- NominationEventEditionFilter(excludeInstancesWithinYear: [\[Int\]](API-Scalar#builtin-graphql-scalars), excludeYears: [\[Int\]](API-Scalar#builtin-graphql-scalars), includeInstancesWithinYear: [\[Int\]](API-Scalar#builtin-graphql-scalars), includeYears: [\[Int\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## NominationsFilter

- NominationsFilter(awards: [AwardsFilter](API-Object-Filter#awardsfilter), events: [EventsFilter](API-Object-Filter#eventsfilter), wins: [WinsFilter](API-ENUM#winsfilter))

[Return to Top](#filters)


## NominationsSort

- NominationsSort(by: [NominationsSortBy!](API-ENUM#nominationssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## OpeningWeekendBoxOfficeGrossFilter

> Only opening weekend grosses for Box Office areas specified in the filter will be returned.
> If the filter isn't provided, opening weekend grosses for all available Box Office areas will be returned.
> If a specified Box Office area doesn't exist or no opening weekend grosses are available for it, nothing will be returned.

- OpeningWeekendBoxOfficeGrossFilter(boxOfficeAreaCodes: [\[String!\]!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## OriginCountrySearchConstraint

> Country contribution guidelines:
> https://help.imdb.com/article/contribution/titles/countries/GTSW4DN8H8LKCXER

- OriginCountrySearchConstraint(allCountries: [\[String\]](API-Scalar#builtin-graphql-scalars), anyCountries: [\[String\]](API-Scalar#builtin-graphql-scalars), anyPrimaryCountries: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeCountries: [\[String\]](API-Scalar#builtin-graphql-scalars), excludePrimaryCountries: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## OutstreamAdParametersApp

> Input for the outstreamVideoAdApp API used to provide context for and decorate the VAES request.

- OutstreamAdParametersApp(adParametersApp: [AdParametersApp!](API-Object-Filter#adparametersapp), overridePlacementType: [VideoPlacementType](API-ENUM#videoplacementtype))

[Return to Top](#filters)


## OverrideLiveEventInput

- OverrideLiveEventInput(awardId: [ID!](API-Scalar#builtin-graphql-scalars), eventEditionId: [ID!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ParentsGuideCategoryFilter

- ParentsGuideCategoryFilter(spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## ParentsGuideFilter

- ParentsGuideFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## PlacementContext

> Provides context for the location of the list widget on client

- PlacementContext(pageType: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PlotMatchingSearchConstraint

> Example: if you want to match titles of plot summary/outline 'Mushroom-Kingdom' OR 'Mysterious', PLUS
> the title must contain 'bloodthirsty', PLUS the title had the plot written by 'huggo' OR 'guy',
> specify anyPlotTextTerms: \['mushroom-kingdom', 'mysterious'\] plus
> allPlotTextTerms: \['bloodthirsty'\] plus plotAuthor: \['huggo', 'guy'\]

- PlotMatchingSearchConstraint(allPlotTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyPlotAuthors: [\[String\]](API-Scalar#builtin-graphql-scalars), anyPlotTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PollAnswerSort

> Sort input for poll answers

- PollAnswerSort(by: [PollAnswerSortBy](API-ENUM#pollanswersortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## PollFilter

> Poll filter options.

- PollFilter(excludeClosed: [Boolean](API-Scalar#builtin-graphql-scalars), excludeVoted: [Boolean](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PollSort

> Sort input for polls

- PollSort(by: [PollSortBy](API-ENUM#pollsortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## PopularTitlesQueryFilter

- PopularTitlesQueryFilter(filterOutUserRatings: [Boolean](API-Scalar#builtin-graphql-scalars), releaseDateRange: [DateRange](API-Object-Filter#daterange))

[Return to Top](#filters)


## PostalCodeLocation

> The location of the client by postal code. The country field is an ISO 3166-1 alpha-2 country code (ex. US or GB).
> The postalCode field is alpha numeric (ex. 98109 or D-11179).

- PostalCodeLocation(country: [String!](API-Scalar#builtin-graphql-scalars), postalCode: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PredefinedListInput

- PredefinedListInput(classId: [ListClassId!](API-ENUM#listclassid))

[Return to Top](#filters)


## PrincipalCreditsFilter

- PrincipalCreditsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PrincipalCreditsV2Filter

- PrincipalCreditsV2Filter(credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), includeAppearances: [Boolean](API-Scalar#builtin-graphql-scalars), mode: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PrivacyPromptInput

- PrivacyPromptInput(type: [PrivacyPromptType!](API-ENUM#privacyprompttype))

[Return to Top](#filters)


## ProfessionSearchOptions

- ProfessionSearchOptions(isCustomerSelectable: [Boolean](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## PromotedVideoAdParameters

> Required and optional parameters to request a Promoted Video Ad from AAX with context from the client

- PromotedVideoAdParameters(adOverrideCreativeId: [String](API-Scalar#builtin-graphql-scalars), adParametersApp: [AdParametersApp](API-Object-Filter#adparametersapp))

[Return to Top](#filters)


## PublicityListingsFilter

- PublicityListingsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## RankedLifetimeBoxOfficeGrossFilter

- RankedLifetimeBoxOfficeGrossFilter(boxOfficeAreaCodes: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## RankedTitleList

- RankedTitleList(rankRange: [IntRangeInput](API-Object-Filter#intrangeinput), rankedTitleListType: [RankedTitleListType!](API-ENUM#rankedtitlelisttype))

[Return to Top](#filters)


## RankedTitleListSearchConstraint

- RankedTitleListSearchConstraint(allRankedTitleLists: [\[RankedTitleList\]](API-Object-Filter#rankedtitlelist), excludeRankedTitleLists: [\[RankedTitleList\]](API-Object-Filter#rankedtitlelist))

[Return to Top](#filters)


## RatingValueConstraint

- RatingValueConstraint(type: [RatingsCondition!](API-ENUM#ratingscondition), value: [Int!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## RatingsConstraints

- RatingsConstraints(ratings: [RatingValueConstraint](API-Object-Filter#ratingvalueconstraint))

[Return to Top](#filters)


## RatingsSort

- RatingsSort(by: [RatingsSortBy!](API-ENUM#ratingssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## RecentVideosQueryFilter

- RecentVideosQueryFilter(contentTypes: [\[VideoContentTypeId\]](API-ENUM#videocontenttypeid))

[Return to Top](#filters)


## RecentlyViewedItemsFilter

> Filter which recently viewed items to return

- RecentlyViewedItemsFilter(domain: [BusinessDomain!](API-ENUM#businessdomain))

[Return to Top](#filters)


## RecommendedVideoTimedTextTrackFilter

- RecommendedVideoTimedTextTrackFilter(format: [VideoTimedTextTrackFormat](API-ENUM#videotimedtexttrackformat), language: [Language](API-Scalar#language))

[Return to Top](#filters)


## RegionCertificateRatingInput

- RegionCertificateRatingInput(rating: [String!](API-Scalar#builtin-graphql-scalars), region: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ReleaseDateSearchConstraint

- ReleaseDateSearchConstraint(releaseDateRange: [DateRange](API-Object-Filter#daterange))

[Return to Top](#filters)


## RetrieveAccountDataInput

- RetrieveAccountDataInput(dataRequestId: [ID!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ReviewsFilter

- ReviewsFilter(authorRating: [Int](API-Scalar#builtin-graphql-scalars), spoiler: [FilterInclusion](API-ENUM#filterinclusion))

[Return to Top](#filters)


## ReviewsSort

- ReviewsSort(by: [ReviewsSortBy!](API-ENUM#reviewssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## RuntimeSearchConstraint

- RuntimeSearchConstraint(runtimeRangeMinutes: [IntRangeInput](API-Object-Filter#intrangeinput))

[Return to Top](#filters)


## SavedSearchFilter

### Fields
- createdTimestamp: [`DateTime!`](API-Scalar#datetime)
> The time when the filter was created
- name: [`String!`](API-Scalar#builtin-graphql-scalars)
> The name of the saved filter
- saveId: [`ID!`](API-Scalar#builtin-graphql-scalars)
> Generated field, this will be unique under the same user and filter type.
- type: [`SavedSearchFilterType!`](API-ENUM#savedsearchfiltertype)
> The domain the filter applies to, such as Names, Titles etc.
> The types available are defined in SavedSearchFilterType
- updatedTimestamp: [`DateTime!`](API-Scalar#datetime)
> The time when the filter was last updated
- url: [`String!`](API-Scalar#builtin-graphql-scalars)
> Url of the filter

[Return to Top](#filters)


## SelfVerifiedNameCreditTypeFilter

- SelfVerifiedNameCreditTypeFilter(excludeTypes: [\[ID\]](API-Scalar#builtin-graphql-scalars), includeTypes: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SharedNamesFilter

- SharedNamesFilter(creditCategoryIds: [\[ID!\]!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SharedNamesInput

- SharedNamesInput(nameId: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SharedTitlesInput

- SharedTitlesInput(nameId: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ShowtimesLocation

> The location of the client. A lat/long or postal code location must be given for the client input to be valid. If both
> lat/long and postal code are provided we default to using lat/long.

- ShowtimesLocation(latLong: [LatLong](API-Object-Filter#latlong), postalCode: [ShowtimesPostalCodeLocation](API-Object-Filter#showtimespostalcodelocation), radiusInMeters: [Int](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ShowtimesPostalCodeLocation

> The location of the client by postal code. The country field is an ISO 3166-1 alpha-2 country code (ex. US or GB).
> The postalCode field is alpha numeric (ex. 98109 or D-11179).
> See Supported Countries:
> https://help.imdb.com/article/imdb/discover-watch/showtimes-ticket-experience-faq/GVV88QD6CJ8FJ2EK#

- ShowtimesPostalCodeLocation(country: [String!](API-Scalar#builtin-graphql-scalars), postalCode: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## ShowtimesTitlesCinemasMetadata

> The cinemas to retrieve showtimes for. If no cinemas are provided no showtimes will be returned.

- ShowtimesTitlesCinemasMetadata(anyCinemaIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), dateRange: [ShowtimesTitlesDateRangeFilter](API-Object-Filter#showtimestitlesdaterangefilter))

[Return to Top](#filters)


## ShowtimesTitlesDateRangeFilter

> Filter showtimes to those within the given date range. 
> It's strongly recommended to explicitly provide startTime to avoid timezone mismatches between server and client, but if `ShowtimesTitlesDateRangeFilter` is not provided, the startTime will default to server's 'now' and the endTime will default to `3000-01-01T00:00:00Z`.
> If no endTime is provided, the endTime will default to `3000-01-01T00:00:00Z`.

- ShowtimesTitlesDateRangeFilter(endTime: [DateTime](API-Scalar#datetime), startTime: [DateTime!](API-Scalar#datetime))

[Return to Top](#filters)


## ShowtimesTitlesDateTimeRangeFilter

> Filter for constraining titles that have a showtime in a theater across a specific date/time range.
> Both `start` and `end` DateTimes must be in ISO-8601 format (e.g. `2025-06-19T17:35:25Z`).

- ShowtimesTitlesDateTimeRangeFilter(end: [DateTime](API-Scalar#datetime), start: [DateTime!](API-Scalar#datetime))

[Return to Top](#filters)


## ShowtimesTitlesQueryMetadata

- ShowtimesTitlesQueryMetadata(dateRange: [ShowtimesTitlesDateRangeFilter](API-Object-Filter#showtimestitlesdaterangefilter), sortField: [ShowtimesTitlesSortField!](API-ENUM#showtimestitlessortfield), sortOrder: [ShowtimesTitlesSortOrder!](API-ENUM#showtimestitlessortorder), ticketingTypes: [\[TicketingType\]](API-ENUM#ticketingtype))

[Return to Top](#filters)


## SignInOptionRedirectURLInput

- SignInOptionRedirectURLInput(additionalWebAuthContext: [AdditionalWebAuthContext](API-Object-Filter#additionalwebauthcontext), associationHandle: [String!](API-Scalar#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url), signInPrefilledEmail: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SignInOptionsRedirectURLsInput

- SignInOptionsRedirectURLsInput(additionalWebAuthContext: [AdditionalWebAuthContext!](API-Object-Filter#additionalwebauthcontext), amazonAccountEmailGating: [Boolean](API-Scalar#builtin-graphql-scalars), associationHandle: [String!](API-Scalar#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url))

[Return to Top](#filters)


## SingleUserRatingSearchConstraint

> Constrain the search results based on a user's ratings.

- SingleUserRatingSearchConstraint(filterType: [SingleUserRatingSearchFilterType](API-ENUM#singleuserratingsearchfiltertype), ratingRange: [IntRangeInput](API-Object-Filter#intrangeinput), userId: [ID!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SlotSize

> Entry in the slots size map.
> This type serves as an input descriptor of an ad slot, while CreativeSize denotes the size of the returned ad.
> These are not the same for certain types of ad.

- SlotSize(height: [Int!](API-Scalar#builtin-graphql-scalars), name: [String!](API-Scalar#builtin-graphql-scalars), width: [Int!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SoundMixSearchConstraint

> Example: if you want to match titles of sound mix 'Silent' OR 'Dolby' AND NOT 'Mono',
> specify anySoundMixTypes: \['silent','dolby'\] and excludeSoundMixTypes: \['mono'\]

- SoundMixSearchConstraint(anySoundMixTypes: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeSoundMixTypes: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SoundtrackMatchingSearchConstraint

> Example: if you want to match titles of soundtrack 'Dissolved Girl' OR 'String Quartet', PLUS
> the title must contain 'Dead Fingers Talking', specify anyAlternateTextTerms: \['Dissolved Girl',
>  'String Quartet'\] plus allSoundtrackTextTerms: \['Dead Fomgers Talking'\].

- SoundtrackMatchingSearchConstraint(allSoundtrackTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anySoundtrackTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## StreamingTitlesFilter

- StreamingTitlesFilter(includeTitleTypes: [\[TitleTypeCategoryValue\]](API-ENUM#titletypecategoryvalue), maxProviders: [Int](API-Scalar#builtin-graphql-scalars), providers: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## SuggestionSearchConstraints

- SuggestionSearchConstraints(nameConstraints: [SuggestionSearchNameConstraints](API-Object-Filter#suggestionsearchnameconstraints))

[Return to Top](#filters)


## SuggestionSearchFilter

- SuggestionSearchFilter(constraints: [SuggestionSearchConstraints](API-Object-Filter#suggestionsearchconstraints), type: [\[SuggestionSearchType\]](API-ENUM#suggestionsearchtype))

[Return to Top](#filters)


## SuggestionSearchNameConstraints

- SuggestionSearchNameConstraints(professions: [\[SuggestionSearchNameProfession\]](API-ENUM#suggestionsearchnameprofession))

[Return to Top](#filters)


## SuggestionSearchOptions

- SuggestionSearchOptions(searchType: [SuggestionSearchMethodType!](API-ENUM#suggestionsearchmethodtype))

[Return to Top](#filters)


## SymphonyMultiValueMapEntry

- SymphonyMultiValueMapEntry(key: [String!](API-Scalar#builtin-graphql-scalars), value: [\[String!\]!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TechnicalSpecificationsFilter

> Allows filtering of technical specifications based on different versions of a title.

- TechnicalSpecificationsFilter(versions: [FilterVersions](API-ENUM#filterversions))

[Return to Top](#filters)


## TitleChartRankingsInput

- TitleChartRankingsInput(rankingsChartType: [TitleChartRankingsType!](API-ENUM#titlechartrankingstype))

[Return to Top](#filters)


## TitleCinemaShowtimesFilter

> Input type for filtering cinema showtimes for a title.

- TitleCinemaShowtimesFilter(anyCinemaIds: [\[ID\]](API-Scalar#builtin-graphql-scalars), dateRange: [ShowtimesTitlesDateRangeFilter](API-Object-Filter#showtimestitlesdaterangefilter), favorites: [FavoriteFilterOption](API-ENUM#favoritefilteroption), location: [ShowtimesLocation](API-Object-Filter#showtimeslocation))

[Return to Top](#filters)


## TitleCreditCategoryWithCreditsFilter

- TitleCreditCategoryWithCreditsFilter(credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludePrincipal: [Boolean](API-Scalar#builtin-graphql-scalars), names: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleCreditSearchInput

> If none of the fields is provided the input will be ignored.

- TitleCreditSearchInput(character: [String](API-Scalar#builtin-graphql-scalars), creditCategory: [String](API-Scalar#builtin-graphql-scalars), jobCategory: [String](API-Scalar#builtin-graphql-scalars), nameId: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleCreditSort

- TitleCreditSort(by: [TitleCreditSortBy](API-ENUM#titlecreditsortby), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## TitleCreditsConstraint

> Example:
> 1. if you want to match titles with name const `nm0000138` AND `nm0000206` then specify:
> `
> allCredits: \[{nameId: 'nm0000138'}, {nameId: 'nm0000206'}\]
> `
> 
> 2. if you want to match titles where name const `nm0000138` was a `Director` AND `nm0000206` was a `Producer` then
> specify:
> `
> allCredits: \[{nameId: 'nm0000138', jobCategory: 'Director'}, {nameId: 'nm0000206', jobCategory: 'Producer'}\]
> `
> 
> 3. if you want to match titles WITHOUT a `Writer` credit then specify:
> `
> excludeCredits: \[{jobCategory: 'Writer'}\]
> `
> 
> 4. if you want to match Titles where `nm0185819` played `James Bond` AND `nm1560977` was a `Director` then specify:
> `
> allCredits: \[{nameId: 'nm0185819', character: 'James Bond'}, {nameId: 'nm1560977', jobCategory: 'Director'}\]
> `
> 
> 5. if you want to match Titles where a character was called `Mario` then specifiy:
> `
> allCredits: \[{character: 'Mario'}\]
> `

- TitleCreditsConstraint(allCredits: [\[TitleCreditSearchInput\]](API-Object-Filter#titlecreditsearchinput), anyCredits: [\[TitleCreditSearchInput\]](API-Object-Filter#titlecreditsearchinput), excludeCredits: [\[TitleCreditSearchInput\]](API-Object-Filter#titlecreditsearchinput))

[Return to Top](#filters)


## TitleCreditsFilter

- TitleCreditsFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludePrincipal: [Boolean](API-Scalar#builtin-graphql-scalars), names: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleCreditsV2Filter

- TitleCreditsV2Filter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object-Filter#creditlevelcreditsfilterset), nameLevelFilter: [NameLevelCreditsFilterSet](API-Object-Filter#namelevelcreditsfilterset))

[Return to Top](#filters)


## TitleCreditsV2Sort

- TitleCreditsV2Sort(by: [String](API-Scalar#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

[Return to Top](#filters)


## TitleEpisodeCreditsFilter

- TitleEpisodeCreditsFilter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object-Filter#creditlevelcreditsfilterset), episodes: [EpisodesFilter](API-Object-Filter#episodesfilter), nameLevelFilter: [NameLevelCreditsFilterSet](API-Object-Filter#namelevelcreditsfilterset))

[Return to Top](#filters)


## TitleKeywordItemCategoriesFilter

- TitleKeywordItemCategoriesFilter(excludeItemCategories: [\[String\]](API-Scalar#builtin-graphql-scalars), itemCategories: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleKeywordsSort

- TitleKeywordsSort(by: [TitleKeywordsSortBy!](API-ENUM#titlekeywordssortby))

[Return to Top](#filters)


## TitleLevelCreditsFilterSet

> Filters that apply to credits at the title level.
> Each specified filter is AND-ed together.
> For filters that accept a list of values, the filter is an OR across that list, so any
> credit matching one value meets the filter's criteria.

- TitleLevelCreditsFilterSet(excludeGenres: [\[ID\]](API-Scalar#builtin-graphql-scalars), excludeProductionStage: [\[ProductionStageFilter\]](API-ENUM#productionstagefilter), excludeTitleType: [\[ID\]](API-Scalar#builtin-graphql-scalars), genres: [\[ID\]](API-Scalar#builtin-graphql-scalars), productionStage: [\[ProductionStageFilter\]](API-ENUM#productionstagefilter), projectStatus: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleId: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleType: [\[ID\]](API-Scalar#builtin-graphql-scalars), titleTypeCategory: [\[TitleTypeCategoryValue\]](API-ENUM#titletypecategoryvalue))

[Return to Top](#filters)


## TitleListSearchSort

- TitleListSearchSort(by: [TitleListSearchSortBy!](API-ENUM#titlelistsearchsortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## TitleMeterRankingHistoryInput

- TitleMeterRankingHistoryInput(endDate: [Date](API-Scalar#date), meterType: [TitleMeterType](API-ENUM#titlemetertype), startDate: [Date](API-Scalar#date))

[Return to Top](#filters)


## TitleMeterRankingInput

- TitleMeterRankingInput(meterType: [TitleMeterType](API-ENUM#titlemetertype))

[Return to Top](#filters)


## TitleMeterSearchConstraint

- TitleMeterSearchConstraint(rankRange: [IntRangeInput](API-Object-Filter#intrangeinput), titleMeterType: [TitleMeterType](API-ENUM#titlemetertype))

[Return to Top](#filters)


## TitleQuoteMatchingSearchConstraint

> Example: if you want to match titles of quote 'actually mammals' OR 'planet', PLUS
> the title must contain 'cancer', specify anyQuoteTextTerms: \['actually mammals', 'planet'\] plus
> allQuoteTextTerms: \['cancer'\].

- TitleQuoteMatchingSearchConstraint(allQuoteTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyQuoteTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleQuotesFilter

- TitleQuotesFilter(names: [\[ID\]](API-Scalar#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## TitleRecommendationsFilter

- TitleRecommendationsFilter(includeTitleTypes: [\[TitleTypeCategoryValue\]](API-ENUM#titletypecategoryvalue))

[Return to Top](#filters)


## TitleReleaseDatesFilter

- TitleReleaseDatesFilter(countries: [\[ID\]](API-Scalar#builtin-graphql-scalars), wideRelease: [WideReleaseFilter](API-ENUM#widereleasefilter))

[Return to Top](#filters)


## TitleReviewSummaryThemesFilter

> Input type for filtering themes in a title's review summary

- TitleReviewSummaryThemesFilter(excludeSentiments: [\[TitleReviewThemeSentiment\]](API-ENUM#titlereviewthemesentiment), includeSentiments: [\[TitleReviewThemeSentiment\]](API-ENUM#titlereviewthemesentiment), themeIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleSearchOptions

- TitleSearchOptions(releaseDateRange: [DateRange](API-Object-Filter#daterange), type: [\[MainSearchTitleType\]](API-ENUM#mainsearchtitletype))

[Return to Top](#filters)


## TitleTextSearchConstraint

> Title name constraints are affected by user language preferences.
> Language preference is determined by x-imdb-user-language header.

- TitleTextSearchConstraint(searchTerm: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleTriviaMatchingSearchConstraint

> Example: if you want to match titles of trivia 'twisted ankle' OR 'shooting scenes', PLUS
> the title must contain 're-cast', specify anyTriviaTextTerms: \['twisted ankle', 'shooting scenes'\]
>  plus allTriviaTextTerms: \['re-cast'\].

- TitleTriviaMatchingSearchConstraint(allTriviaTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars), anyTriviaTextTerms: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleTypeSearchConstraint

- TitleTypeSearchConstraint(anyTitleTypeIds: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeTitleTypeIds: [\[String\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TopGrossingReleasesFilter

> Filter to specify the constraints to use to calculate the grosses.
> Requesting constraints for which no data is available will return null.
> Requesting invalid constraints (i.e. a non-existing area) will return an error.
> Currently only the following are available:
> - XDOM + LATEST_DAY
> - XDOM + LATEST_WEEKEND
> - GB + LATEST_WEEKEND

- TopGrossingReleasesFilter(timeWindow: [TopGrossingReleasesTimeWindow!](API-Object-Filter#topgrossingreleasestimewindow), topGrossingReleasesArea: [BoxOfficeReleasesAreaFilter!](API-Object-Filter#boxofficereleasesareafilter))

[Return to Top](#filters)


## TopGrossingReleasesTimeWindow

- TopGrossingReleasesTimeWindow(timeWindowPeriod: [TopGrossingReleasesTimeWindowPeriod!](API-ENUM#topgrossingreleasestimewindowperiod))

[Return to Top](#filters)


## TopMeterTitlesFilter

- TopMeterTitlesFilter(genreId: [String](API-Scalar#builtin-graphql-scalars), topMeterTitlesType: [TopMeterTitlesType](API-ENUM#topmetertitlestype))

[Return to Top](#filters)


## TopTrendingInput

- TopTrendingInput(dataWindow: [TrendingDataWindow!](API-ENUM#trendingdatawindow), trafficSource: [TrendingTrafficSource!](API-ENUM#trendingtrafficsource))

[Return to Top](#filters)


## TopTrendingSetsPredefinedInput

- TopTrendingSetsPredefinedInput(topTrendingSetPredefined: [TopTrendingPredefinedEnum!](API-ENUM#toptrendingpredefinedenum))

[Return to Top](#filters)


## TrackRecommendationsInput

- TrackRecommendationsInput(profession: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## TriviaCategoryWithTriviaFilter

- TriviaCategoryWithTriviaFilter(spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## TriviaFilter

- TriviaFilter(categories: [\[ID\]](API-Scalar#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## UserBadgesInput

- UserBadgesInput(userId: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## UserConsentInput

- UserConsentInput(consentType: [ConsentType!](API-ENUM#consenttype), idfa: [String](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## UserInterestsFilter

- UserInterestsFilter(includeInterestIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## UserLinkedAuthProviderStatusesInput

- UserLinkedAuthProviderStatusesInput(returnURL: [URL](API-Scalar#url))

[Return to Top](#filters)


## UserNotificationsSortOrder

- UserNotificationsSortOrder(by: [UserNotificationsSortBy!](API-ENUM#usernotificationssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## UserPreferredStreamingProvidersInput

- UserPreferredStreamingProvidersInput(includeFilter: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## UserProfileInput

- UserProfileInput(userId: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## UserRatingsSearchConstraint

- UserRatingsSearchConstraint(aggregateRatingRange: [FloatRangeInput](API-Object-Filter#floatrangeinput), ratingsCountRange: [IntRangeInput](API-Object-Filter#intrangeinput))

[Return to Top](#filters)


## UserReviewsInput

- UserReviewsInput(filter: [ReviewsFilter](API-Object-Filter#reviewsfilter), sort: [UserReviewsSort](API-Object-Filter#userreviewssort), userId: [ID](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## UserReviewsSort

- UserReviewsSort(by: [UserReviewsSortBy!](API-ENUM#userreviewssortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## UserWatchedTitlesInput

- UserWatchedTitlesInput(sort: [UserWatchedTitlesSort](API-Object-Filter#userwatchedtitlessort))

[Return to Top](#filters)


## UserWatchedTitlesSort

- UserWatchedTitlesSort(by: [WatchedTitlesSortBy!](API-ENUM#watchedtitlessortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## VideoAdFeedbackUrlInput

> Parameters used to construct an ad feedback URL for a video ad

- VideoAdFeedbackUrlInput(videoAdXml: [String!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## VideoContentFilter

> Allows for the caller to specify the mime types and/or definitions that should be included

- VideoContentFilter(definitions: [\[VideoDefinition\]](API-ENUM#videodefinition), mimeTypes: [\[VideoMimeType\]](API-ENUM#videomimetype))

[Return to Top](#filters)


## VideoNameFilterConstraints

- VideoNameFilterConstraints(allNameIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## VideoRecommendationsContext

- VideoRecommendationsContext(displayType: [VideoRecommendationsDisplayType!](API-ENUM#videorecommendationsdisplaytype), supportedAdTypes: [\[VideoRecommendationsAdType!\]!](API-ENUM#videorecommendationsadtype))

[Return to Top](#filters)


## VideoSort

- VideoSort(by: [VideoSortBy!](API-ENUM#videosortby), order: [SortOrder!](API-ENUM#sortorder))

[Return to Top](#filters)


## VideoTimedTextTracksFilter

- VideoTimedTextTracksFilter(format: [VideoTimedTextTrackFormat](API-ENUM#videotimedtexttrackformat))

[Return to Top](#filters)


## VideoTitleFilterConstraints

- VideoTitleFilterConstraints(anyTitleIds: [\[ID\]](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## VideosQueryFilter

- VideosQueryFilter(maturityLevel: [MaturityLevel](API-ENUM#maturitylevel), nameConstraints: [VideoNameFilterConstraints](API-Object-Filter#videonamefilterconstraints), titleConstraints: [VideoTitleFilterConstraints](API-Object-Filter#videotitlefilterconstraints), types: [\[VideoContentTypeId\]](API-ENUM#videocontenttypeid))

[Return to Top](#filters)


## ViewPortSize

- ViewPortSize(height: [Int!](API-Scalar#builtin-graphql-scalars), width: [Int!](API-Scalar#builtin-graphql-scalars))

[Return to Top](#filters)


## WatchOptionQueryFilter

> The filters to be used in the query.

- WatchOptionQueryFilter(includeWatchOptionCategories: [\[WatchOptionCategoryType\]](API-ENUM#watchoptioncategorytype))

[Return to Top](#filters)


## WatchOptionsLocation

> The location of the client. A lat/long or postal code location must be given for the client input to be valid. If both
> lat/long and postal code are provided we default to using lat/long.

- WatchOptionsLocation(latLong: [LatLong](API-Object-Filter#latlong), postalCodeLocation: [PostalCodeLocation](API-Object-Filter#postalcodelocation))

[Return to Top](#filters)


## WatchOptionsSearchConstraint

> Watch option constraints are limited to region of the request.
> Region is determined by the x-imdb-detected-country header (gateway determines from request).
> 
> WatchOptionsSearchConstraint currently supports a limited set of providers:
> * 'amzn1.imdb.w2w.provider.amazon' (Amazon physical purchase)
> * 'amzn1.imdb.w2w.provider.prime_video': (Prime Video purchase/rental)
> * 'amzn1.imdb.w2w.provider.prime_video.PRIME' (Prime Video subscription)
> 
> Example: if you want to match titles that are available for purchase/rent on Prime Video in the US,
> specify anyWatchProviderIds: \['amzn1.imdb.w2w.provider.prime_video'\] AND anyWatchRegions: \['US'\]
> 
> Example: if you want to exclude titles that are available for physical purchase on Amazon in the UK,
> specify excludeAnyWatchProviderIds: \['amzn1.imdb.w2w.provider.amazon'\] AND anyWatchRegions: \['GB'\]

- WatchOptionsSearchConstraint(anyWatchProviderIds: [\[String\]](API-Scalar#builtin-graphql-scalars), anyWatchRegions: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeWatchProviderIds: [\[String\]](API-Scalar#builtin-graphql-scalars), excludeWatchRegions: [\[String\]](API-Scalar#builtin-graphql-scalars), hasWatchOptionTypes: [\[SearchWatchOptionType\]](API-ENUM#searchwatchoptiontype))

[Return to Top](#filters)


## WatchProvidersQueryFilter

> The filters to be used in the watch providers query.

- WatchProvidersQueryFilter(includeWatchOptionCategories: [\[WatchOptionCategoryType\]](API-ENUM#watchoptioncategorytype))

[Return to Top](#filters)


## WebAdTargetingParameters

> Parameters specific to web ad targeting

- WebAdTargetingParameters(isAbpAcceptable: [Boolean!](API-Scalar#builtin-graphql-scalars), site: [AdSite!](API-ENUM#adsite), slotSizeMap: [\[SlotSize\]](API-Object-Filter#slotsize), url: [URL](API-Scalar#url))

[Return to Top](#filters)


## WebAdsInput

> Parameters used to make a display ad request for web pages.
> Note: There is some ambiguity between AdParametersWeb and WebAdTargetingParameters, each of which predate
> the web ads schemas, and must be extended to capture all parameters for web display ads.
> In the future, inputs for ad request resolvers should be consolidated to contain one platform-specific parameters
> object (e.g. app vs. web), and one that is format specific (e.g. display vs. video).
> SIM for schema consolidation: https://sim.amazon.com/issues/IMDBADTECH-5463

- WebAdsInput(adParameters: [AdParametersWeb!](API-Object-Filter#adparametersweb), displayAdTargetingParameters: [DisplayAdTargetingParameters!](API-Object-Filter#displayadtargetingparameters), webAdTargetingParameters: [WebAdTargetingParameters!](API-Object-Filter#webadtargetingparameters))

[Return to Top](#filters)


## WithNameDataSearchConstraint

> The constraints here are combined (AND).
> 
> examples: 
> 
> withNameDataConstraint: {
>     allDataAvailable: \[TRIVIA\],
>     noDataAvailable: \[TRIVIA\]
> }
> will not match any names.
> 
> withNameDataConstraint: {
>     allDataAvailable: \[TRIVIA, BIRTH_PLACE\],
>     anyDataAvailable: \[BIRTH_DATE, QUOTES\]
>     noDataAvailable: \[DEATH_PLACE\]
> }
> will match names that have (trivia data AND a birth place) AND no death place AND (either a birth date OR quotes).

- WithNameDataSearchConstraint(allDataAvailable: [\[NameDataType\]](API-ENUM#namedatatype), anyDataAvailable: [\[NameDataType\]](API-ENUM#namedatatype), noDataAvailable: [\[NameDataType\]](API-ENUM#namedatatype))

[Return to Top](#filters)


## WithTitleDataSearchConstraint

- WithTitleDataSearchConstraint(allDataAvailable: [\[TitleDataType\]](API-ENUM#titledatatype), anyDataAvailable: [\[TitleDataType\]](API-ENUM#titledatatype), noDataAvailable: [\[TitleDataType\]](API-ENUM#titledatatype))

[Return to Top](#filters)

