# Peerspace – Site C (Netlify)

Deploy: drag this folder onto app.netlify.com/drop, or connect it as a site with publish directory "." (netlify.toml included).
Live URL used in canonicals/sitemap: https://peerspace-2.netlify.app

- Redirects in netlify.toml send /page and /page/ to /page.html (301).
- Contact forms use Netlify Forms (form name "contact"); submissions appear under Site > Forms.
- Photos in /images: replace files with the same names to swap. The nav logo is assets/peerspace-wordmark-white.svg (a black version is included too).
- Social/press links are static. To load them from Supabase instead, fill SUPABASE_URL / SUPABASE_ANON_KEY / CLIENT_ID in the script block of index, about and contact.
