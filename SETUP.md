# Couch for Two — iPad setup (about 30 minutes, once)

You'll make three free accounts, put the app online, then turn on alerts. Everything below works in Safari on your iPad.

## 1. Unzip
In the Files app, tap Couch-for-Two.zip. A folder appears with 7 files (index.html, sw.js, manifest.webmanifest, three icons, and this guide).

## 2. TMDB — posters, episode guides, air dates, picks
1. Go to themoviedb.org, sign up, and confirm your email.
2. Go to themoviedb.org/settings/api → Create → Developer.
3. Type of use: Personal. App name: Couch for Two. Summary: "Personal TV watchlist for my household." URL: you can come back and fill this in after step 4.
4. Copy the **API Read Access Token** (the long one that starts with eyJ). Paste it into a note for now.

## 3. Supabase — keeps you and Sean in sync
1. Go to supabase.com, sign up (free plan), and tap **New project**. Name: couch-for-two. Pick any database password (you won't need it again). Region: closest to Chicago.
2. When it's ready, open **SQL Editor** → New query, paste the box below, and tap **Run**.
3. Open **Project Settings → API** (or "Data API"). Copy the **Project URL** and the **anon public** key into your note.

```sql
create table if not exists couch (
  id text primary key,
  kind text not null,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
create or replace function couch_touch() returns trigger language plpgsql as $$
begin new.updated_at = now(); return new; end $$;
drop trigger if exists couch_touch on couch;
create trigger couch_touch before update on couch for each row execute function couch_touch();
alter table couch enable row level security;
drop policy if exists "couch read" on couch;
drop policy if exists "couch add" on couch;
drop policy if exists "couch edit" on couch;
drop policy if exists "couch remove" on couch;
create policy "couch read" on couch for select to anon using (true);
create policy "couch add" on couch for insert to anon with check (true);
create policy "couch edit" on couch for update to anon using (true) with check (true);
create policy "couch remove" on couch for delete to anon using (true);
```

## 4. Put the app online (GitHub Pages, free)
1. Sign up at github.com. Pick a username you like, because it becomes part of your app's address.
2. Tap **+ → New repository**. Name: **couch**. Keep it **Public**. Tap Create.
3. On the new page, tap **uploading an existing file**, then **choose your files**. In Files, open the unzipped folder, select all 7 files, and tap Open. Scroll down and tap **Commit changes**.
4. Tap **Settings → Pages**. Under "Branch," choose **main** and **/ (root)**, then tap **Save**.
5. Wait a minute or two. Your app is at **https://YOUR-USERNAME.github.io/couch/**.

## 5. First open
1. Open your app address in Safari. Paste the Supabase URL, the anon key and the TMDB token, then tap **Save & connect**.
2. Tap **Import starter list**. This brings in your shows, with your latest updates.
3. Tap Share → **Add to Home Screen**. From now on, **always open it from that icon** (alerts only work that way).
4. Pick **Katie** on the "Who's on the couch?" screen.

## 6. Phone alerts (in the app: Settings → Phone alerts)
Follow the 5 numbered steps there. Each one has a copy button:
1. **Make keys**, then copy both into your note.
2. In Supabase → **Edge Functions → Secrets**, add three: VAPID_PUBLIC, VAPID_PRIVATE and TMDB_TOKEN.
3. In Supabase → **Edge Functions → Deploy a new function → Via editor**, name it **couch-alerts**, paste the function code, and deploy.
4. In Supabase → **SQL Editor**, paste the schedule code and tap Run.
5. Back in the app, tap **Turn on alerts on this device**, allow notifications, then tap **Send a test**.

## 7. Sean
In Settings, tap **Copy link** under "Set up Sean's phone" and text it to him. He opens it in Safari, adds it to his Home Screen, picks **Sean**, and taps **Turn on alerts on this device**.

## Good to know
- Only share the setup link with Sean. Anyone with it could edit your list (it only holds show titles and check-offs).
- Alerts arrive around 8:30am: new episodes that day, newly announced season premieres, and a Sunday look at the week ahead.
- Settings → **Copy a backup of everything** saves your whole list as text. Paste it into a note now and then.
