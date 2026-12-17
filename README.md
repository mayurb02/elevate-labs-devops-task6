# Task 6: Host a Static Website with GitHub Pages

## Objective
Deploy a simple HTML & CSS static website for free using GitHub Pages.

## Live Links
- **Live Website:** https://mayurb02.github.io/elevate-labs-devops-task6/
- **GitHub Repository:** https://github.com/mayurb02/elevate-labs-devops-task6

## Steps Completed
1. Created a public repository `elevate-labs-devops-task6`.
2. Added `index.html` styled with custom CSS.
3. Enabled GitHub Pages under **Settings → Pages** using the `main` branch and `/ (root)` folder.
4. Verified the deployed live URL.

---

## Interview Questions & Answers

**1. What is GitHub Pages?**  
GitHub Pages is a free static site hosting service by GitHub that publishes HTML, CSS, and JavaScript files directly from a GitHub repository.

**2. Can you host dynamic apps here?**  
No. GitHub Pages only serves static files (HTML, CSS, client-side JS). It does not support server-side languages (like Node.js, Python, PHP) or databases.

**3. What are the limits of GitHub Pages?**  
- Recommended repository size: ~1 GB  
- Published site limit: 1 GB  
- Soft bandwidth limit: 100 GB per month  
- Soft builds limit: 10 builds per hour (unless using custom GitHub Actions)

**4. How do you update the website?**  
Edit or push new changes to the configured branch (e.g., `main`). GitHub Pages automatically rebuilds and redeploys the site within a minute or two.

**5. What happens when you delete the repo?**  
The hosted website is immediately taken down and its GitHub Pages URL stops working (returns a 404 error).

**6. What is the default file that loads?**  
`index.html` (or `README.md` if `index.html` is not present).

**7. Can you use a custom domain?**  
Yes. You can add your custom domain in **Settings → Pages → Custom domain** and configure the corresponding DNS records (`A` / `CNAME`) with your domain registrar.
