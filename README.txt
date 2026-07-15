DREAM DRAMA - PURE FRONT-END PROTOTYPE V2

This version was revised to match the supplied reference video more closely.
It remains a pure front-end simulation: no server, database or real payment is used.

MAIN CHANGES
------------
1. Mobile-first layout remains phone-sized on desktop instead of expanding into a wide desktop site.
2. Full-screen vertical video player with overlay title, actions, progress and playback speed.
3. Right-side Mute, Save, Like, Episode and More controls.
4. Episode drawer with locked episode indicators.
5. Simulated paid episode unlock flow.
6. Simulated login/email linking and coin recharge.
7. Recharge and consumption record pages.
8. Personal Center redesigned with balance, Save, Like, Watch history, records, feedback and contact options.
9. First-visit onboarding guide.
10. All state is stored locally with browser localStorage.

FILES
-----
Home.html          Home and onboarding
player.html        Vertical player, episode list and unlock flow
discover.html      Search and filters
profile.html       Personal Center and coin shop
favorites.html     Saved dramas
likes.html         Liked dramas
history.html       Watch history
records.html       Recharge and consumption records
css/style.css      Shared mobile-first styling
js/data.js         Drama, episode and pricing data
js/app.js          All interactions

HOW TO RUN
----------
1. Open this entire folder in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click Home.html.
4. Choose Open with Live Server.

RESET THE DEMO
--------------
Open browser developer tools, go to Application / Storage / Local Storage,
and remove keys beginning with dreamDrama.

REPLACE MEDIA
-------------
Edit js/data.js.
For local files, create folders such as images/ and videos/, then use paths like:
poster: "images/poster-1.jpg"
video: "videos/drama-1-episode-1.mp4"

The included sample video URLs are public demo media and can be replaced.