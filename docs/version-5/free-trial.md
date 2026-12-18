# Start a 30-day free trial on a new server

A new Integration Soup server can request its own 30-day free trial from its **License** page. You fill in a short form, confirm your email address with a 6-digit code, and the server licenses itself. The trial gives you 10 workflows for 30 days. No credit card is needed.

## Where the trial request appears

The **Request a 30-day free trial** button appears on the **License required** page of a server that has never had a license. The page offers it only for the server that serves the page: a console that manages other servers does not request a trial for them.

On a new server, the page appears before security is set up. On a server where sign-in is already set up, only an administrator sees it.

A server that has ever had a license, including one whose license has expired, shows only the **License number** box and **Apply license**.

![License required, with Request a 30-day free trial above the License number box](images/free-trial-license-required.png)

## Prerequisites

- The server must be able to reach the Integration Soup license service over the internet, using its usual license connection and proxy settings.
- An email address you can read while you complete the request.

If the server has no internet access, request your trial on the website at [integrationsoup.com](https://www.integrationsoup.com/IntegrationHostTrial.html) from any computer. Your license number arrives by email. Enter it in the **License number** box and select **Apply license**.

## Request the trial

1. Open the server's console. On a new Windows installation, open `http://localhost:22000` on the server computer.
2. On **License required**, select **Request a 30-day free trial**.
3. On **Start your free trial**, fill in the form:
    - **First name** and **Last name**
    - **Email**: one address. The code and, later, your license number are sent to it.
    - **Organization**
    - **Phone (optional)**
    - **Which of the following best describes you?**
    - **Primary reason for using Integration Soup**
4. Select **Email me a code**. If a box needs something, the page says so under that box.

    ![Start your free trial, with the form filled in](images/free-trial-form.png)

5. On **Check your email**, type the 6-digit code from the email in **Code** and select **Start my trial**. The code works for 15 minutes and allows 5 tries.

    ![Check your email, with the Code box and Start my trial](images/free-trial-code.png)

6. The page shows **Your free trial has started**, with the number of workflows and the end date. Select **Continue** to go on to the next step, usually **Set up security**.

The license number is also emailed to you. Keep it: you need it to license the server again after a reinstall, or to use the trial on another server.

### Correct the email address or get a new code

- **Use a different email** returns to the form with everything you typed kept and the cursor in **Email**. Correct the address and select **Email me a code**. The new address gets its own code; a code sent to the earlier address does not work for it.
- **Send it again** sends a new code to the same address. It is available after a short wait, shown as "Ready after 60 seconds." When a new code is sent, the page says "Sent a new code. The earlier one no longer works."
- **Back** returns one step.

### If the email address already has a trial

When the address already has a trial, the last screen tells you so instead:

- **Your free trial is running**: the address already has a trial, and this server uses it too. The trial's workflows are shared by the servers that use it.
- **Your free trial is extended**: the address's earlier trial had ended, and the page shows the days added and the new end date.

## Messages the page can show

| Message | What it means and what to do |
| --- | --- |
| That code doesn't match. *n* tries left. After 5 tries or 15 minutes a new code is needed. | The code was mistyped. Check the email and type it again. |
| That code doesn't match, and it no longer works. Send it again for a new code. | All 5 tries are used. Select **Send it again**. |
| That code no longer works. Send it again for a new code. | The code has expired or was already used. Select **Send it again**. |
| Enter the 6-digit code from the email. | The **Code** box does not hold six digits. Spaces are ignored, so `482 913` works. |
| A code went to this address less than a minute ago. Use that one, or send it again in a moment. | A code was already sent. Use the code from that email. |
| Too many requests. Try again in an hour, or email sales@integrationsoup.com. | Too many codes were requested. Wait, then try again. The page says "Try again later" when the wait is longer than an hour. |
| This server has already had a free trial. Buy a license, or email sales@integrationsoup.com for more time. | A server can have one free trial. The request button is removed; the **License number** box remains. |
| A free trial is not available for this email address. Buy a license, or email sales@integrationsoup.com. | The form stays filled in, so you can try another address. |
| The license service did not accept this. Check it and try again. | Shown under one box of the form. Correct that box and select **Email me a code** again. |
| This server could not reach the Integration Soup license service. Check its internet connection, or request your trial at integrationsoup.com from any computer and enter the license number here. | The server has no connection to the license service. Fix the connection, or use the website trial form and enter the license number you receive. |
| Your free trial is ready, but this server could not apply its license. Enter the license number from your trial email below, or request the trial again. | The trial was created, but the server did not apply it. Enter the license number from the trial email and select **Apply license**. |
| A free trial cannot be requested here right now. Request yours on integrationsoup.com, then enter the license number here. | Trial requests from the product are not available. The button becomes a link to the website trial form. |
| The free trial could not be requested just now. Try again in a few minutes, or request your trial at integrationsoup.com from any computer and enter the license number here. | Something else went wrong. Try again later, or use the website trial form. |

When trial requests from the product are not available, **Request a 30-day free trial** is a link that opens the trial form on integrationsoup.com in a new tab, and the **License number** box is the main way in.

## Related

- [Version 5 beta: editor, workflow host, and first sign-in](index.md)
- [Buy a license](https://www.integrationsoup.com/purchaseintegrationhost.html)
