## setear a mano el nombre del proyecto

```sh
export nombre_raya="nombre_compuesto"  
export gitrepo="github"
export nombre_db=${nombre_raya//_/}_db
export nombre_dir=${nombre_raya//_/-}
echo nombre_db: $nombre_db   nombre_dir: $nombre_dir
sudo ls -cal 
```

## traer paquete
```sh
sudo mkdir /opt/npm/$nombre_dir/
sudo chown -R $USER /opt/npm/$nombre_dir/
cd /opt/npm/
git clone https://$gitrepo.com/codenautas/$nombre_dir.git
```

## crear el local-config, ponerle como mínimo una clave nueva y rara a la base de datos (n0 r4r4 4s1!)
```sh
cd /opt/npm/$nombre_dir/
nano local-config.yaml
```

```sh
npm install
npm start -- --dump-db
sudo -u postgres psql < local-db-dump-create-db.sql
sudo -u postgres psql $nombre_db < local-db-dump.sql
mkdir local-install
nano local-install/$nombre_dir.service
```

## Crear un .service más o menos como este:
Reemplazar `nombre-compuesto` y **revisar la versión del node**.
```txt

[Unit]
Description=nombre-compuesto - node

[Service]
ExecStart=/opt/.nvm/versions/node/v8.8.1/bin/node /opt/npm/nombre-compuesto/server/server-nombre-compuesto.js
Restart=always
RestartSec=5
WorkingDirectory=/opt/npm/nombre-compuesto
User=nombre_compuesto_user
Group=runner
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=nombre-compuesto

[Install]
WantedBy=multi-user.target
```

## Levantamos el servicio creando el usuario específico. 

```sh
sudo ln -s /opt/npm/$nombre_dir/local-install/$nombre_dir.service /etc/systemd/system
sudo useradd -m ${nombre_raya}_user
sudo chown -R ${nombre_raya}_user .
sudo chgrp -R runner .
sudo chmod -R g-w,u+wr,o-wr .
sudo systemctl enable $nombre_dir.service
sudo systemctl start $nombre_dir.service

wget --no-proxy localhost:9999/nombre-compuesto
```

## Forma provisoria de configurar el NGINX
```sh
sudo nano /etc/nginx/sites-available/default
```

# agregar
Reemplazar nombre-carpeta(como se ve en la url) y nombre-compuesto (carpeta en /opt/npm/nombre-compuesto) como corresponda, además en proxy_pass cambiar el puerto al que esté en def-config o local-config
```nginx
        location ~ ^/sip?r?/nombre-carpeta/?$ {
            return 301 $scheme://$host$request_uri/menu;
        }
        location ~ /sip?r?/nombre-carpeta {
            rewrite ^/(sip?r?/nombre-carpeta)/(.*)$ /nombre-compuesto/$2 break;
            proxy_pass http://127.0.0.1:3033;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
            proxy_cookie_path /nombre-compuesto /$1;
        }
```

## reiniciamos el nginx
```sh
sudo systemctl restart nginx.service
```