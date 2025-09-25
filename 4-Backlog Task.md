# Mobile. Create a new feature "Placing an order"
*Tags: #Mobile #Android*
**Priority:** High
**Estimation:** 16 (story points)
**Description:**
User wants to place a market order to buy or sell an asset.

On the screen "Asset" (https://www.fakefigma.com) should appear the buttons "BUY" and "SELL".
1. When the User press the button, you need to send POST ***/orderData/orders*** request (https://fakeswagger.io)
While waiting, show the screen "Loader" (https://www.fakefigma.com)
2. If the request succeeds, show the screen "Success" (https://www.fakefigma.com)
Else show the screen "Error" (https://www.fakefigma.com)

For detailed description see https://www.fakeatlassian.com/software/confluence
(as it is a fake link, see file "Requirements")
**Acceptance criteria:**
1. User must be authenticated
**Given** the user is not logged in
When User taps the button "BUY" or "SELL" on "Asset" screen, User should be redirected to the login screen.

2. Order cannot be placed with invalid data
**Given**  the user enters invalid or empty input (for example, assetCount = -14)
When User taps the button "BUY" or "SELL", the button should be disabled.

3. Order is placed successfully
**Given** the user enters valid data and has enough balance
When User taps the button "BUY", the order is sent to the backend and a success confirmation is shown.

4. Order is placed successfully
**Given** the user enters valid data
When User taps the button "SELL", the order is sent to the backend and a success confirmation is shown.

5. Loading screen is shown while processing
**Given** the user taps the button "BUY" or "SELL"
When the request is being sent, a loading spinner is shown and the buttons are disabled to prevent multiple submissions.

6. Error message on network failure
**Given** the user's internet connection is down
When User tries to tap the button "BUY" or "SELL", the button should be disabled.