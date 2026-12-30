# JAM Physics

Lessons, formulas and practice for IIT JAM Physics. Start wherever you like.

**Open it: <https://jeevin17.github.io/jam-study-website/>**

Every formula comes with its derivation, one step at a time, and with a sentence or two on what it means. If you'd rather be told what to do each day, have a look at [JAM Plan](https://jeevin17.github.io/jam-plan-website/) ([repo](https://github.com/Jeevin17/jam-plan-website)). It has the same course with a study plan around it, and one account works on both.

## What's in it

- 107 lessons with derivations, worked examples and figures you can play with
- 1918 questions with solutions, 1062 of them from past exams (JAM, but also GATE, JEST, TIFR and others)
- all 12 JAM papers from 2015 to 2026 as timed mocks
- formula sheets where you can hide the formulas and test yourself
- a page for your mistakes, your progress, and every answer you ever gave
- works offline and on the phone once you've opened it

## Practice, tests and mocks

- **Practice:** one question at a time, with the solution straight after.
- **Custom quiz:** your own mix of units and length.
- **Chapter test:** one unit, or a single lesson. Past exam questions only.
- **Weekly test:** whatever you worked on in the last seven days. Past exam questions only.
- **Full length test:** 60 questions, 100 marks, 3 hours, with new random questions every time.
- **Mock:** a real JAM paper from start to finish, in full screen, as on the day.

## Run it yourself

Download the repo and double-click `index.html`. Really, that's it. If you prefer a local address:

```
git clone https://github.com/Jeevin17/jam-study-website.git
cd jam-study-website
python3 -m http.server 8002
```

Then open <http://localhost:8002>. Stick to one way of opening it, because the browser keeps your answers separately for each address.

For your own copy online, fork the repo and switch on **Settings → Pages** for the `master` branch. On a phone, open the site and choose **Add to Home screen**.

## Sync between devices

Sign in with the same email on your phone and laptop, and your answers and test results follow you. Without an account everything stays in your browser.

<details>
<summary>Setting it up from scratch</summary>

1. Create a free project on [Supabase](https://supabase.com).
2. Open **SQL Editor**, paste in everything from `tools/supabase.sql` and run it.
3. Under **Authentication → Email**, switch **Confirm email** off. The free mail service won't deliver to your friends, so they'd never get in.
4. Copy the project URL and the publishable key (`sb_publishable_…`) into `js/config.js`.
5. Run `python3 tools/build.py` and push.
6. Create your account on the site under **Settings and backup**, then sign in with it on your other devices.

The publishable key is fine to have in public. Every person can only reach their own row. The secret key (`sb_secret_…` or `service_role`) and the database password must **never** end up in this repo.

Good to know if you run this for friends:

- You can see their email addresses and progress in Supabase, so tell them.
- If somebody forgets their password, run this in the SQL Editor and let them change it afterwards:
  `update auth.users set encrypted_password = extensions.crypt('NEW-PASSWORD', extensions.gen_salt('bf')) where email = 'THEIR-EMAIL';`
- Supabase pauses free projects after about a quiet week. Open the project and restore it. Nothing gets lost, the devices just sync again.

</details>

## Changing a lesson

The lessons are plain text files in `content/`: `1a.txt` and `1b.txt` are unit 1, and so on. A derivation looks like this:

```
## Mean free path [0]
say The idea in plain words.
- A step
= \lambda=\frac1{\sqrt2\,\pi d^2n}
!! 1/sqrt(2) ~ 0.707
```

The `!!` line is a number check that readers don't see. When you're done, run

```
python3 tools/build.py
```

You need Python and Node for that. The build complains if a formula has no derivation, if a number is off, or if the maths doesn't render. Run it after touching `css/` or `js/` as well, otherwise people keep the old version from their offline copy. Don't edit the lessons in `data/`, they get overwritten.

[JAM Plan](https://github.com/Jeevin17/jam-plan-website) uses the same lessons and questions. Its README has the commands that keep the two in step.

## Adding a question paper

The papers are in `content/papers/`, one text file per year, with the official keys in `keys.json` and the figures in `img/papers/`. `old.txt` holds questions from 2010 to 2014, which only go into the question bank. The format is explained at the top of `tools/papers.py`.

Add the file and its key, run the build, and the paper shows up as a mock while its questions land in the right lessons. If one of your answers doesn't match the official key, the build stops and tells you.

## If something looks wrong

- **Still the old version?** Close the page and open it twice. The first visit fetches the new files in the background.
- **Progress gone?** Without an account, your answers live in that one browser. Clearing the browser data deletes them, so either sign in or save a file now and then under **Settings and backup**.
- **Something in a lesson is wrong or confusing?** Open an [issue](https://github.com/Jeevin17/jam-study-website/issues) and say which lesson.
