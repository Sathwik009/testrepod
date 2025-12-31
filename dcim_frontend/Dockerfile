# Stage 1: Builder
# Use RedHat 8 Node.js 20 minimal image
FROM registry.redhat.io/rhel8/nodejs-20-minimal:latest AS builder

# Switch to root to avoid permission issues with COPY and npm install
USER 0

# Set working directory
WORKDIR /opt/app-root/src

# Copy package files
COPY package*.json ./

# Copy .npmrc for custom registry configuration (required for air-gapped env)
COPY .npmrc ./

# Install dependencies
# Using ci for clean install, respecting lock file and .npmrc
RUN npm ci

# Copy the rest of the application code
COPY . .

# Build the application for production
# Output will be in dist/dcim-demo/browser (based on angular.json)
RUN npm run build -- --configuration=production

# Stage 2: Final
# Use RedHat 9 Nginx 22 image
FROM rhel9/nginx-22

# Copy build artifacts from builder stage to Nginx default serving directory
# The rhel9/nginx-22 image serves from /opt/app-root/src by default
# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy build artifacts from builder stage to Nginx default serving directory
# Use trailing slash and dot to ensure we copy CONTENTS of browser directory, not the directory itself
COPY --from=builder /opt/app-root/src/dist/dcim-demo/browser/. /opt/app-root/src/

# Ensure permissions are correct for the non-root user (default user 1001)
# We also need to ensure /etc/nginx/nginx.conf is readable, and /tmp/ paths are usable (default /tmp is sticky)
# Check permissions for /opt/app-root/src
USER 0
RUN chown -R 1001:0 /opt/app-root/src && \
    chmod -R ug+rwx /opt/app-root/src && \
    chown 1001:0 /etc/nginx/nginx.conf && \
    chmod 644 /etc/nginx/nginx.conf && \
    mkdir -p /tmp/client_temp /tmp/proxy_temp_path /tmp/fastcgi_temp /tmp/uwsgi_temp /tmp/scgi_temp && \
    chown -R 1001:0 /tmp && \
    chmod -R 777 /tmp
USER 1001

# Health check
# Checks if Nginx is responding on port 4200 (custom port)
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:4200/ || exit 1

# Expose port 4200 (custom port)
EXPOSE 4200

# Run Nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
