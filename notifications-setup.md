# Setting up daily reminder notifications

The code for this is already built and pushed. Three things left, all done
in the Supabase dashboard — no CLI install needed.

## 1. Deploy the Edge Function

1. Supabase dashboard → **Edge Functions** (left sidebar) → **Deploy a new function**
2. Name it exactly: `send-reminders`
3. Open the code editor it gives you, delete the placeholder content, and
   paste in the contents of `supabase/functions/send-reminders/index.ts`
   from this repo
4. Deploy

## 2. Add the VAPID secrets

Still in **Edge Functions** → find **Manage secrets** (or **Settings → Edge Functions**):

Add these four secrets:
- `VAPID_PUBLIC_KEY` = `BPDVEbWtmQr4cKIHALwy8oWxa5kUVztnNd-LvbFksTX_ig3-f98fISqYGro1RPAsyXtrqku3IIlMUmAGePKU7rM`
- `VAPID_PRIVATE_KEY` = *the private key given to you in chat — never put this in a file that gets committed*
- `CRON_SECRET` = *the value given to you in chat — never put this in a file that gets committed.* A shared secret so only the actual cron job can trigger this function (anyone with the app's public anon key could otherwise mass-send push notifications to every user on demand). Also paste this same value into `supabase-reminders-cron.sql` in place of `<CRON_SECRET>` before running that file — just in your own copy, don't commit the real value there either.
- (SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY are already available automatically — you don't need to set those)

## 3. Schedule it to run

Run `supabase-reminders-cron.sql` in the SQL Editor (same as the other
`.sql` files in this repo). This makes the function check every 30 minutes
whether it's anyone's chosen reminder time.

## Testing it

1. In the deployed app, tap your avatar → **Daily Reminder** → pick a time
2. Your browser will ask for notification permission — allow it
3. To test without waiting for your actual chosen hour: the dashboard's
   **Invoke** button won't work anymore (it can't send the required
   `x-cron-secret` header). Instead, re-run `supabase-reminders-cron.sql`'s
   `net.http_post` block directly in the SQL Editor, or wait for the real
   cron schedule (every 30 minutes) — since the function only sends if the
   current hour matches AND you haven't logged today, temporarily set your
   reminder time to the current hour to see a real notification arrive
