Manually requesting indexing every time you publish or update a page quickly becomes impractical. A website with frequent job listings, expiring vacancies, livestreams, or scheduled broadcasts may add and remove dozens of URLs each day. In those situations, automation can keep Google informed without requiring someone to open Google Search Console for every change.

The **Google Indexing API** lets an eligible website notify Google when a supported page is created, updated, or removed. A successful request can prompt Google to schedule a fresh crawl sooner than it might through normal discovery.

However, there is one critical limitation:

Google officially restricts the Indexing API to pages containing JobPosting structured data or BroadcastEvent embedded within a VideoObject.

It is not a general-purpose **Google indexer** for ordinary blog posts, product pages, landing pages, affiliate content, citations, or SEO backlinks. Google’s documentation is explicit about this restriction. 

This guide explains the correct setup, provides an automation example, covers quotas and common errors, and shows what to use when your pages are not eligible for the official API.

**Quick Answer: How Does the Google Indexing API Work?**
--------------------------------------------------------

The API allows an eligible site to send three types of actions:

*   **URL updated:** Tell Google that a new page exists or that an existing page has changed.
    
*   **URL deleted:** Tell Google that an eligible page has been removed.
    
*   **Notification status:** Check when Google last received an update or deletion notification for the URL.
    

The API does not directly place a page into the [Google index](https://www.indexbolt.com/). An HTTP 200 response means Google accepted the notification and may try to recrawl the URL soon. It does not confirm that the page has been crawled, indexed, or ranked. The metadata endpoint only reports the notification Google received, not the page’s current index status. 

**Who Should Use the Google Indexing API?**
-------------------------------------------

The official API is suitable for websites publishing qualifying:

### **Job-posting pages**

Examples include:

*   Recruitment portals
    
*   Company career sections
    
*   Staffing websites
    
*   Government job boards
    
*   Marketplace vacancy pages
    
*   Temporary and contract-job platforms
    

The page should contain valid JobPosting structured data and meet Google’s applicable content and spam policies.

### **Livestream event pages**

The API can also be used for livestream pages containing a BroadcastEvent nested inside VideoObject structured data.

This may apply to:

*   Sports broadcasts
    
*   Live conferences
    
*   Webinars
    
*   Live product events
    
*   Scheduled online performances
    
*   News livestreams
    

These page types are often short-lived. A vacancy may close after a few days, while a livestream may become irrelevant soon after it ends. Google recommends the Indexing API for eligible short-lived pages because it can prompt Googlebot sooner than merely updating a sitemap. Google still recommends maintaining a sitemap for site-wide coverage. 

**Who Should Not Use It?**
--------------------------

Do not treat the public Google Indexing API as an **auto indexer for Google** for unrelated content.

Its supported use does not include ordinary:

*   Blog posts
    
*   Ecommerce products
    
*   Category pages
    
*   Local service pages
    
*   News articles without eligible livestream markup
    
*   Affiliate reviews
    
*   Guest posts
    
*   Directory profiles
    
*   Business citations
    
*   Web 2.0 backlinks
    
*   Forum links
    
*   Social bookmarking pages
    

Some plugins and scripts claim they can submit any URL through the official API. Sending a technically valid request does not make an unsupported page eligible. Google applies spam detection and warns that attempts to abuse quotas—including using multiple accounts to bypass limits—may result in access being revoked. 

For general content, use XML sitemap submission, internal links, Google Search Console, and an appropriate third-party Google indexing service.

**Google Indexing API Setup Guide for Beginners**
=================================================

The setup has four main components:

1.  A verified Google Search Console property
    
2.  A Google Cloud project with the API enabled
    
3.  A service account with secure credentials
    
4.  Code that authenticates and sends notifications
    

**Step 1: Check That the Pages Are Eligible**
---------------------------------------------

Before configuring anything, confirm that the pages contain supported structured data.

For a job page, the source should include valid JobPosting markup. A livestream page needs BroadcastEvent within VideoObject.

The page must also be:

*   Publicly accessible
    
*   Available over HTTP or HTTPS
    
*   Crawlable by Googlebot
    
*   Free from an accidental noindex directive
    
*   Associated with the correct canonical URL
    
*   Returning a successful response
    
*   Compliant with Google’s spam policies
    

An API request cannot correct a blocked or technically broken page. It only sends a notification.

**Step 2: Verify the Website in Google Search Console**
-------------------------------------------------------

The service account must be connected to a Search Console property that you control.

You can verify either:

*   A Domain property, such as example.com
    
*   A URL-prefix property, such as https://example.com/
    

A Domain property is often easier when the website uses multiple subdomains or protocols. A URL-prefix property can be appropriate when the API should cover a specific section.

Google requires the website owner to verify the property first and then add the service account as a delegated owner. 

**Step 3: Create a Google Cloud Project**
-----------------------------------------

Open Google Cloud Console and create a project dedicated to the indexing integration.

Using a separate project makes it easier to:

*   Monitor quotas
    
*   Rotate credentials
    
*   Review API usage
    
*   Separate production and testing
    
*   Remove access later without affecting unrelated systems
    

Enable the **Indexing API** inside the project. Google’s setup process associates the application with the API project before it can send authenticated notifications. 

**Step 4: Create a Service Account**
------------------------------------

Within the selected Cloud project:

1.  Open the Service Accounts section.
    
2.  Create a service account.
    
3.  Give it a descriptive name, such as indexing-api-publisher.
    
4.  Skip optional project roles unless your internal deployment requires them.
    
5.  Create a key.
    
6.  Select JSON format.
    
7.  Save the downloaded file securely.
    

The JSON file contains a private key. Anyone who obtains it may be able to authenticate as the service account, so it must never be:

*   Uploaded to a public repository
    
*   Included in frontend JavaScript
    
*   Stored inside a public WordPress directory
    
*   Sent through email or chat
    
*   Embedded directly in source code
    
*   Committed to Git
    

Google recommends secure management of service-account keys because the downloaded key is the private credential used for authentication. 

**Step 5: Add the Service Account as a Search Console Owner**
-------------------------------------------------------------

Open the JSON credential file locally and find the client\_email value. It will resemble:

indexing-api-publisher@your-project.iam.gserviceaccount.com

In Google Search Console:

1.  Select the verified property.
    
2.  Open the property’s user or ownership settings.
    
3.  Add the service-account email as a delegated owner.
    
4.  Confirm that the account appears with appropriate ownership access.
    

Merely creating the service account in Google Cloud is not enough. It must also have access to the relevant Search Console property. 

**Step 6: Configure Authentication**
------------------------------------

Every Indexing API request must use OAuth 2.0 and include a valid access token.

The required scope is:

https://www.googleapis.com/auth/indexing

Google’s client libraries can exchange the service-account credentials for a short-lived OAuth token, eliminating the need to manually construct and sign authentication requests. 

**Node.js Example: Notify Google When a Page Changes**
======================================================

The following example uses Node.js and the official Google authentication library.

Install the dependency:

npm install google-auth-library

Store the JSON key outside the public application directory and define its location through an environment variable:

export GOOGLE\_APPLICATION\_CREDENTIALS="/secure/path/service-account.json"

Create a file named notify-google.mjs:

import { GoogleAuth } from "google-auth-library";

const INDEXING\_ENDPOINT =

  "https://indexing.googleapis.com/v3/urlNotifications:publish";

const auth = new GoogleAuth({

  scopes: \["https://www.googleapis.com/auth/indexing"\],

});

/\*\*

 \* Notify Google that an eligible page was updated or deleted.

 \*

 \* @param {string} pageUrl - Fully qualified public URL.

 \* @param {"URL\_UPDATED" | "URL\_DELETED"} type

 \*/

async function notifyGoogle(pageUrl, type = "URL\_UPDATED") {

  const parsedUrl = new URL(pageUrl);

  if (!\["http:", "https:"\].includes(parsedUrl.protocol)) {

    throw new Error("The URL must use HTTP or HTTPS.");

  }

  if (!\["URL\_UPDATED", "URL\_DELETED"\].includes(type)) {

    throw new Error("Unsupported notification type.");

  }

  const client = await auth.getClient();

  try {

    const response = await client.request({

      url: INDEXING\_ENDPOINT,

      method: "POST",

      headers: {

        "Content-Type": "application/json",

      },

      data: {

        url: parsedUrl.href,

        type,

      },

    });

    console.log("Notification accepted:", response.data);

    return response.data;

  } catch (error) {

    const details = error.response?.data ?? error.message;

    console.error("Indexing API request failed:", details);

    throw error;

  }

}

const pageUrl = process.argv\[2\];

const notificationType = process.argv\[3\] ?? "URL\_UPDATED";

if (!pageUrl) {

  console.error(

    "Usage: node notify-google.mjs \[URL\_UPDATED|URL\_DELETED\]",

  );

  process.exit(1);

}

await notifyGoogle(pageUrl, notificationType);

Run an update notification:

node notify-google.mjs \\

  "https://example.com/jobs/senior-software-engineer" \\

  URL\_UPDATED

Run a deletion notification:

node notify-google.mjs \\

  "https://example.com/jobs/senior-software-engineer" \\

  URL\_DELETED

Google requires update and deletion calls to use the urlNotifications:publish endpoint with an application/json content type. The body contains the complete URL and either URL\_UPDATED or URL\_DELETED. 

**What an HTTP 200 Response Means**
-----------------------------------

A successful API response confirms that Google received the request.

For an update:

*   Google may try to recrawl the page soon.
    

For a deletion:

*   Google may try to remove the URL after verifying that it is gone or appropriately marked.
    

An HTTP 200 response does **not** prove:

*   The page has been crawled
    
*   The page entered the Google index
    
*   The deletion is already complete
    
*   The URL will rank
    
*   Structured data is valid
    
*   The page complies with all search policies
    

Use Search Console and server logs to monitor what happens after submission.

**How to Check the Last Notification**
======================================

The API includes a metadata endpoint that returns the most recent update and deletion notifications Google received for a URL.

You can extend the previous Node.js script with:

async function getNotificationMetadata(pageUrl) {

  const parsedUrl = new URL(pageUrl);

  const client = await auth.getClient();

  const metadataEndpoint =

    "https://indexing.googleapis.com/v3/urlNotifications/metadata" +

    \`?url=${encodeURIComponent(parsedUrl.href)}\`;

  try {

    const response = await client.request({

      url: metadataEndpoint,

      method: "GET",

    });

    console.log("Notification metadata:", response.data);

    return response.data;

  } catch (error) {

    const details = error.response?.data ?? error.message;

    console.error("Metadata request failed:", details);

    throw error;

  }

}

This endpoint tells you when Google received the last notification. It is not a **Google index checker** and does not reveal whether the page is currently indexed. Google specifically distinguishes notification status from actual index status. 

For site indexing status, inspect the URL through Google Search Console. URL Inspection can show discovery information, crawl status, indexing permission, the last crawl, and the Google-selected canonical. ([Google Help](https://support.google.com/webmasters/answer/9012289))

**How to Auto-Index Pages After Publication**
=============================================

Once the API works, connect it to the content lifecycle of your website.

A reliable automation follows this flow:

1.  A qualifying page is published.
    
2.  The application validates its structured data.
    
3.  The page becomes publicly accessible.
    
4.  The final canonical URL is generated.
    
5.  The application sends URL\_UPDATED.
    
6.  The response is stored in a log.
    
7.  Failures enter a retry queue.
    
8.  Search Console or server logs are used for later verification.
    

**Trigger on meaningful events**
--------------------------------

Submit a notification when:

*   A new eligible job page goes live
    
*   A job description changes substantially
    
*   The location or closing date changes
    
*   A livestream event is created
    
*   A broadcast start time changes
    
*   The canonical URL changes
    
*   The page is deleted or expires
    

Avoid sending a new notification for trivial edits such as whitespace changes, internal admin notes, or unrelated database updates.

**Add a small delay after publication**
---------------------------------------

Do not notify Google before the page is available publicly.

A safe publishing workflow can:

1.  Save the page.
    
2.  Clear the website and CDN caches.
    
3.  Confirm the page returns 200 OK.
    
4.  Verify that structured data appears in the rendered source.
    
5.  Send the API notification.
    

This prevents Google from reaching an unfinished, cached, or temporarily unavailable version.

**Keep a submission log**
-------------------------

Record:

*   URL
    
*   Notification type
    
*   Publication timestamp
    
*   Submission timestamp
    
*   Response code
    
*   Retry count
    
*   Last error
    
*   Content type
    
*   Final outcome
    

Logging prevents accidental duplicate requests and makes quota usage easier to audit.

**Use a retry policy**
----------------------

Retry temporary failures such as:

*   429 Too Many Requests
    
*   500 Internal Server Error
    
*   503 Service Unavailable
    

Use exponential backoff rather than repeatedly sending the same request every second.

Do not blindly retry:

*   400 Bad Request
    
*   401 Unauthorized
    
*   403 Forbidden
    
*   Invalid URLs
    
*   Ownership errors
    
*   Unsupported content
    

Those failures usually require a configuration or input correction.

**Google Indexing API Quotas and Pricing**
==========================================

The official Indexing API is free to use.

Google currently provides an initial default quota of:

*   200 publish requests per day per project
    
*   180 metadata requests per minute per project
    
*   380 total requests per minute per project
    

The daily publish quota covers both URL\_UPDATED and URL\_DELETED calls and resets at midnight Pacific Time. Additional usage requires approval, and quota decisions may consider document quality. 

**Batch requests do not avoid quotas**
--------------------------------------

Google allows up to 100 individual calls to be combined into one multipart batch request. This reduces the number of HTTP connections, but quota is still counted at the URL level.

A batch containing 100 URL notifications consumes 100 requests from the applicable quota—not one. 

Never create several projects or service accounts merely to circumvent limits. Google warns that attempts to bypass submission restrictions may result in API access being revoked. 

**How to Remove an Expired Page Correctly**
===========================================

Use URL\_DELETED only after the page has genuinely been removed or excluded.

Before requesting removal, the URL should:

*   Return 404 Not Found
    
*   Return 410 Gone
    
*   Or contain a valid noindex directive
    

Google states that one of these conditions should exist before a removal notification is sent. 

For an expired job page, choose a treatment based on the user experience:

*   Return 404 or 410 when the position is permanently gone.
    
*   Keep the page temporarily if it contains useful closure information, but remove unsupported job structured data.
    
*   Redirect only when there is a genuinely equivalent replacement—not merely to the homepage.
    

Do not continue submitting URL\_UPDATED for a vacancy that is no longer available.

**Common Google Indexing API Problems**
=======================================

**401 Unauthorized**
--------------------

Likely causes include:

*   Missing access token
    
*   Expired token
    
*   Incorrect OAuth scope
    
*   Invalid private key
    
*   The wrong service-account credential
    

Confirm that the application requests the indexing scope and is loading the intended JSON key.

**403 Forbidden**
-----------------

Possible reasons include:

*   The service account is not an owner of the Search Console property
    
*   The URL falls outside the verified property
    
*   The API is not enabled
    
*   The project lacks approval
    
*   The request violates an access restriction
    

Check the exact property variant, including HTTP, HTTPS, subdomain, and path.

**400 Bad Request**
-------------------

Review:

*   Request JSON
    
*   URL format
    
*   Notification type
    
*   Content-Type header
    
*   Required fields
    

The supported notification values are URL\_UPDATED and URL\_DELETED.

**429 Too Many Requests**
-------------------------

The project has exceeded a per-minute or daily quota.

Queue the request for later and use exponential backoff. Do not create parallel accounts to evade the limit.

**The Request Succeeds but the Page Is Not Indexed**
----------------------------------------------------

A successful notification does not override normal search-engine indexing decisions.

Check:

*   Structured-data eligibility
    
*   Robots access
    
*   The noindex tag
    
*   HTTP response
    
*   Canonical URL
    
*   Content quality
    
*   Duplicate pages
    
*   Mobile rendering
    
*   Search Console status
    

Google may crawl a page and still decide not to index it.

**Is the Google Indexing API a Bulk Link Indexer?**
===================================================

No.

Although it supports batches, the official API is not a general **bulk link indexer** for backlinks or arbitrary URLs.

The API’s eligible-content restriction remains in place regardless of whether you submit one URL or 100 in a batch. 

Do not use it as a free tool to index backlinks on Google when the donor pages are ordinary guest posts, profiles, or directory submissions.

For backlinks, you generally do not control:

*   The publisher’s Search Console property
    
*   Structured data
    
*   The external sitemap
    
*   Internal linking
    
*   Server access
    
*   API credentials
    

A dedicated backlink indexer is more suitable for that workflow.

**How to Auto-Index Ordinary Pages That Are Not Eligible**
==========================================================

For blog posts, products, service pages, and other standard content, use a different process.

**Use XML sitemap submission**
------------------------------

Keep an updated sitemap containing the canonical URLs you want Google to discover.

A sitemap supports site-wide discovery, but Google treats submission as a hint rather than a guarantee. Google recommends Search Console URL Inspection for a few important pages and sitemaps for larger collections. 

**Add strong internal links**
-----------------------------

Connect every important page to existing content using crawlable links.

A new article linked from a relevant topic hub has a clearer discovery path than an orphan URL appearing only in a sitemap.

**Use Search Console for selected pages**
-----------------------------------------

URL Inspection can request indexing for individual owned pages and provide useful diagnostic information.

Do not submit the same unchanged URL repeatedly. Another request will not correct weak content, canonical conflicts, noindex, or server problems.

**Use a dedicated Google URL indexer for scale**
------------------------------------------------

A third-party **Google indexing tool online** can be useful when:

*   You need to submit ordinary pages in bulk
    
*   The URLs belong to several domains
    
*   You are processing backlinks
    
*   You need an API for automation
    
*   A priority page requires faster crawl discovery
    
*   Search Console ownership is unavailable
    

IndexBolt’s API is separate from Google’s official Indexing API. It accepts between one and 1,000 public HTTP or HTTPS URLs per submission, offers normal and instant modes, tracks submissions, and uses bearer-token authentication. Invalid URLs are filtered without consuming credits. 

[IndexBolt](https://www.indexbolt.com/) currently offers:

*   Standard processing at one credit per URL
    
*   Instant Priority at ten credits per URL
    
*   Typical crawl targets of approximately six hours for Standard and one hour for Instant
    
*   Non-expiring credits
    
*   100 free starting credits 
    

This makes it a more appropriate option for regular pages and external backlinks that do not qualify for Google’s official API.

**Start automating general URL submissions with 100 free IndexBolt credits.** 

**Google Indexing API vs. IndexBolt API**
=========================================

The two services should not be confused.

The official Google Indexing API:

*   Is provided by Google
    
*   Is free
    
*   Requires Search Console ownership
    
*   Uses OAuth 2.0
    
*   Is limited to qualifying job and livestream pages
    
*   Provides a default daily quota
    
*   Sends update or deletion notifications
    

The IndexBolt API:

*   Is a third-party Google indexing service
    
*   Supports general public URLs and backlinks
    
*   Uses an IndexBolt bearer key
    
*   Accepts up to 1,000 URLs per submission
    
*   Provides Standard and Instant Priority modes
    
*   Deducts credits per submitted URL
    
*   Tracks submissions through the IndexBolt dashboard and API 
    

Use the official API when the content is eligible. Use a general URL indexing service when it is not.

**Fastest Way to Index New Blog Posts**
=======================================

The public Google Indexing API is not the correct route for ordinary blog content.

A better publishing workflow is:

1.  Publish the complete article.
    
2.  Confirm that the URL returns 200 OK.
    
3.  Check the canonical.
    
4.  Remove accidental noindex rules.
    
5.  Add links from established related posts.
    
6.  Include the new address in the sitemap.
    
7.  Request indexing in Search Console when the page is important.
    
8.  Submit the URL through a standard or priority indexer when additional discovery is needed.
    
9.  Monitor site indexing status.
    
10.  Improve the page rather than repeatedly resubmitting it if Google has already crawled it.
    

This process is also the practical answer to how to get pages indexed by Google quickly without misusing the official API.

**Frequently Asked Questions**
==============================

**Can the Google Indexing API index any page?**
-----------------------------------------------

No. Google officially limits it to pages containing qualifying JobPosting or BroadcastEvent structured data. 

**Is the Google Indexing API free?**
------------------------------------

Yes. Google does not charge for using it, although quotas apply. 

**Does an HTTP 200 response mean my page is indexed?**
------------------------------------------------------

No. It means Google accepted the notification and may attempt to recrawl the URL. 

**Can I submit several URLs at once?**
--------------------------------------

Google allows up to 100 API calls in one batch request. Each URL still counts separately toward quota. 

**What is the default daily quota?**
------------------------------------

The initial default is 200 publish requests per project per day. Additional usage requires approval. 

**Can I use the API as a backlink indexer?**
--------------------------------------------

Not for ordinary backlink pages. The API’s supported page-type restriction still applies.

**How do I check whether the URL is actually indexed?**
-------------------------------------------------------

Use URL Inspection in Google Search Console. The API metadata endpoint only reports the last received notification. 

**Should I delete the service-account JSON after setup?**
---------------------------------------------------------

Your application still needs a secure authentication method. Store the key in an approved secrets manager or protected server location rather than deleting it without replacing the authentication configuration.

**Can I put the JSON key in a WordPress plugin?**
-------------------------------------------------

Do not place a private service-account key in a publicly accessible plugin directory or client-side code. Keep authentication on the server and restrict file access.

**What should I use for ordinary pages?**
-----------------------------------------

Use internal linking, XML sitemaps, Search Console, and a general website indexer tool for bulk or priority discovery.

**Final Verdict**
=================

The Google Indexing API can automate crawl notifications effectively—but only for eligible job-posting and livestream pages.

A correct implementation requires:

1.  Valid supported structured data
    
2.  A verified Search Console property
    
3.  A Google Cloud project
    
4.  An enabled Indexing API
    
5.  A service account
    
6.  Delegated Search Console ownership
    
7.  OAuth authentication
    
8.  Secure credential storage
    
9.  Update and deletion triggers
    
10.  Quota monitoring and error handling
    

The API can notify Google soon after an eligible page is created, updated, or removed. It cannot guarantee indexing, rankings, or organic search visibility.

For normal blog posts, commercial pages, guest posts, and backlinks, do not misuse the official API. Build natural discovery through internal links and sitemaps, use Search Console for owned priority URLs, and choose a dedicated Google URL indexer when you need bulk submission or faster crawl processing.

**Automate ordinary page and backlink submissions with IndexBolt’s:** [**https://www.indexbolt.com/register**](https://www.indexbolt.com/register)
