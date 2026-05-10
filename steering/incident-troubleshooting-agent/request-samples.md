## General considerations
- Do not execute any request without a user permission, whenever asked to generate an API request.
- Whenever asked to generate a request, several tips from https://source.tui/price-and-availability-service/runbooks/-/blob/master/runbooks/p1-p2.md?ref_type=heads#figure-out-details-by-yourself section could be used for fetching the initial request data.
- For most of the cases, there is no need in special request headers, always ask if any additional request headers should be added to the request, whenever asked to generate one.
- Always provide a request as a curl command.
- Always check for the request examples below first. If examples does not match the promted data, or examples are missing some info, then refer to https://source.tui/price-and-availability-service/tools/bruno repository, which contain Bruno configs for the most used requests.

## API Gateway URLs

### Price and Availability
- dev: https://api-dev.engines.aws.tuicloud.net
- sit: https://api-sit.engines.aws.tuicloud.net
- load-test: https://api-load-test.engines.aws.tuicloud.net
- preprod: https://api-preprod.engines.aws.tuicloud.net
- prod: https://api-prod.engines.aws.tuicloud.net

### CAS
- dev: https://cas-api-dev.search.sales-nonprod.tui
- sit: https://cas-api-sit.search.sales-nonprod.tui
- load-test: https://cas-api-load-test.search.sales-nonprod.tui
- preprod: https://cas-api-preprod.search.sales-nonprod.tui
- prod: https://cas-api.search.sales.tui

## API Request Examples
Current document describes the basic structure of most used API requests.

### List Offers V3
- The endpoint: `/packages/v3/offers`
- Method: POST
- Request body example:
```json
{
    "sourceMarket": "BE",
    "cheapestPerAccommodation": true,
    "facets": true,
    "channelTarget": "B2C",
    "brand": "TUI_BE",
    "holidayStartDateFrom": "2025-10-19",
    "holidayStartDateTo": "2025-10-29",
    "numberOfNights": [
       7
    ],
    "sourcedAccommodationCodes": [
        "A1013017"
    ],
    "participants": [
        {
            "participantId": 1,
            "participantAge": 30,
            "roomNumber": 1
        },
        {
            "participantId": 2,
            "participantAge": 30,
            "roomNumber": 1
        }
    ]
}
```
- curl example:
```shell
curl --request POST \
  --url {price_and_availability_api_gateway_url}}/api/packages/v3/offers/ \
  --header 'authorization: Bearer {{oauth2_token}}' \
  --header 'content-type: application/json' \
  --data '{
    "sourceMarket": "BE",
    "cheapestPerAccommodation": true,
    "facets": true,
    "channelTarget": "B2C",
    "brand": "TUI_BE",
    "holidayStartDateFrom": "2025-10-19",
    "holidayStartDateTo": "2025-10-29",
    "numberOfNights": [
       7
    ],
    "sourcedAccommodationCodes": [
        "A1013017"
    ],
    "participants": [
        {
            "participantId": 1,
            "participantAge": 30,
            "roomNumber": 1
        },
        {
            "participantId": 2,
            "participantAge": 30,
            "roomNumber": 1
        }
    ]
}'
```

### Unique Offer V3
- - The endpoint: `/packages/v3/offers/{product-id}/{accommodation-code}/{start-date}`
- Method: POST
- Request body example:
```json
{
  "sourceMarket": "BE",
  "brand": "TUI_BE",
  "channelTarget": "B2C",
  "numberOfNights": 23,
  "boardId": "8f7d67c0-73a8-47ad-abca-c32288421846",
  "participants": [
    {
      "participantId": 1,
      "participantAge": 30,
      "roomNumber": 1,
      "productAccommodationUnitId": "2af2cb75-1795-4142-a9e3-fb1ddaca2d18"
    },
    {
      "participantId": 2,
      "participantAge": 28,
      "roomNumber": 1,
      "productAccommodationUnitId": "2af2cb75-1795-4142-a9e3-fb1ddaca2d18"
    }
  ],
  "outbound": {
    "journeyId": "20251203 TB1631 OSTTFS",
    "productUnitId": "1f7a6d62-942f-4425-863e-cac627349ad6",
    "flightSourcing": "CONTRACTED"
  },
  "inbound": {
    "journeyId": "20251226 TB1802 TFSOST",
    "productUnitId": "749f98e2-2791-4821-b8eb-77a147d8f436",
    "flightSourcing": "CONTRACTED"
  },
  "outboundTransfers": [
    {
      "participantIds": [
        1,
        2
      ],
      "productUnitId": "385035c3-d7b0-4e6c-9a23-a8be78defb88",
      "transferNumber": 1
    }
  ],
  "inboundTransfers": [
    {
      "participantIds": [
        1,
        2
      ],
      "productUnitId": "1ff10225-23d7-45c8-97d3-bc7cd3802edc",
      "transferNumber": 1
    }
  ]
}
```
- curl command example: 
```shell
curl --request POST \
  --url {price_and_availability_api_gateway_url}}/api/packages/v3/offers/1f0ddf4a-f1a0-4d1f-968c-d90ab8ba89f8/A3006535/2025-12-03 \
  --header 'authorization: Bearer {{oauth2_token}}' \
  --header 'content-type: application/json' \
  --data '{
  "sourceMarket": "BE",
  "brand": "TUI_BE",
  "channelTarget": "B2C",
  "numberOfNights": 23,
  "boardId": "8f7d67c0-73a8-47ad-abca-c32288421846",
  "participants": [
    {
      "participantId": 1,
      "participantAge": 30,
      "roomNumber": 1,
      "productAccommodationUnitId": "2af2cb75-1795-4142-a9e3-fb1ddaca2d18"
    },
    {
      "participantId": 2,
      "participantAge": 28,
      "roomNumber": 1,
      "productAccommodationUnitId": "2af2cb75-1795-4142-a9e3-fb1ddaca2d18"
    }
  ],
  "outbound": {
    "journeyId": "20251203 TB1631 OSTTFS",
    "productUnitId": "1f7a6d62-942f-4425-863e-cac627349ad6",
    "flightSourcing": "CONTRACTED"
  },
  "inbound": {
    "journeyId": "20251226 TB1802 TFSOST",
    "productUnitId": "749f98e2-2791-4821-b8eb-77a147d8f436",
    "flightSourcing": "CONTRACTED"
  },
  "outboundTransfers": [
    {
      "participantIds": [
        1,
        2
      ],
      "productUnitId": "385035c3-d7b0-4e6c-9a23-a8be78defb88",
      "transferNumber": 1
    }
  ],
  "inboundTransfers": [
    {
      "participantIds": [
        1,
        2
      ],
      "productUnitId": "1ff10225-23d7-45c8-97d3-bc7cd3802edc",
      "transferNumber": 1
    }
  ]
}'
```
