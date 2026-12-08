# Reverse Proxy

Based on your configuration and symptoms, the issue stems from improper path handling in the Nginx reverse proxy configuration. Here's the corrected setup:

### Step-by-Step Solution:
1. **Modify Nginx Configuration**:
   ```nginx
   location /tws {
        proxy_pass http://192.168.17.20:4200/tws; # No trailing slash!
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
   }
   ```

2. **Key Changes**:
   - **Remove `rewrite` rule**: It was stripping paths after `/tws`, causing all requests to hit the backend root.
   - **Fix `proxy_pass` trailing slash**: Using `http://.../tws` (without trailing slash) preserves full request paths.
   - **Add essential headers**: Ensures Next.js receives correct client/URL information.

3. **How This Fixes the Loop**:
   - **Before**: `/tws/dashboard` → Nginx rewrote to `/tws` → Next.js redirected to `/tws/dashboard` (loop).
   - **After**: `/tws/dashboard` → Proxied to `:4200/tws/dashboard` → Next.js correctly redirects to `/tws/login`.

4. **Test Flow**:
   ```bash
   http://192.168.17.20/tws       → 308 → /tws/dashboard
   http://192.168.17.20/tws/dashboard → 307 → /tws/login
   http://192.168.17.20/tws/login    → 200 (Login Page)
   ```

### Additional Checks:
1. **Next.js Configuration**:
   Ensure `basePath` is correctly set in `next.config.js`:
   ```javascript
   module.exports = {
     basePath: '/tws', // Must match Nginx location
     async redirects() {
       return [
         { source: '/', destination: '/dashboard', permanent: true }
       ]
     }
   }
   ```

2. **Nginx Reload**:
   After changes, reload Nginx:
   ```bash
   sudo nginx -s reload
   ```

3. **Clear Browser Cache**:
   Permanent redirects (308) are cached aggressively - clear browser history or use incognito mode.

### Why the Original Config Failed:
- The `rewrite ^/tws/(.*) /tws break;` directive collapsed all paths (e.g., `/tws/dashboard` became just `/tws`).
- Trailing slash in `proxy_pass http://twsfrontend/;` caused path truncation.
- Missing headers prevented Next.js from generating correct redirect URLs.

This configuration preserves the full path after `/tws`, allowing Next.js to handle redirects as designed. The login page should now load correctly when accessing `http://192.168.17.20/tws`.
