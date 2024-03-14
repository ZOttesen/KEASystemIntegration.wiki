## Description

This is an api to connect your webhooks

## Base URL

The base URL for all API requests is:

`https://zack.serveo.net`

## Endpoints

### `POST /order`

Giver your order details for the webhook

### `POST /delete`

Giver your order details for the webhook and deletes it

### `GET /ping`

Giver your order details for the webhook

### Parameters

- `orderID` (required): The order id on your order.
- `webhook` (required): the webhook our application have to call when there is an update on your customer.

### Webhook Data

The date we will send when there is an update

- `orderID` : The order id on your order.
- `status` : Default is “pending” or will change dependent on the status of the order.

### Example

Request

```json
{
  "orderID": "1234",
  "status": "Finished"
}

```