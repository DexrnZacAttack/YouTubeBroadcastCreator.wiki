To use YouTubeBroadcastCreator, you need a `secrets.json` file containing tokens for a Google Cloud project used to authenticate you and get API access.

1. Go to https://console.cloud.google.com/
2. Click on the `Select a project` button at the top left, and click `New Project` on the top right of the opened dialog.
   - Name the project whatever, it doesn't matter.
3. Click on the notification bell in the top right corner, and click on `Select project` in the newly received notification
   - After this, you should now be on a page with a sidebar containing 'Products'
4. Click on `APIs & Services` in the sidebar
5. On the same sidebar, click `Library`
   - Now you should be on the 'API Library' webpage
6. Click on the search bar in the center of the page, and type 'YouTube', and press enter
7. Click on `YouTube Data API v3`, and on the 'Product details' page, click Enable
   - You will be taken back to the `APIs & Services` webpage
8. On the sidebar, click on `OAuth consent screen`
9. You will see a message titled `Google Auth Platform not configured yet`, click the `Get started` button found below.
10. Give the app a name, this is what you will see when YBCC asks you to 'Sign in with Google'
11. Fill in all the rest of the required fields as needed until step 12.
12. In the `Audience` section, select `External`
13. Continue to fill out the rest of the sections and create the configuration.
    - You will be on a page titled `Google Auth Platform / Overview`
14. From here, open the 'Navigation Menu' (the three lines at the top left corner of the screen)
15. Click on `APIs & Services` under 'Products'
16. On the sidebar, click `Credentials`
17. Click on `Create credentials` found at the top of the page, and click `OAuth client ID` in the dropdown
    - You will be brought to a page to create the OAuth client ID
19. In the `Application type` dropdown, select `Desktop App`
    - The name below does not matter.
    - Do not select 'Use this client for an AI-powered agent'
20. Click the `Create` button
    - You will be shown a modal with the title `OAuth client created`, it is important that you do **NOT** close this screen.
21. At the bottom of the modal, there will be a button titled `Download JSON`, click that.

**You now have your secrets.json.**