# Service Booking – Task 3

## Project Description
This project is a service booking website integrated with mock API functions.

## Features
- Fetches service details from practice-data.csv.
- Displays available services.
- Allows users to select a service.
- Accepts customer name and duration.
- Validates user inputs.
- Displays booking confirmation.
- Shows loading states during mock API operations.

## Mock API Integration
- Mock GET API: Fetches service details from the CSV file.
- Mock POST API: Simulates booking submission.
- Loading indicators are displayed during API operations.
- A success message is displayed after booking.

## Input Data
The project uses practice-data.csv containing 24 service records.

Fields:
- service_id
- name
- duration_min
- price
- available_slot

## Validation Tests
1. Normal booking – Booking submitted successfully.
2. Missing service – Displays "Please select a service".
3. Invalid duration – Displays "Duration must be at least 1".

## Assumptions
- Mock API functions are used for testing.
- Practice data is synthetic.
- No actual payment is processed.
- No real backend is connected.

## Limitations
- Data is loaded from a local CSV file.
- Booking details are not stored in a database.
- No real payment gateway is connected.

## Setup
1. Open the project folder in VS Code.
2. Install Live Server extension.
3. Open index.html using Live Server.
4. Test the booking form in the browser.
## Task 4 – Test and Deploy

### Testing Completed
1. Mobile View Testing – PASS
2. Keyboard Navigation Testing – PASS
3. Failed Request Testing – PASS

### Evidence
- T01-mobile-test.png
- T02-keyboard-test.png
- T03-failed-request.png

### Result
The application was tested successfully.
The failed request displayed an appropriate error message.
The service list loaded successfully after restoring the request.

### Limitations
This project uses a local CSV file and mock booking functionality.