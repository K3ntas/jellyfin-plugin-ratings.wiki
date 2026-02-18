# API Documentation

The Ratings plugin exposes a RESTful API for all functionality. All endpoints require Jellyfin authentication unless noted.

---

## Base URL

```
http://your-jellyfin-server:8096/Ratings
```

---

## Authentication

All requests require a valid Jellyfin API key or authentication token in the header:

```
Authorization: MediaBrowser Token="your-token-here"
```

Or use the `X-Emby-Token` header.

---

## Ratings Endpoints

### Submit/Update Rating

**POST** `/Ratings/Items/{itemId}/Rating`

Submit or update a rating for a media item.

**Parameters:**
| Name | Type | Location | Description |
|------|------|----------|-------------|
| itemId | GUID | Path | The media item ID |
| rating | int | Query | Rating value (1-10) |

**Example:**
```bash
curl -X POST "http://localhost:8096/Ratings/Items/abc123/Rating?rating=8" \
  -H "Authorization: MediaBrowser Token=\"your-token\""
```

**Response:** `200 OK` on success

---

### Get Rating Statistics

**GET** `/Ratings/Items/{itemId}/Stats`

Get rating statistics for a media item.

**Response:**
```json
{
  "averageRating": 7.5,
  "totalRatings": 12,
  "userRating": 8,
  "distribution": [0, 0, 1, 0, 2, 3, 2, 3, 1, 0]
}
```

---

### Get Detailed Ratings

**GET** `/Ratings/Items/{itemId}/DetailedRatings`

Get all user ratings for a media item.

**Response:**
```json
{
  "ratings": [
    {
      "userId": "user-guid-1",
      "userName": "John",
      "rating": 8,
      "timestamp": "2026-02-18T10:00:00Z"
    }
  ]
}
```

---

### Delete Rating

**DELETE** `/Ratings/Items/{itemId}/Rating`

Delete the current user's rating for a media item.

---

## Notification Endpoints

### Get Notifications

**GET** `/Ratings/Notifications?since={ISO8601}`

Get new media notifications since a timestamp.

**Response:**
```json
{
  "notifications": [
    {
      "id": "notif-guid",
      "itemId": "item-guid",
      "title": "The Matrix",
      "year": 1999,
      "type": "Movie",
      "imageUrl": "/Items/item-guid/Images/Primary",
      "createdAt": "2026-02-18T12:00:00Z"
    }
  ]
}
```

---

### Send Test Notification (Admin Only)

**POST** `/Ratings/Notifications/Test`

Send a test notification with a random media item from the library.

---

### Get Plugin Config

**GET** `/Ratings/Config`

Get the plugin configuration (AllowAnonymous).

---

## Media Request Endpoints

### Create Request

**POST** `/Ratings/Requests`

**Body:**
```json
{
  "title": "The Matrix 5",
  "type": "Movie",
  "notes": "Coming out next year"
}
```

---

### Get All Requests

**GET** `/Ratings/Requests`

Get all media requests (users see their own, admins see all).

---

### Update Request Status (Admin Only)

**POST** `/Ratings/Requests/{requestId}/Status?status={status}&mediaLink={url}`

Status values: "Pending", "Processing", "Done"

---

### Delete Request (Admin Only)

**DELETE** `/Ratings/Requests/{requestId}`

---

## Deletion Request Endpoints

### Create Deletion Request

**POST** `/Ratings/DeletionRequests`

**Body:**
```json
{
  "requestId": "original-request-guid",
  "type": "DeleteMedia"
}
```

Types: "DeleteRequest" or "DeleteMedia"

---

### Get Deletion Requests

**GET** `/Ratings/DeletionRequests`

Get all deletion requests (users see their own, admins see all).

---

### Admin Action on Deletion Request

**POST** `/Ratings/DeletionRequests/{requestId}/Action?action={action}&delay={delay}&reason={reason}`

- action: "approve" or "reject"
- delay (optional): "1h", "1d", "1w", "1m"
- reason (optional): rejection reason text

---

## User Ban Endpoints

### Create Ban (Admin Only)

**POST** `/Ratings/Bans?userId={id}&banType={type}&duration={duration}`

- banType: "MediaRequest" or "DeletionRequest"
- duration: "1d", "1w", "1m", "permanent"

---

### Get Active Bans (Admin Only)

**GET** `/Ratings/Bans?banType={type}`

---

### Check If Current User Is Banned

**GET** `/Ratings/Bans/Check?banType={type}`

---

### Lift a Ban (Admin Only)

**DELETE** `/Ratings/Bans/{banId}`

---

## Live Chat Endpoints

### Get Chat Messages

**GET** `/Ratings/Chat/Messages?since={ISO8601}`

Get public chat messages since a timestamp.

**Response:**
```json
{
  "messages": [
    {
      "id": "msg-guid",
      "userId": "user-guid",
      "userName": "John",
      "userAvatar": "/Users/user-guid/Images/Primary",
      "content": "Hello everyone!",
      "gifUrl": null,
      "timestamp": "2026-02-18T12:00:00Z"
    }
  ]
}
```

---

### Send Chat Message

**POST** `/Ratings/Chat/Messages`

**Body:**
```json
{
  "content": "Hello everyone!",
  "gifUrl": null
}
```

---

### Delete Chat Message

**DELETE** `/Ratings/Chat/Messages/{id}`

Delete a message (admin can delete any, users can delete own).

---

### Get Online Users

**GET** `/Ratings/Chat/Users/Online`

Get users currently active in chat.

---

### Send Heartbeat

**POST** `/Ratings/Chat/Heartbeat`

Update online presence (called automatically when chat is open).

---

## Private Message (DM) Endpoints

### Search Users for DM

**GET** `/Ratings/Chat/DM/Users?query={search}`

Search users for DM autocomplete. Excludes self.

**Response:**
```json
{
  "users": [
    {
      "id": "user-guid",
      "name": "John",
      "avatar": "/Users/user-guid/Images/Primary"
    }
  ]
}
```

---

### Get DM Conversations

**GET** `/Ratings/Chat/DM/Conversations`

Get user's DM threads with unread counts.

**Response:**
```json
{
  "conversations": [
    {
      "userId": "other-user-guid",
      "userName": "John",
      "userAvatar": "/Users/user-guid/Images/Primary",
      "lastMessage": "See you later!",
      "lastTimestamp": "2026-02-18T12:00:00Z",
      "unreadCount": 3
    }
  ]
}
```

---

### Get DM Messages

**GET** `/Ratings/Chat/DM/{userId}/Messages?since={ISO8601}`

Get messages with a specific user. Only returns messages where current user is sender or recipient.

---

### Send DM

**POST** `/Ratings/Chat/DM/{userId}/Messages`

**Body:**
```json
{
  "content": "Hey, how are you?",
  "gifUrl": null
}
```

---

### Delete Own DM

**DELETE** `/Ratings/Chat/DM/Messages/{id}`

Delete your own DM message.

---

## Error Responses

All endpoints return standard HTTP error codes:

| Code | Description |
|------|-------------|
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid or missing authentication |
| 403 | Forbidden - Insufficient permissions or banned |
| 404 | Not Found - Item or request not found |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |

Error response body:
```json
{
  "error": "Error message description"
}
```
