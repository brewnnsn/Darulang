# Darulang website on Vercel

Files
- index.html : the whole website (opens at "/")
- api/signup.js : sign-up form handler (Vercel serverless function)

Deploy (pick one)
A. GitHub: put this folder in a GitHub repo, then on vercel.com choose Add New > Project, import the repo, leave the framework as "Other", and press Deploy.
B. Command line: install Node.js, run `npm i -g vercel`, open a terminal in this folder, run `vercel` and follow the prompts, then `vercel --prod`.

Add the Task 3 chatbot (your groupmate sends you ONE of these from Chatbase)
1. Iframe link: open index.html, put the src="..." value in CHATBOT_IFRAME_URL near the top of the script. The chat fills the Chat page and the "Chat with us" button leads to it.
2. Bubble script: paste Chatbase's <script> at the spot marked "CHATBOT BUBBLE" just before </body>, then set CHATBOT_BUBBLE=true. Chatbase's own bubble appears on every page and our Chat button hides.
Then open the live site and check the chat works.

Make the sign-up form work
1. Create a free Brevo account, make a contact list and note its number.
2. In Vercel: Project > Settings > Environment Variables, add BREVO_API_KEY and BREVO_LIST_ID (optional: NOTIFY_EMAIL and SENDER_EMAIL to get the website message by email).
3. Redeploy, submit the form on the live site and check the contact appears in Brevo.
Until this is set up, the form tells visitors it is in demo mode and nothing is stored.

Images
Add AI-generated photos to the IMGS object near the top of the script (keys p1 to p8, plus hero in version B) to replace the illustrations.

Note: the AI photo check and AI stylist call Claude only when the page is opened from its claude.ai link. On Vercel they still run, but the photo check shows only the photo-quality results and the stylist uses style rules.
