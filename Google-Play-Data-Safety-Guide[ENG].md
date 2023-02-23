# Google Play Data Safety
Below is a table of the types of data collected by Bidmad and the Ad Networks that work with Bidmad.<br>
The final answer may be different if other SDKs are used together or if only some of the networks supported by Bidmad are used.

-------
## Data collection and security section
<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="80%">Question</th>
      <th width="20%">Answer</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Does your app collect or share any of the required user data types?</td>
      <td align="center">O</td>
    </tr>
    <tr>
      <td>Is all of the user data collected by your app encrypted in transit?</td>
      <td align="center">X</td>
    </tr>
    <tr>
      <td>do you provide a way for users to request that their data is deleted?</td>
      <td align="center">O</td>
    </tr>
  </tbody>
</table>

## Data types section
<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="15%">Data</th>
      <th width="50%">Description</th>
      <th width="10%">Collect / Share</th>
      <th width="15%">Collector</th>
      <th width="10%">Remark</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=5 align="left">1. Location</th>
    </tr>
    <tr>
      <td>Approximate location</td>
      <td>User or device physical location to an area greater than or equal to 3 square kilometers</td>
      <td align="center">Collected / Shared</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <td>Precise location</td>
      <td>User or device physical location within an area less than 3 square kilometers</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">2. Personal info</th>
    </tr>
    <tr>
      <td>Name</td>
      <td>Such as first or last name</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Email address</td>
      <td>A user’s email address</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>User IDs</td>
      <td>Such as account ID, account number, account name</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Address</td>
      <td>Such as user's mailing address or home address</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Phone number</td>
      <td>A user's phone number</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Race and ethnicity</td>
      <td>A user's Race and Ethnicity</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Political or religious beliefs</td>
      <td>A user's political or religious beliefs</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sexual orientation</td>
      <td>A user's sexual orientation</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Other info</td>
      <td>A user's date of birth, gender, military service, etc</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">3. Financial info</th>
    </tr>
    <tr>
      <td>User payment info</td>
      <td>Information about a user’s financial accounts such as credit card number</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Purchase history</td>
      <td>Information about purchases or transactions a user has made</td>
      <td align="center">Collected / Shared</td>
      <td>Ad Network</td>
      <td>When UnityAds Acquire Optimization feature is enabled</td>
    </tr>
    <tr>
      <td>Credit score</td>
      <td>Information about a user’s credit score</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Other financial info</td>
      <td>Any other financial information such as user salary or debts</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">4. Health and fitness</th>
    </tr>
    <tr>
      <td>Health info</td>
      <td>Information about a user's health, such as medical records or symptoms</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Fitness info</td>
      <td>Information about a user's fitness, such as exercise or other physical activity</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">5. Messages</th>
    </tr>
    <tr>
      <td>Emails</td>
      <td>A user’s emails including the email subject line, sender, recipients, and the content of the email</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>SMS</td>
      <td>A user’s text messages including the sender, recipients, and the content of the message</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Other in-app messages</td>
      <td>Any other types of messages. For example, instant messages or chat content</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">6. Photos and videos</th>
    </tr>
    <tr>
      <td>Photos</td>
      <td>A user’s photos</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Videos</td>
      <td>A user’s videos</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">7. Audio files</th>
    </tr>
    <tr>
      <td>Voice or sound recordings</td>
      <td>A user’s voice such as a voicemail or a sound recording</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Music files</td>
      <td>A user’s music files</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Other audio files</td>
      <td>Any other user-created or user-provided audio files</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">8. Files and docs</th>
    </tr>
    <tr>
      <td>Files and docs</td>
      <td>A user’s files or documents, or information about their files or documents such as file names</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">9. Calendar</th>
    </tr>
    <tr>
      <td>Calendar events</td>
      <td>Information from a user’s calendar such as events, event notes, and attendees</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">10. Contacts</th>
    </tr>
    <tr>
      <td>Contacts</td>
      <td>Information about the user’s contacts such as contact names, message history, contact frequency, interaction duration and call history</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">11. App activity</th>
    </tr>
    <tr>
      <td>App interactions</td>
      <td>For example, the number of times they visit a page or sections they tap on</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>In-app search history</td>
      <td>Information about what a user has searched for in your app</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Installed apps</td>
      <td>Information about the apps installed on a user's device</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Other user-generated content</td>
      <td>For example, user bios, notes, or open-ended responses</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Other actions</td>
      <td>such as gameplay, likes, and dialog options</td>
      <td align="center">Collected / Shared</td>
      <td>Bidmad / Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">12. Web browsing</th>
    </tr>
    <tr>
      <td>Web browsing history</td>
      <td>Information about the websites a user has visited</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">13. App info and performance</th>
    </tr>
    <tr>
      <td>Crash logs</td>
      <td>For example, the number of times your app has crashed, stack traces, or other information directly related to a crash</td>
      <td align="center">Collected / Shared</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <td>Diagnostics</td>
      <td>For example battery life, loading time, latency, framerate, or any technical diagnostics</td>
      <td align="center">Collected / Shared</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <td>Other app performance data</td>
      <td>Any other app performance data not listed here</td>
      <td align="center">Collected / Shared</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">14. Device or other IDs</th>
    </tr>
    <tr>
      <td>Device or other IDs</td>
      <td>Identifiers that relate to an individual device, browser or app. For example, an IMEI number, MAC address, Widevine Device ID, Firebase installation ID, or advertising identifier</td>
      <td align="center">Collected / Shared</td>
      <td>Bidmad / Ad Network</td>
      <td></td>
    </tr>
  </tbody>
</table>

## Data usage and handling section
<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="20%">Data</th>
      <th width="10%">Ephemeral</th>
      <th width="10%">Required</th>
      <th width="60%">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=4 align="left">1. Location</th>
    </tr>
    <tr>
      <td>Approximate location</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to display or target ads or marketing communications, or measuring ad performance</td>
    </tr>
    <tr>
      <th colspan=4 align="left">3. Financial info</th>
    </tr>
    <tr>
      <td>Purchase history</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to display or target ads or marketing communications, or measuring ad performance</td>
    </tr>
    <tr>
      <th colspan=4 align="left">11. App activity</th>
    </tr>
    <tr>
      <td>Other actions</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to display or target ads or marketing communications, or measuring ad performance</td>
    </tr>
    <tr>
      <th colspan=4 align="left">13. App info and performance</th>
    </tr>
    <tr>
      <td>Crash logs</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to collect data about how users use the app or how it performs</td>
    </tr>
    <tr>
      <td>Diagnostics</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to collect data about how users use the app or how it performs</td>
    </tr>
    <tr>
      <td>Other app performance data</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to collect data about how users use the app or how it performs</td>
    </tr>
    <tr>
      <th colspan=4 align="left">14. Device or other IDs</th>
    </tr>
    <tr>
      <td>Device or other IDs</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>Used to display or target ads or marketing communications, or measuring ad performance</td>
    </tr>
  </tbody>
</table>