**THIS IS A DUPLICATE PAGE USED TO VERIFY ALL EXPECTATIONS OF THE TESTING PLAN ARE MET WITH AUTOMATED TESTING**

### ✅ Can activate the plugin without any error

The plugin should be installed and activated without any error or trouble.

**Test Steps**

**NOTE: Covered by activating and deactivating plugin. Plugin installs automatically when tests start.**

1. Download the Plugin zip from [Github](https://github.com/mailchimp/wordpress)
1. Install the plugin zip in the Plugin Uploader screen of the store

**Expected Result**
The plugin should be installed without any error

---

### Mailchimp setup

### ✅ Log in

**Pre-requisites**

Create an account in [Mailchimp](https://mailchimp.com/)

**Test Steps**

1. Go to the Mailchimp extension menu.
2. Click on the **Login** button.
3. A new popup window will open.
4. Enter your valid Mailchimp credentials.
5. Authorize the **Mailchimp List Subscribe Form**.
6. The popup will close automatically and redirect back to the site.
7. On the right-hand side, verify that the logged-in email ID and a **Logout** button are displayed.


**Expected Result:**

1. The WordPress site should establish a successful connection with Mailchimp upon entering the correct credentials.
2. A Logout button should also be visible next to the logged-in email.
3. The Mailchimp form lists should appear in the dropdown menu for selection.

<details>
  <summary>Video</summary>

https://github.com/user-attachments/assets/d2832b15-9142-45e8-b878-22c20a37663a

</details>


### ⚠️ Registration
**BLOCKED: We can not test this flow until we have an email server that allows us to retrieve the contents of confirmation emails programmatically**

**Test Steps**

1. Navigate to the website and click "Create an Account."
2. Enter profile and business details, then click "Activate Account."
3. Check the email inbox and confirm the account by clicking "Confirm Mail."
4. Set a password and return to the login page.
5. Log in with your email and password.
6. Select a Mailchimp plan after logging in.
7. Return to the website and verify automatic login.
8. Check the subscription list dropdown and select a list from the available options.

**Expected Results**

1. The account creation form should be displayed with all fields visible and functional.
2. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - A confirmation email should be sent immediately after clicking "Activate Account."
3. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - The email confirmation should successfully activate the account.
4. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - Password setup should be successful, and the user should be redirected to the login page.
5. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - The user should be able to log in with the email and password without errors.
6. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - The user should be prompted to select a Mailchimp plan and proceed without issues.
7. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - After logging in, the subscription list dropdown should display all available Mailchimp lists.
8. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - The user should be able to select a list from the dropdown without issues.

<details>
  <summary>Video_Registraion flow</summary>

https://github.com/user-attachments/assets/e67c372f-9ff4-4a03-87c0-2b113d156376

</details>

---

### ✅ Your Lists

**Test steps:**

1. Goto Wp-admin dashboard
2. Settings > Mailchimp setup 
3. Navigate to Your Lists
4. Select and Update Mailchimp List:
5. Choose the Mailchimp list that you want to connect to your form from the available options.

**Expected Result:**

1. ✅ Verify that the dropdown or selection menu displays all available Mailchimp lists associated with your Mailchimp account.
2. ✅ Verify that all settings remain hidden until a list is selected and saved from the dropdown.
<br/>🚀 **Fixed with second user that has never selected a list**
3. ⚠️ **(MAY BE REMOVED FROM CYPRESS: This is a "doing it wrong" site owner scenario)** ✅ Verify on the front end that no form is visible until a list is selected and saved from the dropdown in the settings.
<br/>🚀 **Fixed with second user that has never selected a list**
4. ✅ Select any list from the dropdown and save the settings.
5. ✅ Verify that the form on the front end appears and functions without any issues.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/mailchimp/wordpress/assets/67687255/52684cc7-c938-4629-92d1-3a1a1bb7934e)


https://github.com/user-attachments/assets/43e52798-3ca1-45ed-af8d-dfe54d6a388e



</details>

---
### ✅ Create a Signup form using the shortcode

**Test Steps:**

1. Navigate to WordPress Admin Dashboard.
1. Click on Posts or Pages from the left-hand menu.
1. Click on Add New to create a new post or page.
1. Click on the + icon to add a new block.
1. In the Shortcode block, enter the following shortcode: `[mailchimpsf_form]`.
1. Publish post/page
1. View Published Post/Page

**Expected Result:**

1. ✅ The signup form rendered by the [mailchimpsf_form] shortcode should display correctly on the published post or page.
1. ✅ The form fields (such as email, name, etc.) should be visibly laid out as configured in the Mailchimp settings.
1. ‼️ **(BUG: Test is written, but single opt-in is currently bugged. Fix available in [issue 113](https://github.com/mailchimp/wordpress/issues/113))** - Submitting valid data into the form (such as a valid email address) should successfully add the subscriber to the configured Mailchimp audience or list.
1. ✅ Error handling: If invalid data is entered or submission fails, appropriate error messages should be displayed as configured in the plugin. - **NOTE: Only email validation is tested, but that's probably within the scope**


<details>
  <summary>Screenshot</summary>

![image](https://github.com/mailchimp/wordpress/assets/67687255/575c3c3a-036a-4567-97ee-f97d987f5355)

![image](https://github.com/mailchimp/wordpress/assets/67687255/bcd58bdf-353d-426d-8698-ddeab5bb6971)

![image](https://github.com/mailchimp/wordpress/assets/67687255/b890cb80-8f99-4221-86ce-16832a6a2490)

</details>

### ✅ Create a Signup form using the Widget

**Pre-requisites**

1. Install and activate Twenty Twenty-One theme

**Test Steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to the Appearance menu > Widgets
3. Click on + button 
4. Seach "Mailchimp" widget
5. Add Mailchimp widget

****Expected Result:****

1. ✅ The Mailchimp widget should be successfully added to the chosen widget area.
1. ✅ The signup form should display correctly on the website frontend.
1. ‼️ **(BUG: Test is written, but single opt-in is currently bugged. Fix available in [issue 113](https://github.com/mailchimp/wordpress/issues/113))** - Users should be able to subscribe to the mailing list by entering their details and clicking on the subscribe button.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/mailchimp/wordpress/assets/67687255/87f8f423-9bc4-41ad-9955-35c8b3e17391)

![image](https://github.com/mailchimp/wordpress/assets/67687255/fbc4674f-9a4a-4be7-8f68-2cf439f40837)


</details>

---

### ✅ Mailchimp setting > Content Options

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to Content options
4. Enter text in "Header", "Sub-Header", "Submit button" like
 * Header: "Subscribe to our Newsletter"
 *  Sub-Header: "Stay updated with our latest news and offers!"
 *  Submit button: "Subscribe Now"
5. Click on "Update subscription form setting"

**Expected Result:**
1. ✅ The text entered in the "Header", "Sub-Header", and "Submit Button" fields should be saved successfully without any error messages.
2. ✅ When viewing the Mailchimp subscription form on the frontend of the WordPress site (e.g., using a shortcode or widget), the updated text should be displayed as configured.


<details>
  <summary>Screenshot</summary>

![image](https://github.com/mailchimp/wordpress/assets/67687255/ae615598-890d-49a9-acdd-cc448234964b)

![image](https://github.com/mailchimp/wordpress/assets/67687255/42e8a4d4-f880-42bb-9572-0ce5dcf1deb3)

</details>
 
---

### ✅ Mailchimp setting > Remove Mailchimp CSS

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to Remove Mailchimp CSS
4. Checkmark the option to remove Mailchimp CSS styles from the subscription form.
5. Click on update subscribe form settings

**Expected Result:**

1. ✅ Upon checking the "Remove Mailchimp CSS" option and updating the settings, all Mailchimp-provided CSS styles should be disabled or removed from the subscription form.
2. ✅ Verify that the subscription form now uses default styles provided by your WordPress theme or any custom styles applied separately.


<details>
  <summary>Screenshot</summary>

![image](https://github.com/mailchimp/wordpress/assets/67687255/12d841a1-b540-427a-a2f2-c032d00561c5)

![image](https://github.com/mailchimp/wordpress/assets/67687255/9f589f78-22e9-4666-a344-35444a3863db)

</details>

---

### ✅ Mailchimp setting > Custom styling

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to Custom styling
4. Checkmark the option to enable the custom styling 
5. Save the setting

**Expected Result:**

1. ✅ Able to customize various aspects of the Mailchimp subscription form, such as border styles (width, color), background colors, and text color.
2. ✅ Verify that changes made to these styling options are applied consistently across all the Mailchimp subscription forms.
3. ✅ Custom styling should not interfere with the functionality of the subscription form.
4. ✅ If there are any predefined default styles from Mailchimp, they should be overridden by the custom styles set through this setting.

<details>
  <summary>Video</summary>

https://github.com/mailchimp/wordpress/assets/67687255/e9cd150e-3f5d-4b5b-966b-51628c715e55

</details>

---


### **(Idea)** Ensure default settings options are as expected

---
### ✅ Mailchimp setting > List Options > Use JavaScript Support?

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to List Options > Use JavaScript Support?
4. Checkmark the option to enable/disable
5. Click on "Update subscribe form setting" 

**Expected Result:**
1. ✅ Ensure that JavaScript degrades for users who do not have JavaScript enabled, allowing them to still submit the form using standard HTML form submission methods.

Regardless of whether JavaScript support is enabled or disabled, ensure that:
1. ✅ The subscription form continues to collect and process user input correctly.
2. ✅ Error handling mechanisms are in place to notify users of any submission issues.

---
### ✅ Mailchimp setting > List Options > Use JavaScript Datepicker?

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to List Options > Use JavaScript Datepicker?
4. Checkmark the option to enable or disable
5. Click on "Update subscribe form setting" 

**Expected Result:**

1. ✅ If Enabled Datepicker
The plugin should utilize a JavaScript-based Datepicker UI component for date input fields within the subscription form.

2. ✅ If Disable Datepicker
   * JavaScript Datepicker functionality should be turned off.
   * Date input fields within the subscription form should revert to standard HTML date input controls.
   * The form should accept and process birthdate inputs where the month and day fall within the valid ranges (01-12 for month, 01-31 for day).

<details>
  <summary>Video</summary>

https://github.com/mailchimp/wordpress/assets/67687255/a61ab117-0205-4ae7-9f00-e116d2cfca78

</details>

---

### ⚠️ Mailchimp setting > List Options > Use Double Opt-In (Recommended)?
**NOTE: We can not test this flow until we have an email server that allows us to retrieve the contents of confirmation emails programmatically**

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to List Options > Use Double Opt-In (Recommended)?
4. Checkmark the option to enable or disable
5. Click on "Update subscribe form setting" 

**Expected Result:**

If Enabled (Double Opt-In is Recommended):

1. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** New subscribers added through the Mailchimp integration plugin will receive an email requesting them to confirm their email address before they are officially added to the subscriber list.
1. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** Verify that the confirmation email is sent promptly after a user subscribes.
1. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** Upon clicking the confirmation link in the email, the subscriber's email address should be confirmed and added to the Mailchimp audience or list.
1. **NOTE: There's a bug that will redirect a user to a 404 page when clicking the back link after a successful double optin subscribe**


If Disabled:

1. Subscribers added via the plugin will be directly added to the Mailchimp audience or list without requiring confirmation of their email address.

---

### ✅ Mailchimp setting > List Options > Update existing subscribers?

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to List Options > Update existing subscribers?
4. Checkmark the option to enable or disable
5. Click on "Update subscribe form setting" 

**Expected Result:**
If Enabled:

1. ✅ - Existing subscriber records in the Mailchimp audience or list should be updated with the new information.
2. ✅ - Verify that existing subscriber data is updated accurately without creating duplicate records.

If Disabled:

2. ‼️ **(BUG: The test is written, but this is currently bugged. Existing contacts will pass FE form validation even if update existing option is turned off. Fix in [issue 113](https://github.com/mailchimp/wordpress/issues/113) scheduled for 1.7.0.)** - New data submitted via the plugin should not update existing subscriber records in the Mailchimp audience or list.

---

### ✅ Mailchimp setting > List Options > Include Unsubscribe link?

**Test steps:**

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to List Options > Include Unsubscribe link?
4. Checkmark the option to enable or disable
5. Click on "Update subscribe form setting" 
6. Goto front side and click on "unsubscribe from list"
7. After clicking the unsubscribe link, you should be redirected to a confirmation page or a Mailchimp-hosted page where you can confirm your email address to unsubscribe request.
8. On the unsubscribe confirmation page, enter the email address you wish to unsubscribe from the list.
9. Click on the "Unsubscribe" button or similar action to confirm your decision to unsubscribe.

**Expected Result:**

If Enabled:

1. ⚠️ **(BLOCKED: We would need an email we can check to verify this)** - Emails sent through Mailchimp should include an unsubscribe link that allows recipients to easily opt-out from future communications.
1. ✅ A: After entering the email address and clicking "Unsubscribe," Mailchimp should process the request and confirm the successful unsubscribe action.
1. ✅ B: Emails that were never subscribed to the list should not be able to unsubscribe
1. ⚠️ C: Clicking the "return to website" link should sent the user back to the website.
<br/>**NOTE: We can not set the "return to website" URL from the Mailchimp plugin or through the API. This is documented in issue [#91](https://github.com/mailchimp/wordpress/issues/91) and [#92](https://github.com/mailchimp/wordpress/issues/92). The user must set the "return to website" URL from their Mailchimp account. Default behavior is the "return to website" goes to a 404 landing page.**
1. ✅ Upon searching for the email address in the Mailchimp audience or list, the status should reflect as "Unsubscribed".

If Disabled:
1. The "unsubscribe from list" link should disappear.

<details>
  <summary>Video</summary>

https://github.com/mailchimp/wordpress/assets/67687255/b53659b2-3e5d-4408-b377-8a32440b1145

</details>


---

### ✅ Mailchimp setting > Merge Fields Included

1. Navigate to WordPress Admin Dashboard.
2. Navigate to Settings> Mailchimp setup 
3. Navigate to Merge Fields Included
4. Review the available merge fields such as address, birthdate, firstname, lastname, and phone number.
5. For each merge field, locate the "Include?" checkbox or toggle that allows enabling or disabling the visibility of these fields in the subscription form on the frontend.
6. Checkmark or toggle the "Include?" option for each merge field as needed to enable them for display in the subscription form.

**Expected Result:**

1. ✅ Each merge field (address, birthdate, firstname, lastname, phone number) should have an "Include?" option that allows enabling or disabling its visibility in the subscription form.

2. ✅ Confirm that only the merge fields marked as "Included" are visible and accessible for users to fill out during the subscription process.


<details>
  <summary>Video</summary>

https://github.com/mailchimp/wordpress/assets/67687255/bf60123d-90b0-478f-adb8-6a38364cafd3

</details>

---

### ✅ Ensure settings persist between logging out and logging back in

**Test Steps:**

1. Log in with the first Mailchimp account.
1. Navigate to the Mailchimp settings page.
1. Save the settings (including selecting a list).
1. Log out of the account.
1. Log in again with the same account.
1. Verify that the previously saved settings and the selected list are still displayed as they were.
1. Log out again.
1. Log in with a different Mailchimp account.
1. Check that the list is not selected in the Mailchimp settings.
1. Verify that the signup form on the front end does not render until the list is selected and saved in the settings for this account.

**Expected Result:**

1. ✅ Settings and list selection remain persistent between logging out and logging back in with the same account.
1. ⚠️ **SKIPPED: This is a "doing it wrong" site owner scenario** The signup form is not displayed on the front end unless a list is selected and saved in the settings. **NOTE: this test is duplicated in the "Your Lists" section)**

---
### ⚠️ Merge field validation on FE plugin form
**NOTE: We are currently testing some of the merge field validations, but not all. Validation testing can be found in `/e2e/validation/*`**

**Test steps:**

1. In the Mailchimp testing account ensure one merge field of each possible type is present and set all to "Visible"
1. Navigate to WordPress Admin Dashboard.
1. Refresh the integration data by reselecting the "10up" list
1. Navigate to Settings> Mailchimp setup 
1. Under "Merge Fields Included" include all the merge fields
1. Click on "Update subscribe form setting"
1. Navigate to the FE to submit the form

**Expected Result:**
1. Ensure that every merge field can submit with valid data.
1. Ensure that invalid data will trigger a validation error.
1. Ensure that the validation error message is accurately displayed near the top of the form.

