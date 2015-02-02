## User

```javascript
{
  name: String,
  email: String,
  profile: UserProfile
  
  // Also includes authentication data
}
```

## UserProfile

```javascript
{
  location: String, // Google maps compatible string
  photo: String, // URL to photo. (upload to service?)
  phone: String,
  services: [{
    name: String,
    description: String,
    availability: [{
      datetime: String, // ISO 8601 datetime string w/ timezone
      duration: String // Formatted like this: "[value] [unit]" (eg "2 hours")
      price: Number,
      notes: String,
      available: ServiceBooking // If null/undefined then available
    }]
  }]
}
```

## ServiceBooking

```javascript
{
  user: User
}
```