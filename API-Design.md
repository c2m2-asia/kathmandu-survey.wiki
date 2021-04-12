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
      "published date": "",
      "image": "",
      "article" : "",
    },
    {
      "id": "",
      "category": "social",
      "title": "",
      "writer": "",
      "published date": "",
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
    "published date": "",
    "image": "",
    "image_caption": "",
    "article": ""
  }
}
```

## Visualization
#### `GET /api/v1/viz`

##### Parameters:
`"visualization_type": "heatmap" or "crosstabs"` <br />
`"area_of_interest": "businesses" or "workforce"` <br />
`"view_type": "charts" or "tables"` (for visualization_type = crosstabs)

##### Sample response - heatmap

```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "type": "Impact/Need/Outlook",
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
 
##### Sample response - crosstabs

```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "type": "Impact",
      "visualization_control": "Sector",
      "viewType": "chart",
      "distribution_viz_control": [
        {
          "total": "",
          "perc_of_total": "",
          "label": "Hospitality"
        },
        {
          "total": "",
          "perc_of_total": "",
          "label": "Transportation"
        }
      ],
      "distribution_type": [
        {
          "total_responses": "",
          "survey_question": "",
          "chart_details": [
            {
              "total": "",
              "perc_of_total": "",
              "label": ""
            },
            {
              "total": "",
              "perc_of_total": "",
              "label": ""
            }
          ]
        }
      ]
    }
  ]
}
```
#### `GET /api/v1/viz/heatmap`

##### Parameters:
`"area_of_interest": "businesses" or "workforce"` 

##### Sample response

```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "type": "Impact/Need/Outlook",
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
#### `GET /api/v1/viz/crosstabs`

##### Parameters:
`"area_of_interest": "businesses" or "workforce"` <br />
`"view_type": "charts" or "tables"`


##### Sample response
```
{
  "message": "Successfully fetched",
  "code": 200,
  "data": [
    {
      "type": "Impact",
      "visualization_control": "Sector",
      "viewType": "chart",
      "distribution_viz_control": [
        {
          "total": "",
          "perc_of_total": "",
          "label": "Hospitality"
        },
        {
          "total": "",
          "perc_of_total": "",
          "label": "Transportation"
        }
      ],
      "distribution_type": [
        {
          "total_responses": "",
          "survey_question": "",
          "chart_details": [
            {
              "total": "",
              "perc_of_total": "",
              "label": ""
            },
            {
              "total": "",
              "perc_of_total": "",
              "label": ""
            }
          ]
        }
      ]
    }
  ]
}
```
