# 7COM2008 Task 3 - Static Site

Static site for the cloud-networking emulation.

## Deploy on Render.com

1. Push this folder to a GitHub repo (e.g. `7com2008-task3`).
2. In https://dashboard.render.com click **New -> Static Site**.
3. Connect the GitHub repo.
4. **Publish directory**: `.` (the repo root).
5. **Build command**: *(leave empty)*.
6. Click **Create Static Site**. Render issues a URL such as
   `https://student-26001531-site.onrender.com`.
7. Paste that URL into `task3_cloud.py` (constant `RENDER_URL`) and
   into the report's Task 3 section.
