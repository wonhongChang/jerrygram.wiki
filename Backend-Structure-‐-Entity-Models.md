# Backend Entity Models

This page describes the core database models for the Jerrygram backend, built with ASP.NET Core and Entity Framework Core.

---

## ✅ Entities Overview

### 🧑‍💼 User
- `Id` (Guid): Primary key
- `Username`, `Email`, `PasswordHash`, `ProfileImageUrl`
- Navigation:
  - `Posts`, `Comments`
  - `Followers`, `Followings` (via `UserFollow`)
  - `Likes` (via `PostLike`)
- Indexes:
  - `Email` (unique)
  - `Username` (unique)

---

### 🖼 Post
- `Id` (Guid)
- `ImageUrl`, `Caption`
- `UserId` (FK to User)
- Navigation: `Comments`, `Likes`

---

### 💬 Comment
- `Id`, `Content`
- `UserId`, `PostId`

---

### ❤️ PostLike
- Composite Key: `UserId + PostId` (unique index)

---

### 👥 UserFollow
- Composite Key: `FollowerId + FollowingId` (unique index)
- Both point to `User` entity

---

## ⚙️ EF Core Configuration

- Configured in `AppDbContext.cs`
  - Fluent API used for:
    - Relationships
    - Indexes
    - Unique constraints
    - Seed data (admin user, sample post/comment)
- Nullable reference types respected

---

## 🧪 Migration

- Migration: `InitialSchema`
- Applied via `Update-Database`
- Tables created:
  - `Users`, `Posts`, `Comments`, `PostLikes`, `UserFollows`

---

## 📌 Next Steps

- Implement controller endpoints (`UserController`, `PostController`)
- Add authentication/authorization middleware
