SUJITH AJI — INFRASTRUCTURE & DEVOPS PORTFOLIO

Files:
- index.html   Main responsive portfolio page
- profile.webp Portrait cropped from the certification image you supplied

Deploy on Nginx (Linux):
1. Copy both files into your Nginx document root. Common paths:
   /usr/share/nginx/html/  (RHEL / Rocky / CentOS / Amazon Linux)
   /var/www/html/          (Ubuntu / Debian)
2. Back up the existing index:
   sudo cp /usr/share/nginx/html/index.html /usr/share/nginx/html/index.html.bak
3. Copy the new files (adjust source path and destination as needed):
   sudo cp index.html profile.webp /usr/share/nginx/html/
4. Check Nginx configuration:
   sudo nginx -t
5. Reload Nginx:
   sudo systemctl reload nginx

No build step or external libraries are required. The page works as static HTML.
Before publishing, replace the LinkedIn destination with your own profile URL and add your preferred contact details.
