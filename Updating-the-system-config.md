The system config codifies various elements of the system that could conceivably change.

Specifically, it is a yaml file that controls the following:
- The Genders/Groups that the system will use for split events
- The Years that will be iterated through for events
- The Actual events
- The Scoring system.

The syntax looks like this underneath

```yaml
version: 2025 # This needs to be changed for the events to be redeployed

years:
  - id: y9 # The system id, this should be short but descriptive and is the id of the year in the db/frontend
    name: Year 9 # The "friendly" name for the year. Displayed to the user

forms:
  - id: w # Internal id of the form, used in the same places as the year.id
    name: Winston # The friendly name of the form. Displayed to the user
    colour: lightgreen # This is a string that can be anything a browser can render, this is the colour displayed to the user

events:
  - id: 60m # id of the event
    name: 60m # Friendly name of the event
    applicable_years: # An object that can filter down the years the event will be created for
      type: all # The type of filter ("all", "include", "exclude")
    applicable_genders: # An object that can filter down the groups the event will be created for
      type: exclude # The type of filter ("all", "include", "exclude")
      ids: ["mixed"] # The group id's to include/exclude

scores:
  - name: "Nothing" # The name of the score type, displayed to the user
    value: 0 # The underlying value of what the score is worth
    default: true # Whether it is the default selection for a blank score field
```

Any filter supports all 3 types of filter and the ids column if you are using the exclude/include type