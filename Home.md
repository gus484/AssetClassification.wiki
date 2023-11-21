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

## Steps to add a translation
* necessary files to translate
  * create new directory under mappings\translations\xx => language code
  * xx_region_names.json => translated region names (report)
  * xx_translation.json => translations for the generated report and GUI
* needed program code changes
  * add language to list (main.py)
  * add language to parse_args check (ac.py)