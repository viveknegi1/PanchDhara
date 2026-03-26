# PanchDahra Static Website

Premium static marketing site for PanchDahra ghee.

## Project Structure

```text
.
|-- public/
|   |-- index.html
|   `-- assets/
|       |-- css/
|       |   `-- styles.css
|       |-- js/
|       |   `-- main.js
|       `-- images/
|           `-- logo.png
`-- render.yaml
```

## Run Locally

```bash
python3 -m http.server 8000 --directory public
```

Open: [http://localhost:8000](http://localhost:8000)

## Contact Form Email Setup

The contact form is wired for static email delivery via FormSubmit.

1. Open [public/index.html](/Users/viveknegi1gmail.com/Documents/GitHub/PanchDhara/public/index.html).
2. Find the `data-endpoint` on the contact form.
3. Replace:

```text
https://formsubmit.co/ajax/YOUR_EMAIL@example.com
```

with your real inbox endpoint, for example:

```text
https://formsubmit.co/ajax/you@yourdomain.com
```

Then submit the form once from localhost to activate/verify with FormSubmit.

## Deploy on Render (Recommended)

1. Push this repository to GitHub/GitLab.
2. In Render, choose **New +** -> **Blueprint**.
3. Select the repo. Render reads `render.yaml` automatically.
4. Approve and deploy.

## Manual Render Setup (Alternative)

- Service Type: `Static Site`
- Build Command: `true`
- Publish Directory: `public`
