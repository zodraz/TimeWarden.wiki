# Testing

To start testing TimeWarden you will need to send a mail from PowerAutomate and use that as a trigger from Copilot Studio.

Edit the *When a new email arrives (V3)*  and press Test

![](./images/power_automate_test_1.png)

Send an email from a test account you previously set up with a user account on Jira and Bamboo. It must be sent to the manager email which is the account that TimeWarden is monitoring for changes.

*Dear Isabel,*

*I hope this message finds you well. I would like to request time off as per the details below:*

*Start Date: February 25, 2025*

*End Date: March 8, 2025*

*Reason: Family vacation*

*Type of Time Off: Vacation*

*Total Hours: 40 hours*

*Thank you for your attention to this request. I believe this period will ensure minimal disruption to work deliverables, and I will ensure that all my tasks are managed effectively before my departure.*

*Please let me know if you need any additional information or if there's a need for further discussion.*

*Best regards,*

*Anthony Zimmerman*

After the flow is complete use the Test your Trigger funcionality on Copilot

![](./images/copilot_test_1.png)

You will be asked most likely to fix your connections

![](./images/copilot_test_2.png)

You will have to fix all connections pressing on each Connect link

![](./images/copilot_test_3.png)

If pressing the Connect and Submit button doesn't work be sure to set up the correct Run only users connection on the action you are trying to fix.

![](images/power_automate_test_2.png)