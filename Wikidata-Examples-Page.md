# My first example
* This is a query that queries US presidents with birthplace label
```
SELECT ?president ?presidentLabel ?birthplaceLabel WHERE {
  ?president wdt:P31 wd:Q5;  # Get only humans
             wdt:P39 wd:Q11696;  # Who held the position of U.S. President
             wdt:P19 ?birthplace.  # Get their birthplace
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
```

# Second example
* This query gets people with occupations(P106) composer(Q36834), musician(Q639669) and pianist(Q486748) and educated at(P69) Leipzig Univerity(Q154804). The results objects should have all three of the occupations. Therefore the queries are combined with AND relation. 

```
SELECT ?item ?itemLabel
WHERE
{
  ?item wdt:P106 wd:Q36834,
                 wd:Q639669,
                 wd:Q486748;
        wdt:P69 wd:Q154804.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
```

# Third example
* This query gets female cats and pictures of them.
```
SELECT ?item ?itemLabel ?pic
WHERE
{
  ?item wdt:P31 wd:Q146;
        wdt:P21 wd:Q43445;
        wdt:P18 ?pic.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
```

# Fourth example

* This query get instances(P31) of automobile model(Q3231690) where manufacturer(P176) is Porsche(Q40993). Lists with labels and images of the result.
```
SELECT ?item ?itemLabel ?pic WHERE {
  ?item wdt:P31 wd:Q3231690;
        wdt:P176 wd:Q40993;
        wdt:P18 ?pic.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
```