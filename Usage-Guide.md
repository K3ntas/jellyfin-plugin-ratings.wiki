# Usage Guide

## Rating Media

### How to Rate

1. Open any movie, TV show, or media item in Jellyfin
2. Find the rating stars below the title/logo
3. Hover over the stars to preview your rating
4. Click a star (1-10) to submit your rating
5. Your rating is saved immediately

![Rating filled stars](https://raw.githubusercontent.com/K3ntas/jellyfin-plugin-ratings/main/images/rating-filled-stars.png)

### Viewing Ratings

- **Your rating**: Displayed with highlighted/filled stars
- **Average rating**: Shown as "X.X/10" with total count
- **All user ratings**: Hover over stars to see detailed popup

### Changing Your Rating

Simply click a different star to update your rating.

### Deleting Your Rating

Click your currently selected star again to remove your rating.

---

## Card Overlays

Rating badges automatically appear on media cards throughout Jellyfin.

![Card badges](https://raw.githubusercontent.com/K3ntas/jellyfin-plugin-ratings/main/images/rating-card-badges.png)

- Badges show the average rating (e.g., "7.5")
- Only cards with ratings display badges
- Badges load lazily for performance

---

## Live Chat

### Opening Chat

Click the **chat icon** in the header to open the chat panel.

![Chat interface](https://raw.githubusercontent.com/K3ntas/jellyfin-plugin-ratings/main/images/chat-interface.png)

### Public Chat

1. Type your message in the input box
2. Press **Enter** or click **Send**
3. Your message appears with a blue bubble on the right
4. Others' messages appear with grey bubbles and avatars on the left

### Sending GIFs

1. Click the **GIF button** in the chat input
2. Search for a GIF
3. Click a GIF to send it
4. The GIF is sent immediately (your text stays in the input)

### Sending Emojis

1. Click the **emoji button** in the chat input
2. Select an emoji from the picker
3. The emoji is added to your message

### Online Users

The chat header shows how many users currently have chat open.

---

## Private Messages (DMs)

### Starting a DM

To start a private conversation with another user:

1. **Type `/` followed by username** - e.g., `/john` or `/admin` in the message box
2. **Select from dropdown** - A list of matching users appears as you type
3. **Click on user** - Opens a new DM tab for that conversation

You can also click on a user's avatar in the public chat to start a DM with them.

![Chat notification](https://raw.githubusercontent.com/K3ntas/jellyfin-plugin-ratings/main/images/chat-notification.png)

### Switching Conversations

Use the tabs at the top of the chat to switch between:
- **Public** - the main public chat
- **DM tabs** - private conversations with individual users

### Notification Badge

- The chat icon shows a badge with the count of conversations with unread messages
- Individual DM tabs show unread message indicators
- Notifications work even when chat is closed (background polling)

### Closing a DM Tab

Click the **X** on any DM tab to close that conversation.

---

## New Media Notifications

### Enabling/Disabling

Use the toggle switch in the Jellyfin header (near the search field) to enable or disable notifications.

### What Gets Notified

- New movies added to your library
- New TV series added
- New episodes (grouped if multiple at once)

### Notification Format

- **Movies**: Title (Year)
- **Series**: Series Name (Year)
- **Episodes**: "Series Name S01 - Episode X" or "Episodes X-Y"

### Clicking Notifications

Click a notification to navigate directly to that media item.

---

## Latest Media Button

Click the **Latest Media** button in the header (replaced Sync Play) to see:
- Your 50 most recently added movies and series
- Thumbnail, title, year, and type badge for each item
- Time-ago indicator (e.g., "5 min ago", "2 d ago")

Click any item to navigate to it.

---

## Media Request System

### For Users

#### Submitting a Request

1. Click the **"Request Media"** button in the header
2. Fill in the form:
   - **Title** (required): Name of the movie or show
   - **Type**: Movie, TV Series, Anime, Documentary, etc.
   - **Notes** (optional): Season info, year, any details
3. Click **Submit Request**

![User request form](https://raw.githubusercontent.com/K3ntas/jellyfin-plugin-ratings/main/images/request-form-user.png)

#### Tracking Your Requests

Your requests appear in the "Your Requests" section:
- **Pending**: Request submitted, waiting for admin
- **Processing**: Admin is working on it
- **Done**: Request fulfilled!

#### When Request is Fulfilled

When an admin marks your request as "Done" with a media link:
- Status changes to "Done" with timestamp
- A **"Watch Now"** button appears
- Click to go directly to the media

#### Requesting Deletion

From "Your Requests":
- **"Request to delete request"** - cancel a pending/processing request
- **"Request to delete media"** - request removal of fulfilled media
- Maximum 3 deletion requests per media item

---

### For Admins

#### Notification Badge

Admins see a red badge on the "Request Media" button showing pending requests (includes deletion requests).

#### Managing Requests

1. Click the **"Request Media"** button
2. Use tabs: **Manage Media Requests** and **Deletion Requests**
3. View all user requests with details
4. Use the dropdown to change status: Pending → Processing → Done

#### Fulfilling a Request

1. Add the requested media to Jellyfin
2. Copy the media's URL from Jellyfin
3. In the request panel, paste the URL in the "Media Link" field
4. Change status to **Done**
5. User will see a "Watch Now" button

#### Handling Deletion Requests

1. Open the **Deletion Requests** tab
2. For media deletion: choose schedule (~1h, 1 day, 1 week, 1 month)
3. For request deletion: approve to remove the original request
4. Reject with a custom reason using the styled modal

#### Banning Users

1. Scroll to the **Banned Users** section in any admin tab
2. Select a user from the dropdown
3. Choose duration: 1 day, 1 week, 1 month, or permanent
4. Click **Ban User**
5. Click **Unban** to lift a ban

---

## Netflix-Style View

If enabled in plugin settings, Movies and TV Shows pages display in Netflix-style horizontal rows organized by genre.

![Netflix view](https://raw.githubusercontent.com/K3ntas/jellyfin-plugin-ratings/main/images/netflix-view.png)

- Use arrow buttons to scroll each row
- Rating badges appear on each card
- Click any card to open the media

---

## Changing Language

Click the language dropdown in the UI to select from 16 supported languages:
English, Spanish, Chinese, Portuguese, Russian, Japanese, German, French, Korean, Italian, Turkish, Polish, Dutch, Arabic, Hindi, Lithuanian.

---

## Settings

Access plugin settings via **Dashboard → Plugins → Ratings → Settings**

Available options:
- Enable/disable Netflix view
- Enable/disable Request Media button
- Enable/disable notifications
- Enable/disable Latest Media button
- Enable/disable Live Chat
- Group episodes in notifications
- Set default language
- Badge display profiles (customize rating widget appearance)
