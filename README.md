# WhereWePark
WhereWePark is a parking rental platform that connects parking spot owners with drivers looking for convenient parking.

## Application Screenshots

### Landing Page
![WhereWePark Landing Page](./public/screenshot.png)

### Driver
| Favorite Spots | Driver Dashboard |
|---|---|
| ![Driver 1](./public/driver1.png) | ![Driver 2](./public/driver2.png) |

### Owner
![Owner Dashboard](./public/owner1.png)


🔗 **Live demo:** https://where-we-park.vercel.app/

## Tech Stack

React · Next.js · TypeScript · Node.js · PostgreSQL

## Features

**Owners:**
- Add and list parking spots.
- View all owned parking spots.
- Manage incoming bookings.

**Drivers:**
- Browse available parking spots.
- Book parking spots.
- View booking history and upcoming bookings.
- Save parking spots to favorites.

## Authentication & Security

- bcrypt password hashing and httpOnly session cookies

## Currently Working On

- Error Handling 

## Getting Started

```bash
git clone https://github.com/jocodes06/Where-We-Park
cd Where-We-Park
npm install
```
Create a `.env.local` file in the project root:

```env
DATABASE_URL=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
GEOAPIFY_KEY=
NEXT_PUBLIC_GEOAPIFY_KEY=
```

Then start the dev server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.
