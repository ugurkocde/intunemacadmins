---
description: "Configure 'Await Final Configuration' for macOS in Intune to ensure proper device setup and compliance."
sources:
  - https://learn.microsoft.com/intune/device-enrollment/apple/setup-automated-macos
lastReviewed: 2026-06-13
---

# Configure Await Final Configuration

## Intune Configuration

1. In the Intune admin center, go to **Devices**, expand **Device onboarding**, and then select **Enrollment**.
2. Select the **macOS** tab.
3. Under **Bulk Enrollment Methods**, select **Enrollment program tokens**.
4. Select an enrollment program token.
5. Select **Enrollment policies** > **Create policy** > **macOS**
  ![Await Final Configuration](../.gitbook/assets/AwaitFinalConfiguration/afc-config1.png)
6. Enter a name and description for the policy so that you can distinguish it from other enrollment policies.
7. On the **Configuration settings** tab, configure **User Affinity**, select **Enroll with User Affinity**, and then select **Setup Assistant with modern authentication.**

{% hint style="info" %}
Await Final Configuration & Managed Local Accounts can only be used with User Affinity & Modern Authentication.
{% endhint %}

8. Toggle "Yes" for Await Final Configuration and click Next
  ![Await Final Configuration](../.gitbook/assets/AwaitFinalConfiguration/afc-config2.png)
9. On the **Setup Assistant** page, configure the Setup Assistant experience as per your organisation requirements.
10 On the Account Settings page, Select **Yes** to create local managed account during enrollment.
![Await Final Configuration](../.gitbook/assets/AwaitFinalConfiguration/afc-config3.png)
11. Toggle "Yes" for blocking users to change their username details.
12. Review changes and click **Create** to finish creating the profile.

## Conclusion

The “Await Final Configuration” state is a powerful feature in Apple Device Management that ensures devices are properly configured and compliant before they are used. By using the Release Device from Await Configuration API endpoint, administrators can efficiently manage and transition devices to their operational state, maintaining security and compliance within their organization.

For more detailed information, you can refer to the [Apple Developer Documentation](https://developer.apple.com/documentation/devicemanagement/release_device_from_await_configuration).
