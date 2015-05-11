[MailChimp API Key Docs](http://kb.mailchimp.com/accounts/management/about-api-keys#Find-or-Generate-Your-API-Key)

<iframe src="//fast.wistia.net/embed/iframe/0x8n36j330" allowtransparency="true" frameborder="0" scrolling="no" class="wistia_embed" name="wistia_embed" allowfullscreen="allowfullscreen" mozallowfullscreen="mozallowfullscreen" webkitallowfullscreen="webkitallowfullscreen" oallowfullscreen="oallowfullscreen" msallowfullscreen="msallowfullscreen" width="600" height="400"></iframe>

Setting up <strong>YIKES Inc Easy MailChimp Extender</strong> is as simple as generating and retrieving a MailChimp API key from your MailChimp account dashboard.

In the following steps we'll outline how to generate a MailChimp API key for use in connecting your self hosted WordPress.org site with your <a href="http://mailchimp.com/" target="_blank">MailChimp</a> account. Linking up the two accounts allows for some really awesome functionality you won't find in other plugins.

Once you have your site linked to your MailChimp account, you'll be able to import forms you've previously setup, view account info and start capturing user emails!

So let's begin by generating an API key for use with <strong>Easy MailChimp by YIKES Inc</strong>.

<p>&nbsp;</p>

## Step 1) Log into Your MailChimp Account
Lets start by first logging into your <a href="https://login.mailchimp.com/" target="_blank">MailChimp account</a>. Once logged in and on your account dashboard, in the left hand menu you'll want to click your profile image , and when the sliding menu appears, click on **'My Profile'**.

<img src="https://cldup.com/-N0u3FSCm7.jpg" align="center" width="99999" alt="YIKES Inc Easy MailChimp Extender - Setup Step 1">

<p>&nbsp;</p>

## Step 2) Navigate to the API Keys Page
Once on your profile settings page, in the menu towards the top of the page you'll want to click on **'Extras'** and then select **'API Keys'**.

<img src="https://cldup.com/75OdToET-u.jpg" align="center" width="99999" alt="YIKES Inc Easy MailChimp Extender - Setup Step 2">

<p>&nbsp;</p>

## Step 3) Generate the API Key
Once on the API screen, you'll want to start by clicking on **'Create a Key'** towards the bottom left hand corner of the page. A unique API key will then be generated for you.

> **Please Note** : This API key should be protected in the same way you protect your passwords. The API key we just generated is, essentially, another password into your MailChimp account. If your API key ends up in the wrong hands, that person would then have unrestricted access to your account via API calls. Which means they could do nearly anything you could from the MailChimp site.

<img src="https://cldup.com/M1q6V2v2Wu.jpg" align="center" width="99999" alt="YIKES Inc Easy MailChimp Extender - Setup Step 3">

<p>&nbsp;</p>

## Step 4) Enter the API Key into the Plugin
Now that you've generated the API key, you'll just need to enter it into the settings page. First copy the API key from the input field on your API settings page. Then you'll want to Navigate over to the <strong>Easy MailChimp Settings Page</strong> and paste in your newly created API key into the appropriate field.

After pasting your key, you can save your settings. Once saved the small 'Not Connected' indicator should turn green and change to 'Connected' to indicate you made a successful connection to your MailChimp account.

<img src="https://cldup.com/Hlgj30XqsJ.jpg" align="center" width="99999" alt="YIKES Inc Easy MailChimp Extender - Setup Step 4">

<p>&nbsp;</p>

## Common Issues and Errors

<img src="https://cldup.com/yEVNDFhiAE.jpg" align="center" width="99999" alt="Common Errors">

> If you run into an issue when connecting your site to your MailChimp account, you'll see an error message displayed below the API key field explaining what the issue is. This is the response returned from the MailChimp API, so this will give you a much better idea of what may be going wrong.

<p>&nbsp;</p>

#### Error Response : "SSL certificate problem, verify that the CA cert is OK."

> This bug first appeared when the Shell Shock bug swept the web. In an attempt to prevent attacks to your site many web hosts invalidated your servers CA (or certificate authority). With an invalid CA, MailChimp is unable to validate your site.

If you are on a localhost install, please see the following article: http://redwebturtle.blogspot.com/2013/09/mailchimp-api-v20-ssl-error-solution.html