## Add a custom region mapping
* the json files are located in mapping/region
  * the name of the file will be used for region mapping select box of the app
* the key represents the group name and is shown in the report
* the values are the ISO country codes which will be translate in country names
  * the region codes are defined in: mappings/en_region_names.json

Example:
`
{"Europa": [
    "DEU",
    "SWE"
  ],
  "Nordamerika": {
    "US": [
      "USA"
    ],
    "CAN": [
      "CAN"
    ]
  }}
`