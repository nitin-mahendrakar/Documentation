
[ ps aux | grep nginx ] 
- shows all nginx process.

[ manually setup nginx ]
    
    [ packages need ]
    - build-essential , libpcre3, libpcre3-dev zlib1g zlib1g-dev libssl-dev 
    
    ./configure --sbin-path=/usr/bin/nginx --conf-path=/etc/nginx/nginx.conf 
    --error-log-path=/var/nginx/error.log 
    --http-log-path=/var/log/nginx/access.log --with-pcre --pid-path=/var/run/nginx.pid 
    --with-http_ssl_module 

    [ nginx -V ]
    - shows how is configured.

[ nginx.service file ]

[Unit]
Description=The NGINX HTTP and reverse proxy server
After=syslog.target network-online.target remote-fs.target nss-lookup.target // network-manager fully functional hojaye to aage procced karo. matlab ip assign huve ho tab tak wait karo.
Wants=network-online.target

[Service File Location ] /etc/systemd/system/nginx.service;

Type=forking // background me run karo.
PIDFile=/run/nginx.pid // process_id save karo isme
ExecStartPre=/usr/sbin/nginx -t // test karo nginx.conf sahi hai ya nahi 
ExecStart=/usr/sbin/nginx // nginx start karo 
ExecReload=/usr/sbin/nginx -s reload // nginx -s reload pe ye command chalta hai.
ExecStop=/bin/kill -s QUIT $MAINPID // nginx -s stop pe ye command chalta hai.
PrivateTmp=true

sudo systemctl daemon-reload
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx


[Install]
WantedBy=multi-user.target

[ Mime Types ]
    content-type : text/css browser; response me ye hoga to css file manta hai usko apply karta hai.
    content-type : plain/txt browser reponse index.css usko ignore kardega.
    
    isliye mime types important hai. nginx me mime types add kare.
    types {
        .css    text/css
    } but nginx predefined file deta hai.
    include /etc/nginx/mime.types  types { .... } honge.

[ Location Block ]
    ( Priority Order ) =  ( = , ^~ , ~ or ~* , location {} ) high to low.
    
    location = {} low ;
    location = / {} highest exact url match pe.
    location ^~ {} regex winner 
    location ~ {} regex 
    
[ Rewrite Block ]

    rewrite $uri / last;
    rewrite $uri /error.html break;

    last = saare location block phir se check karega.
    break = $uri_file break; ye server pe file search karega 

[ Buffers & Timeouts ] 

    client_max_body_size 1m; // ek mb ke upar raha to server 413 error body to large.
    client_body_buffer_size 10kb; // body a10kb se upar hogi to disk pe write karega    

    client_header_buffer_size 4kb;
    large_client_header_buffers 4 16kb; // 16kb se over hojaye header to 400 Bad Request Error Dega.

    client_body_timeout 12s; // 12s second me headers nahi bhejta connection break kardega. aur client ke paas 408 request
                                timeout error aayega.
    client_header_timeout 12s; // 12 second me body nahi bheja to server 408 reponse dedega.

    keepalive_timeout 20s;

    sendfile off;     // direct disk se read karke reponse me add karta hai.
    tcp_nopush off;   // 
    tcp_nodelay on; // small packets hold karke nahi rakhta direct response me bhej deta hai.
