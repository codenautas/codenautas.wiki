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