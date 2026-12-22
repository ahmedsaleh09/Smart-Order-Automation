# Smart Order Automation

An automated order-processing workflow built with **n8n**, **Google Sheets**, and **Telegram**.

The workflow receives order data through a Webhook, validates the information, calculates the total price, saves valid orders to Google Sheets, and sends Telegram notifications.

## Project Overview

The workflow handles two scenarios:

- **Valid orders:** The order is validated, saved to Google Sheets, and a confirmation message is sent through Telegram.
- **Invalid orders:** The order is rejected, not saved to Google Sheets, and a rejection notification is sent through Telegram.

## Workflow Architecture

![n8n Workflow](screenshots/Workflow.png)

### Workflow Steps

1. **Webhook:** Receives order information through an HTTP POST request.
2. **Edit Fields:** Organizes the incoming data, calculates the total price, and adds the order date.
3. **IF Node:** Validates the customer name, price, and quantity.
4. **Google Sheets:** Saves valid orders in the spreadsheet.
5. **Telegram:** Sends a confirmation or rejection notification.

## Screenshots

### 1. Google Sheets – Saved Orders

Valid orders are automatically stored in Google Sheets.

![Google Sheets](screenshots/Google-Sheets.png)

### 2. Telegram – Successful Order

A confirmation notification is sent when an order is successfully processed.

![Successful Order Notification](screenshots/Success-Notification.png)

### 3. Telegram – Rejected Order

Invalid or incomplete orders trigger a rejection notification and are not saved.

![Rejected Order Notification](screenshots/Rejected-Order.png)

## Technologies Used

- **n8n:** Workflow automation
- **Google Sheets:** Order data storage
- **Telegram Bot API:** Notifications
- **Webhook:** Receives incoming order data
- **JavaScript Expressions:** Calculates totals and formats dates

## Example Order

| Field | Value |
|---|---|
| Customer | Ahmed |
| Email | ahmed@example.com |
| Product | Logitech Mouse |
| Price | 120 SAR |
| Quantity | 2 |
| Total Price | 240 SAR |

## Key Features

- Automated order processing
- Input validation
- Automatic total price calculation
- Readable order date and time
- Google Sheets integration
- Telegram success and rejection notifications
- Basic Authentication for Webhook protection

## Project Status

**Completed and tested.**

This project was developed as a practical learning project to demonstrate workflow automation and integrations between different services.
