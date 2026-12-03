# Authentik: adding a person (a guide for dummies)

Here you read, step by step, how you yourself can add a new person (user) to your
authentik installation, in a few ways:

1. **Regular user** — may log in to the web app, but may do nothing administrative.
2. **Staff** — may, on top of that web app access, also use the stock/management functions.
3. **authentik-admin** — may also open the authentik admin panel and add people themselves.

> This works in your setup on the school VM (`http://10.20.233.15:9000`). Put your web app
> on a different URL later? Then it becomes the URL where your authentik is live; the
> steps are identical.

---

## 0. Where do I start?

Your authentik runs on:

- Admin panel (admin UI): `http://10.20.233.15:9000/if/admin/`
- Login page: `http://10.20.233.15:9000/`

To add someone you need someone who is **already** in the `authentik Admins` group
(such as `akadmin`). A regular user cannot do this themselves.

**Logging in to the admin panel:**

1. Go to `http://10.20.233.15:9000/if/admin/`
2. Log in with an account that is in the `authentik Admins` group (e.g. `akadmin`).
3. You now see the authentik dashboard.

---

## 1. Adding a regular user

This is the basics. Every person who may log in to the web app needs this.

1. In the authentik admin panel: click **Directory** in the left menu.
2. Click on **Users** (you now see the list of all users).
3. At the top of the list you click **New user** (blue button).
4. Fill in the window:
   - **Name**: the full name of the person (e.g. `Jens Peeters`).
     - This may not be duplicated by an existing username.
   - Do **not** tick **Understand the implications of creating the user without setting a password**
     if you want to set a password right away (see step 5).
   - Click **Save**.
5. The user is now in the list. Click on the username to open the profile.
6. Scroll down to the **Password** section:
   - Click **Set password** (or tick that you want to set the password now).
   - Fill in a temporary password (meets: at least 10 characters, letters + digits +
     special characters, may not be a word from a dictionary).
   - Click **Save**.
7. Give the temporary password to the person. On their first login on the web app they are
   asked to change it (default authentik behavior).

**Done.** This person can now log in on `http://10.20.233.15:8000/auth/login` and sees the
regular stock list, but **no** buttons for restocking/phasing out.

---

## 2. Adding a staff member

Staff is a user with additional rights in the web app (restock, add/phase out medicines).
Your web app recognizes staff in two ways:

- The `staff: true` claim that authentik adds at login.
- Or a group called `staff` in the token.

Both mechanisms work in your setup (the scope expression returns `staff: true` for
members of `authentik Admins` **and** the `staff` group). The most explicit and clearest
is to add the `staff` group.

**Steps (after adding the user from section 1):**

1. Go back to **Directory → Users**.
2. Click on the username of the person you just added.
3. In the user profile, look for the **Groups** section.
4. Click **Add Group**.
5. Find the group **`staff`** in the list and select it.
6. Click **Save**.

> 💡 You can also do this the other way around: go to **Directory → Groups**, open the `staff` group,
> tab **Users**, and click **Add to existing group** there.

**Done.** When the person logs in to the web app the next time, they see the staff buttons.

⚠️ The person must **log out and log back in** on the web app to see the change.
A session that is already logged in uses the old claims.

---

## 3. Adding an authentik-admin

An authentik-admin may open the admin panel, create users, manage groups,
providers, flows, maps, … In short: everything that is in the `if/admin/` panel.

In your installation this is the group **`authentik Admins`** (note the capital letters and the space —
that is the exact name authentik creates on a fresh install).

**Steps (after adding the user from section 1):**

1. Go to **Directory → Groups**.
2. Find the group **`authentik Admins`** and click on it to open it.
3. Tab **Users** at the top.
4. Click **Add to existing group**.
5. Find the username of the person, select, **Save**.

**Or via the user profile:** open the profile → section **Groups** → **Add Group** →
`authentik Admins` → **Save**.

**Consequences:**

- This person may open `http://10.20.233.15:9000/if/admin/` and add new users
  themselves (as you do yourself with this guide).
- This person automatically also gets `staff: true` in the web app (see the scope expression),
  so they also have all the staff buttons.

⚠️ This is a **big power**. Do this only with people you fully trust.

---

## 4. The whole picture at a glance

| Role | What they may | How you do it |
|---|---|---|
| Regular user | Only log in and view stock | Only create the user (section 1) |
| Staff | On top: restock, manage medicines | User + group `staff` (section 2) |
| authentik-admin | On top: admin panel, add people themselves | User + group `authentik Admins` (section 3) |

You can also combine: someone who is in both `staff` and `authentik Admins` has
both rights. Someone who is in neither is just a regular user.
