# Build X website

A single-page website. Everything is in `index.html`.

## Files to upload to GitHub
`index.html`, `404.html`, `favicon.png`, `apple-touch-icon.png`, `og-image.png` (and this README if you like). `supabase-setup.sql` is NOT uploaded to GitHub. You paste it into Supabase (step 3).

## 1. Put it on GitHub Pages
1. Create a new public repository on github.com (for example `buildx`).
2. Click **Add file > Upload files**, upload the files above, and **Commit changes**.
3. Open **Settings > Pages**. Set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## 2. Automatic emails (EmailJS)
This sends you each new order, sends the customer a confirmation, and emails the customer when you change their order status. Without it, the site opens the customer's email app instead.
1. Create a free account at emailjs.com.
2. **Email Services > Add New Service** (for example Gmail) and connect samaryan.p@gmail.com. Copy the **Service ID**.
3. **Email Templates > Create New Template**. Set **To Email** to &#123;&#123;to_email&#125;&#125;, **Subject** to &#123;&#123;subject&#125;&#125;, **Content** to &#123;&#123;message&#125;&#125; and **Reply To** to &#123;&#123;reply_to&#125;&#125;. Copy the **Template ID**.
4. **Account > General** and copy your **Public Key**.
5. In `index.html` find `const EMAILJS={service:"",template:"",key:""};`, paste the three values between the quotes, save, and upload the file again.
6. In EmailJS, under **Account > Security**, limit sending to your website's domain. The free plan allows about 200 emails a month.

## 3. Real admin and order database (Supabase)
This gives you a secure admin login, edits that go live instantly, orders saved in a list you can manage, automatic stock updates, real order tracking, and approved reviews.
1. Create a free account and a **New project** at supabase.com. Save the database password somewhere safe.
2. Open **SQL Editor > New query**, paste the whole of `supabase-setup.sql`, and press **Run**. (To use a different admin email, change it in the first lines of the file first.)
3. Open **Authentication > Users > Add user**, enter samaryan.p@gmail.com and a strong password, and tick auto-confirm. Then in the Email sign-in settings turn **off** new user sign-ups.
4. Open **Project Settings > API** (or Data API). Copy the **Project URL** and the **anon public** key. Never use the `service_role` key on the website.
5. In `index.html` find `const SB={url:"",key:""};` and paste the two values between the quotes. Save and upload the file again.
6. Open your site, go to **Admin** and log in with your email and password.
7. The content inside `index.html` is the starting content. Anything you edit and save in Admin from now on is stored in Supabase and shown to every visitor straight away. The **Update website** button is hidden because it is no longer needed.
8. Test it: place an order, check it appears in Admin under Orders, change its status, and look it up on the Track page.

The anon key is meant to be public. The security rules in the SQL file decide who can read and write what: visitors can place orders and send reviews, messages and newsletter signups, but only your admin login can read orders or change the site.

## 4. Social preview (WhatsApp, Instagram, Google)
In `index.html`, find `<meta property="og:image" content="og-image.png">` and change `og-image.png` to the full address, for example `https://YOUR-USERNAME.github.io/buildx/og-image.png`.

## 5. Custom domain (for example buildx.com)
1. Buy the domain from a registrar.
2. In the repository open **Settings > Pages > Custom domain**, type your domain and **Save**.
3. At your registrar add four **A records** for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, and a **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`.
4. Wait for the DNS to update (up to a day), then tick **Enforce HTTPS** in Settings > Pages.

## Notes
- Payment is not connected yet.
- Without the Supabase step, the Admin page on GitHub cannot save changes.
