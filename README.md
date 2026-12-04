# Hands-on Lab: Using Git to Track and Manage Changes for a Simple Form

**Student:** Israel Oginni  
**Repository:** [Hands-on-Lab-Git-Version-Control-Change-Management-for-a-Simple-Form](https://github.com/oginniisrael4-bot/Hands-on-Lab-Git-Version-Control-Change-Management-for-a-Simple-Form)

---

## 1. Repository Setup & Baseline
Clone the project repository and navigate into the workspace:
```bash
git clone [https://github.com/oginniisrael4-bot/simple-form.git](https://github.com/oginniisrael4-bot/simple-form.git)
cd simple-form
```

Add client files (`form.html`, `style.css`), stage, commit, and push the baseline:
```bash
git add form.html style.css
git commit -m "Initial commit for simple form"
git push origin main
```

---

## 2. Feature Update & Commit Tracking
Add the phone input field in `form.html` and update `style.css`:
```bash
git add form.html style.css
git commit -m "Added phone number field and updated styles"
git push origin main
```

---

## 3. Inspection & Target Revert
Inspect the commit history log to locate a stable commit hash:
```bash
git log --oneline
```

Revert `form.html` back to the initial working commit snapshot:
```bash
git checkout <commit-hash> -- form.html
```

---

## 4. Isolated Feature Branching (CAPTCHA)
Create and switch to a feature branch for experimental CAPTCHA work:
```bash
git checkout -b feature-add-captcha
# Add CAPTCHA logic in form.html
git add form.html
git commit -m "Added CAPTCHA feature"
```

---

## 5. Upstream Integration & Merge
Switch to `main`, integrate the feature branch, and push updates upstream:
```bash
git checkout main
git merge feature-add-captcha
git push origin main
```

---

## 6. Uncommitted Local Rollback
Discard uncommitted modifications made to local working files:
```bash
git checkout -- style.css
```

---

## 7. Upstream Sync
Fetch and merge the latest remote branch updates locally:
```bash
git pull origin main
```
