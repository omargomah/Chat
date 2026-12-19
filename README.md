<div align="center">

# 💬 Real-Time MVC Chat

**A full-stack, real-time 1-on-1 chat app built with ASP.NET Core MVC (.NET 10) and SignalR.**

Live messaging, online presence, read receipts, message editing and deleting, and user profiles with cloud-hosted avatars.

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-14-239120?logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![SignalR](https://img.shields.io/badge/SignalR-Real--Time-0078D4)](https://learn.microsoft.com/aspnet/core/signalr/introduction)
[![EF Core](https://img.shields.io/badge/EF%20Core-10.0.10-6DB33F)](https://learn.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)](https://cloudinary.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [How Real-Time Messaging Works](#-how-real-time-messaging-works)
- [SignalR Hub Reference](#-signalr-hub-reference)
- [Routes](#-routes)
- [Data Model](#-data-model)
- [Security](#-security)
- [Getting Started](#-getting-started)
- [Configuration Reference](#-configuration-reference)
- [Project Structure](#-project-structure)
- [Database Migrations](#-database-migrations)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 📖 About

**MVC Chat** is a real-time web chat platform where registered users can find each other, start a conversation, and exchange messages instantly over WebSockets. It uses a clean, layered design. Controllers, a SignalR hub, services, repositories, a Unit of Work, entities, DTOs and view models each handle their own job.

The project is a hands-on showcase of:

- Server-to-client push with **ASP.NET Core SignalR**
- Cookie-based authentication with **ASP.NET Core Identity** (integer keys)
- **EF Core Code-First** with Fluent API configurations and migrations
- The **Repository + Unit of Work** pattern
- Third-party integrations: **Cloudinary** for images and **MailKit** for SMTP email

---

## ✨ Features

### 💬 Messaging
- **Real-time 1-on-1 messaging.** Messages are saved to the database and pushed to the receiver straight away.
- **Edit your own messages.** Changes show up live on both sides. Edited messages store a `LastUpdatedAt` timestamp.
- **Delete your own messages.** This is a soft delete (`IsDeleted`), and both users see it disappear live.
- **Read receipts.** WhatsApp-style ticks (grey for sent, blue for read). Messages are marked as read when the receiver opens the conversation.
- **Ownership checks.** Only the sender can edit or delete a message. The hub checks this on the server.
- **Message length limit.** Up to 3,000 characters.

### 👥 Contacts & Presence
- **Dynamic contact sidebar.** Shows every user with their avatar, last message, last message time and an **unread count** badge.
- **Live search.** Filter contacts by name as you type.
- **Online/offline status.** A green dot shows who is online, updated live through `UserOnline` and `UserOffline` events.
- **Multi-tab aware.** Each connection is tracked on its own, so a user only shows as offline once their **last** tab or device disconnects.

### 👤 User Profile
- View your profile details.
- Update your first and last name.
- **Upload a profile picture.** It goes to Cloudinary with automatic quality and format optimisation, and your old picture is removed from the cloud.
- A default avatar is used when you haven't uploaded a picture.

### 🔐 Authentication
- Register with first name, last name, email, phone number and password.
- Log in and log out with a secure auth cookie.
- Account lockout after repeated failed logins.

---

## 🛠 Tech Stack

| Category | Technology |
| --- | --- |
| **Framework** | ASP.NET Core MVC (.NET 10) |
| **Language** | C# 14 |
| **Real-Time** | ASP.NET Core SignalR · `@microsoft/signalr` 6.0.6 client (via LibMan / unpkg) |
| **Authentication** | ASP.NET Core Identity (`IdentityUser<int>`, `IdentityRole<int>`) |
| **ORM / Database** | Entity Framework Core 10.0.10 · SQL Server |
| **Media Storage** | CloudinaryDotNet 1.29.2 |
| **Email** | MailKit 4.17.0 (SMTP, STARTTLS / SSL) |
| **Frontend** | Razor Views (`.cshtml`), HTML5, CSS3, vanilla JavaScript, Font Awesome 6, Google Fonts (Outfit) |
| **Package Management** | NuGet · Library Manager (`libman.json`) |
| **IDE** | Visual Studio 2026 |

---

## 🏗 Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                         Browser                              │
│  Razor Views  ·  JavaScript  ·  SignalR JS Client            │
└───────────────┬───────────────────────────────┬──────────────┘
                │ HTTP (MVC / JSON)             │ WebSocket (/chatHub)
┌───────────────▼──────────────┐  ┌─────────────▼──────────────┐
│         Controllers          │  │          ChatHub           │
│ Auth · Chat · UserProfile    │  │ Send · Update · Delete     │
│ Home                         │  │ OnConnected/OnDisconnected │
└───────────────┬──────────────┘  └─────────────┬──────────────┘
                │                               │
┌───────────────▼───────────────────────────────▼──────────────┐
│                         Services                             │
│     CloudinaryService · ImageService · EmailService          │
├──────────────────────────────────────────────────────────────┤
│               Repositories + Unit of Work                    │
│  UserRepository · MessageRepository · UserConnectionRepo     │
├──────────────────────────────────────────────────────────────┤
│           ApplicationDbContext (EF Core + Identity)          │
└───────────────────────────────┬──────────────────────────────┘
                                │
                         ┌──────▼──────┐        ┌────────────┐
                         │ SQL Server  │        │ Cloudinary │
                         └─────────────┘        └────────────┘
```

**Design patterns used**

- **Repository pattern.** A generic `BaseRepository` plus specific repositories hide all data access.
- **Unit of Work.** `IUnitOfWork.SaveChangesAsync()` commits changes in one place.
- **Dependency Injection.** All repositories and services are registered as scoped in `Program.cs`.
- **Options pattern.** Strongly typed settings (`EmailConfigurations`, `CloudinaryConfigurations`, `ImageValidationConfigurations`) are bound from configuration.
- **Value Object.** `Picture` (URL and Cloudinary public ID) is owned by the `User` entity.
- **DTOs and ViewModels.** Domain entities are kept separate from the UI and the JSON responses.

---

## ⚡ How Real-Time Messaging Works

1. When the chat page loads, the browser opens a SignalR connection to **`/chatHub`**. The hub requires an authenticated user.
2. `OnConnectedAsync` saves the `ConnectionId` against the user in the **UserConnections** table and broadcasts **`UserOnline`**.
3. When you choose a contact, the page calls **`GET /Chat/GetConversation?targetUserId={id}`**. This returns the message history as JSON and marks the incoming messages as read.
4. Sending a message calls the hub method **`SendMessageToUser`**. The message is saved, then pushed to the receiver through **`ReceiveMessage`**, and the new message ID is returned to the sender.
5. Edits and deletes go through **`UpdateMessage`** and **`DeleteMessage`**. Both sides get **`MessageUpdated`** or **`MessageDeleted`**.
6. `OnDisconnectedAsync` removes the connection. If the user has no connections left, the hub broadcasts **`UserOffline`**.

---

## 📡 SignalR Hub Reference

**Endpoint:** `/chatHub` (requires authentication)

### Client → Server

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `SendMessageToUser` | `int receiverId, string message` | `int` (message ID) | Saves the message and pushes it to the receiver. Empty messages are ignored. |
| `UpdateMessage` | `int messageId, string newContent` | — | Edits a message you sent. |
| `DeleteMessage` | `int messageId` | — | Soft-deletes a message you sent. |

### Server → Client

| Event | Payload | Sent to |
| --- | --- | --- |
| `ReceiveMessage` | `id, senderId, receiverId, content, time, lastUpdatedAt` | Receiver |
| `MessageUpdated` | `id, senderId, receiverId, content, time` | Sender and receiver |
| `MessageDeleted` | `id, senderId, receiverId` | Sender and receiver |
| `UserOnline` | `userId` | All clients |
| `UserOffline` | `userId` | All clients |

---

## 🧭 Routes

| Method | Route | Auth | Description |
| --- | --- | :---: | --- |
| GET | `/` → `/Chat/Index` | ✅ | Main chat screen (default route) |
| GET | `/Chat/GetConversation?targetUserId={id}` | ✅ | Conversation history (JSON) and mark as read |
| GET / POST | `/Auth/Register` | ❌ | Registration form / create account |
| GET / POST | `/Auth/Login` | ❌ | Login form / sign in |
| POST | `/Auth/Logout` | ✅ | Sign out |
| GET | `/UserProfile` | ✅ | Profile page |
| POST | `/UserProfile/UpdateNameData` | ✅ | Update first and last name |
| POST | `/UserProfile/UpdateImageOfUser` | ✅ | Upload a new profile picture |

All POST actions are protected with **anti-forgery tokens**.

---

## 🗃 Data Model

```
┌──────────────────────────┐        ┌──────────────────────────┐
│ User (IdentityUser<int>) │ 1    * │ Message                  │
├──────────────────────────┤────────├──────────────────────────┤
│ Id                       │ sender │ Id                       │
│ FName / LName            │        │ SenderId   → User        │
│ FullName (computed)      │ 1    * │ ReceiverId → User        │
│ Email · PhoneNumber      │────────│ Content (≤ 3000 chars)   │
│ Picture { Url, Id }      │receiver│ SentAt · LastUpdatedAt   │
└────────────┬─────────────┘        │ IsRead · IsDeleted       │
             │ 1                    └──────────────────────────┘
             │ *
┌────────────▼─────────────┐
│ UserConnection           │
├──────────────────────────┤
│ UserId → User            │
│ ConnectionId (SignalR)   │
└──────────────────────────┘
```

- **User** extends Identity with first and last name (3–50 characters), a computed `FullName`, and an owned `Picture` value object.
- **Message** stores direct messages between two users, with read and soft-delete flags.
- **UserConnection** tracks every active SignalR connection, which is what makes multi-tab presence work.
- A `UserGroup` entity already exists as groundwork for group chats (see the [Roadmap](#-roadmap)).

---

## 🔒 Security

| Area | Configuration |
| --- | --- |
| **Password policy** | At least 8 characters, with an uppercase letter, a lowercase letter and a digit |
| **Unique email** | Required |
| **Lockout** | 5 failed attempts lock the account for 5 minutes |
| **Auth cookie** | `Chat.Auth`, `HttpOnly`, `SameSite=Strict`, 15-minute sliding expiration |
| **CSRF** | Anti-forgery tokens on all form POSTs |
| **Authorization** | `[Authorize]` on `ChatController`, `UserProfileController` and `ChatHub` |
| **Message ownership** | Only the sender can edit or delete, checked on the server |
| **Image uploads** | Max 5 MB; checks both the file extension and the MIME type |
| **Secrets** | API secret and SMTP password are kept out of source control with .NET User Secrets |
| **Transport** | HTTPS redirection, and HSTS outside Development |

---

## 🚀 Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- **Visual Studio 2026** with the *ASP.NET and web development* workload, or VS Code with the C# Dev Kit
- **SQL Server** (Developer, Express or LocalDB)
- A free [Cloudinary](https://cloudinary.com/) account, for profile pictures
- *(Optional)* A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833), for email

### 1. Clone the repository

```bash
git clone https://github.com/omargomah/Chat.git
cd Chat/Chat/MVC. Chat
```

### 2. Configure the database

Edit `appsettings.json` so the connection string points to your SQL Server instance:

```json
"ConnectionStrings": {
  "Default": "Data Source=.;Initial Catalog=Chat;Integrated Security=True;Encrypt=True;Trust Server Certificate=True"
}
```

> Using LocalDB? Use `Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Chat;Integrated Security=True;`

### 3. Configure secrets

Set your own Cloudinary and email details in `appsettings.json` (`CloudName`, `ApiKey`, `EmailUsername`). Then store the **sensitive** values with the .NET Secret Manager. Run this from the `MVC.Chat` folder:

```bash
dotnet user-secrets set "CloudinaryConfigurations:ApiSecret" "your_cloudinary_api_secret"
dotnet user-secrets set "EmailConfigurations:EmailPassword" "your_gmail_app_password"
```

### 4. Restore client libraries

Visual Studio restores LibMan packages automatically. From the CLI, run:

```bash
dotnet tool install -g Microsoft.Web.LibraryManager.Cli
libman restore
```

### 5. Create the database

```bash
dotnet tool install --global dotnet-ef   # if you don't have it yet
dotnet ef database update
```

### 6. Run

**Visual Studio:** open `Chat/Chat.slnx` and press **F5**.

**CLI:**

```bash
dotnet run
```

Then open the HTTPS URL shown in the console, register **two accounts** (use two browsers, or one normal window and one private window), and start chatting.

---

## ⚙ Configuration Reference

| Section | Key | Description |
| --- | --- | --- |
| `ConnectionStrings` | `Default` | SQL Server connection string |
| `EmailConfigurations` | `EmailHost` | SMTP host (default `smtp.gmail.com`) |
| | `EmailPort` | `587` (STARTTLS), `465` (SSL) or `25` |
| | `EmailUsername` | Sender email address |
| | `EmailPassword` | 🔑 SMTP or app password (**user secret**) |
| `CloudinaryConfigurations` | `CloudName` | Your Cloudinary cloud name |
| | `ApiKey` | Cloudinary API key |
| | `ApiSecret` | 🔑 Cloudinary API secret (**user secret**) |
| `ImageValidationConfigurations` | `MaxFileSizeBytes` | Upload limit (default `5242880` = 5 MB) |
| | `AllowedExtensions` | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp` |
| | `AllowedMimeTypes` | `image/jpeg`, `image/png`, `image/gif`, `image/webp` |

---

## 📁 Project Structure

```
Chat/
├── Chat/
│   ├── Chat.slnx                      # Solution file
│   └── MVC.Chat/
│       ├── Configurations/            # EF Core Fluent API mappings + Options classes
│       ├── Controllers/
│       │   ├── AuthController.cs      # Register / Login / Logout
│       │   ├── ChatController.cs      # Chat page + conversation API
│       │   ├── HomeController.cs      # Error page
│       │   └── UserProfileController.cs # Profile, name & picture updates
│       ├── Data/                      # ApplicationDbContext (IdentityDbContext)
│       ├── Dtos/                      # Data Transfer Objects (message payloads)
│       ├── Entities/                  # User, Message, UserConnection, UserGroup
│       ├── Hubs/
│       │   └── ChatHub.cs             # SignalR hub: messaging + presence
│       ├── Interfaces/                # Repository & service abstractions
│       ├── Migrations/                # EF Core Code-First migrations
│       ├── Models/                    # View models (Login, Register, ChatIndex, Sidebar, Profile…)
│       ├── Properties/                # launchSettings.json
│       ├── Repositories/              # BaseRepository, Message/User/UserConnection repos, UnitOfWork
│       ├── Services/                  # CloudinaryService, ImageService, EmailService
│       ├── ValueObject/
│       │   └── Picture.cs             # Owned value object (Url + PublicId)
│       ├── Views/                     # Auth, Chat, Home, Shared, UserProfile
│       ├── wwwroot/                   # CSS, JS, images, SignalR client library
│       ├── appsettings.json           # App configuration
│       ├── libman.json                # Client-side library manifest
│       ├── Constants.cs               # Validation limits (name & content lengths)
│       └── Program.cs                 # DI, Identity, cookie, SignalR & pipeline setup
├── .gitignore
└── README.md
```

---

## 🧬 Database Migrations

| Migration | Description |
| --- | --- |
| `20260801154948_Init` | Initial schema: Identity tables, users, messages, connections, groups |
| `20260806003120_RemoveTableConversation…` | Removes the `Conversation` table, switches dates to `DateTime`, adds `ReceiverId` to `Message` |
| `20260812160439_AddPictureToUser` | Adds the `Picture` value object to `User` |

To add a new migration:

```bash
dotnet ef migrations add <MigrationName>
dotnet ef database update
```

---

## 🗺 Roadmap

- [ ] Email confirmation on registration (`EmailService.SendEmailConfirmationAsync` is already built)
- [ ] Forgot / reset password flow (`EmailService.SendPasswordResetEmailAsync` is already built)
- [ ] Group chats (the `UserGroup` entity is already in place)
- [ ] Typing indicators
- [ ] Image and file attachments in messages
- [ ] Message pagination / infinite scroll
- [ ] Responsive mobile layout
- [ ] Unit and integration tests
- [ ] Docker support and cloud deployment

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit using [Conventional Commits](https://www.conventionalcommits.org/): `git commit -m "feat(chat): add typing indicator"`
4. Push: `git push origin feature/amazing-feature`
5. Open a Pull Request.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

## 👨‍💻 Author

**Omar Gomaa**

- GitHub: [@omargomah](https://github.com/omargomah)

<div align="center">

⭐ If you found this project helpful, please give it a star!

</div>
