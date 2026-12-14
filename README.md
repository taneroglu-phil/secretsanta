# secretsanta
A truly ''secret'' santa

Everyone opens the link, sees who has drawn so far, taps their own name, and draws live. Each person sees only their own match.

- **Frontend:**  `index.html`, hosted free on GitHub Pages.
- **Backend:** Supabase (free tier): two tables and three database functions in `schema.sql`.

## How the draw works
 
When someone taps their name, the server picks at random from the people nobody has drawn yet, never themselves. One guard rule stops the last person from being left with only their own name: when only two people are left to draw and the other one is still in the pool, the current drawer gets them.
 
The browser can't read the tables. It can only call:

| function | returns |
|---|---|
| `create_group(names)` | a 6-character code |
| `group_status(code)` | names and ✓/not yet (never matches) |
| `draw(code, name)` | that person's match only |

## Setup (about 10 minutes)
 
### 1. Supabase
The project is `secret-santa` (Frankfurt, free plan), and `schema.sql` has already been run on it. The file is here for reference, or in case the database ever needs rebuilding: paste it into Supabase → SQL Editor → Run.

### 2. Configure the page
Make sure `index.html` points to the live project.
 
### 3. GitHub Pages
1. New repository on GitHub, upload `index.html` (plus this README and `schema.sql` if you like).
2. **Settings → Pages →** Source: *Deploy from a branch*, branch `main`, folder `/ (root)` → Save.
3. After a minute your site is at `https://<your-username>.github.io/<repo-name>/`.
 
### 4. Dry run, then play
- Make a test group with 3 fake names and draw all three. Try two phones at once.
- Then create the real group and send the copied message to your friends.
 
## Things to know
- **No PINs, by design:** the app trusts people to tap their own name. For the same reason,
  nobody can look up a match later. It's shown once (and saved in that person's browser), so tell people to screenshot it.
- **Organizer visibility:** the app never shows you anyone's match. But as the Supabase
  project owner, you *could* open the `members` table in the dashboard and look. If you want
  to be fully out of the loop, have someone outside the group create the Supabase project.
- **Free Supabase projects pause after about a week without use.** Unpause from the dashboard if needed.
- **Reset a group:** in Supabase SQL Editor run `delete from groups where code = 'ABC123';`
