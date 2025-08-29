# Filters
These are used solely for the purpose of filtering selections.

## AdParametersApp

- AdParametersApp(autoStartVideo: [Boolean](API-SCALAR#builtin-graphql-scalars), context: [String](API-SCALAR#builtin-graphql-scalars), deviceId: [String](API-SCALAR#builtin-graphql-scalars), deviceInfo: [DeviceInfo!](API-Object#deviceinfo), idfa: [String](API-SCALAR#builtin-graphql-scalars), pageType: [String](API-SCALAR#builtin-graphql-scalars), subPageType: [String](API-SCALAR#builtin-graphql-scalars), userAgent: [String](API-SCALAR#builtin-graphql-scalars), viewportSize: [ViewPortSize](API-Object#viewportsize))
> Required and optional parameters used to form the VAES request URL that come from the context of the app client.
> Optional params default to null when not present.

## AdParametersWeb

- AdParametersWeb(autoStartVideo: [Boolean](API-SCALAR#builtin-graphql-scalars), context: [String](API-SCALAR#builtin-graphql-scalars), pageType: [String](API-SCALAR#builtin-graphql-scalars), subPageType: [String](API-SCALAR#builtin-graphql-scalars), userAgent: [String](API-SCALAR#builtin-graphql-scalars), viewportSize: [ViewPortSize](API-Object#viewportsize))
> Optional parameters used to form the VAES request URL that come from the context of the web client.
> All params default to null when not present.

## AdditionalCreditCategoriesInput

- AdditionalCreditCategoriesInput(excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## AdditionalWebAuthContext

- AdditionalWebAuthContext(clientContext: [String!](API-SCALAR#builtin-graphql-scalars))

## AdvancedNameSearchConstraints

- AdvancedNameSearchConstraints(awardConstraint: [AwardSearchConstraint](API-Object-Constraint#awardsearchconstraint), biographyConstraint: [BiographySearchConstraint](API-Object-Constraint#biographysearchconstraint), birthDateConstraint: [BirthDateSearchConstraint](API-Object-Constraint#birthdatesearchconstraint), birthPlaceConstraint: [BirthPlaceSearchConstraint](API-Object-Constraint#birthplacesearchconstraint), deathDateConstraint: [DeathDateSearchConstraint](API-Object-Constraint#deathdatesearchconstraint), deathPlaceConstraint: [DeathPlaceSearchConstraint](API-Object-Constraint#deathplacesearchconstraint), explicitContentConstraint: [ExplicitContentSearchConstraint](API-Object-Constraint#explicitcontentsearchconstraint), filmographyConstraint: [FilmographySearchConstraint](API-Object-Constraint#filmographysearchconstraint), genderIdentityConstraint: [GenderIdentitySearchConstraint](API-Object-Constraint#genderidentitysearchconstraint), listConstraint: [ListSearchConstraint](API-Object-Constraint#listsearchconstraint), nameTextConstraint: [NameTextSearchConstraint](API-Object-Constraint#nametextsearchconstraint), professionCategoryConstraint: [NameProfessionCategorySearchConstraint](API-Object-Constraint#nameprofessioncategorysearchconstraint), professionConstraint: [NameProfessionSearchConstraint](API-Object-Constraint#nameprofessionsearchconstraint), quoteMatchingConstraint: [NameQuoteMatchingSearchConstraint](API-Object-Constraint#namequotematchingsearchconstraint), triviaMatchingConstraint: [NameTriviaMatchingSearchConstraint](API-Object-Constraint#nametriviamatchingsearchconstraint), withNameDataConstraint: [WithNameDataSearchConstraint](API-Object-Constraint#withnamedatasearchconstraint))

## AdvancedNameSearchSort

- AdvancedNameSearchSort(sortBy: [AdvancedNameSearchSortBy!](API-ENUM#advancednamesearchsortby), sortOrder: [SortOrder!](API-ENUM#sortorder))

## AdvancedTitleSearchConstraints

- AdvancedTitleSearchConstraints(alternateVersionMatchingConstraint: [AlternateVersionMatchingSearchConstraint](API-Object-Constraint#alternateversionmatchingsearchconstraint), awardConstraint: [AwardSearchConstraint](API-Object-Constraint#awardsearchconstraint), certificateConstraint: [CertificateSearchConstraint](API-Object-Constraint#certificatesearchconstraint), characterConstraint: [CharacterSearchConstraint](API-Object-Constraint#charactersearchconstraint), colorationConstraint: [ColorationSearchConstraint](API-Object-Constraint#colorationsearchconstraint), crazyCreditMatchingConstraint: [CrazyCreditMatchingSearchConstraint](API-Object-Constraint#crazycreditmatchingsearchconstraint), creditedCompanyConstraint: [CreditedCompanySearchConstraint](API-Object-Constraint#creditedcompanysearchconstraint), creditedNameConstraint: [CreditedNameConstraint](API-Object-Constraint#creditednameconstraint), currentProductionStatusStageConstraint: [CurrentProductionStatusStageConstraint](API-Object-Constraint#currentproductionstatusstageconstraint), episodicConstraint: [EpisodicSearchConstraint](API-Object-Constraint#episodicsearchconstraint), experimental_boxOfficeEarningsConstraint: [Experimental_BoxOfficeEarningsSearchConstraint](API-Object-Constraint#experimental_boxofficeearningssearchconstraint), experimental_occupationCreditConstraint: [Experimental_OccupationCreditSearchConstraint](API-Object-Constraint#experimental_occupationcreditsearchconstraint), experimental_professionCatagoryConstraint: [Experimental_ProfessionCatagorySearchConstraint](API-Object-Constraint#experimental_professioncatagorysearchconstraint), explicitContentConstraint: [ExplicitContentSearchConstraint](API-Object-Constraint#explicitcontentsearchconstraint), filmingLocationConstraint: [FilmingLocationSearchConstraint](API-Object-Constraint#filminglocationsearchconstraint), genreConstraint: [GenreSearchConstraint](API-Object-Constraint#genresearchconstraint), goofMatchingConstraint: [GoofMatchingSearchConstraint](API-Object-Constraint#goofmatchingsearchconstraint), inTheatersConstraint: [InTheatersSearchConstraint](API-Object-Constraint#intheaterssearchconstraint), interestConstraint: [InterestSearchConstraint](API-Object-Constraint#interestsearchconstraint), keywordConstraint: [KeywordSearchConstraint](API-Object-Constraint#keywordsearchconstraint), languageConstraint: [LanguageSearchConstraint](API-Object-Constraint#languagesearchconstraint), listConstraint: [ListSearchConstraint](API-Object-Constraint#listsearchconstraint), myRatingConstraint: [MyRatingSearchConstraint](API-Object-Constraint#myratingsearchconstraint), originCountryConstraint: [OriginCountrySearchConstraint](API-Object-Constraint#origincountrysearchconstraint), plotMatchingConstraint: [PlotMatchingSearchConstraint](API-Object-Constraint#plotmatchingsearchconstraint), quoteMatchingConstraint: [TitleQuoteMatchingSearchConstraint](API-Object-Constraint#titlequotematchingsearchconstraint), rankedTitleListConstraint: [RankedTitleListSearchConstraint](API-Object-Constraint#rankedtitlelistsearchconstraint), releaseDateConstraint: [ReleaseDateSearchConstraint](API-Object-Constraint#releasedatesearchconstraint), runtimeConstraint: [RuntimeSearchConstraint](API-Object-Constraint#runtimesearchconstraint), singleUserRatingConstraint: [SingleUserRatingSearchConstraint](API-Object-Constraint#singleuserratingsearchconstraint), soundMixConstraint: [SoundMixSearchConstraint](API-Object-Constraint#soundmixsearchconstraint), soundtrackMatchingConstraint: [SoundtrackMatchingSearchConstraint](API-Object-Constraint#soundtrackmatchingsearchconstraint), titleCreditsConstraint: [TitleCreditsConstraint](API-Object-Constraint#titlecreditsconstraint), titleMeterConstraint: [TitleMeterSearchConstraint](API-Object-Constraint#titlemetersearchconstraint), titleTextConstraint: [TitleTextSearchConstraint](API-Object-Constraint#titletextsearchconstraint), titleTypeConstraint: [TitleTypeSearchConstraint](API-Object-Constraint#titletypesearchconstraint), triviaMatchingConstraint: [TitleTriviaMatchingSearchConstraint](API-Object-Constraint#titletriviamatchingsearchconstraint), userRatingsConstraint: [UserRatingsSearchConstraint](API-Object-Constraint#userratingssearchconstraint), watchOptionsConstraint: [WatchOptionsSearchConstraint](API-Object-Constraint#watchoptionssearchconstraint), withTitleDataConstraint: [WithTitleDataSearchConstraint](API-Object-Constraint#withtitledatasearchconstraint))

## AdvancedTitleSearchSort

- AdvancedTitleSearchSort(sortBy: [AdvancedTitleSearchSortBy!](API-ENUM#advancedtitlesearchsortby), sortOrder: [SortOrder!](API-ENUM#sortorder))

## AkaSort

- AkaSort(by: [AkaSortBy!](API-ENUM#akasortby), order: [SortOrder!](API-ENUM#sortorder))

## AlternateVersionMatchingSearchConstraint

- AlternateVersionMatchingSearchConstraint(allAlternateVersionTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyAlternateVersionTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of alternate version 'car chase' OR 'excessive', PLUS
> the title must contain 'omits nudity', specify anyAlternateTextTerms: \['car chase', 'excessive'\] plus
> allAlternateTextTerms: \['omits nudity'\]. Note that this is term match rather than
> phrase match. 'omits nudity' would match titles that contain 'omits the nudity'; 'chase car' would
> match titles that contain 'car chase'.

## AttachmentSearchConstraint

- AttachmentSearchConstraint(attachmentGroup: [AttachmentGroup!](API-ENUM#attachmentgroup))
> Filter search by broad groups of professions
> 
> Example:
> AttachmentSearchConstraint: {
>     attachmentGroup: 'CASTING_DIRECTORS'
> }

## AwardEventNominationSearchInput

- AwardEventNominationSearchInput(eventId: [ID!](API-SCALAR#builtin-graphql-scalars), searchAwardCategoryId: [ID](API-SCALAR#builtin-graphql-scalars), winnerFilter: [AwardWinnerSearchFilter](API-ENUM#awardwinnersearchfilter))

## AwardNominationCategoriesFilter

- AwardNominationCategoriesFilter(categories: [NominationCategoriesFilter](API-Object-Filter#nominationcategoriesfilter))

[Return to Top](#filters)


## AwardNominationsFilter

- AwardNominationsFilter(awards: [\[ID\]](API-SCALAR#builtin-graphql-scalars), events: [\[ID\]](API-SCALAR#builtin-graphql-scalars), wins: [WinsFilter](API-ENUM#winsfilter))

[Return to Top](#filters)


## AwardNominationsSort

- AwardNominationsSort(by: [AwardNominationsSortBy!](API-ENUM#awardnominationssortby), order: [SortOrder!](API-ENUM#sortorder))

## AwardSearchConstraint

- AwardSearchConstraint(allEventNominations: [\[AwardEventNominationSearchInput\]](API-SCALAR#builtin-graphql-scalars), anyEventNominations: [\[AwardEventNominationSearchInput\]](API-SCALAR#builtin-graphql-scalars), excludeEventNominations: [\[AwardEventNominationSearchInput\]](API-SCALAR#builtin-graphql-scalars), experimental_awardDateRange: [DateRange](API-Object#daterange), experimental_numAwardsRange: [IntRangeInput](API-Object#intrangeinput), experimental_numNominationsRange: [IntRangeInput](API-Object#intrangeinput))
> Constrain title search results based on the awards they have been nominated for and/or won.
> Any combination of `any`, `all`, and `exclude` inputs can be specified.

## AwardsFilter

- AwardsFilter(excludeAwards: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeAwards: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## BiographySearchConstraint

- BiographySearchConstraint(anyBiographyAuthors: [\[String\]](API-SCALAR#builtin-graphql-scalars), searchText: [String](API-SCALAR#builtin-graphql-scalars))

## BirthDateSearchConstraint

- BirthDateSearchConstraint(birthDateRange: [DateRange](API-Object#daterange), birthday: [MonthDay](API-Scalar#monthday))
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

## BirthPlaceSearchConstraint

- BirthPlaceSearchConstraint(birthPlace: [String!](API-SCALAR#builtin-graphql-scalars))
> Matches names based on where they were born.
> There is no fuzzy matching.
> For example: 'Venice Italy' will be matched by 'Venice' and 'Italy' but not 'Venice Ita'

## BoxOfficeReleasesAreaFilter

- BoxOfficeReleasesAreaFilter(boxOfficeArea: [String](API-SCALAR#builtin-graphql-scalars), country: [String](API-SCALAR#builtin-graphql-scalars))
> Box Office Area Filter for box office results. Please provide either the Box Office Area or the Country, not both.
> Throws GRAPHQL_VALIDATION_FAILED if both boxOfficeArea and country code fields are not empty.

[Return to Top](#filters)


## CallToActionContextInput

- CallToActionContextInput(constId: [ID](API-SCALAR#builtin-graphql-scalars), isLoggedIn: [Boolean](API-SCALAR#builtin-graphql-scalars))

## CertificateSearchConstraint

- CertificateSearchConstraint(anyRegionCertificateRatings: [\[RegionCertificateRatingInput\]](API-SCALAR#builtin-graphql-scalars), excludeRegionCertificateRatings: [\[RegionCertificateRatingInput\]](API-SCALAR#builtin-graphql-scalars))
> Match titles that are assigned the specified certificates

## CertificatesFilter

- CertificatesFilter(excludeCountries: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeCountries: [\[ID\]](API-SCALAR#builtin-graphql-scalars), ratingsBody: [ID](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ChangeLoginSecurityRedirectURLInput

- ChangeLoginSecurityRedirectURLInput(associationHandle: [String!](API-SCALAR#builtin-graphql-scalars), clientContext: [String!](API-SCALAR#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url), subPageType: [ChangeLoginSecuritySubPageType](API-ENUM#changeloginsecuritysubpagetype))

## CharacterSearchConstraint

- CharacterSearchConstraint(anyCharacterNames: [\[String\]](API-SCALAR#builtin-graphql-scalars), shouldLimitToCreditedNameIds: [Boolean](API-SCALAR#builtin-graphql-scalars))
> Example:
> 1. if you want to match titles with character name ('Micky Mouse' OR 'Pluto')
> specify anyCharacterName: \['Micky Mouse', 'Pluto'\].
> 
> 2. if you want to match titles where name const ('nm0000138') played a character called ('Jordan')
> specify characterSearchConstraint: { anyCharacterName: \['Jordan'\], shouldLimitToCreditedNameIds: true } and
> creditedNameConstraint: { anyNameIds: \['nm0000138'\] }

## ChartNameOptions

- ChartNameOptions(chartType: [ChartNameType!](API-ENUM#chartnametype))

## ChartTitleOptions

- ChartTitleOptions(chartType: [ChartTitleType!](API-ENUM#charttitletype))

## ClientSort

- ClientSort(by: [ClientSortBy](API-ENUM#clientsortby), order: [SortOrder!](API-ENUM#sortorder))

## ColorationSearchConstraint

- ColorationSearchConstraint(anyColorationTypes: [\[ColorationType\]](API-SCALAR#builtin-graphql-scalars), excludeColorationTypes: [\[ColorationType\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of colorations COLOR OR ACES AND NOT BLACK_AND_WHITE,
> specify anyColorationTypes: \[COLOR,ACES\] plus excludeColorationTypes: \[BLACK_AND_WHITE\]

## ComingSoonSort

- ComingSoonSort(sortBy: [ComingSoonSortBy!](API-ENUM#comingsoonsortby), sortOrder: [SortOrder!](API-ENUM#sortorder))

## CompanyAffiliationSort

- CompanyAffiliationSort(by: [CompanyAffiliationSortBy!](API-ENUM#companyaffiliationsortby), order: [SortOrder!](API-ENUM#sortorder))
> Sort options for company affiliations

## CompanyCreditsFilter

- CompanyCreditsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## CompanyImagesFilter

- CompanyImagesFilter(types: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## CompanyMeterRankingHistoryInput

- CompanyMeterRankingHistoryInput(endDate: [Date](API-Scalar#date), startDate: [Date](API-Scalar#date))

## ConnectionsFilter

- ConnectionsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributionContext

- ContributionContext(business: [String](API-SCALAR#builtin-graphql-scalars), isInIframe: [Boolean](API-SCALAR#builtin-graphql-scalars), returnUrl: [URL!](API-Scalar#url))
> All of the context required to render a contribution link.

## ContributorLeaderboardRankingsFilter

- ContributorLeaderboardRankingsFilter(maximumRank: [Int](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributorLeaderboardsByMonthFilter

- ContributorLeaderboardsByMonthFilter(months: [\[Int\]](API-SCALAR#builtin-graphql-scalars), years: [\[Int\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributorLeaderboardsByYearFilter

- ContributorLeaderboardsByYearFilter(years: [\[Int\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ContributorRankSort

- ContributorRankSort(by: [ContributorRankSortBy](API-ENUM#contributorranksortby), order: [SortOrder](API-ENUM#sortorder))

## ContributorRankingsFilter

- ContributorRankingsFilter(contributorId: [ID!](API-SCALAR#builtin-graphql-scalars), months: [\[Int\]](API-SCALAR#builtin-graphql-scalars), period: [\[ContributorLeaderboardPeriodTypeId\]](API-SCALAR#builtin-graphql-scalars), years: [\[Int\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## CountInterval

- CountInterval(max: [Int](API-SCALAR#builtin-graphql-scalars), min: [Int](API-SCALAR#builtin-graphql-scalars))
> Closed interval of a countable value

## CrazyCreditMatchingSearchConstraint

- CrazyCreditMatchingSearchConstraint(allCrazyCreditTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyCrazyCreditTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of crazy credit 'Ian Underwood' OR 'Ian Underworld', PLUS
> the title must contain 'incorrectly', specify anyCrazyCreditTextTerms: \['Ian Underwood', 'Ian Underworld'\] plus
> allCrazyCreditTextTerms: \['incorrectly'\]. Note that this is term match rather than
> phrase match, e.g., 'Ian Underwood' would match titles that contain 'Underwood, Ian'

## CreateAccountRedirectURLInput

- CreateAccountRedirectURLInput(associationHandle: [String!](API-SCALAR#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url), signInPrefilledEmail: [String](API-SCALAR#builtin-graphql-scalars))

## CreditAggregation

- CreditAggregation(aggregationType: [String](API-SCALAR#builtin-graphql-scalars))

## CreditGroupingSort

- CreditGroupingSort(by: [String](API-SCALAR#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

## CreditLevelCreditsFilterSet

- CreditLevelCreditsFilterSet(archived: [ArchivedOrUnarchivedFilter](API-ENUM#archivedorunarchivedfilter), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), creditedRole: [String](API-SCALAR#builtin-graphql-scalars), excludeGroupings: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeTraits: [\[CreditCategoryTrait\]](API-SCALAR#builtin-graphql-scalars), groupings: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeTraits: [\[CreditCategoryTrait\]](API-SCALAR#builtin-graphql-scalars), professions: [ProfessionsFilter](API-ENUM#professionsfilter))
> Filters that apply to credits at the contributed credit level.
> Each specified filter is AND-ed together.
> For filters that accept a list of values, the filter is an OR across that list, so any
> credit matching one value meets the filter's criteria.

## CreditedCompanySearchConstraint

- CreditedCompanySearchConstraint(allCompanyIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyCompanyCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyCompanyIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeCompanyIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles with companyIds ('co0764707' OR 'co0854530') PLUS 'co0005073' PLUS NOT 'co0921192',
> specify anyCompanyIds: \['co0764707', 'co0854530'\] plus allCompanyIds: \['co0005073'\] plus excludeCompanyIds: \['co0921192'\]

## CreditedNameConstraint

- CreditedNameConstraint(allNameIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyNameIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeNameIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles with nameIds ('nm0634240' OR 'nm5397459') AND 'nm1139258' AND NOT 'nm0331516',
> specify anyNameIds: \['nm0634240', 'nm5397459'\], allNameIds: \['nm1139258'\], and excludeNameIds: \[nm0331516'\]

## CreditedRoleSort

- CreditedRoleSort(by: [String](API-SCALAR#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

## CreditsCompletenessStatusFilter

- CreditsCompletenessStatusFilter(excludeValues: [\[String\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## CurrentProductionStatusStageConstraint

- CurrentProductionStatusStageConstraint(anyProductionStageIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeProductionStageIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles with production status stages
> ('in_development' OR 'pre_production') AND NOT 'abandoned',
> specify anyProductionStageIds: \['in_development', 'pre_production'\], and excludeProductionStageIds: \['abandoned'\]

## DateRange

- DateRange(end: [Date](API-Scalar#date), start: [Date](API-Scalar#date))

## DeathDateSearchConstraint

- DeathDateSearchConstraint(deathDateRange: [DateRange!](API-Object#daterange))

## DeathPlaceSearchConstraint

- DeathPlaceSearchConstraint(deathPlace: [String!](API-SCALAR#builtin-graphql-scalars))
> Matches names based on where they died.
> There is no fuzzy matching.
> For example: 'Venice Italy' will be matched by 'Venice' and 'Italy' but not 'Venice Ita'

## DemographicDataFilter

- DemographicDataFilter(excludeTypes: [\[DemographicDataTypeValue\]](API-SCALAR#builtin-graphql-scalars), includeTypes: [\[DemographicDataTypeValue\]](API-SCALAR#builtin-graphql-scalars), selfVerified: [Boolean](API-SCALAR#builtin-graphql-scalars), visibility: [VisibilityLevel](API-ENUM#visibilitylevel))
> Common input type for filtering demographic data items

[Return to Top](#filters)


## DemographicFilter

- DemographicFilter(age: [Age](API-ENUM#age), country: [Country](API-ENUM#country), gender: [Gender](API-ENUM#gender), userCategory: [UserCategory](API-ENUM#usercategory))

[Return to Top](#filters)


## DeviceInfo

- DeviceInfo(carrier: [String](API-SCALAR#builtin-graphql-scalars), make: [String!](API-SCALAR#builtin-graphql-scalars), model: [String!](API-SCALAR#builtin-graphql-scalars), os: [String!](API-SCALAR#builtin-graphql-scalars), osVersion: [String](API-SCALAR#builtin-graphql-scalars), scalingFactor: [String](API-SCALAR#builtin-graphql-scalars))
> Device info used in the display and video ads flows for apps.
> This information is used upstream in Amazon Advertising systems for targeting and metrics.

## DisplayAdTargetingParameters

- DisplayAdTargetingParameters(adLayout: [String!](API-SCALAR#builtin-graphql-scalars), pageConst: [ID](API-SCALAR#builtin-graphql-scalars), refreshableSlots: [\[String\]](API-SCALAR#builtin-graphql-scalars), subSectionType: [String](API-SCALAR#builtin-graphql-scalars))
> Required and optional parameters used to make an AAX request that come from the context of the client.

## DisplayAdsForAppInput

- DisplayAdsForAppInput(adParametersApp: [AdParametersApp!](API-Object#adparametersapp), displayAdTargetingParameters: [DisplayAdTargetingParameters!](API-Object#displayadtargetingparameters))
> Required parameters used to make an AAX request that come from the context of the app client.
> Includes app-specific parameters and general targeting parameters.

## DisplayableSeasonsSort

- DisplayableSeasonsSort(order: [SortOrder!](API-ENUM#sortorder))

## DisplayableYearsSort

- DisplayableYearsSort(order: [SortOrder!](API-ENUM#sortorder))

## EpisodeCreditsFilter

- EpisodeCreditsFilter(episodes: [EpisodesFilter](API-Object-Filter#episodesfilter))

[Return to Top](#filters)


## EpisodeCreditsSort

- EpisodeCreditsSort(by: [EpisodeCreditsSortBy!](API-ENUM#episodecreditssortby), order: [SortOrder!](API-ENUM#sortorder))

## EpisodeReleaseDate

- EpisodeReleaseDate(day: [Int](API-SCALAR#builtin-graphql-scalars), month: [Int](API-SCALAR#builtin-graphql-scalars), year: [Int!](API-SCALAR#builtin-graphql-scalars))

## EpisodesFilter

- EpisodesFilter(excludeSeasons: [\[String\]](API-SCALAR#builtin-graphql-scalars), includeSeasons: [\[String\]](API-SCALAR#builtin-graphql-scalars), releasedOnOrAfter: [EpisodeReleaseDate](API-Object#episodereleasedate), releasedOnOrBefore: [EpisodeReleaseDate](API-Object#episodereleasedate), unknownReleaseDate: [UnknownReleaseDateFilter](API-ENUM#unknownreleasedatefilter))

[Return to Top](#filters)


## EpisodesSort

- EpisodesSort(by: [EpisodesSortBy!](API-ENUM#episodessortby), order: [SortOrder!](API-ENUM#sortorder))

## EpisodicSearchConstraint

- EpisodicSearchConstraint(anyEpisodeNumbers: [\[String\]](API-SCALAR#builtin-graphql-scalars), anySeasons: [\[String\]](API-SCALAR#builtin-graphql-scalars), anySeriesIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeEpisodeNumbers: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeSeasons: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeSeriesIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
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

## EventLiveResultsOverrideInput

- EventLiveResultsOverrideInput(enableOverride: [Boolean!](API-SCALAR#builtin-graphql-scalars), overrideEvent: [OverrideLiveEventInput](API-Object#overrideliveeventinput))

## EventsFilter

- EventsFilter(excludeEvents: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeEvents: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ExperimentalTitleCreditsFilter

- ExperimentalTitleCreditsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), copy_jobs: [Boolean](API-SCALAR#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludePrincipal: [Boolean](API-SCALAR#builtin-graphql-scalars), names: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Experimental Field: DO NOT USE.

[Return to Top](#filters)


## Experimental_AdditionalCreditCategoriesInput

- Experimental_AdditionalCreditCategoriesInput(excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## Experimental_AdditionalCreditsInput

- Experimental_AdditionalCreditsInput(includeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## Experimental_BoxOfficeEarningsSearchConstraint

- Experimental_BoxOfficeEarningsSearchConstraint(experimental_boxOfficePerformanceRange: [FloatRangeInput](API-Object#floatrangeinput), experimental_productionBudgetRange: [FloatRangeInput](API-Object#floatrangeinput))
> \@experimental Inputs for constraining titles for earnings

## Experimental_OccupationCreditSearchConstraint

- Experimental_OccupationCreditSearchConstraint(experimental_anyOccupationCreditKeywords: [\[String\]](API-SCALAR#builtin-graphql-scalars), experimental_excludeOccupationCreditKeywords: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> \@experimental Inputs for constraining searches for occupation credits

## Experimental_ProfessionCatagorySearchConstraint

- Experimental_ProfessionCatagorySearchConstraint(experimental_anyProfessionCategoryIDs: [\[ID\]](API-SCALAR#builtin-graphql-scalars), experimental_excludeProfessionCategoryIDs: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> \@experimental Inputs for constraining searches for profession catagories

## Experimental_SlotSize

- Experimental_SlotSize(height: [Int!](API-SCALAR#builtin-graphql-scalars), name: [String!](API-SCALAR#builtin-graphql-scalars), width: [Int!](API-SCALAR#builtin-graphql-scalars))
> Entry in the slots size map.

## Experimental_WebAdTargetingParameters

- Experimental_WebAdTargetingParameters(abpAcceptable: [Boolean!](API-SCALAR#builtin-graphql-scalars), site: [Experimental_Site!](API-ENUM#experimental_site), slotSizeMap: [\[Experimental_SlotSize\]](API-SCALAR#builtin-graphql-scalars), url: [URL](API-Scalar#url))
> Parameters specific to web ad targeting.

## Experimental_WebAdsInput

- Experimental_WebAdsInput(adParameters: [AdParametersWeb!](API-Object#adparametersweb), adTargetingParameters: [Experimental_WebAdTargetingParameters!](API-Object-Experimental#experimental_webadtargetingparameters), displayAdTargetingParameters: [DisplayAdTargetingParameters!](API-Object#displayadtargetingparameters))
> Parameters used to make an ad request for web pages.

## ExplicitContentSearchConstraint

- ExplicitContentSearchConstraint(explicitContentFilter: [ExplicitContentFilter](API-ENUM#explicitcontentfilter))

## ExportFilterByInput

- ExportFilterByInput(status: [\[ExportStatusId\]](API-SCALAR#builtin-graphql-scalars))

## ExportSortByInput

- ExportSortByInput(by: [ExportSortByField!](API-ENUM#exportsortbyfield), order: [SortOrder!](API-ENUM#sortorder))

## ExternalLinksFilter

- ExternalLinksFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## FanPicksFilter

- FanPicksFilter(includeTitleTypes: [\[TitleTypeCategoryValue\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## FaqsFilter

- FaqsFilter(hasAnswer: [Boolean](API-SCALAR#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## FeedbackGivenInput

- FeedbackGivenInput(featureType: [FeedbackGivenFeatureType!](API-ENUM#feedbackgivenfeaturetype))

## FilmingLocationSearchConstraint

- FilmingLocationSearchConstraint(allLocations: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyLocations: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of locations 'Los Angeles' OR 'Paris', PLUS
> the title must contain 'Austin', specify anyKeywords: \['Los Angeles', 'Paris'\] plus
> allKeywords: \['Austin'\]

## FilmographySearchConstraint

- FilmographySearchConstraint(allTitleIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyTitleIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeTitleIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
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

## FilterPlots

- FilterPlots(spoilers: [FilterSpoilers](API-ENUM#filterspoilers), type: [\[PlotType\]](API-SCALAR#builtin-graphql-scalars))

## FloatRangeInput

- FloatRangeInput(max: [Float](API-SCALAR#builtin-graphql-scalars), min: [Float](API-SCALAR#builtin-graphql-scalars))

## FollowFilter

- FollowFilter(followTypeConstraints: [FollowTypeFilterConstraints](API-Object#followtypefilterconstraints), interestConstraints: [FollowInterestFilterConstraints](API-Object#followinterestfilterconstraints))
> Follow filter options.

[Return to Top](#filters)


## FollowInterestFilterConstraints

- FollowInterestFilterConstraints(anyInterestIds: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

## FollowSort

- FollowSort(by: [FollowSortBy!](API-ENUM#followsortby), order: [SortOrder!](API-ENUM#sortorder))

## FollowTypeFilterConstraints

- FollowTypeFilterConstraints(anyFollowTypes: [\[FollowedEntityType!\]!](API-SCALAR#builtin-graphql-scalars))

## ForgotPasswordRedirectURLInput

- ForgotPasswordRedirectURLInput(associationHandle: [String!](API-SCALAR#builtin-graphql-scalars))

## GenderIdentitySearchConstraint

- GenderIdentitySearchConstraint(anyGender: [\[NameGenderIdentity\]](API-SCALAR#builtin-graphql-scalars), excludeGender: [\[NameGenderIdentity\]](API-SCALAR#builtin-graphql-scalars))

## GenreSearchConstraint

- GenreSearchConstraint(allGenreIds: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyGenreIds: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeGenreIds: [\[String\]](API-SCALAR#builtin-graphql-scalars), maxRelevantGenres: [Int](API-SCALAR#builtin-graphql-scalars))
> Available genres https://tiny.amazon.com/1ch8tksjf/codeamazpackIMDbblobmainsrc

## GenreSort

- GenreSort(by: [GenreSortBy](API-ENUM#genresortby), order: [SortOrder](API-ENUM#sortorder))

## GetExportsInput

- GetExportsInput(exportTypes: [\[ExportType!\]!](API-SCALAR#builtin-graphql-scalars))

## GetLatestUIWorkflowInput

- GetLatestUIWorkflowInput(executionId: [ID!](API-SCALAR#builtin-graphql-scalars))

## GetNameWeightInput

- GetNameWeightInput(unit: [WeightUnit](API-ENUM#weightunit))

## GetPlacementsInput

- GetPlacementsInput(additionalPageTargetingCriteria: [\[SymphonyMultiValueMapEntry\]](API-SCALAR#builtin-graphql-scalars), containerId: [String!](API-SCALAR#builtin-graphql-scalars), containerType: [String!](API-SCALAR#builtin-graphql-scalars), queryParams: [\[SymphonyMultiValueMapEntry\]](API-SCALAR#builtin-graphql-scalars), slotNames: [\[String!\]!](API-SCALAR#builtin-graphql-scalars))

## GoofCategoryWithGoofsFilter

- GoofCategoryWithGoofsFilter(spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## GoofMatchingSearchConstraint

- GoofMatchingSearchConstraint(allGoofTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyGoofTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of goof 'no handcuffs visible' OR 're-appear', PLUS
> the title must contain 'military building', specify anyGoofTextTerms: \['no handuffs visible',
>  're-appear'\] plus allGoofsTextTerms: \['military building'\]. Note that this is term match rather than
> phrase match, e.g., 'no handcuffs visible' would match titles that contain 'no handcuffs are visible'

## GoofsFilter

- GoofsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## GroupingTextInput

- GroupingTextInput(format: [String!](API-SCALAR#builtin-graphql-scalars))
> Input object for specifying how the grouping name should be displayed.

## GuildAffiliationsFilter

- GuildAffiliationsFilter(includeDataVerificationTypes: [\[GuildDataVerificationType\]](API-SCALAR#builtin-graphql-scalars))
> Filter to specify the data verification type to include

[Return to Top](#filters)


## ImageGalleryFilterConstraints

- ImageGalleryFilterConstraints(allGalleryIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyGalleryIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## ImageNameFilterConstraints

- ImageNameFilterConstraints(allNameIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyNameIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## ImageTitleFilterConstraints

- ImageTitleFilterConstraints(allTitleIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyTitleIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## ImagesFilter

- ImagesFilter(galleryConstraints: [ImageGalleryFilterConstraints](API-Object#imagegalleryfilterconstraints), nameConstraints: [ImageNameFilterConstraints](API-Object#imagenamefilterconstraints), namesCount: [CountInterval](API-Object#countinterval), titleConstraints: [ImageTitleFilterConstraints](API-Object#imagetitlefilterconstraints), types: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## InTheatersSearchConstraint

- InTheatersSearchConstraint(allTheaterAttributes: [\[SearchTheaterAttribute\]](API-SCALAR#builtin-graphql-scalars), anyCinemaIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), dateTimeRange: [ShowtimesTitlesDateTimeRangeFilter](API-Object-Filter#showtimestitlesdatetimerangefilter), location: [ShowtimesLocation](API-Object#showtimeslocation), myFavoriteTheaters: [MyFavoriteTheaterSearchFilter](API-ENUM#myfavoritetheatersearchfilter))

## IntRangeInput

- IntRangeInput(max: [Int](API-SCALAR#builtin-graphql-scalars), min: [Int](API-SCALAR#builtin-graphql-scalars))

## InterestCategoriesFilter

- InterestCategoriesFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Filter options for interest categories.

[Return to Top](#filters)


## InterestSearchConstraint

- InterestSearchConstraint(allInterestIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyInterestIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeInterestIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Match titles based on their tagged interests.
> Any combination of `all`, `any`, and `exclude` inputs can be specified.
> Note that a title tagged with both an included and excluded interest would
> still be excluded.

## InvalidAuthProviderInterstitialInput

- InvalidAuthProviderInterstitialInput(type: [AuthProviderType!](API-ENUM#authprovidertype))

## KeyStaffFilter

- KeyStaffFilter(occupations: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Filter options for company key staff

[Return to Top](#filters)


## KeyStaffSort

- KeyStaffSort(by: [KeyStaffSortBy!](API-ENUM#keystaffsortby), order: [SortOrder!](API-ENUM#sortorder))
> Input for sorting key staff

## KeywordSearchConstraint

- KeywordSearchConstraint(allKeywords: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyKeywords: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeKeywords: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of sub-genre 'martial-arts' OR 'cyberpunk', AND
> the title must contain 'cat' AND the title must NOT contain 'dog', specify anyKeywords: \['martial-arts', 'cyberpunk'\],
> allKeywords: \['cat'\], and excludeKeywords: \['dog'\]

## LanguageSearchConstraint

- LanguageSearchConstraint(allLanguages: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyLanguages: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyPrimaryLanguages: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeLanguages: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludePrimaryLanguages: [\[String\]](API-SCALAR#builtin-graphql-scalars), isSilent: [Boolean](API-SCALAR#builtin-graphql-scalars))
> Language contribution guidelines:
> https://help.imdb.com/article/contribution/titles/languages/GSCRBZYEH5NX5SXL

## LatLong

- LatLong(lat: [LocationDecimal!](API-Scalar#locationdecimal), long: [LocationDecimal!](API-Scalar#locationdecimal))
> Represents a location in the latitude/longitude format.
> Values should not be more precise than one hundredth of a degree. More precise inputs will be
> treated as invalid inputs.

## LatestTrailerFilter

- LatestTrailerFilter(country: [String](API-SCALAR#builtin-graphql-scalars), maturityLevel: [MaturityLevel](API-ENUM#maturitylevel), preferredAudioLanguage: [Language](API-Scalar#language))

[Return to Top](#filters)


## ListFilter

- ListFilter(classTypes: [\[ListClassId\]](API-SCALAR#builtin-graphql-scalars), listElementType: [ListTypeId](API-ENUM#listtypeid))

[Return to Top](#filters)


## ListItemFilter

- ListItemFilter(rated: [FilterInclusion](API-ENUM#filterinclusion), released: [FilterInclusion](API-ENUM#filterinclusion))
> Filter options

[Return to Top](#filters)


## ListItemSort

- ListItemSort(by: [ListItemSortBy](API-ENUM#listitemsortby), order: [SortOrder](API-ENUM#sortorder))
> Sort input for list items

## ListSearchConstraint

- ListSearchConstraint(inAllLists: [\[ID\]](API-SCALAR#builtin-graphql-scalars), inAllPredefinedLists: [\[PredefinedListInput\]](API-SCALAR#builtin-graphql-scalars), inAnyList: [\[ID\]](API-SCALAR#builtin-graphql-scalars), inAnyPredefinedList: [\[PredefinedListInput\]](API-SCALAR#builtin-graphql-scalars), notInAnyList: [\[ID\]](API-SCALAR#builtin-graphql-scalars), notInAnyPredefinedList: [\[PredefinedListInput\]](API-SCALAR#builtin-graphql-scalars))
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

## ListSearchFilter

- ListSearchFilter(anyClassTypes: [\[ListClassId\]](API-SCALAR#builtin-graphql-scalars), anyListTypes: [\[ListTypeId\]](API-SCALAR#builtin-graphql-scalars), anyVisibilities: [\[ListVisibilityId\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ListSearchSort

- ListSearchSort(by: [ListSearchSortBy!](API-ENUM#listsearchsortby), order: [SortSearchOrder!](API-ENUM#sortsearchorder))

## ListSort

- ListSort(by: [ListSortBy](API-ENUM#listsortby), order: [SortOrder](API-ENUM#sortorder))
> Sort input for lists

## LogoutRedirectURLInput

- LogoutRedirectURLInput(associationHandle: [String!](API-SCALAR#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url))

## MainSearchOptions

- MainSearchOptions(includeAdult: [Boolean](API-SCALAR#builtin-graphql-scalars), isExactMatch: [Boolean](API-SCALAR#builtin-graphql-scalars), professionSearchOptions: [ProfessionSearchOptions](API-Object#professionsearchoptions), searchTerm: [String!](API-SCALAR#builtin-graphql-scalars), titleSearchOptions: [TitleSearchOptions](API-Object#titlesearchoptions), type: [\[MainSearchType\]](API-SCALAR#builtin-graphql-scalars))

## MyRatingSearchConstraint

- MyRatingSearchConstraint(filterType: [MyRatingSearchFilterType!](API-ENUM#myratingsearchfiltertype), ratingRange: [IntRangeInput](API-Object#intrangeinput))
> Rating that the requesting user has given to the title.
> Customer is determined by x-imdb-customer-id header  (gateway determines from request)

## NameBiosFilter

- NameBiosFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeAllLocales: [Boolean](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## NameChartRankingsInput

- NameChartRankingsInput(rankingsChartType: [NameChartRankingsType](API-ENUM#namechartrankingstype))

## NameCreditAggregation

- NameCreditAggregation(aggregationType: [String](API-SCALAR#builtin-graphql-scalars))

## NameCreditCategoryFilter

- NameCreditCategoryFilter(archived: [ArchivedOrUnarchivedFilter](API-ENUM#archivedorunarchivedfilter), categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeGenres: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeProductionStage: [\[ProductionStageFilter\]](API-SCALAR#builtin-graphql-scalars), excludeTitleType: [\[ID\]](API-SCALAR#builtin-graphql-scalars), genres: [\[ID\]](API-SCALAR#builtin-graphql-scalars), productionStage: [\[ProductionStageFilter\]](API-SCALAR#builtin-graphql-scalars), professions: [ProfessionsFilter](API-ENUM#professionsfilter), projectStatus: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleType: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleTypeCategory: [\[TitleTypeCategoryValue\]](API-SCALAR#builtin-graphql-scalars), titles: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## NameCreditSort

- NameCreditSort(by: [NameCreditSortBy!](API-ENUM#namecreditsortby), order: [SortOrder!](API-ENUM#sortorder))

## NameCreditV2Sort

- NameCreditV2Sort(by: [String](API-SCALAR#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

## NameCreditsFilter

- NameCreditsFilter(archived: [ArchivedOrUnarchivedFilter](API-ENUM#archivedorunarchivedfilter), categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeGenres: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeGroupings: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeProductionStage: [\[ProductionStageFilter\]](API-SCALAR#builtin-graphql-scalars), excludeTitleType: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeTraits: [\[String\]](API-SCALAR#builtin-graphql-scalars), genres: [\[ID\]](API-SCALAR#builtin-graphql-scalars), groupings: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeTraits: [\[String\]](API-SCALAR#builtin-graphql-scalars), productionStage: [\[ProductionStageFilter\]](API-SCALAR#builtin-graphql-scalars), projectStatus: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleType: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleTypeCategory: [\[TitleTypeCategoryValue\]](API-SCALAR#builtin-graphql-scalars), titles: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> In name.credits API, filters only applied to top level credits. Episodes under series have their own filters

[Return to Top](#filters)


## NameCreditsV2Filter

- NameCreditsV2Filter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object#creditlevelcreditsfilterset), titleLevelFilter: [TitleLevelCreditsFilterSet](API-Object#titlelevelcreditsfilterset))

[Return to Top](#filters)


## NameEpisodeCreditsFilter

- NameEpisodeCreditsFilter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object#creditlevelcreditsfilterset), episodeLevelFilter: [EpisodesFilter](API-Object-Filter#episodesfilter), titleLevelFilter: [TitleLevelCreditsFilterSet](API-Object#titlelevelcreditsfilterset))

[Return to Top](#filters)


## NameImagesFilter

- NameImagesFilter(featured: [FeaturedImagesOption](API-ENUM#featuredimagesoption), galleryConstraints: [ImageGalleryFilterConstraints](API-Object#imagegalleryfilterconstraints), nameConstraints: [ImageNameFilterConstraints](API-Object#imagenamefilterconstraints), namesCount: [CountInterval](API-Object#countinterval), titleConstraints: [ImageTitleFilterConstraints](API-Object#imagetitlefilterconstraints), types: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## NameLevelCreditsFilterSet

- NameLevelCreditsFilterSet(nameId: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Filters that apply to credits at the name level.
> Each specified filter is AND-ed together.
> For filters that accept a list of values, the filter is an OR across that list, so any
> credit matching one value meets the filter's criteria.

## NameListSearchSort

- NameListSearchSort(by: [NameListSearchSortBy!](API-ENUM#namelistsearchsortby), order: [SortOrder!](API-ENUM#sortorder))

## NameMeterRankingHistoryInput

- NameMeterRankingHistoryInput(endDate: [Date](API-Scalar#date), startDate: [Date](API-Scalar#date))

## NameProfessionCategorySearchConstraint

- NameProfessionCategorySearchConstraint(allProfessionCategoryIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyProfessionCategoryIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeProfessionCategoryIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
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

## NameProfessionSearchConstraint

- NameProfessionSearchConstraint(allProfessionIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), anyProfessionIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeProfessionIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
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

## NameQuoteMatchingSearchConstraint

- NameQuoteMatchingSearchConstraint(allQuoteTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyQuoteTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))

## NameRelationsFilter

- NameRelationsFilter(excludeRelationshipTypes: [\[RelationshipTypeFilter\]](API-SCALAR#builtin-graphql-scalars), relationshipTypes: [\[RelationshipTypeFilter\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## NameTextSearchConstraint

- NameTextSearchConstraint(searchTerm: [String!](API-SCALAR#builtin-graphql-scalars))

## NameTriviaMatchingSearchConstraint

- NameTriviaMatchingSearchConstraint(allTriviaTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyTriviaTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))

## NearbyCinemasFilter

- NearbyCinemasFilter(favorites: [FavoriteFilterOption](API-ENUM#favoritefilteroption), location: [ShowtimesLocation!](API-Object#showtimeslocation))

[Return to Top](#filters)


## NewsCategoryConstraints

- NewsCategoryConstraints(domain: [BusinessDomain](API-ENUM#businessdomain))
> Specifies which types of news categories we want to return.
> 
> domain can be used to return only Consumer or only Pro categories.

## NominationCategoriesFilter

- NominationCategoriesFilter(excludeCategories: [\[String\]](API-SCALAR#builtin-graphql-scalars), includeCategories: [\[String\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## NominationEventEditionAwardsFilter

- NominationEventEditionAwardsFilter(awards: [AwardsFilter](API-Object-Filter#awardsfilter))

[Return to Top](#filters)


## NominationEventEditionFilter

- NominationEventEditionFilter(excludeInstancesWithinYear: [\[Int\]](API-SCALAR#builtin-graphql-scalars), excludeYears: [\[Int\]](API-SCALAR#builtin-graphql-scalars), includeInstancesWithinYear: [\[Int\]](API-SCALAR#builtin-graphql-scalars), includeYears: [\[Int\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## NominationsFilter

- NominationsFilter(awards: [AwardsFilter](API-Object-Filter#awardsfilter), events: [EventsFilter](API-Object-Filter#eventsfilter), wins: [WinsFilter](API-ENUM#winsfilter))

[Return to Top](#filters)


## NominationsSort

- NominationsSort(by: [NominationsSortBy!](API-ENUM#nominationssortby), order: [SortOrder!](API-ENUM#sortorder))

## OpeningWeekendBoxOfficeGrossFilter

- OpeningWeekendBoxOfficeGrossFilter(boxOfficeAreaCodes: [\[String!\]!](API-SCALAR#builtin-graphql-scalars))
> Only opening weekend grosses for Box Office areas specified in the filter will be returned.
> If the filter isn't provided, opening weekend grosses for all available Box Office areas will be returned.
> If a specified Box Office area doesn't exist or no opening weekend grosses are available for it, nothing will be returned.

[Return to Top](#filters)


## OriginCountrySearchConstraint

- OriginCountrySearchConstraint(allCountries: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyCountries: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyPrimaryCountries: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeCountries: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludePrimaryCountries: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Country contribution guidelines:
> https://help.imdb.com/article/contribution/titles/countries/GTSW4DN8H8LKCXER

## OutstreamAdParametersApp

- OutstreamAdParametersApp(adParametersApp: [AdParametersApp!](API-Object#adparametersapp), overridePlacementType: [VideoPlacementType](API-ENUM#videoplacementtype))
> Input for the outstreamVideoAdApp API used to provide context for and decorate the VAES request.

## OverrideLiveEventInput

- OverrideLiveEventInput(awardId: [ID!](API-SCALAR#builtin-graphql-scalars), eventEditionId: [ID!](API-SCALAR#builtin-graphql-scalars))

## ParentsGuideCategoryFilter

- ParentsGuideCategoryFilter(spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## ParentsGuideFilter

- ParentsGuideFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## PlacementContext

- PlacementContext(pageType: [String](API-SCALAR#builtin-graphql-scalars))
> Provides context for the location of the list widget on client

## PlotMatchingSearchConstraint

- PlotMatchingSearchConstraint(allPlotTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyPlotAuthors: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyPlotTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of plot summary/outline 'Mushroom-Kingdom' OR 'Mysterious', PLUS
> the title must contain 'bloodthirsty', PLUS the title had the plot written by 'huggo' OR 'guy',
> specify anyPlotTextTerms: \['mushroom-kingdom', 'mysterious'\] plus
> allPlotTextTerms: \['bloodthirsty'\] plus plotAuthor: \['huggo', 'guy'\]

## PollAnswerSort

- PollAnswerSort(by: [PollAnswerSortBy](API-ENUM#pollanswersortby), order: [SortOrder](API-ENUM#sortorder))
> Sort input for poll answers

## PollFilter

- PollFilter(excludeClosed: [Boolean](API-SCALAR#builtin-graphql-scalars), excludeVoted: [Boolean](API-SCALAR#builtin-graphql-scalars))
> Poll filter options.

[Return to Top](#filters)


## PollSort

- PollSort(by: [PollSortBy](API-ENUM#pollsortby), order: [SortOrder](API-ENUM#sortorder))
> Sort input for polls

## PopularTitlesQueryFilter

- PopularTitlesQueryFilter(filterOutUserRatings: [Boolean](API-SCALAR#builtin-graphql-scalars), releaseDateRange: [DateRange](API-Object#daterange))

[Return to Top](#filters)


## PostalCodeLocation

- PostalCodeLocation(country: [String!](API-SCALAR#builtin-graphql-scalars), postalCode: [String!](API-SCALAR#builtin-graphql-scalars))
> The location of the client by postal code. The country field is an ISO 3166-1 alpha-2 country code (ex. US or GB).
> The postalCode field is alpha numeric (ex. 98109 or D-11179).

## PredefinedListInput

- PredefinedListInput(classId: [ListClassId!](API-ENUM#listclassid))

## PrincipalCreditsFilter

- PrincipalCreditsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## PrincipalCreditsV2Filter

- PrincipalCreditsV2Filter(credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), includeAppearances: [Boolean](API-SCALAR#builtin-graphql-scalars), mode: [String](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## PrivacyPromptInput

- PrivacyPromptInput(type: [PrivacyPromptType!](API-ENUM#privacyprompttype))

## ProfessionSearchOptions

- ProfessionSearchOptions(isCustomerSelectable: [Boolean](API-SCALAR#builtin-graphql-scalars))

## PromotedVideoAdParameters

- PromotedVideoAdParameters(adOverrideCreativeId: [String](API-SCALAR#builtin-graphql-scalars), adParametersApp: [AdParametersApp](API-Object#adparametersapp))
> Required and optional parameters to request a Promoted Video Ad from AAX with context from the client

## PublicityListingsFilter

- PublicityListingsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## RankedLifetimeBoxOfficeGrossFilter

- RankedLifetimeBoxOfficeGrossFilter(boxOfficeAreaCodes: [\[String\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## RankedTitleList

- RankedTitleList(rankRange: [IntRangeInput](API-Object#intrangeinput), rankedTitleListType: [RankedTitleListType!](API-ENUM#rankedtitlelisttype))

## RankedTitleListSearchConstraint

- RankedTitleListSearchConstraint(allRankedTitleLists: [\[RankedTitleList\]](API-SCALAR#builtin-graphql-scalars), excludeRankedTitleLists: [\[RankedTitleList\]](API-SCALAR#builtin-graphql-scalars))

## RatingValueConstraint

- RatingValueConstraint(type: [RatingsCondition!](API-ENUM#ratingscondition), value: [Int!](API-SCALAR#builtin-graphql-scalars))

## RatingsConstraints

- RatingsConstraints(ratings: [RatingValueConstraint](API-Object-Constraint#ratingvalueconstraint))

## RatingsSort

- RatingsSort(by: [RatingsSortBy!](API-ENUM#ratingssortby), order: [SortOrder!](API-ENUM#sortorder))

## RecentVideosQueryFilter

- RecentVideosQueryFilter(contentTypes: [\[VideoContentTypeId\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## RecentlyViewedItemsFilter

- RecentlyViewedItemsFilter(domain: [BusinessDomain!](API-ENUM#businessdomain))
> Filter which recently viewed items to return

[Return to Top](#filters)


## RecommendedVideoTimedTextTrackFilter

- RecommendedVideoTimedTextTrackFilter(format: [VideoTimedTextTrackFormat](API-ENUM#videotimedtexttrackformat), language: [Language](API-Scalar#language))

[Return to Top](#filters)


## RegionCertificateRatingInput

- RegionCertificateRatingInput(rating: [String!](API-SCALAR#builtin-graphql-scalars), region: [String!](API-SCALAR#builtin-graphql-scalars))

## ReleaseDateSearchConstraint

- ReleaseDateSearchConstraint(releaseDateRange: [DateRange](API-Object#daterange))

## RetrieveAccountDataInput

- RetrieveAccountDataInput(dataRequestId: [ID!](API-SCALAR#builtin-graphql-scalars))

## ReviewsFilter

- ReviewsFilter(authorRating: [Int](API-SCALAR#builtin-graphql-scalars), spoiler: [FilterInclusion](API-ENUM#filterinclusion))

[Return to Top](#filters)


## ReviewsSort

- ReviewsSort(by: [ReviewsSortBy!](API-ENUM#reviewssortby), order: [SortOrder!](API-ENUM#sortorder))

## RuntimeSearchConstraint

- RuntimeSearchConstraint(runtimeRangeMinutes: [IntRangeInput](API-Object#intrangeinput))

[Return to Top](#filters)


## SelfVerifiedNameCreditTypeFilter

- SelfVerifiedNameCreditTypeFilter(excludeTypes: [\[ID\]](API-SCALAR#builtin-graphql-scalars), includeTypes: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## SharedNamesFilter

- SharedNamesFilter(creditCategoryIds: [\[ID!\]!](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## SharedNamesInput

- SharedNamesInput(nameId: [ID](API-SCALAR#builtin-graphql-scalars))

## SharedTitlesInput

- SharedTitlesInput(nameId: [ID](API-SCALAR#builtin-graphql-scalars))

## ShowtimesLocation

- ShowtimesLocation(latLong: [LatLong](API-Object#latlong), postalCode: [ShowtimesPostalCodeLocation](API-Object#showtimespostalcodelocation), radiusInMeters: [Int](API-SCALAR#builtin-graphql-scalars))
> The location of the client. A lat/long or postal code location must be given for the client input to be valid. If both
> lat/long and postal code are provided we default to using lat/long.

## ShowtimesPostalCodeLocation

- ShowtimesPostalCodeLocation(country: [String!](API-SCALAR#builtin-graphql-scalars), postalCode: [String!](API-SCALAR#builtin-graphql-scalars))
> The location of the client by postal code. The country field is an ISO 3166-1 alpha-2 country code (ex. US or GB).
> The postalCode field is alpha numeric (ex. 98109 or D-11179).
> See Supported Countries:
> https://help.imdb.com/article/imdb/discover-watch/showtimes-ticket-experience-faq/GVV88QD6CJ8FJ2EK#

## ShowtimesTitlesCinemasMetadata

- ShowtimesTitlesCinemasMetadata(anyCinemaIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), dateRange: [ShowtimesTitlesDateRangeFilter](API-Object-Filter#showtimestitlesdaterangefilter))
> The cinemas to retrieve showtimes for. If no cinemas are provided no showtimes will be returned.

## ShowtimesTitlesDateRangeFilter

- ShowtimesTitlesDateRangeFilter(endTime: [DateTime](API-Scalar#datetime), startTime: [DateTime!](API-Scalar#datetime))
> Filter showtimes to those within the given date range. 
> It's strongly recommended to explicitly provide startTime to avoid timezone mismatches between server and client, but if `ShowtimesTitlesDateRangeFilter` is not provided, the startTime will default to server's 'now' and the endTime will default to `3000-01-01T00:00:00Z`.
> If no endTime is provided, the endTime will default to `3000-01-01T00:00:00Z`.

[Return to Top](#filters)


## ShowtimesTitlesDateTimeRangeFilter

- ShowtimesTitlesDateTimeRangeFilter(end: [DateTime](API-Scalar#datetime), start: [DateTime!](API-Scalar#datetime))
> Filter for constraining titles that have a showtime in a theater across a specific date/time range.
> Both `start` and `end` DateTimes must be in ISO-8601 format (e.g. `2025-06-19T17:35:25Z`).

[Return to Top](#filters)


## ShowtimesTitlesQueryMetadata

- ShowtimesTitlesQueryMetadata(dateRange: [ShowtimesTitlesDateRangeFilter](API-Object-Filter#showtimestitlesdaterangefilter), sortField: [ShowtimesTitlesSortField!](API-ENUM#showtimestitlessortfield), sortOrder: [ShowtimesTitlesSortOrder!](API-ENUM#showtimestitlessortorder), ticketingTypes: [\[TicketingType\]](API-SCALAR#builtin-graphql-scalars))

## SignInOptionRedirectURLInput

- SignInOptionRedirectURLInput(additionalWebAuthContext: [AdditionalWebAuthContext](API-Object#additionalwebauthcontext), associationHandle: [String!](API-SCALAR#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url), signInPrefilledEmail: [String](API-SCALAR#builtin-graphql-scalars))

## SignInOptionsRedirectURLsInput

- SignInOptionsRedirectURLsInput(additionalWebAuthContext: [AdditionalWebAuthContext!](API-Object#additionalwebauthcontext), amazonAccountEmailGating: [Boolean](API-SCALAR#builtin-graphql-scalars), associationHandle: [String!](API-SCALAR#builtin-graphql-scalars), returnURL: [URL](API-Scalar#url))

## SingleUserRatingSearchConstraint

- SingleUserRatingSearchConstraint(filterType: [SingleUserRatingSearchFilterType](API-ENUM#singleuserratingsearchfiltertype), ratingRange: [IntRangeInput](API-Object#intrangeinput), userId: [ID!](API-SCALAR#builtin-graphql-scalars))
> Constrain the search results based on a user's ratings.

## SlotSize

- SlotSize(height: [Int!](API-SCALAR#builtin-graphql-scalars), name: [String!](API-SCALAR#builtin-graphql-scalars), width: [Int!](API-SCALAR#builtin-graphql-scalars))
> Entry in the slots size map.
> This type serves as an input descriptor of an ad slot, while CreativeSize denotes the size of the returned ad.
> These are not the same for certain types of ad.

## SoundMixSearchConstraint

- SoundMixSearchConstraint(anySoundMixTypes: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeSoundMixTypes: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of sound mix 'Silent' OR 'Dolby' AND NOT 'Mono',
> specify anySoundMixTypes: \['silent','dolby'\] and excludeSoundMixTypes: \['mono'\]

## SoundtrackMatchingSearchConstraint

- SoundtrackMatchingSearchConstraint(allSoundtrackTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anySoundtrackTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of soundtrack 'Dissolved Girl' OR 'String Quartet', PLUS
> the title must contain 'Dead Fingers Talking', specify anyAlternateTextTerms: \['Dissolved Girl',
>  'String Quartet'\] plus allSoundtrackTextTerms: \['Dead Fomgers Talking'\].

## StreamingTitlesFilter

- StreamingTitlesFilter(includeTitleTypes: [\[TitleTypeCategoryValue\]](API-SCALAR#builtin-graphql-scalars), maxProviders: [Int](API-SCALAR#builtin-graphql-scalars), providers: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## SuggestionSearchConstraints

- SuggestionSearchConstraints(nameConstraints: [SuggestionSearchNameConstraints](API-Object#suggestionsearchnameconstraints))

## SuggestionSearchFilter

- SuggestionSearchFilter(constraints: [SuggestionSearchConstraints](API-Object#suggestionsearchconstraints), type: [\[SuggestionSearchType\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## SuggestionSearchNameConstraints

- SuggestionSearchNameConstraints(professions: [\[SuggestionSearchNameProfession\]](API-SCALAR#builtin-graphql-scalars))

## SuggestionSearchOptions

- SuggestionSearchOptions(searchType: [SuggestionSearchMethodType!](API-ENUM#suggestionsearchmethodtype))

## SymphonyMultiValueMapEntry

- SymphonyMultiValueMapEntry(key: [String!](API-SCALAR#builtin-graphql-scalars), value: [\[String!\]!](API-SCALAR#builtin-graphql-scalars))

## TechnicalSpecificationsFilter

- TechnicalSpecificationsFilter(versions: [FilterVersions](API-ENUM#filterversions))
> Allows filtering of technical specifications based on different versions of a title.

[Return to Top](#filters)


## TitleChartRankingsInput

- TitleChartRankingsInput(rankingsChartType: [TitleChartRankingsType!](API-ENUM#titlechartrankingstype))

## TitleCinemaShowtimesFilter

- TitleCinemaShowtimesFilter(anyCinemaIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars), dateRange: [ShowtimesTitlesDateRangeFilter](API-Object-Filter#showtimestitlesdaterangefilter), favorites: [FavoriteFilterOption](API-ENUM#favoritefilteroption), location: [ShowtimesLocation](API-Object#showtimeslocation))
> Input type for filtering cinema showtimes for a title.

[Return to Top](#filters)


## TitleCreditCategoryWithCreditsFilter

- TitleCreditCategoryWithCreditsFilter(credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludePrincipal: [Boolean](API-SCALAR#builtin-graphql-scalars), names: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleCreditSearchInput

- TitleCreditSearchInput(character: [String](API-SCALAR#builtin-graphql-scalars), creditCategory: [String](API-SCALAR#builtin-graphql-scalars), jobCategory: [String](API-SCALAR#builtin-graphql-scalars), nameId: [ID](API-SCALAR#builtin-graphql-scalars))
> If none of the fields is provided the input will be ignored.

## TitleCreditSort

- TitleCreditSort(by: [TitleCreditSortBy](API-ENUM#titlecreditsortby), order: [SortOrder](API-ENUM#sortorder))

## TitleCreditsConstraint

- TitleCreditsConstraint(allCredits: [\[TitleCreditSearchInput\]](API-SCALAR#builtin-graphql-scalars), anyCredits: [\[TitleCreditSearchInput\]](API-SCALAR#builtin-graphql-scalars), excludeCredits: [\[TitleCreditSearchInput\]](API-SCALAR#builtin-graphql-scalars))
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

## TitleCreditsFilter

- TitleCreditsFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), credited: [CreditedOrUncreditedFilter](API-ENUM#creditedoruncreditedfilter), excludeCategories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludePrincipal: [Boolean](API-SCALAR#builtin-graphql-scalars), names: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleCreditsV2Filter

- TitleCreditsV2Filter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object#creditlevelcreditsfilterset), nameLevelFilter: [NameLevelCreditsFilterSet](API-Object#namelevelcreditsfilterset))

[Return to Top](#filters)


## TitleCreditsV2Sort

- TitleCreditsV2Sort(by: [String](API-SCALAR#builtin-graphql-scalars), order: [SortOrder](API-ENUM#sortorder))

## TitleEpisodeCreditsFilter

- TitleEpisodeCreditsFilter(creditLevelFilter: [CreditLevelCreditsFilterSet](API-Object#creditlevelcreditsfilterset), episodes: [EpisodesFilter](API-Object-Filter#episodesfilter), nameLevelFilter: [NameLevelCreditsFilterSet](API-Object#namelevelcreditsfilterset))

[Return to Top](#filters)


## TitleKeywordItemCategoriesFilter

- TitleKeywordItemCategoriesFilter(excludeItemCategories: [\[String\]](API-SCALAR#builtin-graphql-scalars), itemCategories: [\[String\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleKeywordsSort

- TitleKeywordsSort(by: [TitleKeywordsSortBy!](API-ENUM#titlekeywordssortby))

## TitleLevelCreditsFilterSet

- TitleLevelCreditsFilterSet(excludeGenres: [\[ID\]](API-SCALAR#builtin-graphql-scalars), excludeProductionStage: [\[ProductionStageFilter\]](API-SCALAR#builtin-graphql-scalars), excludeTitleType: [\[ID\]](API-SCALAR#builtin-graphql-scalars), genres: [\[ID\]](API-SCALAR#builtin-graphql-scalars), productionStage: [\[ProductionStageFilter\]](API-SCALAR#builtin-graphql-scalars), projectStatus: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleId: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleType: [\[ID\]](API-SCALAR#builtin-graphql-scalars), titleTypeCategory: [\[TitleTypeCategoryValue\]](API-SCALAR#builtin-graphql-scalars))
> Filters that apply to credits at the title level.
> Each specified filter is AND-ed together.
> For filters that accept a list of values, the filter is an OR across that list, so any
> credit matching one value meets the filter's criteria.

## TitleListSearchSort

- TitleListSearchSort(by: [TitleListSearchSortBy!](API-ENUM#titlelistsearchsortby), order: [SortOrder!](API-ENUM#sortorder))

## TitleMeterRankingHistoryInput

- TitleMeterRankingHistoryInput(endDate: [Date](API-Scalar#date), meterType: [TitleMeterType](API-ENUM#titlemetertype), startDate: [Date](API-Scalar#date))

## TitleMeterRankingInput

- TitleMeterRankingInput(meterType: [TitleMeterType](API-ENUM#titlemetertype))

## TitleMeterSearchConstraint

- TitleMeterSearchConstraint(rankRange: [IntRangeInput](API-Object#intrangeinput), titleMeterType: [TitleMeterType](API-ENUM#titlemetertype))

## TitleQuoteMatchingSearchConstraint

- TitleQuoteMatchingSearchConstraint(allQuoteTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyQuoteTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of quote 'actually mammals' OR 'planet', PLUS
> the title must contain 'cancer', specify anyQuoteTextTerms: \['actually mammals', 'planet'\] plus
> allQuoteTextTerms: \['cancer'\].

## TitleQuotesFilter

- TitleQuotesFilter(names: [\[ID\]](API-SCALAR#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## TitleRecommendationsFilter

- TitleRecommendationsFilter(includeTitleTypes: [\[TitleTypeCategoryValue\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## TitleReleaseDatesFilter

- TitleReleaseDatesFilter(countries: [\[ID\]](API-SCALAR#builtin-graphql-scalars), wideRelease: [WideReleaseFilter](API-ENUM#widereleasefilter))

[Return to Top](#filters)


## TitleReviewSummaryThemesFilter

- TitleReviewSummaryThemesFilter(excludeSentiments: [\[TitleReviewThemeSentiment\]](API-SCALAR#builtin-graphql-scalars), includeSentiments: [\[TitleReviewThemeSentiment\]](API-SCALAR#builtin-graphql-scalars), themeIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))
> Input type for filtering themes in a title's review summary

[Return to Top](#filters)


## TitleSearchOptions

- TitleSearchOptions(releaseDateRange: [DateRange](API-Object#daterange), type: [\[MainSearchTitleType\]](API-SCALAR#builtin-graphql-scalars))

## TitleTextSearchConstraint

- TitleTextSearchConstraint(searchTerm: [String](API-SCALAR#builtin-graphql-scalars))
> Title name constraints are affected by user language preferences.
> Language preference is determined by x-imdb-user-language header.

## TitleTriviaMatchingSearchConstraint

- TitleTriviaMatchingSearchConstraint(allTriviaTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyTriviaTextTerms: [\[String\]](API-SCALAR#builtin-graphql-scalars))
> Example: if you want to match titles of trivia 'twisted ankle' OR 'shooting scenes', PLUS
> the title must contain 're-cast', specify anyTriviaTextTerms: \['twisted ankle', 'shooting scenes'\]
>  plus allTriviaTextTerms: \['re-cast'\].

## TitleTypeSearchConstraint

- TitleTypeSearchConstraint(anyTitleTypeIds: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeTitleTypeIds: [\[String\]](API-SCALAR#builtin-graphql-scalars))

## TopGrossingReleasesFilter

- TopGrossingReleasesFilter(timeWindow: [TopGrossingReleasesTimeWindow!](API-Object#topgrossingreleasestimewindow), topGrossingReleasesArea: [BoxOfficeReleasesAreaFilter!](API-Object-Filter#boxofficereleasesareafilter))
> Filter to specify the constraints to use to calculate the grosses.
> Requesting constraints for which no data is available will return null.
> Requesting invalid constraints (i.e. a non-existing area) will return an error.
> Currently only the following are available:
> - XDOM + LATEST_DAY
> - XDOM + LATEST_WEEKEND
> - GB + LATEST_WEEKEND

[Return to Top](#filters)


## TopGrossingReleasesTimeWindow

- TopGrossingReleasesTimeWindow(timeWindowPeriod: [TopGrossingReleasesTimeWindowPeriod!](API-ENUM#topgrossingreleasestimewindowperiod))

## TopMeterTitlesFilter

- TopMeterTitlesFilter(genreId: [String](API-SCALAR#builtin-graphql-scalars), topMeterTitlesType: [TopMeterTitlesType](API-ENUM#topmetertitlestype))

[Return to Top](#filters)


## TopTrendingInput

- TopTrendingInput(dataWindow: [TrendingDataWindow!](API-ENUM#trendingdatawindow), trafficSource: [TrendingTrafficSource!](API-ENUM#trendingtrafficsource))

## TopTrendingSetsPredefinedInput

- TopTrendingSetsPredefinedInput(topTrendingSetPredefined: [TopTrendingPredefinedEnum!](API-ENUM#toptrendingpredefinedenum))

## TrackRecommendationsInput

- TrackRecommendationsInput(profession: [String](API-SCALAR#builtin-graphql-scalars))

## TriviaCategoryWithTriviaFilter

- TriviaCategoryWithTriviaFilter(spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## TriviaFilter

- TriviaFilter(categories: [\[ID\]](API-SCALAR#builtin-graphql-scalars), spoilers: [FilterSpoilers](API-ENUM#filterspoilers))

[Return to Top](#filters)


## UserBadgesInput

- UserBadgesInput(userId: [ID](API-SCALAR#builtin-graphql-scalars))

## UserConsentInput

- UserConsentInput(consentType: [ConsentType!](API-ENUM#consenttype), idfa: [String](API-SCALAR#builtin-graphql-scalars))

## UserInterestsFilter

- UserInterestsFilter(includeInterestIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## UserLinkedAuthProviderStatusesInput

- UserLinkedAuthProviderStatusesInput(returnURL: [URL](API-Scalar#url))

## UserNotificationsSortOrder

- UserNotificationsSortOrder(by: [UserNotificationsSortBy!](API-ENUM#usernotificationssortby), order: [SortOrder!](API-ENUM#sortorder))

## UserPreferredStreamingProvidersInput

- UserPreferredStreamingProvidersInput(includeFilter: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## UserProfileInput

- UserProfileInput(userId: [ID](API-SCALAR#builtin-graphql-scalars))

## UserRatingsSearchConstraint

- UserRatingsSearchConstraint(aggregateRatingRange: [FloatRangeInput](API-Object#floatrangeinput), ratingsCountRange: [IntRangeInput](API-Object#intrangeinput))

## UserReviewsInput

- UserReviewsInput(filter: [ReviewsFilter](API-Object-Filter#reviewsfilter), sort: [UserReviewsSort](API-Object-Sort#userreviewssort), userId: [ID](API-SCALAR#builtin-graphql-scalars))

## UserReviewsSort

- UserReviewsSort(by: [UserReviewsSortBy!](API-ENUM#userreviewssortby), order: [SortOrder!](API-ENUM#sortorder))

## UserWatchedTitlesInput

- UserWatchedTitlesInput(sort: [UserWatchedTitlesSort](API-Object-Sort#userwatchedtitlessort))

## UserWatchedTitlesSort

- UserWatchedTitlesSort(by: [WatchedTitlesSortBy!](API-ENUM#watchedtitlessortby), order: [SortOrder!](API-ENUM#sortorder))

## VideoAdFeedbackUrlInput

- VideoAdFeedbackUrlInput(videoAdXml: [String!](API-SCALAR#builtin-graphql-scalars))
> Parameters used to construct an ad feedback URL for a video ad

## VideoContentFilter

- VideoContentFilter(definitions: [\[VideoDefinition\]](API-SCALAR#builtin-graphql-scalars), mimeTypes: [\[VideoMimeType\]](API-SCALAR#builtin-graphql-scalars))
> Allows for the caller to specify the mime types and/or definitions that should be included

[Return to Top](#filters)


## VideoNameFilterConstraints

- VideoNameFilterConstraints(allNameIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## VideoRecommendationsContext

- VideoRecommendationsContext(displayType: [VideoRecommendationsDisplayType!](API-ENUM#videorecommendationsdisplaytype), supportedAdTypes: [\[VideoRecommendationsAdType!\]!](API-SCALAR#builtin-graphql-scalars))

## VideoSort

- VideoSort(by: [VideoSortBy!](API-ENUM#videosortby), order: [SortOrder!](API-ENUM#sortorder))

## VideoTimedTextTracksFilter

- VideoTimedTextTracksFilter(format: [VideoTimedTextTrackFormat](API-ENUM#videotimedtexttrackformat))

[Return to Top](#filters)


## VideoTitleFilterConstraints

- VideoTitleFilterConstraints(anyTitleIds: [\[ID\]](API-SCALAR#builtin-graphql-scalars))

## VideosQueryFilter

- VideosQueryFilter(maturityLevel: [MaturityLevel](API-ENUM#maturitylevel), nameConstraints: [VideoNameFilterConstraints](API-Object#videonamefilterconstraints), titleConstraints: [VideoTitleFilterConstraints](API-Object#videotitlefilterconstraints), types: [\[VideoContentTypeId\]](API-SCALAR#builtin-graphql-scalars))

[Return to Top](#filters)


## ViewPortSize

- ViewPortSize(height: [Int!](API-SCALAR#builtin-graphql-scalars), width: [Int!](API-SCALAR#builtin-graphql-scalars))

## WatchOptionQueryFilter

- WatchOptionQueryFilter(includeWatchOptionCategories: [\[WatchOptionCategoryType\]](API-SCALAR#builtin-graphql-scalars))
> The filters to be used in the query.

[Return to Top](#filters)


## WatchOptionsLocation

- WatchOptionsLocation(latLong: [LatLong](API-Object#latlong), postalCodeLocation: [PostalCodeLocation](API-Object#postalcodelocation))
> The location of the client. A lat/long or postal code location must be given for the client input to be valid. If both
> lat/long and postal code are provided we default to using lat/long.

## WatchOptionsSearchConstraint

- WatchOptionsSearchConstraint(anyWatchProviderIds: [\[String\]](API-SCALAR#builtin-graphql-scalars), anyWatchRegions: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeWatchProviderIds: [\[String\]](API-SCALAR#builtin-graphql-scalars), excludeWatchRegions: [\[String\]](API-SCALAR#builtin-graphql-scalars), hasWatchOptionTypes: [\[SearchWatchOptionType\]](API-SCALAR#builtin-graphql-scalars))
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

## WatchProvidersQueryFilter

- WatchProvidersQueryFilter(includeWatchOptionCategories: [\[WatchOptionCategoryType\]](API-SCALAR#builtin-graphql-scalars))
> The filters to be used in the watch providers query.

[Return to Top](#filters)


## WebAdTargetingParameters

- WebAdTargetingParameters(isAbpAcceptable: [Boolean!](API-SCALAR#builtin-graphql-scalars), site: [AdSite!](API-ENUM#adsite), slotSizeMap: [\[SlotSize\]](API-SCALAR#builtin-graphql-scalars), url: [URL](API-Scalar#url))
> Parameters specific to web ad targeting

## WebAdsInput

- WebAdsInput(adParameters: [AdParametersWeb!](API-Object#adparametersweb), displayAdTargetingParameters: [DisplayAdTargetingParameters!](API-Object#displayadtargetingparameters), webAdTargetingParameters: [WebAdTargetingParameters!](API-Object#webadtargetingparameters))
> Parameters used to make a display ad request for web pages.
> Note: There is some ambiguity between AdParametersWeb and WebAdTargetingParameters, each of which predate
> the web ads schemas, and must be extended to capture all parameters for web display ads.
> In the future, inputs for ad request resolvers should be consolidated to contain one platform-specific parameters
> object (e.g. app vs. web), and one that is format specific (e.g. display vs. video).
> SIM for schema consolidation: https://sim.amazon.com/issues/IMDBADTECH-5463

## WithNameDataSearchConstraint

- WithNameDataSearchConstraint(allDataAvailable: [\[NameDataType\]](API-SCALAR#builtin-graphql-scalars), anyDataAvailable: [\[NameDataType\]](API-SCALAR#builtin-graphql-scalars), noDataAvailable: [\[NameDataType\]](API-SCALAR#builtin-graphql-scalars))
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

## WithTitleDataSearchConstraint

- WithTitleDataSearchConstraint(allDataAvailable: [\[TitleDataType\]](API-SCALAR#builtin-graphql-scalars), anyDataAvailable: [\[TitleDataType\]](API-SCALAR#builtin-graphql-scalars), noDataAvailable: [\[TitleDataType\]](API-SCALAR#builtin-graphql-scalars))