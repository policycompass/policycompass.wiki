
**Service Identifier:** GET / rating/<entity type>/<entity id>  

**Resources:**	GET / rating /<entity type>/<entity id> – Get all the ratings / votes of an entity of a specific id  

<entity type> can be “visualization”,”metric”,”fuzzymap”  

**Examples:** / rating /visualization/12 – Lists all ratings for visualization with id 15 (paginated)  

`{`
  `“count”: 13,`
  `“sort”: “dateModified desc”,`
  `“results: [`
    `{`
      `“id”: 26263,`
      `“rating value”: “4”,`
      `...`
    `},`
    `...`
   `] `
`}`  


**Service Identifier:** GET / rating /<rating id>  

**Resources:** GET / rating /<rating id>– Display all available metadata for a rating with a specific id  

**Examples:** / rating  /15 – Display all available metadata for the rating with id 15  

`{`
  `“results: [`
    `{`
      `“id”: 15,`
      `“rating value”: “3”,`
      `“entity type”: “fuzzymap”,`
      `...`
    `},`
    `...`
   `] `
`}`



