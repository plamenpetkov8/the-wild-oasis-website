# The Wild Oasis

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app). It serves as a simplistic booking platform where you could reserve fictional cabins and keep track of them in your profile.

## The GUI features:

**1\.** a unique set of cabins that could be sorted by the ammount of guests they could accomodate  
**2.** the ability to see detailed information for a selected cabin and the feature to book it for a particular ammount of time using a dedicated calendar  
**3.** a way to authenticate yourself with your Google account (needed to be able to make a reservation)  
**4.** an user profile section where you could update your personal information and keep track of all of your bookings

## How to build and start the project locally

### Tech Stack used:

- NodeJS (24.13.0LTS)
- NextJS (14)
- NextAuth (5)
- Supabase (2)
- [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load `Inter`, a custom `Google Font`.

### Prerequisites

The project was developed using Node 24.13.0LTS (You could use `nvm` to easily install and switch between different versions of `node`). Additionally, the `OS` used was `Windows 10`.

### Installation process (via Terminal)

1. Download in a directory of your choosing using any of the following:
   - Over SSH:
     `git clone git@github.com:plamenpetkov8/the-wild-oasis-website.git`
   - over HTTPS:
     `https://github.com/plamenpetkov8/the-wild-oasis-website.git`

2. From the root of the project execute the following to install module's dependencies:

```bash
npm install
```

3. Create a `.env.local` file with the following key-value pair structure:

```bash
SUPABASE_URL=https://nvutdaetgsltzhcmvwwk.supabase.co
SUPABASE_KEY=${PROJECT_SUPABASE_KEY}
NEXTAUTH_URL=${APPS_URL}
NEXTAUTH_SECRET=${YOUR_NEXTAUTH_SECRET}
AUTH_GOOGLE_ID=${YOUR_GOOGLE_ID}
AUTH_GOOGLE_SECRET=${YOUR_GOOGLE_SECRET}
```

**NOTE:** Request the `SUPABASE_KEY` from the owner of the project

**NOTE:** An example for the `${APPS_URL}` could be `http://localhost:3000/`. It depends on where the app gets hosted in the following steps

4. There are 2 different types of build  
   4.1 Dev Build
   - execute the following to create a dev build and host it on a dedicated dev server with one command simultaneously:

   ```bash
   npm run dev
   ```

   **NOTE**: Now you could see the UI following the provided link in the terminal (most commonly [localhost:3000](http://localhost:3000/)). If by any chance you have any other process running on that port, the next available one will be appointed

   4.2 Production Build
   - create a production build:

   ```bash
   npm run build
   ```

   - host your newly created optimized production build on a special server provided by vite:

   ```bash
   npm run start
   ```

   **NOTE**: Now you could see the UI following the provided link in the terminal (most commonly [localhost:3000](http://localhost:3000/)). If by any chance you have any other process running on that port, the next available one will be appointed

   4.3 Production build (one command)

   ```bash
   npm run prod
   ```

   **NOTE**: Now you could see the UI following the provided link in the terminal (most commonly [localhost:3000](http://localhost:3000/)). If by any chance you have any other process running on that port, the next available one will be appointed

5. You could do sanitary checks executing the following command in the terminal:

```bash
npm run lint
```

6. ENJOY THE APP!!!
