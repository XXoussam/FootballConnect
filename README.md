# FootballConnect

A networking website for football players, coaches, scouts and clubs. It is a team prototype: the social features use a real Supabase database, and some pages still show demo data.

## Stack

- Front end: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, wouter
- Back end: Node.js, Express, Zod, Drizzle (table definitions)
- Data and login: Supabase (PostgreSQL, Auth, Realtime)
- Maps: Leaflet with OpenStreetMap
- Model experiments on separate branches: Python, scikit-learn, XGBoost, TensorFlow

## What it does

Connected to Supabase:

- Sign up, log in and pages that require a session
- Profiles that the owner can edit
- A feed with posts from the user's connections, with likes, comments and sharing
- Connection requests, sent and accepted from a profile page
- Private messages, with an unread counter that updates in real time
- Upcoming events with a type filter and a map

Demo only:

- The AI assistant page returns prepared answers chosen by keyword. It does not call a model.
- The Opportunities page shows a fixed list.
- Career statistics are fixed, and the connections box on a profile shows sample people.
- Scouting insights are random numbers.

## How it works

The React app talks to Supabase directly for login, posts, messages, events and profiles. The Network page goes through the Express API. That API checks the Supabase access token, then calls a service layer and a storage layer.

## Technical highlights

- The storage layer sits behind one `IStorage` interface, so the database code is kept apart from the routes.
- The API checks profile updates with Zod, and users can only change their own profile through it.
- The unread counter listens to new rows in the `messages` table with Supabase Realtime.
- TanStack Query handles caching and refreshes the lists after a change.

## Project structure

```
client/src/pages/        one file per page
client/src/components/   feed, network, opportunities, profile, layout, ui
server/                  Express routes, services, Supabase storage, seed script
shared/schema.ts         tables, Zod schemas and shared types
```

## Run it

1. Run `npm install`.
2. Set your own Supabase URL and anon key in `server/supabase.ts` and `client/src/lib/queryClient.ts`. They are written in the code, not read from the environment.
3. Run `npm run dev` and open `http://localhost:5000`.

`DATABASE_URL` is only needed for `npm run db:push`. Warning: `npm run seed` deletes all posts, comments, likes, connections, opportunities and events before it adds sample data.

## Team

- [XXoussam](https://github.com/XXoussam) (also `saoudioussama13`): the web app, from the interface to the API and the Supabase integration. The first version was built on Replit, partly with its AI agent.
- [adamlouhichi1](https://github.com/adamlouhichi1): player rating models, on the `edem` branch.
- [dhiakhalfalli](https://github.com/dhiakhalfalli): recommendation notebooks, on the `dhia` branch.

These two branches are not merged, and the website does not use their models:

- `edem`: a notebook, a player dataset and saved Random Forest models. They predict FIFA-style ratings for players under 21, with separate models for goalkeepers. The notebook also compares XGBoost, SVR and Gradient Boosting.
- `dhia`: three notebooks. One recommends players to clubs with cosine similarity. Two train small neural networks that match players with clubs. Their input CSV files are not included.

## Limits

- On the Network page, Connect requests fail the API's own validation, and Accept and Decline call routes that do not exist. The profile page has its own code for sending and accepting requests.
- `server/schema.sql` uses integer ids, while sign-up stores Supabase Auth ids (UUID). A new database needs this fixed first.
- Database access rules (row level security) are not in the repository.
- `npm run build` works, but `npm run check` reports TypeScript errors. There are no automated tests.
