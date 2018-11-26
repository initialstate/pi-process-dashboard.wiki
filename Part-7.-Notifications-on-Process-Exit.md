![Alert Setup](https://github.com/InitialState/pi-process-dashboard/wiki/img/triggers.png)

Let's create a SMS alert whenever a process exits.  

We are going to follow the Trigger notification setup process outlined at [here](https://support.initialstate.com/hc/en-us/articles/360002992031-Adding-a-Trigger?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pi%20Process%20Dashboard%20-%20%5BFUS%5D%20-%20Adding%20a%20Trigger%20Support%20Page).   

1. Make sure your process data bucket is loaded.
2. Click on the bucket's settings in the data shelf (under its name).
3. Click on the Triggers tab.
4. Select the data stream to trigger on (you can use the drop-down list to select from existing streams once a data bucket has loaded or you can type in the stream name/key manually; *note Safari does not support HTML5 dropdown lists). 
5. Select the conditional operator, in this case 'match'.
6. Select the Trigger value that will trigger an action (manually type in the desired value). In this case, type in Exited as shown above.
7. Click the '+' button to add the Trigger condition.
8. Select the action (current actions available are notify by SMS or email).
9. Click the '+' button to add the action.
10. Input any verification code if adding a new phone number or email to complete setup.

Your trigger is now live and will fire whenever a process exits. Click done to return to the main screen.

![PIR SMS](https://github.com/InitialState/pi-process-dashboard/wiki/img/sms.png)

[<< Part 6: Process Dashboard](Part-6.-Process-Dashboard)