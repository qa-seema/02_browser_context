 
 
 
 - Using inbuilt page fixture that gives one ready-to-use page
 - a browser context is a separate session container, and a fresh context starts with isolated state.
 - /login using the base URL configured in playwright.config.ts
 - set a simple retry value in congig file | retries : 1
 - Assert page title, email field and Sign In button is visible.
 - use built-in page fixture to open the login page, fill email field with beginner@sample.com, 
   and confirm the same field still shows that value.
 - create a fresh isolated browser context and page, open the login page with the full application URL, 
   and confirm the Sign in to EventHub heading is visible while the email field starts empty. Close the isolated context 
   when finished.
 - Run the smoke suite across the configured browsers and confirm the same assertions execute for each project.
