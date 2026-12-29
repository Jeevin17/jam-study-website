# JAM Physics: lessons, formulas, practice

A website to learn in any order: 107 lessons with derivations and moving figures, formula sheets, 1918 questions with solutions, the 12 real JAM papers 2015 to 2026 as full length mocks, a page for your mistakes, your progress and your history.

## Put it online for free

Choose one way. All of them are free for a site like this. The files in the folder are the finished website, nothing has to be installed.

| Way | Account | Good for |
|---|---|---|
| 1. Netlify Drop | needed to keep it | fastest, no git |
| 2. GitHub Pages, in the browser | yes | a lasting address, no git |
| 3. GitHub Pages, with git | yes | easy updates later |
| 4. Cloudflare Pages | yes | fast everywhere |
| 5. Vercel Drop | needed to keep it | another way without git |

### 1. Netlify Drop (about 2 minutes)

1. Open <https://app.netlify.com/drop>.
2. Drag the whole folder `jam-study-website` onto the page.
3. You get an address at once. **Sign up and claim the site**, or it is deleted after a short time.
4. In the site settings you can change the name, for example to `my-jam-study.netlify.app`.

To update: open the site in Netlify, then **Deploys**, and drag the new folder there.

### 2. GitHub Pages, in the browser

1. Make an account on <https://github.com>, then **New repository**. Name: `jam-study`. Choose **Public**. Create it.
2. Click **uploading an existing file**.
3. Open the folder `jam-study-website`, select **everything inside it** (not the folder itself) and drag it onto the page. It is about 77 files; GitHub takes up to 100 at a time.
4. Click **Commit changes**.
5. Open **Settings**, then **Pages**. Source: **Deploy from a branch**. Branch: **main**, folder **/ (root)**. **Save**.
6. Wait one or two minutes. The address is `https://YOUR-NAME.github.io/jam-study/`.

The file `.nojekyll` is hidden, so your file manager may not show it. The site also works without it.

### 3. GitHub Pages, with git

Make the empty public repository `jam-study` on GitHub first. Then:

```
cd ~/Documents/jam-study-website
git init -b main
git add .
git commit -m "First version"
git remote add origin https://github.com/YOUR-NAME/jam-study.git
git push -u origin main
```

GitHub asks for a login. Your password does not work there: use a personal access token, or run `gh auth login` first if you have the GitHub program `gh`. Then do step 5 of way 2.

To update later:

```
git add .
git commit -m "Update"
git push
```

### 4. Cloudflare Pages

1. Make an account on <https://dash.cloudflare.com>.
2. Open **Workers & Pages**, **Create application**, then the Pages way **Drag and drop your files**.
3. Name it `jam-study` and drag the folder `jam-study-website` in. Deploy.
4. The address is `https://jam-study.pages.dev`, or a similar one if the name is taken.

### 5. Vercel Drop

1. Open <https://vercel.com/drop> and drag the folder `jam-study-website` in.
2. Sign in to keep the site. Without an account it runs out.

Buttons on these websites change now and then. If one has another name, look for "Pages", "Deploy" or "Drag and drop".

### If something does not work

- **404 on GitHub:** wait two minutes. Then check that `index.html` is at the top of the repository and not inside a folder.
- **Old version after an update:** close the page and open it twice. The first time loads the new files in the background.

## On the phone

Open the address once with internet. Android (Chrome): menu ⋮, **Install app** or **Add to Home screen**. iPhone (Safari): Share, **Add to Home Screen**. After that it also works without internet.

## Only on this computer

Double-click `index.html`. It needs no internet and no server. If you prefer a local address:

```
cd ~/Documents/jam-study-website
python3 -m http.server 8002
```

Then open <http://localhost:8002>. Always open it the same way: your answers belong to that address. The double-clicked file and `localhost:8002` count as two.

## Sync between devices

Optional. Everybody gets an account, and the progress is the same on phone and computer. The website stays where it is (for example GitHub Pages); only the progress is stored in a free Supabase project.

1. Make an account on <https://supabase.com> and create a **new project**. Keep the database password for yourself.
2. Open **SQL Editor**, new query, paste everything from `tools/supabase.sql`, **Run**. It should say that it succeeded.
3. Open **Authentication**, then the sign-in providers, then **Email**. Switch **Confirm email** off and save. (The free mail service of Supabase does not send to your friends, so they could never confirm.)
4. Open **Connect** (or **Settings**, **API Keys**). Copy the **project URL** and the **publishable key** (`sb_publishable_…`) into `js/config.js`, between the quotes.
5. Run `python3 tools/build.py`, then upload the website again.
6. On the website: **Settings and backup**, type email and password, **Create account**. On your other devices: **Sign in**.
7. When all friends have an account, switch off new sign-ups in the Authentication settings.

**Never** put the secret key (`sb_secret_…` or `service_role`) or the database password into the website. The publishable key may be public: the rules in `supabase.sql` let each person reach only their own row.

- **You can see the progress and email addresses of your friends** in Supabase. Tell them.
- **Forgotten password:** in the SQL Editor run this with their email and a new password, then let them change it in the settings:
  `update auth.users set encrypted_password = extensions.crypt('NEW-PASSWORD', extensions.gen_salt('bf')) where email = 'THEIR-EMAIL';`
- **Paused project:** Supabase pauses a free project after about a week with little use. Open it in Supabase and restore it. Nothing is lost on the devices; they sync again afterwards.

## Change a lesson

The lessons are plain text in `content/` (`1a.txt` and `1b.txt` are unit 1, and so on). Edit the text, then run:

```
python3 tools/build.py
```

A derivation starts with `## Title`. The line `say …` below it is the explanation in plain words, then come the steps (`- words`, `= maths`).

It needs Python and Node. It checks every formula, writes the files in `data/` and gives the offline copy a new version. Run it after changes in `css/` or `js/` too. Do not edit the lessons in `data/` by hand: the next run replaces them.

## Your answers

They are kept in your browser and stay there when you update the website. Without sync they are on no server, and another phone or another address starts empty. To move them without sync: **Settings and backup**, **Save my progress to a file**, and load that file on the other device. Clearing the browser data deletes them, so save a file every week.

Do not upload the scanned slides of your teachers. They are not in this folder.

## Question papers

`content/papers/2015.txt` to `2026.txt` hold the 12 JAM papers in the present pattern, `old.txt` the short-answer questions of 2010 to 2014 (only for the question bank). The format is explained at the top of `tools/papers.py`; the official keys are in `keys.json`, the figures in `img/papers/`. For a new year, add a file and its key and run `python3 tools/build.py`: every question then goes to its topic and the paper appears under “Full length mock”. An answer that differs from the official key stops the build.
