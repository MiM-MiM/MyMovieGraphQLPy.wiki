# Builtin GraphQL Scalars
- Boolean
- Float
- Int
- String
- ID

# Custom Scalars
IMDb defined scalars, strings of a specific format.

> A name identifier for a given action link in a CTA. This value is only unique within a list of action links.
> It is not globally unique.

## ActionLinkName

[Return to Top](#builtin-graphql-scalars)


> A date string in the ISO-8601 format: https://www.iso.org/iso-8601-date-and-time-format.html

## Date

[Return to Top](#builtin-graphql-scalars)


> A datetime string in the ISO-8601 format: https://www.iso.org/iso-8601-date-and-time-format.html
> (e.g. 2020-05-11T18:15:55Z)

## DateTime

[Return to Top](#builtin-graphql-scalars)


> A BCP-47 String with the primary language in ISO 639-1 followed by
> a dash and ISO 3166-1 or UN M.49 code (e.g en-US es-419 fr-FR)
> 
> https://en.wikipedia.org/wiki/ISO_639-1
> https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2
> https://en.wikipedia.org/wiki/UN_M.49

## Language

[Return to Top](#builtin-graphql-scalars)


> A decimal used for a latitude or longitude degree value. If more granular location data is given than one hundredth of a degree, the request will be rejected.

## LocationDecimal

[Return to Top](#builtin-graphql-scalars)


> A month and day string in the ISO-8601 format, for example '--06-19'

## MonthDay

[Return to Top](#builtin-graphql-scalars)


> An identifier for a given result of a CTA. This value is only unique within the CTA. It is not globally unique.
> When provided as a resultOverride, the value must match a resultId for one of the results of the requested CTA.
> Otherwise it will be ignored and the evaluated result for the CTA will be returned.
> If it does match to a result, the back-end conditional logic is skipped and the matching result is returned.
> If the CTA supports a "do not display" result, the resultId to use for override will be "DoNotDisplayResult".
> Result override should be used for testing purposes only.

## ResultID

[Return to Top](#builtin-graphql-scalars)


> The type to represent a URL for some resource. Format is as follows:
> 
> scheme:\[userinfo\@\]host\[:port\]path\[?query\]\[#fragment\]
> 
> https://en.wikipedia.org/wiki/URL

## URL

[Return to Top](#builtin-graphql-scalars)


