# My first example
* This is a query that queries US presidents with birthplace label
`SELECT ?president ?presidentLabel ?birthplaceLabel WHERE {`
  `?president wdt:P31 wd:Q5;  # Get only humans`
             `wdt:P39 wd:Q11696;  # Who held the position of U.S. President`
             `wdt:P19 ?birthplace.  # Get their birthplace`
  `SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }`
`}`