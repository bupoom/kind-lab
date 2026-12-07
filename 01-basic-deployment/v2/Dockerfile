FROM nginx:alpine
# แทนที่ config เริ่มต้นของ nginx เพื่อเพิ่ม header X-Pod-Name
COPY default.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
