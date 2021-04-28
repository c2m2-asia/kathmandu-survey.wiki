## Download
#### `POST /api/v1/download/`

##### Parameters:
`"area_of_interest": "businesses" or "workforce"` <br />
`"type": "Impact" or "Need" or "Outlook" or "Preparedness"` <br />
`"survey_question": ""` <br />

##### Sample response:
```
{
  "message": "Successfully fetched",
  "code": 200,
  "csv_link": "_____.csv"
}
```
## Stories
#### `GET /api/v1/stories/`

##### Parameters:
`limit: 20` <br />
`page_number: 1`

##### Sample response:
```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "id": "",
      "category": "economy",
      "title": "",
      "writer": "",
      "created_at": "",
      "image": "",
      "article" : "",
    },
    {
      "id": "",
      "category": "social",
      "title": "",
      "writer": "",
      "created_at": "",
      "image": "",
      "article" : "",
    }
  ]
}
```
#### `GET /api/v1/stories/{id}`

##### Sample response:
```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": {
    "title": "",
    "writer": "",
    "created_at": "",
    "image": "",
    "image_caption": "",
    "article": ""
  }
}
```

## Visualization
#### `GET /api/v1/viz/heatmap/businesses` 

##### Sample response

```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "research_area": "Impact/Need/Outlook",
      "highlights": {
        "revenue_category": "10% of businesses had revenue for 2020 below 25% of 2019",
        "employment_category": "78% businesses’ employment was affected."
      },
      "distribution": {
        "revenue_category": [
          {
            "label": "None or insignificant impact",
            "total": "",
            "perc_of_total": ""
          },
          {
            "label": "Revenue for 2020 was below 25% of 2019",
            "total": "",
            "perc_of_total": ""
          },
          {
            "label": "Revenue for 2020 was between 25% to 50% of 2019",
            "total": "",
            "perc_of_total": ""
          },
          {
            "label": "Revenue for 2020 was between 50% to 75% of 2019",
            "total": "",
            "perc_of_total": ""
          }
        ],
        "employment_category": [
          {
            "label": "",
            "total": "",
            "perc_of_total": ""
          },
          {
            "label": "",
            "total": "",
            "perc_of_total": ""
          }
        ]
      }
    }
  ]
}
```

#### `GET /api/v1/viz/heatmap/workforce` 

##### Sample response

```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "research_area": "Impact/Need/Outlook",
      "highlights": {
        "migration_category": "10% नेपाली पर्यटन श्रमिकले कोभिड-१९ को कारणले आफु बस्दै आएको ठाउँ परिवर्तन गर्नुपर्यो",
        "employment_category": " "
      },
      "distribution": {
        "migration_category": [
          {
            "label": " ",
            "total": "",
            "perc_of_total": ""
          },
          {
            "label": " ",
            "total": "",
            "perc_of_total": ""
          }
        ]
      }
    }
  ]
}
```

#### `GET /api/v1/data/distributions?survey=workers&var_group=impact&dimension=gender`

##### Parameters and values:
1. `survey` can take the following values: `workers`, `businesses`
2. `var_group` can take the following values: `impact`, `preparednes`, <add more here>
3. `dimension` can take the following values: `gender`, `edu_levl`, <add more here>


##### Notes
This was previously `/viz/workers/univariate`.

##### Sample response
```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      variable: "b_has_loan",
      title_en: "Do you have any outstanding loans", // maybe not needed if metadata available
      title_ne: "", // maybe not needed if metadata available
      dist: [
         {
            "label_ne": "",
            "label_en": "Yes",
            "total": "",
            "perc_of_total": ""
        },
                 {
            "label_ne": "",
            "label_en": "No",
            "total": "",
            "perc_of_total": ""
        }
      ]
    }, {
      variable: "i_lost_job",
      title_en: "Did you lose your job during the pandemic?", // maybe not needed if metadata available
      title_ne: "", // maybe not needed if metadata available
      dist: [
         {
            "label_ne": "",
            "label_en": "Yes",
            "total": "",
            "perc_of_total": ""
        },
                 {
            "label_ne": "",
            "label_en": "No",
            "total": "",
            "perc_of_total": ""
        },
      ]
    }
  ]
}
```

#### `GET /api/v1/data/relationships?survey=workers&var_group=impact&dimension=gender`

##### Parameters and values:
1. `survey` can take the following values: `workers`, `businesses`
2. `var_group` can take the following values: `impact`, `preparednes`, <add more here>
3. `dimension` can take the following values: `gender`, `edu_levl`, <add more here>


##### Notes
This was previously `/viz/workers/bivariate`.

##### Sample response
```
{
  message: "Successfully fetched",
  code: 200,
  data: {
    univariate: [
      {
        variable: "m_gender",
        varable_label_en: "Do you have any outstanding loans", // maybe not needed if metadata available
        variable_label_ne: "",
        dist: [
          {
            label_ne: "",
            label_en: "Male",
            total: "",
            perc_of_total: "",
          },
          {
            label_ne: "",
            label_en: "Female",
            total: "",
            perc_of_total: "",
          },
          {
            label_ne: "",
            label_en: "Third gendder",
            total: "",
            perc_of_total: "",
          },
        ],
      },
    ],
    bivariate: [
      {
        X_variable: "m_gender",
        y_variable: "i_took_loan",
        title_en: "",
        title_ne: "",
        chart_data: [
          {
            x_label_ne: "",
            x_label_en: "Male",
            y_label_ne: "",
            y_label_en: "Yes, took loan",
            total: "",
            perc_of_total: "",
          },
          {
            x_label_ne: "",
            x_label_en: "Female",
            y_label_ne: "",
            y_label_en: "Yes, took loan",
            total: "",
            perc_of_total: "",
          },
        ],
      },
      {
        X_variable: "m_gender",
        y_variable: "i_sold_assets",
        title_en: "",
        title_ne: "",
        chart_data: [
          {
            x_label_ne: "",
            x_label_en: "Male",
            y_label_ne: "",
            y_label_en: "Yes, sold assets",
            total: "",
            perc_of_total: "",
          },
          {
            x_label_ne: "",
            x_label_en: "Female",
            y_label_ne: "",
            y_label_en: "Yes, sold assets",
            total: "",
            perc_of_total: "",
          },
        ],
      },
    ],
  },
};

```