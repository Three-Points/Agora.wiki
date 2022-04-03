## About "Agora"
> The propuse of this project is to create a minimal Single Page Application with ReactJS.

[![Website](https://img.shields.io/badge/Website-ECEFF4?style=for-the-badge&logo=iCloud&logoColor=2E3440)](https://three-points.github.io/Agora/)
[![API](https://img.shields.io/badge/API_v0.1.0-ECEFF4?style=for-the-badge&logo=Swagger&logoColor=2E3440)](https://github.com/Three-Points/Agora/blob/development/docs/agora.yaml)

### Author
> Person who write a post in Agora named as AWritter.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/author/{id}` | **GET** | Find an author by ID. |

**Response:**
```JSON
{
  "id": 1,
  "username": "paeolohiram",
  "description": "Traveler lover and photographer",
  "avatar": "https://randomuser.me/api/portraits/men/32.jpg"
}
```

### Post
> Resource created by AWritter.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/posts` | **GET** | Return all posts in the database (max. 10 posts). |
| `/post/{id}` | **PATCH** | Rank the popularity (like or dislike) of a post. |

**Response:**
```JSON
{
  "results": [
    {
      "id": 3,
      "image": "https://images.unsplash.com/photo-1527631746610-bca00a040d60?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1974&q=80",
      "description": "Some quick example to build on the card title and make up the bulk the card's content.",
      "like": 100,
      "comments": 15,
      "author": {
        "id": 1,
        "username": "paeolohiram",
        "description": "Traveler lover and photographer",
        "example": "https://randomuser.me/api/portraits/men/32.jpg"
      }
    }
  ]
}
```