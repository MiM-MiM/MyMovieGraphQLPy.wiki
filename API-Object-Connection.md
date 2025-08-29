# Connections and Edges
These are essentially lists of other objects that are paginated.

## AdditionalResumeInfoConnection
### Fields
- edges: [`[AdditionalResumeInfoEdge!]!`](API-Object-Connection#additionalresumeinfoedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## AdditionalResumeInfoEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`AdditionalResumeInfo!`](API-Object#additionalresumeinfo)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## AdvancedNameSearchConnection
### Fields
- edges: [`[AdvancedNameSearchEdge!]!`](API-Object-Connection#advancednamesearchedge)
- facet: [`[SearchFacet]`](API-Object#searchfacet)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## AdvancedNameSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`AdvancedNameSearchResult!`](API-Object#advancednamesearchresult)

[Return to Top](#connections-and-edges)


## AdvancedTitleSearchConnection
### Fields
- edges: [`[AdvancedTitleSearchEdge!]!`](API-Object-Connection#advancedtitlesearchedge)
- facet: [`[SearchFacet]`](API-Object#searchfacet)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## AdvancedTitleSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`AdvancedTitleSearchResult!`](API-Object#advancedtitlesearchresult)

[Return to Top](#connections-and-edges)


## AkaConnection
> Pagination for AKA types which always has a known total number of edges.
### Fields
- edges: [`[AkaEdge!]!`](API-Object-Connection#akaedge)
> Pages of AKAs
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## AkaEdge
> Page of Akas
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Aka!`](API-Object#aka)
> A AKA node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: AKA 4 out of 31

[Return to Top](#connections-and-edges)


## AlexaQuestionConnection
> Pagination for Alexa questions which always has a known total number of edges.
### Fields
- edges: [`[AlexaQuestionEdge!]!`](API-Object-Connection#alexaquestionedge)
> Pages of Alexa questions.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## AlexaQuestionEdge
> Page of Alexa questions.
### Fields
- node: [`AlexaQuestion!`](API-Object#alexaquestion)
> A Alexa question node

[Return to Top](#connections-and-edges)


## AlternateVersionConnection
> Pagination for alternate version types which always has a known total number of edges.
### Fields
- edges: [`[AlternateVersionEdge!]!`](API-Object-Connection#alternateversionedge)
> Pages of alternate versions
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## AlternateVersionEdge
> Page of alternate versions
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`AlternateVersion!`](API-Object#alternateversion)
> An alternate version node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: AlternateVersion 4 out of 46

[Return to Top](#connections-and-edges)


## AwardDetailsConnection
> Pagination for AwardDetails types which always has a known total number of edges.
### Fields
- edges: [`[AwardDetailsEdge!]!`](API-Object-Connection#awarddetailsedge)
> Pages of award details
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## AwardDetailsEdge
> Page of award details
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`AwardDetails!`](API-Object#awarddetails)
> An AwardDetails node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: AwardDetails 4 out of 312

[Return to Top](#connections-and-edges)


## AwardNominationConnection
> Pagination for award types which always has a known total number of edges.
### Fields
- edges: [`[AwardNominationEdge!]!`](API-Object-Connection#awardnominationedge)
> Pages of award nominations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## AwardNominationEdge
> Page of awards
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`AwardNomination!`](API-Object#awardnomination)
> An award nomination node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Award 4 out of 31

[Return to Top](#connections-and-edges)


## AwardNominationsWithCategoryConnection
> Pagination for AwardNominationsWithCategory types which always has a known total number of edges.
### Fields
- edges: [`[AwardNominationsWithCategoryEdge!]!`](API-Object-Connection#awardnominationswithcategoryedge)
> Pages of awardNominations with category
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## AwardNominationsWithCategoryEdge
> Page of awardNominations with category
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`AwardNominationsWithCategory!`](API-Object#awardnominationswithcategory)
> An AwardNominationsWithCategory node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: AwardNominationsWithCategory 4 out of 312

[Return to Top](#connections-and-edges)


## BadgeConnection
> Connection type for paginated badge results
### Fields
- edges: [`[BadgeEdge!]!`](API-Object-Connection#badgeedge)
> A list of edges containing badge nodes
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Information about pagination in a connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of badges for the user

[Return to Top](#connections-and-edges)


## BadgeEdge
> An edge in a connection
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A cursor for use in pagination
- node: [`Badge!`](API-Object#badge)
> The earned badge node at the end of the edge

[Return to Top](#connections-and-edges)


## BadgeGuideEntryConnection
> Connection type for paginated badge guide entry results
### Fields
- edges: [`[BadgeGuideEntryEdge!]!`](API-Object-Connection#badgeguideentryedge)
> A list of edges containing badge guide entry nodes
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Information about pagination in a connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of badges for the user

[Return to Top](#connections-and-edges)


## BadgeGuideEntryEdge
> An edge in a connection
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> A cursor for use in pagination
- node: [`BadgeGuideEntry!`](API-Object#badgeguideentry)
> The badge guide entry node at the end of the edge

[Return to Top](#connections-and-edges)


## CertificatesConnection
### Fields
- edges: [`[CertificatesEdge!]!`](API-Object-Connection#certificatesedge)
> Pages of certificates
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CertificatesEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Certificate!`](API-Object#certificate)
> A Certificate node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context

[Return to Top](#connections-and-edges)


## CharacterConnection
### Fields
- edges: [`[CharacterEdge!]!`](API-Object-Connection#characteredge)
> Pages of Character
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CharacterEdge
> Page of Character
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Character!`](API-Object#character)
> Details of the Character

[Return to Top](#connections-and-edges)


## ChartNameEdge
### Fields
- currentRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Current rank of the chart item
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Name!`](API-Object#name)
- rankChange: [`RankChange`](API-Object#rankchange)
> If a previous rank exists, this is a set of fields comparing the current rank
> to the previous rank

[Return to Top](#connections-and-edges)


## ChartNameSearchConnection
### Fields
- edges: [`[ChartNameEdge!]!`](API-Object-Connection#chartnameedge)
- facet: [`[SearchFacet]`](API-Object#searchfacet)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ChartTitleEdge
### Fields
- currentRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Current rank of the chart item
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)
- rankChange: [`RankChange`](API-Object#rankchange)
> If a previous rank exists, this is a set of fields comparing the current rank
> to the previous rank

[Return to Top](#connections-and-edges)


## ChartTitleSearchConnection
### Fields
- edges: [`[ChartTitleEdge!]!`](API-Object-Connection#charttitleedge)
- facet: [`[SearchFacet]`](API-Object#searchfacet)
- myRatedCount: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The number of titles in the filtered list that a customer has rated.
> Customer Id is required for this field or an authentication error will be thrown.
- myRatedPercentage: [`LocalizedString`](API-Object#localizedstring)
> The percentage of titles in the filtered list that a customer has rated.  We round the percentage to the nearest
> integer but we may change the precision depending on Product's requirement update.
> Customer Id is required for this field or an authentication error will be thrown.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## CinemaConnection
> Connection type for a paginated cinema result.
### Fields
- edges: [`[CinemaEdge!]!`](API-Object-Connection#cinemaedge)
> Edges of CinemaConnection.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Pagination information.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set.

[Return to Top](#connections-and-edges)


## CinemaEdge
> Edge type for a Cinema in a paginated result.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor for pagination.
- node: [`Cinema!`](API-Object#cinema)
> Cinema information.
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of this edge in the result set.

[Return to Top](#connections-and-edges)


## CompanyAcronymConnection
> Pagination for CompanyAcronym which always has a known total number of edges
### Fields
- edges: [`[CompanyAcronymEdge!]!`](API-Object-Connection#companyacronymedge)
> Pages of CompanyAcronym
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CompanyAcronymEdge
> Page of CompanyAcronym
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CompanyAcronym!`](API-Object#companyacronym)
> Details of the page
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CompanyAcronym 4 out of 31

[Return to Top](#connections-and-edges)


## CompanyAffiliationConnection
> Pagination for CompanyAffiliation which always has a known total number of edges
### Fields
- edges: [`[CompanyAffiliationEdge!]!`](API-Object-Connection#companyaffiliationedge)
> Pages of CompanyAffiliation
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CompanyAffiliationEdge
> Page of CompanyAffiliation
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CompanyAffiliation!`](API-Object#companyaffiliation)
> Details of the page
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CompanyAffiliation 4 out of 31

[Return to Top](#connections-and-edges)


## CompanyBranchConnection
### Fields
- edges: [`[CompanyBranchEdge!]!`](API-Object-Connection#companybranchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## CompanyBranchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`CompanyBranch!`](API-Object#companybranch)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## CompanyClientConnection
### Fields
- edges: [`[CompanyClientEdge!]!`](API-Object-Connection#companyclientedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## CompanyClientEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`CompanyClient!`](API-Object#companyclient)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## CompanyCreditConnection
> Pagination for CompanyCredit type.
### Fields
- edges: [`[CompanyCreditEdge!]!`](API-Object-Connection#companycreditedge)
> Pages of credits
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CompanyCreditRestriction`](API-Object#companycreditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CompanyCreditEdge
> Page of credits
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CompanyCredit!`](API-Object#companycredit)
> A CompanyCredit node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: credit 4 out of 312

[Return to Top](#connections-and-edges)


## CompanyKeyStaffConnection
> Pagination for company key staff which always has a known total number of edges
### Fields
- edges: [`[CompanyKeyStaffEdge!]!`](API-Object-Connection#companykeystaffedge)
> Pages of company key staff for this company
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- recordPoolSize: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of staff members available in the pool for this company
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CompanyKeyStaffEdge
> Page of company key staff
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CompanyKeyStaff!`](API-Object#companykeystaff)
> A company key staff node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CompanyKeyStaffEdge 4 out of 100

[Return to Top](#connections-and-edges)


## CompanyKeyStaffVersionEdge
> Page of company key staff version
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ManagedCompanyKnownForKeyStaffVersion!`](API-Object#managedcompanyknownforkeystaffversion)
> A key saff version node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: ManagedCompanyKnownForKeyStaffVersion 4 out of 100

[Return to Top](#connections-and-edges)


## CompanyKnownForClientConnection
> Pagination for company known for client which always has a known total number of edges
### Fields
- edges: [`[CompanyKnownForClientEdge!]!`](API-Object-Connection#companyknownforclientedge)
> Pages of company known for client for this company
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- recordPoolSize: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of clients available in the pool for this company
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CompanyKnownForClientEdge
> Page of company known for client
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CompanyKnownForClient!`](API-Object#companyknownforclient)
> A company known for client node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CompanyKnownForClient 4 out of 100

[Return to Top](#connections-and-edges)


## CompanyKnownForClientVersionEdge
> Page of company known for client version
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ManagedCompanyKnownForClientVersion!`](API-Object#managedcompanyknownforclientversion)
> A known for client version node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: ManagedCompanyKnownForClientVersion 4 out of 100

[Return to Top](#connections-and-edges)


## CompanyKnownForTitleConnection
> Pagination for company known for title which always has a known total number of edges
### Fields
- edges: [`[CompanyKnownForTitleEdge!]!`](API-Object-Connection#companyknownfortitleedge)
> Pages of company known for title for this company
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- recordPoolSize: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of titles available in the pool for this company
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CompanyKnownForTitleEdge
> Page of company known for title
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CompanyKnownForTitle!`](API-Object#companyknownfortitle)
> A company known for title node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CompanyKnownForTitle 4 out of 100

[Return to Top](#connections-and-edges)


## CompanyKnownForTitleVersionEdge
> Page of company known for title version
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ManagedCompanyKnownForTitleVersion!`](API-Object#managedcompanyknownfortitleversion)
> A known for title version node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: ManagedCompanyKnownForTitleVersion 4 out of 100

[Return to Top](#connections-and-edges)


## ContributorLeaderboardConnection
### Fields
- edges: [`[ContributorLeaderboardEdge!]!`](API-Object-Connection#contributorleaderboardedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## ContributorLeaderboardEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ContributorLeaderboard!`](API-Object#contributorleaderboard)

[Return to Top](#connections-and-edges)


## ContributorLeaderboardRankConnection
### Fields
- edges: [`[ContributorLeaderboardRankEdge!]!`](API-Object-Connection#contributorleaderboardrankedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## ContributorLeaderboardRankEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ContributorLeaderboardRank!`](API-Object#contributorleaderboardrank)

[Return to Top](#connections-and-edges)


## ContributorRankEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ContributorRank!`](API-Object#contributorrank)

[Return to Top](#connections-and-edges)


## ContributorRankingsConnection
### Fields
- edges: [`[ContributorRankEdge!]!`](API-Object-Connection#contributorrankedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## CrazyCreditConnection
> Pagination for crazy credit types which always has a known total number of edges.
### Fields
- edges: [`[CrazyCreditEdge!]!`](API-Object-Connection#crazycreditedge)
> Pages of crazy credits
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CrazyCreditEdge
> Page of crazy credits
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CrazyCredit!`](API-Object#crazycredit)
> A crazy credit node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CrazyCredit 4 out of 46

[Return to Top](#connections-and-edges)


## CreditConnection
> Pagination for Credit type on a Title.
### Fields
- completenessStatus: [`CreditsCompletenessStatus`](API-Object#creditscompletenessstatus)
> Indicates whether the requested filmography data accurately reflects the onscreen cast or crew credits
- edges: [`[CreditEdge!]!`](API-Object-Connection#creditedge)
> Pages of credits
- orderBy: [`CreditsOrderedBy`](API-Object#creditsorderedby)
> How the credits are ordered
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CreditEdge
> Page of credits
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Credit!`](API-Object#credit)
> A Credit node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Credit 4 out of 31

[Return to Top](#connections-and-edges)


## CreditGroupingConnection
> Pagination for NameCreditGrouping type
### Fields
- edges: [`[CreditGroupingEdge!]!`](API-Object-Connection#creditgroupingedge)
> Pages of NameCreditGroupings
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of groupings in the entire set

[Return to Top](#connections-and-edges)


## CreditGroupingEdge
> Single entry of NameCreditGroupings pagination
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CreditGroupingNode!`](API-Object-Connection#creditgroupingnode)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CreditGrouping 4 out of 31

[Return to Top](#connections-and-edges)


## CreditGroupingNode
### Fields
- credits: [`CreditV2Connection`](API-Object-Connection#creditv2connection)
- grouping: [`CreditGrouping!`](API-Object#creditgrouping)
- hierarchy: [`CreditHierarchy`](API-Object#credithierarchy)
> Captures details of the hierarchy of credits, for credit groups that support a hierarchy.
> Only populated in title-sourced responses such as title.creditsV2.

[Return to Top](#connections-and-edges)


## CreditV2Connection
> Pagination for CreditV2 type
### Fields
- edges: [`[CreditV2Edge!]!`](API-Object-Connection#creditv2edge)
> Pages of credits
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CreditV2Edge
> Page of credits
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`CreditV2!`](API-Object#creditv2)
> A Credit node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CreditV2 4 out of 31. 1-indexed values

[Return to Top](#connections-and-edges)


## CreditedRoleConnection
### Fields
- edges: [`[CreditedRoleEdge!]!`](API-Object-Connection#creditedroleedge)
> Pages of CreditedRole
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## CreditedRoleEdge
> Page of CreditedRole
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`CreditedRole!`](API-Object#creditedrole)
> Details of the CreditedRole

[Return to Top](#connections-and-edges)


## CreditedWithNameEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID of the credited with name
- node: [`CreditedWithNameItem!`](API-Object#creditedwithnameitem)
> A credited with name item
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: CreditedWithNameEdge 2 out of 10

[Return to Top](#connections-and-edges)


## CreditedWithNamesConnection
### Fields
- edges: [`[CreditedWithNameEdge!]!`](API-Object-Connection#creditedwithnameedge)
> A page of credited with names
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of credited with names

[Return to Top](#connections-and-edges)


## DisplayableSeasonConnection
### Fields
- edges: [`[DisplayableSeasonEdge!]!`](API-Object-Connection#displayableseasonedge)
> Pages of DisplayableSeason
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## DisplayableSeasonEdge
> Page of DisplayableSeason
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`LocalizedDisplayableSeason!`](API-Object#localizeddisplayableseason)
> Details of the DisplayableSeason
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: DisplayableSeason 4 out of 8

[Return to Top](#connections-and-edges)


## DisplayableYearConnection
### Fields
- edges: [`[DisplayableYearEdge!]!`](API-Object-Connection#displayableyearedge)
> Pages of DisplayableYear
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## DisplayableYearEdge
> Page of DisplayableYear
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`LocalizedDisplayableEpisodeYear!`](API-Object#localizeddisplayableepisodeyear)
> Details of the DisplayableYear
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: DisplayableYear 4 out of 8

[Return to Top](#connections-and-edges)


## EmploymentConnection
### Fields
- edges: [`[EmploymentEdge!]!`](API-Object-Connection#employmentedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## EmploymentEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`PersonalEmployment!`](API-Object#personalemployment)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## EpisodeCastConnection
> Pagination for Cast credit type on a Cast credit (for episode credits of a series title).
### Fields
- characters: [`[Character]`](API-Object#character)
> All of the characters in this list of Cast credits
- displayableSeasons: [`DisplayableSeasonConnection`](API-Object-Connection#displayableseasonconnection)
> The seasons of episodes in the connection
> 
> Sorted in increasing order by numerical seasons
> followed by non-numerical season in alphabetical order e.g. \[1, 2, 3, C, D\]
- displayableYears: [`DisplayableYearConnection`](API-Object-Connection#displayableyearconnection)
> The years of episodes in the connection
> 
> Sorted in increasing order by numerical years
> followed by non-numerical in alphabetical order e.g. \[2015, 2018, 2020, UNKNOWN\]
- edges: [`[CreditEdge!]!`](API-Object-Connection#creditedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- yearRange: [`YearRange`](API-Object#yearrange)
> The earliest and latest release years for the Title(s) in these credits. If these would be the same,
> only a single year is populated.

[Return to Top](#connections-and-edges)


## EpisodeConnection
> Pagination for Episode types which always has a known total number of edges.
### Fields
- edges: [`[EpisodeEdge!]!`](API-Object-Connection#episodeedge)
> Pages of episodes
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## EpisodeCreditConnection
### Fields
- displayableSeasons: [`DisplayableSeasonConnection`](API-Object-Connection#displayableseasonconnection)
> The seasons of episodes in the connection
> 
> Sorted in increasing order by numerical seasons
> followed by non-numerical season in alphabetical order e.g. \[1, 2, 3, C, D\]
> Field is null when no season information is present on the associated episodes.
- displayableYears: [`DisplayableYearConnection`](API-Object-Connection#displayableyearconnection)
> The years of episodes in the connection
> 
> Sorted in increasing order by numerical years
> followed by non-numerical in alphabetical order e.g. \[2015, 2018, 2020, UNKNOWN\].
> Field is null when no year information is present on the associated episodes.
- edges: [`[CreditV2Edge!]!`](API-Object-Connection#creditv2edge)
> Results are sorted by release date ascending.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- yearRange: [`YearRange`](API-Object#yearrange)
> The earliest and latest release years for the Title(s) in these credits. If these would be the same,
> only a single year is populated.
> Field is null when no year information is present on the associated episodes.

[Return to Top](#connections-and-edges)


## EpisodeCrewConnection
> Pagination for Crew credit type on a Crew credit (for episode credits of a series title).
### Fields
- displayableSeasons: [`DisplayableSeasonConnection`](API-Object-Connection#displayableseasonconnection)
> The seasons of episodes in the connection
> 
> Sorted in increasing order by numerical seasons
> followed by non-numerical season in alphabetical order e.g. \[1, 2, 3, C, D\]
- displayableYears: [`DisplayableYearConnection`](API-Object-Connection#displayableyearconnection)
> The years of episodes in the connection
> 
> Sorted in increasing order by numerical years
> followed by non-numerical in alphabetical order e.g. \[2015, 2018, 2020, UNKNOWN\]
- edges: [`[CreditEdge!]!`](API-Object-Connection#creditedge)
- jobs: [`[CrewJob]`](API-Object#crewjob)
> All of the jobs in this list of Crew credits
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- yearRange: [`YearRange`](API-Object#yearrange)
> The earliest and latest release years for the Title(s) in these credits. If these would be the same,
> only a single year is populated.

[Return to Top](#connections-and-edges)


## EpisodeEdge
> Page of episodes
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Title!`](API-Object#title)
> An episode node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context

[Return to Top](#connections-and-edges)


## EventConnection
> Pagination for Events which always has a known total number of edges.
### Fields
- edges: [`[EventEdge!]!`](API-Object-Connection#eventedge)
> Pages of Events
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## EventEdge
> Page of Events
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`AwardsEvent!`](API-Object#awardsevent)
> An AwardsEvent node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Event 4 out of 31

[Return to Top](#connections-and-edges)


## EventEditionConnection
> Pagination for EventEdition types which always has a known total number of edges.
### Fields
- edges: [`[EventEditionEdge!]!`](API-Object-Connection#eventeditionedge)
> Pages of event editions
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## EventEditionEdge
> Page of event editions
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`EventEdition!`](API-Object#eventedition)
> An EventEdition node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: EventEdition 4 out of 312

[Return to Top](#connections-and-edges)


## ExperimentalCreditConnection
> Experimental Field: DO NOT USE. Pagination for Credit type on a Title.
### Fields
- completenessStatus: [`CreditsCompletenessStatus`](API-Object#creditscompletenessstatus)
> Indicates whether the requested filmography data accurately reflects the onscreen cast or crew credits
- edges: [`[ExperimentalCreditEdge!]!`](API-Object-Connection#experimentalcreditedge)
> Pages of credits
- orderBy: [`CreditsOrderedBy`](API-Object#creditsorderedby)
> How the credits are ordered
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ExperimentalCreditEdge
> Experimental Field: DO NOT USE. Page of credits
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ExperimentalCredit!`](API-Object-Experimental#experimentalcredit)
> A Credit node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Credit 4 out of 31

[Return to Top](#connections-and-edges)


## ExperimentalEpisodeCastConnection
> Experimental Field: DO NOT USE. Pagination for Cast credit type on a Cast credit (for episode credits of a series title).
### Fields
- characters: [`[Character]`](API-Object#character)
> All of the characters in this list of Cast credits
- displayableSeasons: [`DisplayableSeasonConnection`](API-Object-Connection#displayableseasonconnection)
> The seasons of episodes in the connection
> 
> Sorted in increasing order by numerical seasons
> followed by non-numerical season in alphabetical order e.g. \[1, 2, 3, C, D\]
- displayableYears: [`DisplayableYearConnection`](API-Object-Connection#displayableyearconnection)
> The years of episodes in the connection
> 
> Sorted in increasing order by numerical years
> followed by non-numerical in alphabetical order e.g. \[2015, 2018, 2020, UNKNOWN\]
- edges: [`[ExperimentalCreditEdge!]!`](API-Object-Connection#experimentalcreditedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- yearRange: [`YearRange`](API-Object#yearrange)
> The earliest and latest release years for the Title(s) in these credits. If these would be the same,
> only a single year is populated.

[Return to Top](#connections-and-edges)


## ExperimentalEpisodeCrewConnection
> Experimental Field: DO NOT USE. Pagination for Crew credit type on a Crew credit (for episode credits of a series title).
### Fields
- displayableSeasons: [`DisplayableSeasonConnection`](API-Object-Connection#displayableseasonconnection)
> The seasons of episodes in the connection
> 
> Sorted in increasing order by numerical seasons
> followed by non-numerical season in alphabetical order e.g. \[1, 2, 3, C, D\]
- displayableYears: [`DisplayableYearConnection`](API-Object-Connection#displayableyearconnection)
> The years of episodes in the connection
> 
> Sorted in increasing order by numerical years
> followed by non-numerical in alphabetical order e.g. \[2015, 2018, 2020, UNKNOWN\]
- edges: [`[ExperimentalCreditEdge!]!`](API-Object-Connection#experimentalcreditedge)
- jobs: [`[CrewJob]`](API-Object#crewjob)
> All of the jobs in this list of Crew credits
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- yearRange: [`YearRange`](API-Object#yearrange)
> The earliest and latest release years for the Title(s) in these credits. If these would be the same,
> only a single year is populated.

[Return to Top](#connections-and-edges)


## ExperimentalNameCreditConnection
> Experimental Field: DO NOT USE. Pagination for Credit type on a Name.
### Fields
- edges: [`[ExperimentalCreditEdge!]!`](API-Object-Connection#experimentalcreditedge)
> Pages of credits
- orderBy: [`CreditsOrderedBy`](API-Object#creditsorderedby)
> How the credits are ordered
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## Experimental_AdditionalCreditItemConnection
### Fields
- edges: [`[Experimental_AdditionalCreditItemEdge!]!`](API-Object-Connection#experimental_additionalcredititemedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_AdditionalCreditItemEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_AdditionalCreditItem!`](API-Object-Experimental#experimental_additionalcredititem)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_AdditionalResumeInfoConnection
### Fields
- edges: [`[Experimental_AdditionalResumeInfoEdge!]!`](API-Object-Connection#experimental_additionalresumeinfoedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_AdditionalResumeInfoEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_AdditionalResumeInfo!`](API-Object-Experimental#experimental_additionalresumeinfo)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_CompanyBranchConnection
> \@experimental Experimental: DO NOT USE
### Fields
- edges: [`[Experimental_CompanyBranchEdge!]!`](API-Object-Connection#experimental_companybranchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_CompanyBranchEdge
> \@experimental Experimental: DO NOT USE
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_CompanyBranch!`](API-Object-Experimental#experimental_companybranch)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_CompanyClientConnection
### Fields
- edges: [`[Experimental_CompanyClientEdge!]!`](API-Object-Connection#experimental_companyclientedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_CompanyClientEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_CompanyClient!`](API-Object-Experimental#experimental_companyclient)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_EmploymentConnection
### Fields
- edges: [`[Experimental_EmploymentEdge!]!`](API-Object-Connection#experimental_employmentedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_EmploymentEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_PersonalEmployment!`](API-Object-Experimental#experimental_personalemployment)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_NameRepresentationConnection
### Fields
- edges: [`[Experimental_NameRepresentationEdge!]!`](API-Object-Connection#experimental_namerepresentationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_NameRepresentationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_NameRepresentation!`](API-Object-Experimental#experimental_namerepresentation)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedAwardConnection
### Fields
- edges: [`[Experimental_SelfVerifiedAwardEdge!]!`](API-Object-Connection#experimental_selfverifiedawardedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedAwardEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_SelfVerifiedAward!`](API-Object-Experimental#experimental_selfverifiedaward)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedEducationConnection
### Fields
- edges: [`[Experimental_SelfVerifiedEducationEdge!]!`](API-Object-Connection#experimental_selfverifiededucationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedEducationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_SelfVerifiedEducation!`](API-Object-Experimental#experimental_selfverifiededucation)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedReferenceConnection
### Fields
- edges: [`[Experimental_SelfVerifiedReferenceEdge!]!`](API-Object-Connection#experimental_selfverifiedreferenceedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedReferenceEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_SelfVerifiedReference!`](API-Object-Experimental#experimental_selfverifiedreference)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedTrainingConnection
### Fields
- edges: [`[Experimental_SelfVerifiedTrainingEdge!]!`](API-Object-Connection#experimental_selfverifiedtrainingedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## Experimental_SelfVerifiedTrainingEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Experimental_SelfVerifiedTraining!`](API-Object-Experimental#experimental_selfverifiedtraining)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ExportDetailConnection
### Fields
- edges: [`[ExportDetailEdge!]!`](API-Object-Connection#exportdetailedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ExportDetailEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ExportDetail!`](API-Object#exportdetail)

[Return to Top](#connections-and-edges)


## ExternalLinkConnection
> Pagination for external link types which always has a known total number of edges.
### Fields
- edges: [`[ExternalLinkEdge!]!`](API-Object-Connection#externallinkedge)
> Pages of external links
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`ExternalLinkRestriction`](API-Object#externallinkrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ExternalLinkEdge
> Page of external links
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ExternalLink!`](API-Object#externallink)
> An External link node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: external link 4 out of 31

[Return to Top](#connections-and-edges)


## FanPicksConnection
### Fields
- edges: [`[FanPicksEdge!]!`](API-Object-Connection#fanpicksedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- refTag: [`RefTag`](API-Object#reftag)

[Return to Top](#connections-and-edges)


## FanPicksEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## FaqConnection
> Pagination for FAQ types which always has a known total number of edges.
### Fields
- edges: [`[FaqEdge!]!`](API-Object-Connection#faqedge)
> Pages of FAQs
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## FaqEdge
> Page of Faqs
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Faq!`](API-Object#faq)
> A FAQ node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: FAQ 4 out of 31

[Return to Top](#connections-and-edges)


## FilmingDatesConnection
> Pagination for FilmingDates types which always has a known total number of edges.
### Fields
- edges: [`[FilmingDatesEdge!]!`](API-Object-Connection#filmingdatesedge)
> Pages of FilmingDates
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## FilmingDatesEdge
> Page of FilmingDates
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`FilmingDates!`](API-Object#filmingdates)
> A FilmingDates node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: FilmingDates 4 out of 31

[Return to Top](#connections-and-edges)


## FilmingLocationConnection
> Pagination for filming locations which always has a known total number of edges
### Fields
- edges: [`[FilmingLocationEdge!]!`](API-Object-Connection#filminglocationedge)
> Pages of locations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`FilmingLocationRestriction`](API-Object#filminglocationrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## FilmingLocationEdge
> Page of filming locations
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`FilmingLocation!`](API-Object#filminglocation)
> A filming location node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Location 3 out of 28

[Return to Top](#connections-and-edges)


## FollowedEntitiesConnection
> Pagination for followed entities, which always has a known total number of edges.
### Fields
- edges: [`[FollowedEntitiesEdge!]!`](API-Object-Connection#followedentitiesedge)
> A page of followed entities.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of followed entities in the entire set.

[Return to Top](#connections-and-edges)


## FollowedEntitiesEdge
> Item in a page of followed entities.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID.
- node: [`FollowedEntity!`](API-Object#followedentity)
> A followed entity node.
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of this item in this context.

[Return to Top](#connections-and-edges)


## GoofConnection
> Pagination for Goof types which always has a known total number of edges.
### Fields
- edges: [`[GoofEdge!]!`](API-Object-Connection#goofedge)
> Pages of goofs
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## GoofEdge
> Page of goofs
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Goof!`](API-Object#goof)
> A Goof node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Goof 4 out of 312

[Return to Top](#connections-and-edges)


## GuildAffiliationEdge
> Page of guild affilation
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`GuildAffiliationVerificationStatus!`](API-Object#guildaffiliationverificationstatus)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of this item in this context.

[Return to Top](#connections-and-edges)


## GuildAffiliationVisibilitiesConnection
> Pagination for the list of visibility settings for guilds a name is affiliated with
### Fields
- edges: [`[GuildAffiliationVisibilitiesEdge!]!`](API-Object-Connection#guildaffiliationvisibilitiesedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of guilds affiliated with this name

[Return to Top](#connections-and-edges)


## GuildAffiliationVisibilitiesEdge
> Page of guild affiliation visibilities
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`GuildAffiliationVisibilityStatus!`](API-Object#guildaffiliationvisibilitystatus)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of this item in this context

[Return to Top](#connections-and-edges)


## GuildAffiliationsConnection
> Pagination for the list of affiliated guilds
### Fields
- edges: [`[GuildAffiliationEdge!]!`](API-Object-Connection#guildaffiliationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of affiliated guilds

[Return to Top](#connections-and-edges)


## ImageConnection
> Pagination for Image types which always has a known total number of edges.
### Fields
- edges: [`[ImageEdge!]!`](API-Object-Connection#imageedge)
- facets: [`ImageFacets`](API-Object#imagefacets)
> Indicates the possible image facets available for filtering on
- isPaginationDirty: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Indicates that image collection was changed, pagination result might be outdated if true
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- restriction: [`ImageRestriction`](API-Object#imagerestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ImageEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Image!`](API-Object#image)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context. eg: Image 4 out of 312

[Return to Top](#connections-and-edges)


## ImageGalleryFacetConnection
> Pagination for Image gallery facets
### Fields
- edges: [`[ImageGalleryFacetEdge!]!`](API-Object-Connection#imagegalleryfacetedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Provides information on the total number of galleries you could filter on

[Return to Top](#connections-and-edges)


## ImageGalleryFacetEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ImageGallery!`](API-Object#imagegallery)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> How many items are associated with this image gallery node

[Return to Top](#connections-and-edges)


## ImageTypesConnection
> Pagination for images by type, page info is intended for use with the related images field.
### Fields
- edges: [`[ImageEdge!]!`](API-Object-Connection#imageedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- restriction: [`ImageRestriction`](API-Object#imagerestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## InterestCategoryConnection
> Pagination for InterestCategory types which always has a known total number of edges.
### Fields
- edges: [`[InterestCategoryEdge!]!`](API-Object-Connection#interestcategoryedge)
> A page of InterestCategories.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of categories in the entire set.

[Return to Top](#connections-and-edges)


## InterestCategoryEdge
> Item in a page of InterestCategories.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID.
- node: [`InterestCategory!`](API-Object#interestcategory)
> An InterestCategory node.

[Return to Top](#connections-and-edges)


## InterestConnection
> Pagination for Interest types which always has a known total number of edges.
### Fields
- edges: [`[InterestEdge!]!`](API-Object-Connection#interestedge)
> A page of Interests.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of interests in the entire set.

[Return to Top](#connections-and-edges)


## InterestEdge
> Item in a page of Interests.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor for this interest
- node: [`Interest!`](API-Object#interest)
> The node for this interest.

[Return to Top](#connections-and-edges)


## InterestSearchConnection
> Pagination for interest search results.
### Fields
- edges: [`[InterestSearchEdge!]!`](API-Object-Connection#interestsearchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## InterestSearchEdge
> Item in a page of interest search results.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Interest!`](API-Object#interest)

[Return to Top](#connections-and-edges)


## KeywordTitleConnection
> Pagination for Title types which always has a known total number of edges.
### Fields
- edges: [`[KeywordTitleEdge!]!`](API-Object-Connection#keywordtitleedge)
> Pages of titles
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## KeywordTitleEdge
> Page of titles
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Title!`](API-Object#title)
> A Title node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Title 4 out of 312

[Return to Top](#connections-and-edges)


## ListCollectionConnection
### Fields
- edges: [`[ListCollectionEdge!]!`](API-Object-Connection#listcollectionedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ListCollectionEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`List!`](API-Object#list)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ListConnection
> A Connection which always has a known total number of edges.
### Fields
- edges: [`[ListItemEdge!]!`](API-Object-Connection#listitemedge)
- isPaginationDirty: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Denotes whether the data in connection has been updated after the passed pagination token
- jumpToFound: [`Boolean`](API-SCALAR#builtin-graphql-scalars)
> Optional field returned if jumpTo param passed
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ListItemEdge
> List Item Edge type
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor for this item.
- node: [`ListItemNode!`](API-Object-Connection#listitemnode)
> Item node.
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Item's contextual position in the list (i.e. after applying filtering and/or sorting).

[Return to Top](#connections-and-edges)


## ListItemNode
### Fields
- absolutePosition: [`Int`](API-SCALAR#builtin-graphql-scalars)
> Item's one-based position in the entire list before applying any sorting or filtering, i.e. its position in ascending LIST_ORDER ordering.
> Will be present except for the ModifiedListOutput of removeElementFromList, removeElementFromPredefinedList, addItemToList, and addItemToPredefinedList.
- createdDate: [`DateTime`](API-Scalar#datetime)
> Created time
> Will be present except for the ModifiedListOutput of removeElementFromList, removeElementFromPredefinedList, addItemToList, and addItemToPredefinedList
- description: [`ListDescription`](API-Object#listdescription)
> Description of the list
- itemId: [`ID`](API-SCALAR#builtin-graphql-scalars)
> Will be present except for the ModifiedListOutput of removeElementFromList and removeElementFromPredefinedList
- lastModifiedDate: [`DateTime`](API-Scalar#datetime)
> Last modified time
> Will be present except for the ModifiedListOutput of removeElementFromList, removeElementFromPredefinedList, addItemToList, and addItemToPredefinedList
- listItem: [`ListItem`](API-Object#listitem)
> The list item (title, name, video, image, cinema).
> Videos can be nullable when returning geo-blocked videos (visible to users in one location but not another) or transient videos associated with marketing campaigns.
> Cinemas can be nullable when the cinema has become inaccessible.

[Return to Top](#connections-and-edges)


## ListItemSearchNode
### Fields
- absolutePosition: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Item's one-based position in the entire list before applying any sorting or
> filtering, i.e. its position in ascending LIST_ORDER ordering.
> If this result set contains items from multiple lists, this will be each
> item's position within its own list, so there could
> be duplicate values in this field.
- createdDate: [`DateTime`](API-Scalar#datetime)
- description: [`ListDescription`](API-Object#listdescription)
- itemId: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- lastModifiedDate: [`DateTime`](API-Scalar#datetime)

[Return to Top](#connections-and-edges)


## MainSearchConnection
### Fields
- edges: [`[MainSearchEdge!]!`](API-Object-Connection#mainsearchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## MainSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`MainSearchNode!`](API-Object-Connection#mainsearchnode)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## MainSearchNode
### Fields
- entity: [`MainSearchEntity!`](API-Object#mainsearchentity)
- id: [`ID!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ManagedCompanyKeyStaffHistoryConnection
> Pagination for managed company key staff version which always has a known total number of edges
### Fields
- edges: [`[CompanyKeyStaffVersionEdge!]!`](API-Object-Connection#companykeystaffversionedge)
> Pages of company key staff versions
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ManagedCompanyKnownForClientHistoryConnection
> Pagination for managed company known for client version which always has a known total number of edges
### Fields
- edges: [`[CompanyKnownForClientVersionEdge!]!`](API-Object-Connection#companyknownforclientversionedge)
> Pages of company known for client versions
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ManagedCompanyKnownForTitleHistoryConnection
> Pagination for managed company known for title version which always has a known total number of edges
### Fields
- edges: [`[CompanyKnownForTitleVersionEdge!]!`](API-Object-Connection#companyknownfortitleversionedge)
> Pages of company known for title versions
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## MetacriticReviewConnection
### Fields
- edges: [`[MetacriticReviewEdge!]!`](API-Object-Connection#metacriticreviewedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## MetacriticReviewEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`MetacriticReview!`](API-Object#metacriticreview)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## MoreLikeThisConnection
### Fields
- edges: [`[MoreLikeThisEdge!]!`](API-Object-Connection#morelikethisedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## MoreLikeThisEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> This cursor doesn't work for pagination right now. Please use PageInfo.endCursor instead.
- node: [`Title!`](API-Object#title)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## MoreLikeThisNameConnection
### Fields
- edges: [`[MoreLikeThisNameEdge!]!`](API-Object-Connection#morelikethisnameedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## MoreLikeThisNameEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Name!`](API-Object#name)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameAkaConnection
> Pagination for NameAkas types which always has a known total number of edges
### Fields
- edges: [`[NameAkaEdge!]!`](API-Object-Connection#nameakaedge)
> Pages of NameAkas
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameAkaEdge
> Page of NameAkas
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NameAka!`](API-Object#nameaka)
> Details of the person's alternative names
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: NameAka 4 out of 31

[Return to Top](#connections-and-edges)


## NameBioEdge
> Page of name bios
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NameBio!`](API-Object#namebio)
> A NameBio node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: NameBio 4 out of 312

[Return to Top](#connections-and-edges)


## NameBiosConnection
> Pagination for NameBio types which always has a known total number of edges.
### Fields
- edges: [`[NameBioEdge!]!`](API-Object-Connection#namebioedge)
> Pages of name bios
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameChartRankingsConnection
### Fields
- edges: [`[NameChartRankingsEdge!]!`](API-Object-Connection#namechartrankingsedge)

[Return to Top](#connections-and-edges)


## NameChartRankingsEdge
### Fields
- node: [`NameChartRankingsNode!`](API-Object-Connection#namechartrankingsnode)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameChartRankingsNode
### Fields
- item: [`Name!`](API-Object#name)
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameCreditConnection
> Pagination for Credit type on a Name.
### Fields
- edges: [`[CreditEdge!]!`](API-Object-Connection#creditedge)
> Pages of credits
- orderBy: [`CreditsOrderedBy`](API-Object#creditsorderedby)
> How the credits are ordered
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`CreditRestriction`](API-Object#creditrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameFacetConnection
> Pagination for name facets
### Fields
- edges: [`[NameFacetEdge!]!`](API-Object-Connection#namefacetedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Provides information on the total number of names you could filter on

[Return to Top](#connections-and-edges)


## NameFacetEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Name!`](API-Object#name)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> How many items are associated with this name node

[Return to Top](#connections-and-edges)


## NameKnownForConnection
> Pagination for Known For titles which always has a known total number of edges.
### Fields
- edges: [`[NameKnownForEdge!]!`](API-Object-Connection#nameknownforedge)
> Pages of Known For Titles
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`NameKnownForRestriction`](API-Object#nameknownforrestriction)
> Restriction related information if exists for the connection
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameKnownForEdge
> Page of Known For Titles
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NameKnownFor!`](API-Object#nameknownfor)
> A Known For node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: KnownFor 4 out of 100

[Return to Top](#connections-and-edges)


## NameListItemSearchConnection
### Fields
- edges: [`[NameListItemSearchEdge!]!`](API-Object-Connection#namelistitemsearchedge)
- facet: [`[SearchFacet]`](API-Object#searchfacet)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameListItemSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- name: [`Name!`](API-Object#name)
- node: [`ListItemSearchNode!`](API-Object-Connection#listitemsearchnode)

[Return to Top](#connections-and-edges)


## NameOtherWorkConnection
> Pagination for Other Works types which always has a known total number of edges.
### Fields
- edges: [`[NameOtherWorkEdge!]!`](API-Object-Connection#nameotherworkedge)
> Pages of OtherWork
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameOtherWorkEdge
> Page of OtherWork
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NameOtherWork!`](API-Object#nameotherwork)
> A OtherWork node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: OtherWork 4 out of 31

[Return to Top](#connections-and-edges)


## NameQuoteConnection
### Fields
- edges: [`[NameQuoteEdge!]!`](API-Object-Connection#namequoteedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameQuoteEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`NameQuote!`](API-Object#namequote)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameRecommendationConnection
### Fields
- edges: [`[NameRecommendationEdge!]!`](API-Object-Connection#namerecommendationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## NameRecommendationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`NameRecommendation!`](API-Object#namerecommendation)

[Return to Top](#connections-and-edges)


## NameRelationsConnection
### Fields
- edges: [`[NameRelationsEdge!]!`](API-Object-Connection#namerelationsedge)
> Pages of NameRelation
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameRelationsEdge
> Page of NameRelation
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NameRelation!`](API-Object#namerelation)
> Details of the relationship
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: NameRelation 4 out of 31

[Return to Top](#connections-and-edges)


## NameRepresentationConnection
### Fields
- edges: [`[NameRepresentationEdge!]!`](API-Object-Connection#namerepresentationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameRepresentationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`NameRepresentation!`](API-Object#namerepresentation)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NameSearchConnection
### Fields
- edges: [`[NameSearchEdge!]!`](API-Object-Connection#namesearchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## NameSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Name!`](API-Object#name)

[Return to Top](#connections-and-edges)


## NameToTitleAttachmentConnection
### Fields
- edges: [`[NameToTitleAttachmentEdge!]!`](API-Object-Connection#nametotitleattachmentedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of attachments that match the input query

[Return to Top](#connections-and-edges)


## NameToTitleAttachmentEdge
> cursor matches the Id of the last attachment event returned
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`NameToTitleAttachment!`](API-Object#nametotitleattachment)

[Return to Top](#connections-and-edges)


## NameTrackRecommendationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID of the name track recommendation
- node: [`Name!`](API-Object#name)
> A name track recommendation node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, e.g. NameTrackRecommendationEdge 2 out of 10

[Return to Top](#connections-and-edges)


## NameTrackRecommendationsConnection
### Fields
- edges: [`[NameTrackRecommendationEdge!]!`](API-Object-Connection#nametrackrecommendationedge)
> Page of name track recommendations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of name track recommendations

[Return to Top](#connections-and-edges)


## NameTriviaConnection
> Pagination for Trivia types which always has a known total number of edges.
### Fields
- edges: [`[NameTriviaEdge!]!`](API-Object-Connection#nametriviaedge)
> Pages of Trivia
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NameTriviaEdge
> Page of Trivia
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NameTrivia!`](API-Object#nametrivia)
> A Trivia node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Trivia 4 out of 31

[Return to Top](#connections-and-edges)


## NewsConnection
> Pagination for news articles which always has a known total number of edges.
### Fields
- edges: [`[NewsEdge!]!`](API-Object-Connection#newsedge)
> Pages of news
- pageInfo: [`NewsPageInfo!`](API-Object-Connection#newspageinfo)
> Details of the page
- restriction: [`NewsRestriction`](API-Object#newsrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NewsEdge
> Page of news articles.
### Fields
- node: [`News!`](API-Object#news)
> A news node

[Return to Top](#connections-and-edges)


## NewsPageInfo
> Page info of news articles.
### Fields
- endCursor: [`ID`](API-SCALAR#builtin-graphql-scalars)
> When paginating forwards, the cursor to continue
- hasNextPage: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## NominationConnection
### Fields
- edges: [`[NominationEdge!]!`](API-Object-Connection#nominationedge)
> Pages of award nominations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NominationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Nomination!`](API-Object#nomination)
> An award nomination node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Nomination 4 out of 31

[Return to Top](#connections-and-edges)


## NominationsWithCategoryConnection
> Pagination for NominationsWithCategory types which always has a known total number of edges.
### Fields
- edges: [`[NominationsWithCategoryEdge!]!`](API-Object-Connection#nominationswithcategoryedge)
> Pages of nominations with category
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## NominationsWithCategoryEdge
> Page of nominations with category
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`NominationsWithCategory!`](API-Object#nominationswithcategory)
> An NominationsWithCategory node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: NominationsWithCategory 4 out of 312

[Return to Top](#connections-and-edges)


## OpeningWeekendBoxOfficeGrossConnection
### Fields
- edges: [`[OpeningWeekendBoxOfficeGrossEdge!]!`](API-Object-Connection#openingweekendboxofficegrossedge)
> Pages of opening weekend box office grosses
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## OpeningWeekendBoxOfficeGrossEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`OpeningWeekendGross!`](API-Object#openingweekendgross)
> An opening weekend box office gross node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: opening weekend box office gross 4 out of 31

[Return to Top](#connections-and-edges)


## PageInfo
### Fields
- endCursor: [`ID`](API-SCALAR#builtin-graphql-scalars)
> When paginating forwards, the cursor to continue
- hasNextPage: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- hasPreviousPage: [`Boolean!`](API-SCALAR#builtin-graphql-scalars)
- startCursor: [`ID`](API-SCALAR#builtin-graphql-scalars)
> When paginating backwards, the cursor to continue

[Return to Top](#connections-and-edges)


## ParentsGuideConnection
> Pagination for parents guide items
### Fields
- edges: [`[ParentsGuideEdge!]!`](API-Object-Connection#parentsguideedge)
> Pages of parents guides
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ParentsGuideEdge
> Page of parents guide items
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ParentsGuideItem!`](API-Object#parentsguideitem)
> A parents guide item
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Parents Guide 4 out of 312

[Return to Top](#connections-and-edges)


## PersonalizedSuggestedVideosConnection
### Fields
- edges: [`[PersonalizedSuggestedVideosEdge!]!`](API-Object-Connection#personalizedsuggestedvideosedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## PersonalizedSuggestedVideosEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Video!`](API-Object#video)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## PlotConnection
> Pagination for plot types which always has a known total number of edges.
### Fields
- edges: [`[PlotEdge!]!`](API-Object-Connection#plotedge)
> Pages of plots
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`PlotRestriction`](API-Object#plotrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## PlotEdge
> Page of plots
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Plot!`](API-Object#plot)
> A plot node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Plot 4 out of 31

[Return to Top](#connections-and-edges)


## PollAdminActivityConnection
### Fields
- edges: [`[PollAdminActivityEdge!]!`](API-Object-Connection#polladminactivityedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## PollAdminActivityEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`PollAdminActivity!`](API-Object#polladminactivity)

[Return to Top](#connections-and-edges)


## PollAnswerEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`PollAnswer!`](API-Object#pollanswer)

[Return to Top](#connections-and-edges)


## PollAnswersConnection
### Fields
- edges: [`[PollAnswerEdge!]!`](API-Object-Connection#pollansweredge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## PollEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Poll!`](API-Object#poll)

[Return to Top](#connections-and-edges)


## PollVoteConnection
### Fields
- edges: [`[PollVoteEdge!]!`](API-Object-Connection#pollvoteedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## PollVoteEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`PollVote!`](API-Object#pollvote)

[Return to Top](#connections-and-edges)


## PollsConnection
> Total will vend total polls returned instead of the absolute total number of polls.
> PageInfo fields are accurate and will provide information on subsequent pagination requests.
### Fields
- edges: [`[PollEdge!]!`](API-Object-Connection#polledge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ProductionDatesConnection
> Pagination for ProductionDates types which always has a known total number of edges.
### Fields
- edges: [`[ProductionDatesEdge!]!`](API-Object-Connection#productiondatesedge)
> Pages of ProductionDates
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## ProductionDatesEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`ProductionDate!`](API-Object#productiondate)
> A ProductionDate node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: ProductionDates 4 out of 31

[Return to Top](#connections-and-edges)


## PublicityListingConnection
> Pagination for Publicity Listing types which always has a known total number of edges.
### Fields
- edges: [`[PublicityListingEdge!]!`](API-Object-Connection#publicitylistingedge)
> Pages of publicityListings
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## PublicityListingEdge
> Page of publicityListings
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`PublicityListingType!`](API-Object#publicitylistingtype)
> A PublicityListing node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: PublicityListing 4 out of 312

[Return to Top](#connections-and-edges)


## RankedLifetimeBoxOfficeGrossConnection
### Fields
- edges: [`[RankedLifetimeBoxOfficeGrossEdge!]!`](API-Object-Connection#rankedlifetimeboxofficegrossedge)
> Pages of ranked lifetime box office grosses
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## RankedLifetimeBoxOfficeGrossEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`RankedLifetimeBoxOfficeGross!`](API-Object#rankedlifetimeboxofficegross)
> An ranked lifetime box office gross node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: ranked lifetime box office gross 4 out of 31

[Return to Top](#connections-and-edges)


## RatingsConnection
### Fields
- edges: [`[RatingsEdge!]!`](API-Object-Connection#ratingsedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## RatingsEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`RatingsResult!`](API-Object#ratingsresult)

[Return to Top](#connections-and-edges)


## RecentlyViewedConnection
### Fields
- edges: [`[RecentlyViewedEdge!]!`](API-Object-Connection#recentlyviewededge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- refTag: [`RefTag`](API-Object#reftag)

[Return to Top](#connections-and-edges)


## RecentlyViewedEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`RecentlyViewedItem!`](API-Object#recentlyvieweditem)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ReleaseDateConnection
### Fields
- edges: [`[ReleaseDateEdge!]!`](API-Object-Connection#releasedateedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ReleaseDateEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ReleaseDate!`](API-Object#releasedate)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## ReviewEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Review!`](API-Object#review)

[Return to Top](#connections-and-edges)


## ReviewsConnection
### Fields
- edges: [`[ReviewEdge!]!`](API-Object-Connection#reviewedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## RuntimeConnection
> Pagination for Runtime types which always has a known total number of edges.
### Fields
- edges: [`[RuntimeEdge!]!`](API-Object-Connection#runtimeedge)
> Pages of Runtime
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## RuntimeEdge
> Page of Runtime
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Runtime!`](API-Object#runtime)
> A Runtime node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Runtime 4 out of 31

[Return to Top](#connections-and-edges)


## SalaryConnection
> Pagination for Salary
### Fields
- edges: [`[SalaryEdge!]!`](API-Object-Connection#salaryedge)
> Pages of Salary
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## SalaryEdge
> Page of Salary
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Salary!`](API-Object#salary)
> Details of the person's salaries
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Salary 4 out of 31

[Return to Top](#connections-and-edges)


## SavedSearchFiltersConnection
> Pagination for SavedSearchFilters.
### Fields
- edges: [`[SavedSearchFiltersEdge!]!`](API-Object-Connection#savedsearchfiltersedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SavedSearchFiltersEdge
> Item in a page of saved search filters results.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SavedSearchFilter!`](API-Object-Filter#savedsearchfilter)
> Saved search filters node

[Return to Top](#connections-and-edges)


## SelfVerifiedAwardConnection
### Fields
- edges: [`[SelfVerifiedAwardEdge!]!`](API-Object-Connection#selfverifiedawardedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedAwardEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedAward!`](API-Object#selfverifiedaward)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedEducationConnection
### Fields
- edges: [`[SelfVerifiedEducationEdge!]!`](API-Object-Connection#selfverifiededucationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedEducationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedEducation!`](API-Object#selfverifiededucation)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedNameAwardConnection
### Fields
- edges: [`[SelfVerifiedNameAwardEdge!]!`](API-Object-Connection#selfverifiednameawardedge)
> A page of awards
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of awards

[Return to Top](#connections-and-edges)


## SelfVerifiedNameAwardEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedNameAward!`](API-Object#selfverifiednameaward)
> A single award node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> 1-based position of the node in this context

[Return to Top](#connections-and-edges)


## SelfVerifiedNameCreditConnection
### Fields
- edges: [`[SelfVerifiedNameCreditEdge!]!`](API-Object-Connection#selfverifiednamecreditedge)
> A page of credits
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of credits

[Return to Top](#connections-and-edges)


## SelfVerifiedNameCreditEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedNameCredit!`](API-Object#selfverifiednamecredit)
> A single credit node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> 1-based position of the node in this context

[Return to Top](#connections-and-edges)


## SelfVerifiedNameEducationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedNameEducation`](API-Object#selfverifiednameeducation)
> A single education item node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> 1-based position of the node in this context

[Return to Top](#connections-and-edges)


## SelfVerifiedNameEducationalHistoryConnection
### Fields
- edges: [`[SelfVerifiedNameEducationEdge!]!`](API-Object-Connection#selfverifiednameeducationedge)
> A page of education items
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of education items

[Return to Top](#connections-and-edges)


## SelfVerifiedNameReferenceConnection
### Fields
- edges: [`[SelfVerifiedNameReferenceEdge!]!`](API-Object-Connection#selfverifiednamereferenceedge)
> A page of references
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of references

[Return to Top](#connections-and-edges)


## SelfVerifiedNameReferenceEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedNameReference!`](API-Object#selfverifiednamereference)
> A single reference node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> 1-based position of this node in this context

[Return to Top](#connections-and-edges)


## SelfVerifiedNameTrainingConnection
### Fields
- edges: [`[SelfVerifiedNameTrainingEdge!]!`](API-Object-Connection#selfverifiednametrainingedge)
> A page of trainings
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of trainings

[Return to Top](#connections-and-edges)


## SelfVerifiedNameTrainingEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedNameTraining`](API-Object#selfverifiednametraining)
> A single training node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> 1-based position of the node in this context

[Return to Top](#connections-and-edges)


## SelfVerifiedReferenceConnection
### Fields
- edges: [`[SelfVerifiedReferenceEdge!]!`](API-Object-Connection#selfverifiedreferenceedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedReferenceEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedReference!`](API-Object#selfverifiedreference)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedResumeCustomSectionConnection
### Fields
- edges: [`[SelfVerifiedResumeCustomSectionEdge!]!`](API-Object-Connection#selfverifiedresumecustomsectionedge)
> A page of customer sections
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of resume custom sections

[Return to Top](#connections-and-edges)


## SelfVerifiedResumeCustomSectionEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedResumeCustomSection!`](API-Object#selfverifiedresumecustomsection)
> A single custom section node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> 1-based position of this node in this context

[Return to Top](#connections-and-edges)


## SelfVerifiedTrainingConnection
### Fields
- edges: [`[SelfVerifiedTrainingEdge!]!`](API-Object-Connection#selfverifiedtrainingedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SelfVerifiedTrainingEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SelfVerifiedTraining!`](API-Object#selfverifiedtraining)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SharedNameEdge
> Page of Name that have a 2 degree connection with the input and parent names
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`SharedNameItem!`](API-Object#sharednameitem)
> A shared name Item with related info
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: SharedTitleEdge 2 out of 10

[Return to Top](#connections-and-edges)


## SharedNamesConnection
### Fields
- edges: [`[SharedNameEdge!]!`](API-Object-Connection#sharednameedge)
> Pages of Names that have a 2 degree connection with the input and parent nmconsts
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of shared names

[Return to Top](#connections-and-edges)


## SharedTitleEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID of the shared title
- node: [`SharedTitle!`](API-Object#sharedtitle)
> A shared Title node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: SharedTitleEdge 2 out of 10

[Return to Top](#connections-and-edges)


## SharedTitlesConnection
### Fields
- edges: [`[SharedTitleEdge!]!`](API-Object-Connection#sharedtitleedge)
> Pages of shared titles between the input and the parent name
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of shared titles

[Return to Top](#connections-and-edges)


## ShowtimesTitleConnection
### Fields
- edges: [`[ShowtimesTitleEdge!]!`](API-Object-Connection#showtimestitleedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## ShowtimesTitleEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## SoundtrackConnection
> Pagination for soundtrack items which always has a known total number of edges.
### Fields
- edges: [`[SoundtrackEdge!]!`](API-Object-Connection#soundtrackedge)
> Pages of tracks
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`SoundtrackRestriction`](API-Object#soundtrackrestriction)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## SoundtrackEdge
> Page of Tracks
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Track!`](API-Object#track)
> A Track node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the Track in this context, eg: Track 6 out of 11

[Return to Top](#connections-and-edges)


## StreamingTitleConnection
### Fields
- edges: [`[StreamingTitleEdge!]!`](API-Object-Connection#streamingtitleedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## StreamingTitleEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`StreamingTitle!`](API-Object#streamingtitle)

[Return to Top](#connections-and-edges)


## SuggestionSearchConnection
### Fields
- edges: [`[SuggestionSearchEdge!]!`](API-Object-Connection#suggestionsearchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## SuggestionSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`SuggestionSearchItem!`](API-Object#suggestionsearchitem)

[Return to Top](#connections-and-edges)


## TaglineConnection
> Pagination for tagline types which always has a known total number of edges.
### Fields
- edges: [`[TaglineEdge!]!`](API-Object-Connection#taglineedge)
> Pages of taglines
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TaglineEdge
> Page of taglines
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Tagline!`](API-Object#tagline)
> A Tagline node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Tagline 4 out of 46

[Return to Top](#connections-and-edges)


## TitleChartRankingsConnection
### Fields
- edges: [`[TitleChartRankingsEdge!]!`](API-Object-Connection#titlechartrankingsedge)
- metadata: [`TitleChartMetadata!`](API-Object#titlechartmetadata)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TitleChartRankingsEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TitleChartRankingsNode!`](API-Object-Connection#titlechartrankingsnode)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TitleChartRankingsNode
### Fields
- chartRating: [`Float!`](API-SCALAR#builtin-graphql-scalars)
> Rating for title that appears on the chart that may be different from ratings on other properties
> See for details: https://w.amazon.com/bin/view/IMDb/Ratings/Build/Logic/
- chartVoteCount: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Count of votes used in determining chart rating for title
- item: [`Title!`](API-Object#title)

[Return to Top](#connections-and-edges)


## TitleCinemaShowtimesByScreeningTypeConnection
> Connection type for paginated cinema showtimes by screening type results.
### Fields
- edges: [`[TitleCinemaShowtimesByScreeningTypeEdge!]!`](API-Object-Connection#titlecinemashowtimesbyscreeningtypeedge)
> Edges of TitleCinemaShowtimesByScreeningType.
- fallback: [`TitleCinemaShowtimesFallbackResult`](API-Object#titlecinemashowtimesfallbackresult)
> Contains information about the fallback results when no showtimes were found in the original response.
> Only populated when fallback is provided as an input and fallback results were found.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Pagination information.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set.

[Return to Top](#connections-and-edges)


## TitleCinemaShowtimesByScreeningTypeEdge
> Edge type for cinema showtimes by screening type for a given title in a paginated result.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor for pagination.
- node: [`TitleCinemaShowtimesByScreeningType!`](API-Object#titlecinemashowtimesbyscreeningtype)
> Cinema showtime information for the title.
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of this edge in the result set.

[Return to Top](#connections-and-edges)


## TitleConnection
> Title connection details
### Fields
- associatedTitle: [`Title!`](API-Object#title)
> The other title in this connection
- category: [`TitleConnectionCategory!`](API-Object#titleconnectioncategory)
> The category of this connection
- description: [`Markdown`](API-Object#markdown)
> A description of how these two titles are connected, can contain markdown links to other names and titles

[Return to Top](#connections-and-edges)


## TitleConnectionConnection
> Pagination for title connection which always has a known total number of edges.
### Fields
- edges: [`[TitleConnectionEdge!]!`](API-Object-Connection#titleconnectionedge)
> Pages of title connections
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TitleConnectionEdge
> Page of title connection
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`TitleConnection!`](API-Object-Connection#titleconnection)
> A TitleConnection node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: TitleConnection 3 out of 340

[Return to Top](#connections-and-edges)


## TitleFacetConnection
> Pagination for title facets
### Fields
- edges: [`[TitleFacetEdge!]!`](API-Object-Connection#titlefacetedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Provides information on the total number of titles you could filter on

[Return to Top](#connections-and-edges)


## TitleFacetEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> How many items are associated with this title node

[Return to Top](#connections-and-edges)


## TitleGenreRecommendationConnection
### Fields
- edges: [`[TitleGenreRecommendationEdge!]!`](API-Object-Connection#titlegenrerecommendationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TitleGenreRecommendationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)

[Return to Top](#connections-and-edges)


## TitleKeywordConnection
> Pagination for keywords which always has a known total number of edges.
### Fields
- edges: [`[TitleKeywordEdge!]!`](API-Object-Connection#titlekeywordedge)
> Pages of keywords
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TitleKeywordEdge
> Page of keywords
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`TitleKeyword!`](API-Object#titlekeyword)
> A TitleKeyword node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: TitleKeyword 3 out of 340

[Return to Top](#connections-and-edges)


## TitleListItemSearchConnection
### Fields
- edges: [`[TitleListItemSearchEdge!]!`](API-Object-Connection#titlelistitemsearchedge)
- facet: [`[SearchFacet]`](API-Object#searchfacet)
- myRatedCount: [`Int`](API-SCALAR#builtin-graphql-scalars)
> The number of titles in the filtered list that a customer has rated.
> Cutomer Id is required for this field or an authentication error will be thrown.
- myRatedPercentage: [`LocalizedString`](API-Object#localizedstring)
> The percentage of titles in the filtered list that a customer has rated.  We round the percentage
> to the nearest integer but we may change the precision depending on Product's requirement update.
> Customer Id is required for this field or an authentication error will be thrown.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TitleListItemSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`ListItemSearchNode!`](API-Object-Connection#listitemsearchnode)
- title: [`Title!`](API-Object#title)

[Return to Top](#connections-and-edges)


## TitleQuoteConnection
> Pagination for Quote types which always has a known total number of edges.
### Fields
- edges: [`[TitleQuoteEdge!]!`](API-Object-Connection#titlequoteedge)
> Pages of Quotes
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TitleQuoteEdge
> Page of Quotes
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`TitleQuote!`](API-Object#titlequote)
> A Quote node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Quote 3 out of 27

[Return to Top](#connections-and-edges)


## TitleRecommendationConnection
### Fields
- edges: [`[TitleRecommendationEdge!]!`](API-Object-Connection#titlerecommendationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TitleRecommendationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TitleRecommendation!`](API-Object#titlerecommendation)

[Return to Top](#connections-and-edges)


## TitleSearchConnection
### Fields
- edges: [`[TitleSearchEdge!]!`](API-Object-Connection#titlesearchedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TitleSearchEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)

[Return to Top](#connections-and-edges)


## TitleTrackRecommendationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID of the title track recommendation
- node: [`Title!`](API-Object#title)
> A title track recommendation node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, e.g. TitleTrackRecommendationEdge 2 out of 10

[Return to Top](#connections-and-edges)


## TitleTrackRecommendationsConnection
### Fields
- edges: [`[TitleTrackRecommendationEdge!]!`](API-Object-Connection#titletrackrecommendationedge)
> Page of title track recommendations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of title track recommendations

[Return to Top](#connections-and-edges)


## TitleWatchlistRecommendationConnection
### Fields
- edges: [`[TitleWatchlistRecommendationEdge!]!`](API-Object-Connection#titlewatchlistrecommendationedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- refTag: [`String!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TitleWatchlistRecommendationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TitleWatchlistRecommendation!`](API-Object#titlewatchlistrecommendation)

[Return to Top](#connections-and-edges)


## TopGrossingReleasesConnection
### Fields
- displayableBoxOfficeArea: [`BoxOfficeAreaType`](API-Object#boxofficeareatype)
> Displayable Box Office area
- edges: [`[TopGrossingReleasesEdge!]!`](API-Object-Connection#topgrossingreleasesedge)
> Pages of top grossing releases
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- timeWindowEndDate: [`Date!`](API-Scalar#date)
> End date of the specified timeWindow
- timeWindowStartDate: [`Date!`](API-Scalar#date)
> Start date of the specified timeWindow
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TopGrossingReleasesEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`TopGrossingReleasesNode!`](API-Object-Connection#topgrossingreleasesnode)
> A top grossing release
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the release in this context, eg: top grossing release 2 out of 10

[Return to Top](#connections-and-edges)


## TopGrossingReleasesNode
### Fields
- gross: [`BoxOfficeGross!`](API-Object#boxofficegross)
> Gross of the release according to the specified filter
- release: [`BoxOfficeRelease!`](API-Object#boxofficerelease)
> Top Grossing Release

[Return to Top](#connections-and-edges)


## TopPicksConnection
### Fields
- edges: [`[TopPicksEdge!]!`](API-Object-Connection#toppicksedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- refTag: [`RefTag`](API-Object#reftag)

[Return to Top](#connections-and-edges)


## TopPicksEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TrackedNameEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID of the tracked name
- node: [`Name!`](API-Object#name)
> A tracked name node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, e.g. TrackedNameEdge 2 out of 10

[Return to Top](#connections-and-edges)


## TrackedNamesConnection
### Fields
- edges: [`[TrackedNameEdge!]!`](API-Object-Connection#trackednameedge)
> Page of tracked names
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of tracked names

[Return to Top](#connections-and-edges)


## TrackedTitleEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID of the tracked title
- node: [`Title!`](API-Object#title)
> A tracked title node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, e.g. TrackedTitleEdge 2 out of 10

[Return to Top](#connections-and-edges)


## TrackedTitlesConnection
### Fields
- edges: [`[TrackedTitleEdge!]!`](API-Object-Connection#trackedtitleedge)
> Page of tracked titles
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of tracked titles

[Return to Top](#connections-and-edges)


## TrademarkConnection
> Pagination for Trademarks which always has a known total number of edges.
### Fields
- edges: [`[TrademarkEdge!]!`](API-Object-Connection#trademarkedge)
> Pages of Trademarks
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TrademarkEdge
> Page of Trademarks
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`Trademark!`](API-Object#trademark)
> Details of the person's trademark
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Trademark 4 out of 31

[Return to Top](#connections-and-edges)


## TrendingNameConnection
### Fields
- edges: [`[TrendingNameEdge!]!`](API-Object-Connection#trendingnameedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TrendingNameEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TrendingNameNode!`](API-Object-Connection#trendingnamenode)

[Return to Top](#connections-and-edges)


## TrendingNameNode
### Fields
- item: [`Name!`](API-Object#name)
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- weightRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TrendingTitleConnection
> Trending schema
### Fields
- edges: [`[TrendingTitleEdge!]!`](API-Object-Connection#trendingtitleedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TrendingTitleEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TrendingTitleNode!`](API-Object-Connection#trendingtitlenode)

[Return to Top](#connections-and-edges)


## TrendingTitleNode
### Fields
- item: [`Title!`](API-Object#title)
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- weightRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TrendingVideoConnection
### Fields
- edges: [`[TrendingVideoEdge!]!`](API-Object-Connection#trendingvideoedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## TrendingVideoEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TrendingVideoNode!`](API-Object-Connection#trendingvideonode)

[Return to Top](#connections-and-edges)


## TrendingVideoNode
### Fields
- item: [`Video!`](API-Object#video)
- rank: [`Int!`](API-SCALAR#builtin-graphql-scalars)
- weightRank: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## TriviaConnection
> Pagination for Trivia types which always has a known total number of edges.
### Fields
- edges: [`[TriviaEdge!]!`](API-Object-Connection#triviaedge)
> Pages of Trivia
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page
- restriction: [`TriviaRestriction`](API-Object#triviarestriction)
> Details of any applied restriction
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## TriviaEdge
> Page of Trivia
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID
- node: [`TitleTrivia!`](API-Object#titletrivia)
> A Trivia node
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of the node in this context, eg: Trivia 4 out of 31

[Return to Top](#connections-and-edges)


## UserInterestsConnection
### Fields
- edges: [`[InterestEdge!]!`](API-Object-Connection#interestedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> The total number of objects in this set

[Return to Top](#connections-and-edges)


## UserNotificationConnection
> Pagination for notifications, which always has a known total number of edges.
### Fields
- edges: [`[UserNotificationEdge!]!`](API-Object-Connection#usernotificationedge)
> A page of notifications.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Details of the page.
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of notifications in the entire set.

[Return to Top](#connections-and-edges)


## UserNotificationEdge
> Item in a page of notifications.
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
> Cursor ID.
- node: [`UserNotification!`](API-Object#usernotification)
> A notification node.
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Position of this item in this context.

[Return to Top](#connections-and-edges)


## VideoConnection
### Fields
- edges: [`[VideoEdge!]!`](API-Object-Connection#videoedge)
> List of videos
- facets: [`VideoFacets`](API-Object#videofacets)
> Indicates the possible video facets available for filtering on.
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Additional information useful for pagination
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of videos that fit the selection criteria.

[Return to Top](#connections-and-edges)


## VideoEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Video!`](API-Object#video)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## VideoNameRelationConnection
### Fields
- edges: [`[VideoNameRelationEdge!]!`](API-Object-Connection#videonamerelationedge)
> List of name relations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Additional information useful for pagination
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of names related to this video

[Return to Top](#connections-and-edges)


## VideoNameRelationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Name!`](API-Object#name)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## VideoRecommendationsConnection
### Fields
- edges: [`[VideoRecommendationsItemsEdge!]!`](API-Object-Connection#videorecommendationsitemsedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## VideoRecommendationsItemsEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`VideoRecommendationsItem!`](API-Object#videorecommendationsitem)

[Return to Top](#connections-and-edges)


## VideoTitleRelationConnection
### Fields
- edges: [`[VideoTitleRelationEdge!]!`](API-Object-Connection#videotitlerelationedge)
> List of title relations
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
> Additional information useful for pagination
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of names related to this video

[Return to Top](#connections-and-edges)


## VideoTitleRelationEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`Title!`](API-Object#title)
- position: [`Int!`](API-SCALAR#builtin-graphql-scalars)

[Return to Top](#connections-and-edges)


## VideoTypesConnection
> Pagination for videos by type, page info is intended for use with the related videos field
### Fields
- edges: [`[VideoEdge!]!`](API-Object-Connection#videoedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of objects in the entire set

[Return to Top](#connections-and-edges)


## WatchProviderConnection
### Fields
- edges: [`[WatchProviderEdge!]!`](API-Object-Connection#watchprovideredge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)

[Return to Top](#connections-and-edges)


## WatchProviderEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`WatchProvider!`](API-Object#watchprovider)

[Return to Top](#connections-and-edges)


## WatchedTitleEdge
### Fields
- cursor: [`ID!`](API-SCALAR#builtin-graphql-scalars)
- node: [`TitleWatchedStatus!`](API-Object#titlewatchedstatus)

[Return to Top](#connections-and-edges)


## WatchedTitlesConnection
### Fields
- edges: [`[WatchedTitleEdge!]!`](API-Object-Connection#watchedtitleedge)
- pageInfo: [`PageInfo!`](API-Object-Connection#pageinfo)
- total: [`Int!`](API-SCALAR#builtin-graphql-scalars)
> Total number of the titles this customer has watched.

[Return to Top](#connections-and-edges)
